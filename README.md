# 真到 / ATTEND

## An Integrated Attendance Solution Merging Wi-Fi AP Data with Two-Stage Face Recognition

> **Official assignment title** — retained for grading. The implemented system is the **v2
> rotating-QR design**: the Wi-Fi AP / ARP stage of the original proposal was replaced by a
> **rotating QR token bound to a live class session**, and the network condition is now a
> deterministic **subnet check**. See [What changed in v2](#what-changed-in-v2).

**v2.1.0** · FastAPI 0.115 · Flutter 3.x · SQLite · YOLOv8-face + InsightFace ArcFace · **42 tests passing**

---

## Table of contents

- [What this is](#what-this-is)
- [The three-condition rule](#the-three-condition-rule)
- [The rotating QR code — full specification](#the-rotating-qr-code--full-specification)
- [Feature matrix](#feature-matrix)
- [What changed in v2](#what-changed-in-v2)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Database schema](#database-schema)
- [API reference](#api-reference)
- [Attendance rules and error codes](#attendance-rules-and-error-codes)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Demo flow](#demo-flow)
- [Documentation index](#documentation-index)
- [Measured results](#measured-results)
- [Limitations and roadmap](#limitations-and-roadmap)
- [Team](#team)
- [Repository](#repository)
- [License](#license)

---

## What this is

A school attendance system that replaces manual roll-call. A teacher starts a class session from a
web dashboard and projects a **QR code that rotates every 5 seconds** on the classroom screen. A
student scans that QR with the mobile app and takes a selfie. Attendance is granted **only when all
three conditions agree**:

1. the scanned **QR token is valid** for the live class session,
2. the **selfie matches the student's enrolled face** *and* belongs to the logged-in student,
3. the request arrives from the **school network**.

If any condition fails, **no attendance row is written** and the API returns a specific error
explaining which condition failed. The system also records *which* conditions held (client IP,
number of faces detected, similarity confidence), so a decision can be audited later instead of
being collapsed into a single "present" flag.

The core problem it attacks is **proxy attendance** ("titip absen"): a static QR code can be
photographed and shared, a tap card can be handed to a friend, and a face camera can be shown a
photo. A rotating token plus identity-bound face matching closes those specific holes.

---

## The three-condition rule

| # | Condition | Enforced by | Failure response |
|---|---|---|---|
| 1 | Valid, non-expired rotating QR token for a live session | `services/qr_service.validate_token` | `400 Invalid or expired QR code` |
| 2 | Selfie matches the enrolled face **and** equals the logged-in student | `services/attendance.recognize_face` + identity binding in `routers/attendance.py` | `403 Identity mismatch` / `400 Face not recognized` |
| 3 | Client IP inside `SCHOOL_SUBNET` | `services/qr_service.is_school_subnet` | `403 You are not connected to the school network.` |

**ALL THREE are required.** The check-in is also bound to the `student_id` sent by the app, so a
friend's face in front of the camera produces `403` and writes nothing.

---

## The rotating QR code — full specification

This is the heart of the presence proof. Everything below is implemented in
`backend/services/qr_service.py`, `backend/routers/qr_sessions.py`,
`backend/static/dashboard.html`, and `mobile/lib/screens/qr_scanner_screen.dart`.

### 1. Why the code rotates

| Attack | Static QR | Rotating QR (this system) |
|---|---|---|
| Photograph the code and send it to an absent friend | works — code stays valid all class | fails — the code is dead within 10 s |
| Post the code in a group chat | works | fails |
| Reuse last week's code | works if not invalidated | fails — tokens are per session and per phase |
| Screenshot the projector while walking out | works | fails — the student must be present when the live code is on screen |

The rotation converts "I have a picture of the code" into "I am in the room while the code is
being displayed". It does **not** prove the person sat in the room — see
[Limitations](#limitations-and-roadmap).

### 2. Token generation

| Property | Value |
|---|---|
| Source file | `backend/services/qr_service.py` → `generate_token()` |
| Randomness | `secrets.choice` (cryptographically secure, not `random`) |
| Alphabet | `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` — **32 characters** |
| Excluded characters | `0` `O` `1` `I` `L` — visually ambiguous when read aloud or typed by hand |
| Default length | `QR_TOKEN_LENGTH = 6` |
| Search space | 32⁶ = **1,073,741,824** possible tokens |
| Effective guessing window | ~10 s per token (rotation 5 s + grace 10 s), and each wrong attempt is a logged HTTP request |
| Comparison | `secrets.compare_digest` — constant time, no timing side channel |

The token is **not** a secret shared out of band: it is displayed publicly on the projector. Its
job is freshness, not secrecy.

### 3. Session and token lifecycle

```
POST /qr-sessions/start
        │  token = generate_token()        phase = 'start'
        ▼
   ┌─────────┐   every QR_ROTATION_SECONDS (5 s)
   │ ACTIVE  │ ─────────────────────────────► prev_token = token
   │         │                              token      = generate_token()
   └─────────┘                              token_rotated_at = now
        │
        │  POST /qr-sessions/phase  {phase: spot|end}
        │     → new token, prev_token = NULL, phase_started_at = now
        │
        │  POST /qr-sessions/end  (or auto-close after FINAL_CHECK_GRACE_MINUTES)
        ▼
   ┌─────────┐
   │ CLOSED  │  no token accepted
   └─────────┘
```

| Moment | `token` | `prev_token` | Accepted tokens |
|---|---|---|---|
| Session created | new | `NULL` | current only |
| 0–5 s after rotation | new | old | current **and** old (grace) |
| 6–15 s after rotation | new | old | current **and** old (still inside 10 s grace) |
| >15 s after rotation | new | old | current only — old is expired |
| Phase change | new | `NULL` | current only (grace deliberately reset) |
| Session closed | last | last | none |

Rotation happens lazily: the first request that observes a stale `token_rotated_at` performs the
swap, so an idle dashboard costs nothing and a busy one rotates exactly once per interval.

### 4. QR payload schema

The QR encodes **JSON**, not a bare token (`backend/routers/qr_sessions.py`, `get_active_qr_png`):

```json
{
  "session_id": 12,
  "token": "K7M2QX",
  "class_name": "Mathematics A",
  "phase": "start",
  "spot_round": 0
}
```

| Field | Type | Purpose |
|---|---|---|
| `session_id` | int | Which `qr_sessions` row this code belongs to |
| `token` | string | The 6-character rotating token — the only field the server trusts |
| `class_name` | string | Shown to the student for confirmation ("Mathematics A") |
| `phase` | string | `start` \| `spot` \| `end` — lets the app show the right result screen |
| `spot_round` | int | Which spot-check round (0 when not in a spot phase) |

**`room` is deliberately not in the payload**, and no field except `token` is trusted. Everything
else is display data; the server re-derives the session from the token it validates.

The app tolerates both formats: it parses the JSON and uses `payload["token"]`, falling back to the
raw scanned string if the QR is a plain token.

### 5. Server-side rendering

| Property | Value |
|---|---|
| Endpoint | `GET /qr-sessions/active/qr.png` |
| Library | `qrcode[pil] == 8.0.0` (Pillow 10.4 for the image) |
| Call | `qrcode.make(payload, box_size=12, border=2)` |
| Output | PNG bytes in memory (`io.BytesIO`) — never written to disk |
| Cache | `Cache-Control: no-store` so a proxy or browser cannot serve a stale code |
| Error case | `404 No active class session` when nothing is running |

`box_size=12` with `border=2` produces a code that stays scannable when projected on a classroom
LCD from the back row. The PNG is generated per request; there is no cached file to invalidate.

### 6. Dashboard side (the projector)

| Behaviour | Implementation |
|---|---|
| Session state poll | `setInterval(…, 5000)` — projector mode polls every **3000 ms** |
| QR refresh | `qrImage.src = '/qr-sessions/active/qr.png?v=' + Date.now()` (cache-busting) |
| Token readout | The 6 characters are also printed as text (`letter-spacing: 5px`) so a student can type them if the camera fails |
| Phase buttons | Start → Optional Spot Check → Start Final Attendance → End Session |
| Roster refresh | Same 5 s loop; statuses Verified / Partial / Pending / Absent |

The dashboard never generates a QR itself: it only displays the server-rendered PNG, so the code on
the projector and the token in the database can never drift apart.

### 7. App side (the scanner)

| Step | Implementation |
|---|---|
| Detect | `mobile_scanner` 5.2.3, `DetectionSpeed.noDuplicates` |
| Read | `capture.barcodes.first.rawValue` |
| Parse | `jsonDecode` → `payload["token"]`; fallback to the raw string |
| Validate | `POST /qr-sessions/validate {token}` — **before** the camera screen opens |
| On valid | Open the selfie camera with the token attached |
| On invalid | Show the server's reason ("Invalid or expired QR code") and keep scanning |
| Camera handoff | The scanner is disposed before the selfie screen opens (both plugins share Android CameraX) |

Validating first means a stale code fails in under a second, instead of after a photo upload and a
face-recognition round trip.

### 8. Verification and the grace window

```python
if secrets.compare_digest(token, session["token"]):
    return valid                      # current token
if session["prev_token"] and secrets.compare_digest(token, session["prev_token"]):
    if now - token_rotated_at <= QR_GRACE_SECONDS:   # default 10 s
        return valid                  # slow scan, still inside grace
return invalid                        # "Invalid or expired QR code"
```

The grace window exists because a scan takes time: the student aims, the phone focuses, the JSON is
posted. Without it, a code that rotates mid-scan would fail for a student who is physically
present. The window is a deliberate usability/security trade-off — 10 s of extra validity for a
5 s rotation interval.

### 9. End-to-end sequence

```
Teacher browser            FastAPI                        Phone app
      │                       │                               │
      │ POST /qr-sessions/start│                              │
      ├──────────────────────►│ create row, token=T1          │
      │◄──────────────────────┤ phase=start                   │
      │                       │                               │
      │ GET /active/qr.png    │                               │
      ├──────────────────────►│ qrcode.make(JSON{T1})         │
      │◄──────────────────────┤ PNG                           │
      │  (projects T1)        │                               │
      │                       │       scan QR → T1            │
      │                       │◄──────────────────────────────┤ POST /validate {T1}
      │                       │ compare_digest(T1, T1) ✓      │
      │                       ├──────────────────────────────►│ valid, phase=start
      │                       │                               │ selfie
      │                       │◄──────────────────────────────┤ POST /check-qr?token=T1
      │                       │ subnet ✓ token ✓ face ✓ id ✓  │
      │                       ├──────────────────────────────►│ 200 status=partial
      │  (roster: Partial)    │                               │
      │                       │  ── 5 s ──► token T2          │
      │ GET /active/qr.png    │  prev_token=T1                │
      ├──────────────────────►│                               │
      │◄──────────────────────┤ PNG{T2}                       │
```

### 10. Failure modes

| Symptom | Cause | What the system does |
|---|---|---|
| `400 Invalid or expired QR code` | Token older than 10 s after rotation | Reject, no row; the student rescans the live code |
| `400 No active class session` | Teacher has not started, or already ended | Reject with the exact reason |
| `409 Complete the start check-in before this QR phase` | Final/spot QR scanned without a start | Reject, no row |
| `409 Already checked in for this final check` | Duplicate scan of the same phase | Reject, no row |
| Code scans but the phase is wrong | Student kept an old screenshot of a previous phase | Server validates against the **current** phase token; old phase tokens are invalidated on phase change |
| QR unreadable on the projector | Too small, glare, or low projector resolution | Token is also printed as 6 characters; increase `box_size` or move closer |
| Clock skew between machines | Server time is the only clock used | `TIMEZONE` pins the zone; tokens are compared against the server's own `token_rotated_at` |
| Camera unavailable on the phone | Release build stripped MLKit classes | ProGuard keep-rules in `mobile/android/app/proguard-rules.pro` |

### 11. Tunables

| Variable | Default | Effect |
|---|---|---|
| `QR_ROTATION_SECONDS` | `5` | How often the token changes |
| `QR_GRACE_SECONDS` | `10` | How long the previous token stays valid |
| `QR_TOKEN_LENGTH` | `6` | Token length (search space = 32^length) |
| `FINAL_CHECK_GRACE_MINUTES` | `5` | Auto-close window for the `end` phase |

Lowering `QR_ROTATION_SECONDS` tightens the freshness guarantee but increases failed scans;
raising `QR_GRACE_SECONDS` helps slow phones but widens the sharing window. The defaults were
chosen for a classroom LCD and a mid-range Android phone.

---

## Feature matrix

| Feature | Status | Where |
|---|---|---|
| Rotating QR session lifecycle | **Shipped** | `services/qr_service.py` |
| 6-char unambiguous token, constant-time compare | **Shipped** | `qr_service.generate_token`, `validate_token` |
| Server-side QR PNG rendering | **Shipped** | `GET /qr-sessions/active/qr.png` |
| Phase machine `start → (spot)* → end → closed` | **Shipped** | `qr_service.set_phase` |
| Auto-close after the final-check window | **Shipped** | `qr_service.get_active_session` |
| One active session at a time | **Shipped** | `qr_service.create_session` |
| YOLOv8-face detection + duplicate-box merge | **Shipped** | `services/face_detection.py` |
| ArcFace 512-D recognition, cosine ≥ 0.5 | **Shipped** | `services/face_recognition.py` |
| Identity binding to the logged-in student | **Shipped** | `routers/attendance.py` |
| Multi-face rejection (≥ 10 % relative area) | **Shipped** | `services/attendance.py` |
| Two-stage check-in (start → partial, final → verified) | **Shipped** | `routers/attendance.py` |
| Optional spot-check rounds | **Shipped** | `phase=spot`, `spot_round` |
| Duplicate / missing-start rejection (409) | **Shipped** | `routers/attendance.py` |
| Exact-photo replay rejection (409) | **Shipped** | `services/photo_guard.py` |
| Subnet enforcement (`SCHOOL_SUBNET`) | **Shipped** | `qr_service.is_school_subnet` |
| Concurrency cap with retryable 429 | **Shipped** | `MAX_CONCURRENT_RECOGNITIONS` |
| Upload hardening (magic bytes, size, bbox min) | **Shipped** | `routers/faces.py` |
| Enrollment rejects two people in one photo | **Shipped** | `services/attendance.py` |
| Teacher bearer-token auth | **Shipped** | `routers/teachers.py` |
| Class creation + roster enrollment | **Shipped** | `routers/classes.py` |
| Dashboard: QR projection + phase buttons | **Shipped** | `static/dashboard.html` |
| Dashboard: live roster (5 s) + status counts | **Shipped** | `static/dashboard.html` |
| Dashboard: audited manual attendance | **Shipped** | `POST /attendance/manual` |
| Dashboard: roster CSV export | **Shipped** | `GET /attendance/export/csv` |
| Mobile: NIM login, phase-aware home, QR scan, selfie | **Shipped** | `mobile/lib/screens/` |
| Mobile: face enrollment, history, settings | **Shipped** | `mobile/lib/screens/` |
| Schema contract tests + legacy-DB refusal | **Shipped** | `models/database.py`, `tests/test_schema.py` |
| Docker image (CPU-only torch) + compose | **Shipped** | `backend/Dockerfile`, `docker-compose.yml` |
| Demo seed script, E2E smoke test | **Shipped** | `backend/scripts/` |
| Passive liveness heuristic | **Unvalidated** | `services/liveness.py` — not tested against real spoofs |
| Room-level presence | **Not implemented** | Subnet proves network, not room |
| TLS / per-student session token | **Planned** | Hardening phase |
| Multi-school / PostgreSQL | **Out of scope** | Single-school server design |

---

## What changed in v2

The original proposal combined **Wi-Fi AP data (ARP scan / BSSID pinning)** with a **two-stage face
check**. Real-network measurements on the campus network showed the AP stage was not viable: with
client isolation and VLAN segmentation enabled, only the gateway was visible to an ARP scan, and
BSSID pinning required management-plane access the project did not have. That stage was **removed**
and replaced with a design that is deterministic and platform-independent.

| Area | v1 (proposal) | v2 (current) |
|---|---|---|
| Presence proof | ARP scan for the student's MAC on the classroom AP | **Rotating QR token** bound to the live session |
| Network proof | `ap_bssid` pinning + MAC collection | **`SCHOOL_SUBNET`** membership check on the client IP |
| Class definition | `schedules` table with time windows | **`classes` + `qr_sessions`** started by the teacher |
| Check-in | Two selfies, `face_only` fallback | **Start + final selfie**, phase-bound |
| DB tables | `schedules`, `schedule_students`, `ap_logs` | **`classes`, `class_students`, `qr_sessions`** |

**Removed in v2:** `backend/services/wifi_scanner.py` (scapy ARP scanning), `backend/routers/wifi.py`,
`backend/routers/schedules.py`, per-student MAC collection, schedule-based rosters, the `face_only`
two-stage fallback, and auto-prompt polling.

> **Database policy — current schema only.** Databases from the removed schedule-based design are
> **refused at startup** with a clear `RuntimeError` instead of being silently rebuilt (the old
> rebuild dropped tables and rewrote every attendance row to `qr_session_id=0`). Keep such files in
> `backups/`, delete or rename the live `attendance.db`, restart, then restore demo data with
> `python backend/scripts/seed_demo.py --reset` and re-enroll faces. Contract tests:
> `backend/tests/test_schema.py`.

---

## Tech stack

| Component | Technology | Role |
|---|---|---|
| Backend | Python 3.11/3.12, FastAPI 0.115, Uvicorn 0.30 | HTTP API, business logic |
| Database | SQLite via `aiosqlite` 0.20 (async, WAL mode) | Students, faces, classes, sessions, attendance |
| Face detection | Ultralytics **YOLOv8-face** 8.2.100 (`yolov8m-face.pt`, ~50 MB) | Locate faces |
| Face recognition | InsightFace **ArcFace `buffalo_l`**, ONNX Runtime 1.18.1 | 512-D embeddings, cosine matching |
| **QR generation** | **`qrcode[pil]` 8.0.0 + Pillow 10.4** | Server-side PNG, `box_size=12`, `border=2` |
| **QR scanning** | **`mobile_scanner` 5.2.3 (MLKit barcode)** | Detect + decode the payload in the app |
| Mobile app | Flutter 3.x (`zhen_dao` 2.0.0) — `camera`, `http`, `shared_preferences`, `path_provider`, `intl` | Login, scan, selfie, history |
| Teacher dashboard | Single-file vanilla HTML/CSS/JS | Session control, QR projection, roster, CSV |
| Testing | pytest 8.3, pytest-asyncio, httpx | 42 tests, ML mocked |
| Packaging | Docker (CPU-only torch 2.4.1) + `docker compose` | Reproducible deployment |

---

## Architecture

```
[ Student phone (Flutter) ]                 [ Teacher browser ]
   login by NIM · QR scan · selfie            dashboard · QR projection
                |                                     |
                +------------ FastAPI 2.1.0 ----------+
                |  routers/  students · faces · attendance
                |            qr_sessions · teachers · classes
                |  services/ face_detection · face_recognition
                |            qr_service · attendance
                |            photo_guard · liveness
                |  data/     SQLite · YOLO weights · ArcFace models
                +-------------------------------------+
```

Full check-in flow:

```
Teacher                    Server                        Student phone
   │                          │                                │
   │ start session            │                                │
   ├─────────────────────────►│ qr_sessions row (token, phase) │
   │                          │                                │
   │ project rotating QR ◄────┤ /active/qr.png every 5 s       │
   │                          │                                │
   │                          │◄──── scan QR + POST /validate ─┤
   │                          │──── valid, phase ─────────────►│
   │                          │◄──── selfie + POST /check-qr ──┤
   │                          │  1. subnet check               │
   │                          │  2. token check                │
   │                          │  3. YOLO → ArcFace → cosine    │
   │                          │  4. identity binding           │
   │                          │  5. duplicate / replay guard   │
   │                          ├──── 200 partial/verified ─────►│
   │ live roster updates ◄────┤                                │
   │ CSV export ◄─────────────┤                                │
```

The backend is a single process with a **single enforcement point** for attendance. There is exactly
one place in the code where attendance can be granted, which is what makes the system auditable.

---

## Quick start

### Prerequisites

- Python **3.11+**
- Flutter SDK **3.x** (only for the mobile app)
- ~2 GB free disk space (YOLO weights 50 MB + ArcFace `buffalo_l` ~330 MB)

### 1. Backend

```bash
pip install -r backend/requirements.txt

# Download the YOLOv8-face weights (50 MB)
curl -L -o backend/data/models/yolov8m-face.pt \
  https://github.com/YapaLab/yolo-face/releases/download/1.0.0/yolov8m-face.pt

# Start the server from the repository root
uvicorn backend.main:app --reload
```

The InsightFace `buffalo_l` model downloads automatically on first use. Set `INSIGHTFACE_HOME` to
relocate it.

| URL | What |
|---|---|
| `http://localhost:8000/dashboard` | Teacher dashboard |
| `http://localhost:8000/docs` | Interactive API docs (Swagger) |
| `http://localhost:8000/health` | Health check with DB ping |

### 2. Demo data (optional)

```bash
python backend/scripts/seed_demo.py --reset --students 30
```

Creates demo students, a class, an open session, and sample attendance rows. Without `--reset` it
appends; `--students` is capped at 99.

### 3. Mobile app

```bash
cd mobile
flutter pub get
flutter run
```

On first launch, log in with a student NIM. Set the backend URL in **Settings**:

- Android emulator: `http://10.0.2.2:8000`
- Real phone on the same network: `http://<server-ip>:8000`
- USB-tethered phone: `adb reverse tcp:8000 tcp:8000`, then `http://127.0.0.1:8000`

> **Network caveat.** The check-in endpoint enforces `SCHOOL_SUBNET`, so the phone must reach the
> server from an address inside that subnet (loopback is always allowed). On a campus network with
> client isolation, phone→PC HTTP may be blocked — use a controlled hotspot or `adb reverse` for the
> demo.

### 4. Docker

```bash
docker compose up -d --build
docker compose logs -f backend
```

Override the host port with `BACKEND_PORT` if `8000` is taken. Persisted state (database + ArcFace
models) lives in the `backend-data` volume; the YOLO weights are baked into the image when
`backend/data/models/yolov8m-face.pt` exists at build time.

---

## Configuration

Every value is environment-overridable (`backend/config.py`).

| Variable | Default | Description |
|---|---|---|
| `DATABASE_PATH` | `backend/attendance.db` | SQLite database file |
| `DATA_DIR` | `backend/data` | Models, embeddings, enrolled face images |
| `SCHOOL_SUBNET` | `192.168.0.0/16` | Accepted client subnet (loopback always allowed) |
| `QR_ROTATION_SECONDS` | `5` | Token rotation interval |
| `QR_GRACE_SECONDS` | `10` | Grace window for the previous token |
| `QR_TOKEN_LENGTH` | `6` | Token length |
| `FINAL_CHECK_GRACE_MINUTES` | `5` | Auto-close window after the `end` phase |
| `FACE_SIMILARITY_THRESHOLD` | `0.5` | Cosine similarity match threshold |
| `FACE_DUPLICATE_IO_MIN` | `0.6` | Containment ratio for merging duplicate boxes |
| `MULTIPLE_FACES_MIN_RELATIVE_AREA` | `0.10` | Second-face area ratio that counts as another person |
| `YOLO_CONF_THRESHOLD` | `0.25` | Detection confidence |
| `YOLO_IMG_SIZE` | `640` | Detection input size |
| `INSIGHTFACE_MODEL` | `buffalo_l` | ArcFace model pack |
| `INSIGHTFACE_HOME` | auto | Where the ArcFace models are cached |
| `LIVENESS_ENABLED` | `true` | Enable the passive liveness heuristic |
| `LIVENESS_MIN_SCORE` | `0.35` | Minimum liveness score |
| `MAX_CONCURRENT_RECOGNITIONS` | `4` | Concurrent face jobs; excess gets `429` |
| `TEACHER_USERNAME` | `teacher` | Dashboard login username |
| `TEACHER_PASSWORD` | `attendance2026` | Dashboard login password |
| `TEACHER_TOKEN_HOURS` | `8` | Bearer token lifetime |
| `MAX_UPLOAD_BYTES` | `10485760` | Upload cap (`413` above) |
| `MAX_EMBEDDINGS_PER_STUDENT` | `5` | Stored samples per student |
| `MIN_FACE_BBOX_PX` | `40` | Minimum accepted face size at enrollment |
| `TIMEZONE` | system local | IANA name (e.g. `Asia/Jakarta`); needs `tzdata` on Windows |
| `CORS_ORIGINS` | `*` | Comma-separated allowed origins |

> **Set `TEACHER_USERNAME` / `TEACHER_PASSWORD` before any real deployment**, and scope
> `CORS_ORIGINS` to the dashboard's origin.

---

## Database schema

Six tables — source of truth is `backend/models/database.py`, asserted by
`backend/tests/test_schema.py`. Migrations are **additive only** (`ALTER TABLE ... ADD COLUMN`).

| Table | Columns |
|---|---|
| `students` | `id`, `name`, `nim` (UNIQUE), `mac_address` (legacy, unused), `created_at` |
| `faces` | `id`, `student_id`, `embedding` (BLOB), `image_path`, `created_at` |
| `classes` | `id`, `class_name`, `room`, `created_by`, `created_at` |
| `class_students` | `id`, `class_id`, `student_id`, `added_at` — `UNIQUE(class_id, student_id)` |
| `qr_sessions` | `id`, `token`, `prev_token`, `token_rotated_at`, `created_by`, `class_id`, `class_name`, `room`, `started_at`, `ended_at`, `is_active`, `phase` (`start\|spot\|end\|closed`), `spot_round`, `phase_started_at` |
| `attendance` | `id`, `student_id`, `qr_session_id`, `check_type` (`start\|end\|spot`), `spot_round`, `confidence`, `ip_address`, `status`, `timestamp`, `faces_detected`, `manual_by`, `manual_at`, `manual_reason` |

### The six QR columns, explained

| Column | Written by | Meaning |
|---|---|---|
| `token` | `create_session`, `current_token`, `set_phase` | The token currently displayed on the projector |
| `prev_token` | `current_token` (on rotation) | The token displayed before the last rotation; valid only inside the grace window. Reset to `NULL` on a phase change |
| `token_rotated_at` | `current_token`, `set_phase` | Timestamp of the last rotation; the grace window is measured from here |
| `phase` | `create_session`, `set_phase`, `end_session` | `start` \| `spot` \| `end` \| `closed` — which check-in the QR currently authorises |
| `spot_round` | `set_phase` (increments on each spot) | Distinguishes multiple spot checks inside one session |
| `phase_started_at` | `set_phase`, `create_session` | When the current phase began; the `end`-phase auto-close timer starts here |

Indexes: `idx_attendance_session_student`, `idx_class_students_class`.

There is **no `teachers` table**: teacher login uses environment credentials and an in-memory bearer
token, so restarting the server logs every teacher out.

---

## API reference

### Students and faces

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/students/?nim=` | List students, or look up one by NIM (login) |
| `POST` | `/students/` | Create a student (`name`, `nim`) |
| `GET` | `/students/{id}` | Get a student by ID |
| `DELETE` | `/students/{id}` | Delete a student |
| `POST` | `/faces/enroll?student_id=` | Enroll a face (multipart image) |
| `POST` | `/faces/recognize` | Recognize a face without writing attendance |

### Teacher authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/teachers/login` | `{username, password}` → bearer token |
| `POST` | `/teachers/verify` | Check whether the current token is valid |
| `POST` | `/teachers/logout` | Drop the bearer token |

### Classes

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/classes/` | Create a class (teacher auth) |
| `GET` | `/classes/` | List classes |
| `GET` | `/classes/{id}/students` | Class roster |
| `POST` | `/classes/{id}/students` | Enroll students (`{student_ids: [...]}`) |
| `DELETE` | `/classes/{id}/students/{student_id}` | Remove one student (profile kept) |
| `DELETE` | `/classes/{id}` | Delete a class (teacher auth) |

### QR sessions

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/qr-sessions/start` | Start a session (auto-closes any active one) |
| `POST` | `/qr-sessions/phase` | Move phase: `start` \| `spot` \| `end` \| `closed` |
| `POST` | `/qr-sessions/end` | End the session, returns total attendance |
| `GET` | `/qr-sessions/history` | Teacher's recent sessions (teacher auth) |
| `GET` | `/qr-sessions/active` | Active session info (rotates the token when stale) |
| `GET` | `/qr-sessions/active/token` | Current token (lightweight dashboard poll) |
| `GET` | `/qr-sessions/active/qr.png` | QR image (PNG) of the current token |
| `POST` | `/qr-sessions/validate` | Validate a scanned token (`{token}`) |

### Attendance

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/attendance/check-qr?student_id=&token=` | QR check-in with selfie (multipart) |
| `GET` | `/attendance/roster?qr_session_id=` | Roster + attendance status for one session |
| `GET` | `/attendance/today?qr_session_id=` | Today's attendance (joined names) |
| `GET` | `/attendance/student/{id}` | Student history (`limit`, `offset`, `date_from`, `date_to`; total in `X-Total-Count`) |
| `POST` | `/attendance/manual` | Audited manual row after the session closes (teacher auth) |
| `GET` | `/attendance/export/csv?qr_session_id=` | Roster CSV (raw check-in CSV without a session) |

### System

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/dashboard` | Teacher web dashboard |
| `GET` | `/health` | Health check with DB ping (`503` on failure) |

---

## Attendance rules and error codes

| Situation | Status | Message |
|---|---|---|
| Client IP outside `SCHOOL_SUBNET` | `403` | `You are not connected to the school network.` |
| No active session / ended session | `400` | `No active class session` / `Invalid or expired QR code` |
| Student not enrolled in the session's class | `403` | `You are not enrolled in this class` |
| Already checked in for this phase | `409` | `Already checked in for this <phase>` |
| `end`/`spot` before `start` | `409` | `Complete the start check-in before this QR phase` |
| No face in the photo | `400` | `Face not recognized: ...` |
| Two people in frame | `400` | `Multiple faces detected` |
| Face does not belong to the logged-in student | `403` | `Identity mismatch: this face does not belong to the logged-in student` |
| Same image bytes reused | `409` | `This exact photo was already used. Capture a fresh selfie in the app.` |
| Upload too large | `413` | `Image is too large` |
| Non-JPEG/PNG upload | `400` | `Unsupported image format. Use JPEG or PNG` |
| Server saturated with face jobs | `429` | `Server is busy processing other selfies. Please try again in a few seconds.` |
| Manual attendance before the session closes | `409` | `End the class session before marking manual attendance` |

---

## Project structure

```
├── backend/
│   ├── main.py                     # FastAPI entry point, lifespan, /dashboard, /health
│   ├── config.py                   # All settings, env-overridable
│   ├── requirements.txt
│   ├── Dockerfile                  # CPU-only torch, opencv/insightface build deps
│   ├── attendance.db               # Live SQLite database (not committed)
│   ├── static/
│   │   └── dashboard.html          # Teacher dashboard (single-file vanilla JS)
│   ├── models/
│   │   ├── database.py             # Schema, additive migrations, legacy-DB refusal
│   │   └── schemas.py              # Pydantic request/response models
│   ├── services/
│   │   ├── face_detection.py       # YOLOv8-face detection + duplicate-box merging
│   │   ├── face_recognition.py     # ArcFace embeddings + cosine matching
│   │   ├── attendance.py           # Recognition orchestration
│   │   ├── qr_service.py           # Session lifecycle, rotating tokens, subnet check
│   │   ├── photo_guard.py          # Replay detection (photo fingerprints)
│   │   └── liveness.py             # Passive anti-spoof heuristic
│   ├── routers/
│   │   ├── students.py             # Student CRUD + NIM lookup
│   │   ├── faces.py                # Face enrollment + recognition
│   │   ├── attendance.py           # Check-in, roster, manual, history, CSV
│   │   ├── qr_sessions.py          # Session lifecycle + QR PNG
│   │   ├── teachers.py             # Bearer-token teacher login
│   │   └── classes.py              # Classes + enrollment
│   ├── scripts/
│   │   ├── seed_demo.py            # Demo students/class/session/attendance
│   │   ├── smoke_test.py           # End-to-end test against a live server
│   │   ├── evaluate_threshold.py   # FAR/FRR study on stored embeddings
│   │   ├── yolo_tuning.py          # Detection size/confidence grid
│   │   ├── robustness_eval.py      # Recognition robustness study
│   │   ├── bulk_enroll.py          # Batch enrollment from a folder
│   │   └── reenroll_clean.py       # Clean single-person re-enrollment
│   ├── tests/
│   │   ├── test_schema.py          # Schema contract tests
│   │   ├── test_qr_sessions.py     # Session lifecycle + token rotation
│   │   └── test_attendance_qr.py   # Check-in rules (mocked ML)
│   └── data/
│       ├── models/                 # yolov8m-face.pt
│       ├── embeddings/             # Stored face embeddings
│       └── faces/                  # Enrolled face images
├── mobile/
│   └── lib/
│       ├── main.dart               # Login-state routing
│       ├── models/student.dart
│       ├── screens/
│       │   ├── login_screen.dart   # NIM login
│       │   ├── home_screen.dart    # Live session + phase action button
│       │   ├── qr_scanner_screen.dart
│       │   ├── camera_screen.dart  # Selfie capture
│       │   ├── attendance_screen.dart
│       │   ├── enroll_screen.dart
│       │   ├── history_screen.dart
│       │   └── settings_screen.dart
│       └── services/
│           ├── api_service.dart
│           └── session_service.dart
├── docs/                           # Decisions, design, reports, per-member tasks
├── docker-compose.yml
├── AGENTS.md                       # System contract (source of truth for AI assistants)
└── LICENSE
```

---

## Testing

```bash
# Unit + contract tests (ML is mocked — no model files needed, runs in seconds)
python -m pytest backend/tests -q

# End-to-end smoke test against a running server
python backend/scripts/smoke_test.py --base-url http://127.0.0.1:8000

# Concurrency/load variant: N concurrent faceless uploads
python backend/scripts/smoke_test.py --load 30
```

- **42 automated tests pass** (~3.5 s). They cover the schema contract, the QR session lifecycle and
  token rotation, and every check-in rule (identity binding, duplicates, phase order, subnet
  enforcement, replay, upload limits).
- The **smoke test runs 26 checks**: class creation, both QR phases, session close, manual
  attendance, and roster CSV export.
- The suite needs **no ML models**: detection and recognition are mocked in `backend/tests/conftest.py`.

---

## Demo flow

1. Open `http://127.0.0.1:8000/dashboard` and log in as the teacher.
2. Create a class, enroll students, then press **Start Class Session** → the rotating QR appears.
3. Project it on the classroom LCD (it changes every 5 s).
4. On the phone: log in with NIM → **Scan Start QR** → scan → selfie → status **Partial**.
5. Press **Start Final Attendance** → the student scans the new QR → final selfie → **Verified**.
6. The dashboard roster updates every 5 s; **Download CSV** exports the sheet.
7. **End Session** closes the class — QR check-ins are refused afterwards.
8. Optional: mark audited manual attendance, or seed data with
   `python backend/scripts/seed_demo.py --reset --students 30`.

---

## Documentation index

| Path | Contents |
|---|---|
| `AGENTS.md` | System contract: current architecture, endpoints, schema, rules |
| `docs/PROJECT_CONTEXT.md` | Full project context for humans and AI assistants |
| `docs/PLAN_TIMELINE.md` | Milestones, work packages, progress log |
| `docs/MIDYEAR_PRESENTATION_GUIDE.md` | Slide-by-slide presentation guide + demo script |
| `docs/MIDYEAR_REPORT.md` | Mid-year report (abstract → conclusion → appendices) |
| `docs/threshold_report.md` | FAR/FRR study behind `FACE_SIMILARITY_THRESHOLD=0.5` |
| `docs/A/`, `docs/B/`, `docs/C/`, `docs/D/` | Per-member tasks, decisions, evidence |
| `mobile/README.md` | Mobile app guide (screens, build, troubleshooting) |

---

## Measured results

| Measurement | Value |
|---|---|
| Recognition threshold | `0.5`, FAR = FRR = **0.00** across a 0.25–0.65 band |
| Held-out photos matched | 0.78 / 0.96 / 0.81 similarity |
| Detection input size | `640` — **3.8× faster** than 1280 (481 ms vs 1816 ms), identical recall (52/52) |
| Warm recognition latency | 1.5–1.6 s (first call 13.4 s while models load) |
| Cold start → healthy | 17.3 s (Windows 11) / 5.9 s (Linux) |
| Backend RSS with both models | ~1.0 GB |
| SQLite concurrency | 24 parallel writes (823 ms) + 24 parallel reads (68 ms), **0 locks** |
| Automated tests | **42 passed** |
| Smoke test | **26/26 checks** |
| Restore from backup to healthy | 13.9 s |

Every number above traces to a re-runnable script or a document under `docs/`.

---

## Limitations and roadmap

Stated honestly, because they are the questions a reviewer will ask first:

| # | Limitation | Plan |
|---|---|---|
| 1 | No **validated anti-spoofing** — a photo-of-a-photo may pass | evaluate the passive heuristic, document spoof FAR/FRR, add active liveness |
| 2 | The network check proves **subnet membership**, not room presence | future room-level study (AP management plane / BLE beacon) |
| 3 | **SQLite single-writer** — fine for one school server, not a multi-school SaaS | PostgreSQL if the scope grows |
| 4 | **Classroom pilot not yet run** | pilot with real students and record real numbers |
| 5 | Multi-phone scan on a flat hotspot **not measured** | measure with two phones during the pilot |
| 6 | **No TLS / no student session token** — the demo runs on a controlled network | TLS, scoped CORS, per-student token in the hardening phase |
| 7 | Student identity is **claimed** by `student_id` at check-in | per-student session token closes the colluding-pair gap |

---

## Team

| Member | Role |
|---|---|
| A | Lead — ML accuracy, threshold tuning, backend integration, code review |
| B | Documentation, deployment, network validation, demo operations |
| C | Flutter app, teacher dashboard, device testing |
| D | Design, mockups, presentation, reporting |
| E | QA, test coverage, dry runs, demo operations |

---

## Repository

- **Name:** `zhen-dao-attendance`
- **Owner:** `Healme29`
- **URL:** `https://github.com/Healme29/zhen-dao-attendance`

> **Rename status.** The repository is being renamed from its original assignment-length name to
> `zhen-dao-attendance`, because the system no longer uses the Wi-Fi AP / ARP design the old name
> describes. GitHub keeps a permanent redirect from the old URL, so existing links, clones and pull
> requests keep working either way.
>
> If the new URL does not resolve yet, the rename has not been applied on GitHub — use the old URL
> until it is. Local clones refresh their remote once with:
>
> ```bash
> git remote set-url origin https://github.com/Healme29/zhen-dao-attendance.git
> git remote -v
> ```
>
> The official assignment title is still shown at the top of this README, so the repository remains
> identifiable for grading regardless of its URL.

---

## License

MIT License — see [LICENSE](LICENSE) for details.

Face recognition models are third-party and carry their own licences:
[YOLOv8-face](https://github.com/YapaLab/yolo-face) (Ultralytics YOLOv8 terms) and
[InsightFace](https://github.com/deepinsight/insightface) `buffalo_l` (non-commercial research
licence). Real student photographs and embeddings are never committed to this repository.
