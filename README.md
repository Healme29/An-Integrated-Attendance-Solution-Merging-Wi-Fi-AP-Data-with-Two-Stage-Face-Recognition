# 真到 / ATTEND

## An Integrated Attendance Solution Merging Wi-Fi AP Data with Two-Stage Face Recognition

> **Official assignment title** — retained for grading. The implemented system is the **v2 rotating-QR design**: the Wi-Fi AP / ARP stage of the original proposal was replaced by a **rotating QR token bound to a live class session**, and the network condition is now a deterministic **subnet check**.

**v2.1.0** · FastAPI 0.115 · Flutter 3.x · SQLite · YOLOv8-face + InsightFace ArcFace · **42 tests passing**

---

## What this is

A school attendance system that replaces manual roll-call. A teacher starts a class session from a web dashboard and projects a **QR code that rotates every 5 seconds** on the classroom screen. A student scans that QR with the mobile app and takes a selfie.

Attendance is granted **only when all three conditions agree**:

1. The scanned **QR token is valid** for the live class session.
2. The **selfie matches the student's enrolled face** and belongs to the logged-in student.
3. The request arrives from the **school network** (`SCHOOL_SUBNET`).

If any condition fails, **no attendance row is written** and the API returns a specific error explaining which condition failed.

The core problem is **proxy attendance** ("titip absen"): a static QR can be photographed and shared, a card can be handed to a friend, and a face camera can be shown a photo. A rotating token plus identity-bound face matching closes those holes.

---

## How it works (schematic)

```
Teacher browser                          FastAPI backend                         Student phone
      │                                         │                                        │
      │ 1. Start class session                  │                                        │
      ├────────────────────────────────────────►│ qr_sessions row (token, phase)         │
      │                                         │                                        │
      │ 2. Project rotating QR ◄────────────────│ /active/qr.png (PNG, every 5 s)        │
      │  (LCD shows 6-char token)               │                                        │
      │                                         │◄───── 3. Scan QR + POST /validate ─────┤
      │                                         │  valid / invalid                       │
      │                                         │◄───── 4. Selfie + POST /check-qr ─────┤
      │                                         │  1) subnet check                       │
      │                                         │  2) token check                        │
      │                                         │  3) YOLO → ArcFace → cosine ≥ 0.5      │
      │                                         │  4) identity binding to logged-in id   │
      │                                         │  5) duplicate / replay guard           │
      │                                         ├──── 200 partial / verified ───────────►│
      │ 5. Live roster updates ◄────────────────│                                        │
      │ 6. CSV export ◄─────────────────────────│                                        │
```

Phase machine: `start` → (`spot`)* → `end` → `closed`. One active session at a time; starting a new session auto-closes the previous one.

---

## The rotating QR (key facts)

| Item | Value |
|------|-------|
| Token | 6 chars from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (32 chars; no `0/O/1/I/L`) |
| Randomness | `secrets.choice` (cryptographically secure) |
| Comparison | `secrets.compare_digest` (constant time) |
| Rotation | Every `QR_ROTATION_SECONDS` (default 5 s) |
| Grace window | Previous token valid for `QR_GRACE_SECONDS` (default 10 s) |
| Payload | JSON: `session_id`, `token`, `class_name`, `phase`, `spot_round` (`room` excluded; only `token` trusted) |
| Rendering | `qrcode[pil]` → `qrcode.make(payload, box_size=12, border=2)` → PNG, `Cache-Control: no-store` |
| Endpoint | `GET /qr-sessions/active/qr.png` |

The app validates the token (`POST /qr-sessions/validate`) **before** opening the selfie camera, so a stale code fails in under a second.

---

## Quick start

### 1. Backend
```bash
pip install -r backend/requirements.txt

# Download YOLOv8-face weights (50 MB)
curl -L -o backend/data/models/yolov8m-face.pt \
  https://github.com/YapaLab/yolo-face/releases/download/1.0.0/yolov8m-face.pt

uvicorn backend.main:app --reload
```
InsightFace `buffalo_l` downloads automatically on first use. Set `INSIGHTFACE_HOME` to relocate it.

| URL | Purpose |
|-----|---------|
| `http://localhost:8000/dashboard` | Teacher dashboard |
| `http://localhost:8000/docs` | Swagger API docs |
| `http://localhost:8000/health` | Health check |

### 2. Demo data (optional)
```bash
python backend/scripts/seed_demo.py --reset --students 30
```

### 3. Mobile app
```bash
cd mobile
flutter pub get
flutter run
```
Backend URL in **Settings**: Android emulator `http://10.0.2.2:8000`; real phone `http://<server-ip>:8000`; USB `adb reverse tcp:8000 tcp:8000` then `http://127.0.0.1:8000`.

> The phone must reach the server from inside `SCHOOL_SUBNET` (loopback always allowed). Use a controlled hotspot or `adb reverse` for the demo.

### 4. Docker
```bash
docker compose up -d --build
docker compose logs -f backend
```
Container name: `zhen-dao-backend`. Persisted state lives in the `backend-data` volume.

---

## Configuration (env-overridable)

| Variable | Default | Description |
|----------|---------|-------------|
| `SCHOOL_SUBNET` | `192.168.0.0/16` | Accepted client subnet |
| `QR_ROTATION_SECONDS` | `5` | Token rotation interval |
| `QR_GRACE_SECONDS` | `10` | Grace window for previous token |
| `QR_TOKEN_LENGTH` | `6` | Token length |
| `FACE_SIMILARITY_THRESHOLD` | `0.5` | Cosine match threshold |
| `MAX_UPLOAD_BYTES` | `10485760` | Upload cap (413 above) |
| `MAX_EMBEDDINGS_PER_STUDENT` | `5` | Stored samples per student |
| `TIMEZONE` | system local | IANA name, e.g. `Asia/Jakarta` |
| `TEACHER_USERNAME` / `TEACHER_PASSWORD` | `teacher` / `attendance2026` | Dashboard bearer login |

Set `TEACHER_USERNAME` / `TEACHER_PASSWORD` before any real deployment.

---

## Database schema

Six tables — source of truth `backend/models/database.py`, asserted by `backend/tests/test_schema.py`. Migrations are additive only.

| Table | Key columns |
|-------|-------------|
| `students` | `id`, `name`, `nim` (UNIQUE), `mac_address` (legacy), `created_at` |
| `faces` | `id`, `student_id`, `embedding`, `image_path`, `created_at` |
| `classes` | `id`, `class_name`, `room`, `created_by`, `created_at` |
| `class_students` | `class_id`, `student_id` (UNIQUE pair) |
| `qr_sessions` | `token`, `prev_token`, `token_rotated_at`, `phase`, `spot_round`, `is_active` |
| `attendance` | `student_id`, `qr_session_id`, `check_type`, `status`, `confidence`, `ip_address`, `faces_detected`, `timestamp` |

No `teachers` table: teacher login uses env credentials and an in-memory bearer token.

---

## Error codes (selected)

| Situation | Status | Message |
|-----------|--------|---------|
| IP outside `SCHOOL_SUBNET` | 403 | `You are not connected to the school network.` |
| No active session | 400 | `No active class session` / `Invalid or expired QR code` |
| Not enrolled in class | 403 | `You are not enrolled in this class` |
| Already checked in | 409 | `Already checked in for this <phase>` |
| `end`/`spot` before `start` | 409 | `Complete the start check-in before this QR phase` |
| No face / two people | 400 | `Face not recognized` / `Multiple faces detected` |
| Identity mismatch | 403 | `Identity mismatch: ...` |
| Reused photo | 409 | `This exact photo was already used.` |
| Upload too large | 413 | `Image is too large` |

---

## Testing

```bash
python -m pytest backend/tests -q           # 42 passed, ML mocked
python backend/scripts/smoke_test.py --base-url http://127.0.0.1:8000
```

---

## Repository

- **Name:** `zhen-dao-attendance`
- **Owner:** `Healme29`
- **URL:** `https://github.com/Healme29/zhen-dao-attendance`

> **Rename status.** The repository is being renamed from its original assignment-length name to `zhen-dao-attendance`, because the system no longer uses the Wi-Fi AP / ARP design. GitHub keeps a permanent redirect from the old URL, so existing links, clones, and pull requests keep working either way.
>
> If the new URL does not resolve yet, the rename has not been applied on GitHub — use the old URL until it is. Local clones refresh their remote once with:
>
> ```bash
> git remote set-url origin https://github.com/Healme29/zhen-dao-attendance.git
> git remote -v
> ```

The official assignment title is still shown at the top of this README so the repository remains identifiable for grading.

---

## License

MIT License — see [LICENSE](LICENSE).

Face recognition models are third-party: [YOLOv8-face](https://github.com/YapaLab/yolo-face) and [InsightFace](https://github.com/deepinsight/insightface) `buffalo_l`. Real student photographs and embeddings are never committed to this repository.
