# PROJECT CONTEXT — Master Reference for AI Assistants

> **Purpose of this file:** Give any AI coding assistant (OpenCode, Cursor, Copilot, ChatGPT,
> etc.) a complete and concrete picture of this project with ZERO prior knowledge.
> If you are an AI working for team member A, B, C, D, or E: read this file first, then read
> the member's folder (`docs/A/`, `docs/B/`, `docs/C/`, `docs/D/`, or `docs/E/` — the last is
> created when member E's task package is written) which contains a detailed `TASK.md`.
>
> **Single source of truth.** `AGENTS.md` and this file describe the CURRENT system. Documents
> under `docs/archive/` are HISTORICAL ONLY — they describe bugs and blockers that have already
> been fixed. Never use them as a status reference. Older files under `docs/B/` still describe the
> removed schedule-based design and are being rewritten (PR #18).
>
> **Last verified against the codebase:** Saturday, 2026-11-29 (v2.1.0, 42 tests passing).

---

## 1. What this project is

**Project name (official, for grading):** An Integrated Attendance Solution Merging Wi-Fi AP Data
with Two-Stage Face Recognition.
**Product name:** **真到 / ATTEND**.
**Repository:** `zhen-dao-attendance` (renamed; the official title is kept in the README H1 for
grading).

A school attendance system that replaces manual roll-call. The teacher starts a class session from
a web dashboard; a **QR code rotates every 5 seconds** on the classroom screen. A student:

1. Logs in to the Flutter mobile app with their NIM (student ID number),
2. Scans the rotating QR code with the phone,
3. Takes **one selfie**; the backend verifies the face and identity.

**The core rule — attendance is granted only when ALL THREE conditions are met:**

| # | Condition | How it is checked |
|---|-----------|-------------------|
| 1 | **Valid rotating QR token** for a live class session | `services/qr_service.validate_token` — current token, or the previous token inside `QR_GRACE_SECONDS` |
| 2 | **Face match bound to identity** | YOLOv8 detection → ArcFace embedding → cosine ≥ `FACE_SIMILARITY_THRESHOLD` (0.5), and the matched face must equal the logged-in `student_id` |
| 3 | **School network** | Client IP must be inside `SCHOOL_SUBNET` (default `192.168.0.0/16`; loopback always allowed) |

If any condition fails, **no attendance row is written** and a specific HTTP error explains which
condition failed.

**Users:** students (mobile app) and teachers (web dashboard at `/dashboard`).

> **Why the title mentions Wi-Fi AP data.** The original proposal used ARP scanning and BSSID
> pinning. Real-network measurements showed that was not viable (client isolation / VLAN
> segmentation on the campus network), so the presence proof was replaced by a rotating QR token
> and the network proof by a deterministic subnet check. The face pipeline and the two-stage
> start/final check-in were kept. The official title is retained because the assignment is graded
> on it.

---

## 2. Business rules (verified in code — do not re-implement, they exist)

All rules below are ALREADY IMPLEMENTED and covered by the test suite. An AI assistant must NOT
redesign them — only build on top of them.

### Session phases

```
start  →  (spot)*  →  end  →  closed
```

| Phase | Student action | Resulting `attendance.check_type` |
|-------|----------------|-----------------------------------|
| `start` | Scan start QR + selfie | `start` |
| `spot` | Scan spot QR + selfie (optional, teacher-opened; `spot_round` increments) | `spot` |
| `end` | Scan final QR + selfie | `end` |
| `closed` | No check-ins accepted | — |

Allowed transitions: `start → {spot, end, closed}`, `spot → {start, end, closed}`,
`end → {closed}`. Anything else raises a `409`.

### Student status (derived, not stored as a single flag)

| Status | Meaning |
|--------|---------|
| `verified` | Final (`end`) check-in exists, or a manual attendance row exists |
| `partial` | Only the `start` check-in exists |
| `pending` | Enrolled in the class, no check-in yet |
| `absent` | Enrolled in the class, session closed, nothing recorded |

### One active session at a time

`create_session` closes any open session (`is_active = 0`, `phase = 'closed'`) before inserting the
new one. An `end`-phase session left open longer than `FINAL_CHECK_GRACE_MINUTES` (default 5) is
auto-closed the next time it is read.

### Rotating QR mechanics

- Token: **6 characters** from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (32 chars, no `0/O`/`1/I`/`L`),
  drawn with `secrets.choice` → 32⁶ ≈ 1.07 billion possibilities; compared with
  `secrets.compare_digest` (constant time).
- Rotation is **lazy**: the first request that observes a stale `token_rotated_at` performs the swap
  (`prev_token = token`, `token = generate_token()`, `token_rotated_at = now`). An idle dashboard
  costs nothing; a busy one rotates exactly once per interval.
- The previous token stays valid for `QR_GRACE_SECONDS` (10 s), measured from `token_rotated_at`.
- **A phase change issues a new token and resets `prev_token = NULL`**, so a token captured in an
  earlier phase can never authorise the next one.
- **QR payload is JSON**, rendered server-side:
  `{"session_id": N, "token": "K7M2QX", "class_name": "...", "phase": "start|spot|end", "spot_round": 0}`.
  `room` is NOT in the payload, and **only `token` is trusted** — the server re-derives the session.
- Rendering: `qrcode[pil]` 8.0.0 → `qrcode.make(payload, box_size=12, border=2)` → PNG in memory,
  served by `GET /qr-sessions/active/qr.png` with `Cache-Control: no-store`. `box_size=12` keeps the
  code scannable on a classroom LCD from the back row.
- **Dashboard:** polls `/qr-sessions/active` every **5 s** (3 s in projector mode) and reloads the
  PNG with `?v=<Date.now()>` to bypass the cache; the 6 characters are also printed as text so a
  student can type them if the camera fails. The dashboard never renders a QR itself, so the
  projected code and the database cannot drift apart.
- **App:** `mobile_scanner` (`DetectionSpeed.noDuplicates`) → `jsonDecode` → `payload["token"]`,
  falling back to the raw string for a plain-token QR → `POST /qr-sessions/validate` **before** the
  camera opens, so a stale code fails in under a second.
- What this buys: a photographed or shared code is dead within 10 s, so the scanning student must be
  present while the live code is displayed. It does **not** prove room-level presence (§14).

### Error responses (exact strings)

| Situation | HTTP | Detail |
|-----------|------|--------|
| Client IP outside `SCHOOL_SUBNET` | 403 | `You are not connected to the school network.` |
| No active session | 400 | `No active class session` |
| Bad/expired token | 400 | `Invalid or expired QR code` |
| Student not enrolled in the session's class | 403 | `You are not enrolled in this class` |
| Duplicate check-in for this phase | 409 | `Already checked in for this <label>` |
| `end`/`spot` without a prior `start` | 409 | `Complete the start check-in before this QR phase` |
| No face in the photo | 400 | `Face not recognized: <reason>` |
| Two people in frame | 400 | `Multiple faces detected` |
| Face is not the logged-in student | 403 | `Identity mismatch: this face does not belong to the logged-in student` |
| Same image bytes reused | 409 | `This exact photo was already used. Capture a fresh selfie in the app.` |
| Upload too large | 413 | `Image is too large` |
| Not JPEG/PNG | 400 | `Unsupported image format. Use JPEG or PNG` |
| Recognition slots saturated | 429 | `Server is busy processing other selfies. Please try again in a few seconds.` |
| Manual attendance before the session closes | 409 | `End the class session before marking manual attendance` |
| Manual attendance for an already-verified student | 409 | `Student is already verified for this session` |
| Unknown class / session / student | 404 | `Class not found` / `Class session not found` / `Student not found` |

### Other verified facts

- Face recognition uses 512-D InsightFace ArcFace embeddings; cosine similarity threshold
  **0.5** (`FACE_SIMILARITY_THRESHOLD`) — **measured**: FAR = FRR = 0.00 across 0.25–0.65
  (`docs/threshold_report.md`).
- `get_embedding(image, bbox)` expects the FULL image plus the YOLO bounding box (it crops
  internally). It does NOT take a pre-cropped face.
- Face detection: YOLOv8-face (`yolov8m-face.pt`, ~50 MB, from YapaLab/yolo-face),
  `YOLO_IMG_SIZE=640` (measured 3.8× faster than 1280 with identical recall on 52 photos).
- Nested duplicate detector boxes of one face are merged first using **containment** ≥
  `FACE_DUPLICATE_IO_MIN` (0.6), not plain IoU.
- A second face with area ≥ `MULTIPLE_FACES_MIN_RELATIVE_AREA` (0.10) of the largest face counts as
  a second person → 400. Measured: genuine second people 0.147–0.243, background faces 0.007–0.028.
- Token alphabet is `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (no `0/O`, no `1/I`), generated with
  `secrets.choice`, compared with `secrets.compare_digest`.
- QR PNG is rendered server-side with `qrcode[pil]` at `GET /qr-sessions/active/qr.png`.
- Timestamps are stored as explicit LOCAL time strings (`YYYY-MM-DD HH:MM:SS`) because SQLite
  `CURRENT_TIMESTAMP` is UTC. `TIMEZONE` env pins the zone, e.g. `Asia/Jakarta`.
- Enrollment hardening: magic-byte check (JPEG/PNG), `MAX_UPLOAD_BYTES` (10 MB),
  `MIN_FACE_BBOX_PX` (40 px), max `MAX_EMBEDDINGS_PER_STUDENT` (5) samples per student, and a photo
  with two people is rejected (only the largest distinct face is stored).
- Teacher auth is a **bearer token in memory** (no `teachers` table), so restarting the server logs
  every teacher out.
- `attendance.ip_address` and `attendance.faces_detected` are audit columns recorded per check-in.

---

## 3. Tech stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Backend | Python 3.11+ / FastAPI 0.115 / Uvicorn 0.30 | Single app, **6 routers** |
| Database | SQLite via aiosqlite (async, WAL) | `backend/attendance.db`, **6 tables** |
| Face detection | Ultralytics YOLOv8-face 8.2.100 (`yolov8m-face.pt`) | Weights NOT in git, download manually |
| Face recognition | InsightFace ArcFace `buffalo_l`, ONNX Runtime 1.18.1 | Auto-downloads on first use (~330 MB) |
| QR generation | `qrcode[pil]` 8.0.0 + Pillow 10.4 | Server-side PNG, `box_size=12`, `border=2`, `Cache-Control: no-store` |
| QR scanning | `mobile_scanner` 5.2.3 (MLKit barcode) | `DetectionSpeed.noDuplicates`, JSON payload parsed in the app |
| Network check | `ipaddress` subnet membership (`SCHOOL_SUBNET`) | No ARP, no scapy, no Npcap |
| Mobile app | Flutter 3.x (`zhen_dao` 2.0.0) | http, camera, mobile_scanner, shared_preferences |
| Teacher dashboard | Single-file vanilla HTML/JS | `backend/static/dashboard.html` at `/dashboard` |
| Testing | pytest, pytest-asyncio, httpx | ML mocked, no models needed, ~3.5 s |
| Deployment | Docker + docker-compose (CPU-only torch) | Volume `backend-data` persists DB + ArcFace models |

---

## 4. Repository layout (current)

```
project-root/
├── README.md                  # Accurate, up to date — read it
├── AGENTS.md                  # System contract (source of truth)
├── docker-compose.yml
├── backend/
│   ├── main.py                # FastAPI app, CORS, /health, /dashboard
│   ├── config.py              # ALL settings, env-overridable
│   ├── Dockerfile
│   ├── attendance.db          # SQLite (gitignored, do not commit)
│   ├── models/                # database.py (schema + migrations), schemas.py (Pydantic)
│   ├── services/              # face_detection, face_recognition, attendance,
│   │                          # qr_service, photo_guard, liveness
│   ├── routers/               # students, faces, attendance, qr_sessions, teachers, classes
│   ├── utils/helpers.py       # ensure_dir, image_bytes_to_array, ...
│   ├── static/dashboard.html  # Teacher dashboard (single file, no build step)
│   ├── scripts/               # seed_demo, smoke_test, evaluate_threshold, yolo_tuning,
│   │                          # robustness_eval, bulk_enroll, reenroll_clean
│   ├── tests/                 # test_schema, test_qr_sessions, test_attendance_qr (42 tests)
│   └── data/
│       ├── models/            # yolov8m-face.pt (downloaded, not in git)
│       ├── embeddings/        # student_<id>.pkl, pickled 512-D embeddings
│       └── faces/             # enrolled selfie images
├── docs/                      # ALL project documentation lives here
│   ├── PROJECT_CONTEXT.md     # THIS FILE — master reference
│   ├── PLAN_TIMELINE.md       # Milestones, deadlines, progress log (living doc)
│   ├── MIDYEAR_PRESENTATION_GUIDE.md
│   ├── MIDYEAR_REPORT.md
│   ├── threshold_report.md    # FAR/FRR evaluation (measured, real embeddings)
│   ├── meetings/              # Meeting minutes
│   ├── A/ B/ C/ D/ E/         # Per-member TASK.md + DECISIONS.md
│   └── archive/               # OUTDATED historical docs — do not use as reference
└── mobile/
    ├── README.md              # App documentation
    └── lib/
        ├── main.dart          # Login-state routing
        ├── models/student.dart
        ├── screens/           # login, home, qr_scanner, camera, attendance,
        │                      # enroll, history, settings
        └── services/          # api_service.dart, session_service.dart
```

---

## 5. Database schema (current QR session model)

Source of truth: `backend/models/database.py`; contract tests: `backend/tests/test_schema.py`.

- **students**: id, name, nim (UNIQUE), mac_address (legacy, unused), created_at
- **faces**: id, student_id → students.id, embedding (BLOB, pickled), image_path, created_at
- **classes**: id, class_name, room, created_by, created_at
- **class_students**: id, class_id, student_id, added_at (UNIQUE(class_id, student_id))
- **qr_sessions**: id, token, prev_token, token_rotated_at, created_by, class_id, class_name, room,
  started_at, ended_at, is_active, phase ('start'|'spot'|'end'|'closed'), spot_round,
  phase_started_at
- **attendance**: id, student_id, qr_session_id, check_type ('start'|'end'|'spot'), spot_round,
  confidence, ip_address, status, timestamp, faces_detected, manual_by, manual_at, manual_reason

Indexes: `idx_attendance_session_student`, `idx_class_students_class`.

Removed tables (schedule-based design): `schedules`, `schedule_students`, `ap_logs`. A database
containing them is **refused at startup** by design; archive it and start fresh. Migrations are
additive only. There is no `teachers` table (login uses env credentials + in-memory token).

---

## 6. API endpoints (30 + root)

### Students and faces

| Method | Endpoint | Notes |
|--------|----------|-------|
| GET | `/students/?nim=` | List, or lookup by NIM (used by mobile login) |
| POST | `/students/` | Create |
| GET | `/students/{id}` | Read |
| DELETE | `/students/{id}` | Delete |
| POST | `/faces/enroll?student_id=` | Multipart upload, hardening rules apply |
| POST | `/faces/recognize` | Multipart upload → recognized + confidence (no row written) |

### Teachers

| Method | Endpoint | Notes |
|--------|----------|-------|
| POST | `/teachers/login` | `{username, password}` → bearer token (`TEACHER_TOKEN_HOURS`) |
| POST | `/teachers/verify` | Is the current token still valid? |
| POST | `/teachers/logout` | Drop the token |

### Classes

| Method | Endpoint | Notes |
|--------|----------|-------|
| POST | `/classes/` | Create (teacher auth) |
| GET | `/classes/` | List |
| GET | `/classes/{id}/students` | Roster |
| POST | `/classes/{id}/students` | Enroll `{student_ids: [...]}` |
| DELETE | `/classes/{id}/students/{student_id}` | Remove one (profile kept) |
| DELETE | `/classes/{id}` | Delete a class (teacher auth) |

### QR sessions

| Method | Endpoint | Notes |
|--------|----------|-------|
| POST | `/qr-sessions/start` | Start (auto-closes any active one); needs ≥1 student in the class |
| POST | `/qr-sessions/phase` | Move phase: `start` \| `spot` \| `end` \| `closed` |
| POST | `/qr-sessions/end` | End the session, returns `total_attendance` |
| GET | `/qr-sessions/history` | Recent sessions (teacher auth) |
| GET | `/qr-sessions/active` | Active session info (rotates the token when stale) |
| GET | `/qr-sessions/active/token` | Current token (lightweight dashboard poll) |
| GET | `/qr-sessions/active/qr.png` | QR PNG of the current token |
| POST | `/qr-sessions/validate` | Validate a scanned token → `{valid, session_id, class_name, room, phase, spot_round}` |

### Attendance

| Method | Endpoint | Notes |
|--------|----------|-------|
| POST | `/attendance/check-qr?student_id=&token=` | QR check-in with selfie (subnet-checked, identity-bound) |
| GET | `/attendance/roster?qr_session_id=` | Roster + status for one session |
| GET | `/attendance/today?qr_session_id=` | Today's records, joined with names |
| GET | `/attendance/student/{id}` | History: `limit`, `offset`, `date_from`, `date_to`; total in `X-Total-Count` |
| POST | `/attendance/manual` | Audited manual row after the session closes (teacher auth) |
| GET | `/attendance/export/csv?qr_session_id=` | Roster CSV (raw check-in CSV without a session) |

### System

| Method | Endpoint | Notes |
|--------|----------|-------|
| GET | `/dashboard` | Teacher dashboard (HTML, `include_in_schema=False`) |
| GET | `/health` | DB ping, 503 on failure |

---

## 7. Configuration (all env-overridable, `backend/config.py`)

| Env var | Default | Meaning |
|---------|---------|---------|
| `DATABASE_PATH` | `backend/attendance.db` | SQLite file location |
| `DATA_DIR` | `backend/data` | Models, embeddings, faces |
| `SCHOOL_SUBNET` | `192.168.0.0/16` | Accepted client subnet (loopback always allowed) |
| `QR_ROTATION_SECONDS` | `5` | Token rotation interval |
| `QR_GRACE_SECONDS` | `10` | Grace window for the previous token |
| `QR_TOKEN_LENGTH` | `6` | Token length |
| `FINAL_CHECK_GRACE_MINUTES` | `5` | Auto-close window after the `end` phase |
| `FACE_SIMILARITY_THRESHOLD` | `0.5` | Cosine match threshold (measured, D-001) |
| `FACE_DUPLICATE_IO_MIN` | `0.6` | Containment ratio for merging duplicate boxes |
| `MULTIPLE_FACES_MIN_RELATIVE_AREA` | `0.10` | Second-face area ratio that counts as another person |
| `INSIGHTFACE_MODEL` | `buffalo_l` | Recognition model pack |
| `INSIGHTFACE_HOME` | *(auto)* | Where ArcFace models are cached |
| `YOLO_CONF_THRESHOLD` | `0.25` | Detection confidence |
| `YOLO_IMG_SIZE` | `640` | Detection input size (D-002; 1280 only via env for re-measurement) |
| `LIVENESS_ENABLED` | `true` | Passive anti-spoof heuristic on/off |
| `LIVENESS_MIN_SCORE` | `0.35` | Minimum liveness score |
| `MAX_CONCURRENT_RECOGNITIONS` | `4` | Concurrent face jobs; excess → 429 |
| `TEACHER_USERNAME` | `teacher` | Dashboard username — CHANGE before deployment |
| `TEACHER_PASSWORD` | `attendance2026` | Dashboard password — CHANGE before deployment |
| `TEACHER_TOKEN_HOURS` | `8` | Bearer token lifetime |
| `TIMEZONE` | *(unset → system local)* | IANA name, e.g. `Asia/Jakarta` (needs `tzdata` on Windows) |
| `MAX_UPLOAD_BYTES` | `10485760` | Upload cap (413 above) |
| `MAX_EMBEDDINGS_PER_STUDENT` | `5` | Enrollment sample cap |
| `MIN_FACE_BBOX_PX` | `40` | Reject tiny faces |
| `CORS_ORIGINS` | `*` | Comma-separated whitelist |

---

## 8. Verified project status — 2026-11-29

**Overall: the v2 core feature set is complete and demonstrable end-to-end on a real phone and a
real server. What remains is classroom validation, anti-spoofing, security hardening, and the final
report.**

### Done and verified

- ✅ Rotating QR session lifecycle: 6-char token, 5 s rotation, 10 s grace, one active session,
  auto-close after the final-check window
- ✅ Phase machine `start → (spot)* → end → closed` with transition validation (409 on illegal moves)
- ✅ Identity-bound face check-in: start/final/spot, duplicate + missing-start + replay rejection
- ✅ Multi-face rejection with duplicate-box merging; enrollment rejects two people
- ✅ Subnet enforcement with the exact 403 message
- ✅ Concurrency cap with retryable 429; upload hardening (magic bytes, size, bbox min, sample cap)
- ✅ Teacher auth (bearer token), class creation, student enrollment, class deletion
- ✅ Dashboard: rotating QR projection, phase buttons, live roster (5 s), manual attendance, CSV export
- ✅ Full Flutter flow on a real device: NIM login, phase-aware home, QR scan, selfie, history,
  enrollment, settings
- ✅ Schema contract tests (fresh DB, additive migration, legacy refusal without data loss)
- ✅ Test suite: **42 tests passing** (~3.5 s, mocked ML)
- ✅ E2E smoke test: **26/26 checks** against a live server
- ✅ Threshold measured on real embeddings: FAR = FRR = 0.00 across 0.25–0.65 at 0.5
- ✅ Detection tuned: 640 is 3.8× faster than 1280 with identical recall

### Open items (this is what the team actually works on now)

| # | Item | Owner |
|---|------|-------|
| 1 | Classroom pilot with real students; record linkage %, verified %, latency | A leads, all support |
| 2 | Validate the passive liveness heuristic against real spoof attempts; document spoof FAR/FRR | A |
| 3 | Measure the flat-hotspot multi-phone scan (two phones, one session) | B |
| 4 | Security hardening: TLS, per-student session token, scoped CORS, rate-limit tuning | A + B |
| 5 | Rewrite `docs/B/*` from the schedule-based design to the QR design (PR #18) | B |
| 6 | Deployment on a school machine; Docker validated on target hardware | B |
| 7 | Final report + release build v1.0 | D + all |

---

## 9. Team structure

| Member | Role | Documentation folder |
|--------|------|----------------------|
| **A** (lead) | ML accuracy validation, threshold tuning, backend, integration, code review | `docs/A/` |
| **B** | Documentation, deployment, network validation, demo operations | `docs/B/` |
| **C** | Flutter app, teacher dashboard, device testing | `docs/C/` |
| **D** | Design, mockups, presentation, reporting | `docs/D/` |
| **E** | QA, test coverage, dry runs, demo operations | `docs/E/` |

Every member keeps a `docs/<X>/DECISIONS.md` log (problem → options → evidence → decision →
consequences). This "measure before you decide" discipline is a graded part of the project.

---

## 10. Milestones (see `docs/PLAN_TIMELINE.md` for the full plan)

| Milestone | Deadline (approx.) | What must exist |
|-----------|--------------------|-----------------|
| **M1 — Progress report** | **Nov 1, 2026** | Real-data threshold report, real-network results, real-device test log, written progress report |
| **M2 — Presentation & demo** | **Jan 18, 2027** | Live end-to-end demo on a real phone + real Wi-Fi, pilot classroom test, slides + demo script + backup video |
| **M3 — Final submission** | **Mar 18, 2027** | Code freeze, regression-tested release build v1.0, deployment on a school machine, complete final report |

M2 is executed as **four large work packages with fixed gates**, not as a task list: see
`docs/PLAN_TIMELINE.md` §2.

---

## 11. Development environment facts (the team's machine)

- Windows. **No Npcap / scapy needed** anymore (ARP scanning was removed in v2).
- Flutter SDK at `C:\flutter` (on PATH); Android SDK at `C:\Android\Sdk`
  (platform 36, build-tools 36.0.0); JDK 17 (Eclipse Adoptium 17.0.16.8).
- Backend run from repo root: `uvicorn backend.main:app --reload` (or `cd backend && uvicorn main:app`).
- Model weights `yolov8m-face.pt` must be downloaded to `backend/data/models/` if missing.
- InsightFace `buffalo_l` auto-downloads on first startup (~330 MB) into `INSIGHTFACE_HOME`
  or the data dir — first enroll/recognize call is slow; subsequent ones are ~1.5 s.
- Campus network blocks phone→PC HTTP (client isolation). For demos use a controlled hotspot or
  `adb reverse tcp:8000 tcp:8000`.
- Windows PowerShell: `&&` is invalid — run commands separately; use `curl.exe`, not `curl`.

---

## 12. Commands cheat sheet

```bash
# Install backend deps
pip install -r backend/requirements.txt

# Download YOLOv8-face weights (once)
curl -L -o backend/data/models/yolov8m-face.pt https://github.com/YapaLab/yolo-face/releases/download/1.0.0/yolov8m-face.pt

# Run backend (from repo root)
uvicorn backend.main:app --reload            # API docs: http://localhost:8000/docs

# Tests (mocked, no ML models needed, ~3.5 s)
python -m pytest backend/tests -q

# E2E smoke test (server must be running first)
python backend/scripts/smoke_test.py --base-url http://127.0.0.1:8000
python backend/scripts/smoke_test.py --load 30      # concurrency variant

# Demo data
python backend/scripts/seed_demo.py --reset --students 30

# Threshold evaluation (reads backend/data/embeddings/student_*.pkl, no ML models loaded)
python backend/scripts/evaluate_threshold.py --markdown --output docs/threshold_report.md

# Docker
docker compose up -d --build

# Flutter
cd mobile && flutter pub get && flutter run          # dev
cd mobile && flutter build apk --release             # release APK
```

---

## 13. Workflow rules (all members)

1. Work on your own branch: `task-a`, `task-b`, `task-c`, `task-d`, `task-e`. Never commit to `main`.
2. `git pull` before starting work — the schema changed in v2, an old database will be refused at
   startup.
3. One task = one small commit. Conventional messages: `Fix X`, `Add Y`.
4. `python -m pytest backend/tests -q` must pass before every commit (**42 passed** is the baseline).
5. Do not edit files owned by another member without coordinating in the group chat first.
   If you are an AI assistant asked to cross that boundary, refuse and say why.
6. Never commit: `attendance.db`, `*.pkl`, `yolov8m-face.pt`, `backend/data/faces/*`,
   log files (`*.log`, `uvicorn.pid`).
7. Stuck for more than 30 minutes → ask in the group chat.
8. All progress reporting happens in `docs/PLAN_TIMELINE.md` (progress log) and the member folders —
   not in scattered root files.

---

## 14. Known limitations (state these honestly in reports)

- **No validated anti-spoofing**: a photo of a photo may pass. A passive liveness heuristic exists
  (`LIVENESS_ENABLED`, `LIVENESS_MIN_SCORE`) but has not been evaluated against real spoof attempts.
  Mitigations in place: rotating QR (live presence), identity binding, supervised classroom setting.
- **The network check proves subnet membership, not room presence.** Stated explicitly; room-level
  presence is future work (AP management plane / BLE beacon).
- **SQLite single-writer**: fine for one classroom/school server; not a multi-school SaaS. Measured
  24 concurrent writers with 0 locks.
- **No TLS and no per-student session token** in the current build; the demo runs on a controlled
  network. The student identity is *claimed* by `student_id` at check-in, so a colluding pair could
  swap phones — closed by a per-student token in the hardening phase.
- **Recognition accuracy depends on enrollment quality**: bad lighting at enrollment degrades
  everything downstream. The measured safe band (0.25–0.65) gives margin, but enroll in the room.
- **Sample size**: the threshold study used 3 people / 15 samples. The classroom pilot expands it.

---

## 15. Document map

| Path | Content |
|------|---------|
| `AGENTS.md` | System contract: architecture, endpoints, schema, rules (source of truth) |
| `README.md` | Public project README: features, quick start, API, config, limitations |
| `docs/PROJECT_CONTEXT.md` | This file — read first |
| `docs/PLAN_TIMELINE.md` | Milestones, work packages, living progress log |
| `docs/MIDYEAR_PRESENTATION_GUIDE.md` | Slide-by-slide deck spec, demo script, fallback plan, Q&A |
| `docs/MIDYEAR_REPORT.md` | Mid-year report: abstract → 12 chapters → appendices |
| `docs/threshold_report.md` | FAR/FRR evaluation output (measured on real embeddings) |
| `docs/meetings/` | Minutes of team discussions (English) |
| `docs/A/`, `docs/B/`, `docs/C/`, `docs/D/`, `docs/E/` | Per-member `TASK.md` (what to do) + `DECISIONS.md` |
| `docs/archive/` | Historical docs — outdated status, kept for the record only |
