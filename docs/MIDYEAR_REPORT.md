# Mid-Year Project Report

## An Integrated Attendance Solution Merging Wi-Fi AP Data with Two-Stage Face Recognition

> **Report type:** Mid-year progress report
> **Project code name:** 真到 / ATTEND — Student Attendance System
> **Date:** November 2026
> **Team:** A (lead / ML), B (backend / deployment), C (mobile / dashboard), D (design / reporting), E (QA / operations)
> **Language:** English (project rule — see `AGENTS.md`)
>
> **How to use this file with a document generator:** paste this file and instruct the model to
> "produce a formatted DOCX report with a title page, table of contents, numbered chapters as in
> the headings below, and the tables rendered as tables." Keep the numbers exactly as written —
> every number is a measurement, not an estimate.

---

## Abstract

Manual roll-call is slow and easy to fake, and single-factor digital attendance (a shared card,
a photographed QR, or a photo held up to a face camera) is trivially defeated. This project
builds an integrated attendance system that grants attendance only when **three independent
conditions agree**: (1) a **rotating QR token** that belongs to the live class session, (2) a
**selfie that matches the enrolled face** and belongs to the logged-in student, and (3) a
request that arrives from the **school network**. The system consists of a FastAPI backend with
an SQLite database, a Flutter mobile app for students, and a single-file teacher dashboard. Face
detection uses YOLOv8-face and face recognition uses InsightFace ArcFace (512-D embeddings,
cosine similarity threshold 0.5, measured FAR = FRR = 0.00 across a 0.25–0.65 band). At the
mid-year checkpoint the core feature set is complete and demonstrable end-to-end on a real phone
and a real server; the automated suite reports 42 passing tests and the end-to-end smoke test
reports 26/26 checks. This report documents the design, the measured results, the honest
limitations, and the plan to the final submission.

---

## Table of Contents

1. Introduction
2. Background and Technology
3. System Design and Architecture
4. Methodology: The Core Algorithms
5. Implementation
6. Results and Evaluation
7. Testing and Quality Assurance
8. Security, Ethics, and Limitations
9. Project Management
10. Mid-Year Progress Assessment
11. Remaining Work and Plan to Final Submission
12. Conclusion
- References
- Appendix A — API Reference
- Appendix B — Configuration
- Appendix C — Commands

---

## 1. Introduction

### 1.1 Background

Classroom attendance is usually taken by roll-call or a signature sheet. Both cost class time
and both are easy to fake: a student can answer for an absent friend, or sign and leave. The
common phrase for this in practice is proxy attendance ("titip absen"). Digital alternatives
have their own weaknesses — a tap card can be handed to a friend, a fixed QR code can be
photographed and shared over a chat app, and a pure face scan can be fooled by a photograph of a
photograph.

### 1.2 Problem statement

The project addresses a single question: **how can a school verify that the right student is
actually present for a class, without relying on a single factor that can be shared or faked?**

### 1.3 Objectives

1. Design an attendance check-in that requires several independent proofs of presence.
2. Bind each check-in to a specific live class session so a code from yesterday is useless.
3. Bind each selfie to a specific student identity, not just "a face in the database".
4. Provide a teacher workflow that is fast, auditable, and exportable.
5. Measure, not assume: every threshold and performance claim must trace to a re-runnable
   measurement.

### 1.4 Scope

**In scope (current build):** rotating-QR class sessions; two-stage (start/final) face check-in;
class enrollment; teacher authentication; live roster; CSV export; manual (audited) attendance;
a passive liveness heuristic; basic network-subnet verification.

**Out of scope (future work):** active anti-spoofing; room-level presence; multi-school
deployment; TLS and full user-account management.

### 1.5 Contributions at the mid-year checkpoint

- A working end-to-end system (backend + app + dashboard) demonstrable today.
- A measured recognition threshold and detection configuration, with the evidence recorded.
- A rotating-token QR mechanism that defeats code sharing.
- An honest limitations analysis and a plan to close each gap.

---

## 2. Background and Technology

| Layer | Technology | Role |
|---|---|---|
| Backend | Python 3.12, FastAPI 2.1.0, Uvicorn | HTTP API, business logic |
| Database | SQLite via `aiosqlite` (async) | Students, faces, classes, sessions, attendance |
| Face detection | Ultralytics YOLOv8-face (`yolov8m-face.pt`) | Locate faces in an image |
| Face recognition | InsightFace ArcFace `buffalo_l`, ONNX Runtime | 512-D embeddings, cosine matching |
| Mobile app | Flutter (Android + iOS) | Login, QR scan, selfie, history |
| Teacher dashboard | Single-file vanilla HTML/JS | Session control, live roster, CSV |
| Testing | pytest, pytest-asyncio, httpx | Automated tests with mocked ML |

**Why these choices.** YOLOv8-face is accurate and fast enough on CPU; ArcFace is a standard,
well-understood face embedding model; SQLite is appropriate for a single classroom server and
was measured to handle 24 concurrent writers without lock errors; and a single FastAPI process
keeps deployment simple for a machine that must run offline during a demo.

---

## 3. System Design and Architecture

### 3.1 High-level architecture

```
[ Student phone (Flutter) ]        [ Teacher browser ]
        |  QR scan + selfie                 |  session control
        v                                   v
        +------------- FastAPI backend -------------+
        |  routers: students, faces, attendance,    |
        |           qr_sessions, teachers, classes   |
        |  services: face_detection, face_recognition,|
        |            qr_service, attendance,          |
        |            photo_guard, liveness            |
        |  data: SQLite  +  YOLO weights  +  ArcFace  |
        +--------------------------------------------+
```

The backend is a single process with a single enforcement point for attendance. This is a
deliberate design choice: there is exactly one place in the code where attendance can be
granted, which makes the system auditable.

### 3.2 The three-condition rule

Attendance is granted only when **all three** hold:

| # | Condition | Enforced by |
|---|---|---|
| 1 | Valid, non-expired QR token for a live session | `services/qr_service.validate_token` |
| 2 | Selfie matches the enrolled face **and** equals the logged-in student | `services/attendance.recognize_face` + identity binding in `routers/attendance` |
| 3 | Request originates from the school subnet | `services/qr_service.is_school_subnet` |

If any condition fails, **no attendance row is written** and a specific HTTP error is returned.

### 3.3 Class session lifecycle

A session belongs to one class and moves through fixed phases:

```
start  →  (spot)*  →  end  →  closed
```

- **start:** students scan the start QR and take a selfie → status `partial`.
- **spot (optional):** the teacher may open one or more spot checks mid-class.
- **end:** students scan a *new* final QR and take a final selfie → status `verified`.
- **closed:** no further check-ins are accepted.

Only one session may be active at a time; starting a new session auto-closes the previous one.
An `end`-phase session that is left open past the final-check grace period is auto-closed.

### 3.4 Database schema

The current schema has six tables (source of truth: `backend/models/database.py`, asserted by
`backend/tests/test_schema.py`):

| Table | Key columns | Purpose |
|---|---|---|
| `students` | id, name, nim (UNIQUE), mac_address (unused), created_at | Student identities |
| `faces` | id, student_id, embedding (BLOB), image_path, created_at | Enrolled face embeddings |
| `classes` | id, class_name, room, created_by, created_at | Classes owned by a teacher |
| `class_students` | id, class_id, student_id, added_at (UNIQUE) | Class roster |
| `qr_sessions` | id, token, prev_token, token_rotated_at, class_id, class_name, room, started_at, ended_at, is_active, phase, spot_round, phase_started_at | Class sessions |
| `attendance` | id, student_id, qr_session_id, check_type, spot_round, confidence, ip_address, status, timestamp, faces_detected, manual_by, manual_at, manual_reason | Check-in records |

**Schema policy.** The project supports the current schema only. Databases from an earlier
(removed) schedule-based design are **refused at startup** with a clear error instead of being
silently rebuilt, so no data is lost to a migration surprise. Migrations are additive
(`ALTER TABLE ... ADD COLUMN`) only. This policy is itself covered by contract tests.

---

## 4. Methodology: The Core Algorithms

### 4.1 Rotating QR tokens

- The token is a **6-character** string drawn from an unambiguous alphabet
  (`ABCDEFGHJKLMNPQRSTUVWXYZ23456789` — no `0/O`, no `1/I`), generated with a cryptographic
  random source.
- The token **rotates every `QR_ROTATION_SECONDS` (default 5 s)**. The previous token remains
  acceptable for **`QR_GRACE_SECONDS` (default 10 s)** so that a slow scan does not fail.
- The token is rendered server-side as a QR PNG and displayed on the teacher's screen. The QR
  payload is JSON: `{session_id, token, class_name, phase, spot_round}`.
- Comparison is constant-time (`secrets.compare_digest`) to avoid timing side channels.

**Why it works.** A static QR can be photographed and shared. A rotating token means the shared
image is almost always expired by the time it is scanned, so the scanning student must be
physically present when the live code is on screen.

### 4.2 Face detection and recognition

1. **Detection.** YOLOv8-face returns face bounding boxes. Nested duplicate boxes of the same
   face are merged first (containment ≥ 0.6), because the detector can emit 2–3 boxes for one
   face at high input sizes.
2. **Multi-face rejection.** A second face whose area is ≥ 10 % of the largest face is treated as
   a second person → **400 multiple faces detected**. (Measured separation: genuine second people
   scored 0.147–0.243 relative area; background faces 0.007–0.028.)
3. **Recognition.** ArcFace produces a 512-D embedding; the check-in image is compared to the
   student's stored embeddings by **cosine similarity**. A match requires similarity ≥
   `FACE_SIMILARITY_THRESHOLD` (default **0.5**).
4. **Identity binding.** The matched student must equal the logged-in `student_id`; otherwise
   **403 identity mismatch** and no row is written.

### 4.3 Threshold selection (measured)

The recognition threshold was chosen from a real evaluation over stored embeddings
(`backend/scripts/evaluate_threshold.py`; full table in `docs/threshold_report.md`):

- 3 people, 15 samples, 30 genuine pairs, 75 impostor pairs.
- **FAR = FRR = 0.00** across the whole **0.25–0.65** band at threshold 0.5.
- After a clean re-enrollment (single-person photos only), the impostor tail moved down further
  (FAR reached 0 already at 0.20), widening the safe band. The decision stayed **0.5** because the
  band is wide and 0.5 was live-proven on a real phone.

Detection configuration was chosen from a grid over 52 photos (`backend/scripts/yolo_tuning.py`):

- `YOLO_IMG_SIZE=640` is **3.8× faster** than 1280 (median **481 ms** vs **1816 ms**) with
  **identical detection** (52/52).
- `YOLO_CONF_THRESHOLD=0.25`; changing it across 0.25–0.35 changed nothing on well-lit selfies.

### 4.4 Network condition

The check-in request's client IP must belong to `SCHOOL_SUBNET` (default `192.168.0.0/16`;
loopback is always allowed for on-server testing). This proves the device is on the school
network. It does **not** prove the person is in the room — this is stated as a limitation, and
room-level presence is future work.

### 4.5 Duplicate, replay, and abuse controls

- **Duplicate phase check-in** for the same student + session + phase → **409**.
- **`end`/`spot` without a prior `start`** → **409**.
- **Exact-photo replay** (same image bytes reused) → **409** (`services/photo_guard.py`).
- **Rate limiting:** at most `MAX_CONCURRENT_RECOGNITIONS` (default 4) concurrent face jobs;
  excess requests receive a retryable **429** so a whole class scanning at once cannot exhaust
  the server.
- **Upload hardening:** JPEG/PNG magic-byte check, `MAX_UPLOAD_BYTES` cap (**413**), and a
  minimum face size at enrollment.

---

## 5. Implementation

### 5.1 Backend

Six routers: `students`, `faces`, `attendance`, `qr_sessions`, `teachers`, `classes`. The teacher
endpoints require a bearer token obtained from `POST /teachers/login` (credentials are
environment-driven; tokens live in memory and expire after `TEACHER_TOKEN_HOURS`, default 8 h).
The application runs with `uvicorn backend.main:app`. A `/health` endpoint pings the database and
returns **503** on failure.

### 5.2 Mobile app

A Flutter app with screens for login (NIM), home (live session + phase), QR scan, selfie camera,
face enrollment, history, and settings. The home screen polls the active session every 5 s so it
reacts when the teacher changes phase. The QR scanner validates the token server-side **before**
opening the selfie camera, so invalid/expired codes fail fast. The scanner releases its camera
before the selfie screen opens, because both plugins share the Android CameraX provider — a real
bug found and fixed during device testing.

### 5.3 Teacher dashboard

A single-file HTML/JS page at `/dashboard` (no build step). It provides: teacher login; class
creation and student enrollment; start/stop session; a projected rotating QR; phase buttons
(Start / Optional Spot Check / Start Final Attendance / End Session); a live roster with
Verified / Partial / Pending / Absent counts; manual attendance; and roster CSV download.

### 5.4 Demo data and tooling

`backend/scripts/seed_demo.py` creates demo students, a class with an open session, and sample
attendance rows for offline demonstration. Other scripts support threshold evaluation
(`evaluate_threshold.py`), clean re-enrollment (`reenroll_clean.py`), robustness evaluation
(`robustness_eval.py`), and YOLO tuning (`yolo_tuning.py`).

---

## 6. Results and Evaluation

All numbers below are measured and traceable to a script or a document under `docs/`.

### 6.1 Face recognition accuracy

| Metric | Result | Source |
|---|---|---|
| Recognition threshold | 0.5 (chosen) | `docs/threshold_report.md` |
| FAR / FRR at 0.5 | 0.00 / 0.00 | `docs/threshold_report.md` |
| Safe band | 0.25–0.65 fully separated | `docs/threshold_report.md` |
| Held-out photos matched | 0.78 / 0.96 / 0.81 similarity | `docs/PLAN_TIMELINE.md` (2026-11-25) |
| Detection recall (52 photos) | 52/52 at all tested settings | `docs/A/yolo_tuning.md` |

### 6.2 Performance

| Measurement | Value | Notes |
|---|---|---|
| Cold start → healthy | 17.3 s (Windows 11) / 5.9 s (Linux) | dominated by `torch` import |
| First recognition (cold model) | 13.4 s | lazy model load |
| Warm recognition | 1.5–1.6 s | after warm-up |
| Backend RSS with both models | ~1.0 GB | YOLO + ArcFace resident |
| Dependency install (fresh venv) | 577 s | Python 3.12, pinned set |
| Seed demo data | 0.7 s | 5 students + open session |

### 6.3 Reliability

| Measurement | Value |
|---|---|
| Automated test suite | **42 passed** (~3.5 s) |
| End-to-end smoke test | **26/26 checks** |
| SQLite 24 parallel writes | 823 ms total, 24×200, 0 locks |
| SQLite 24 parallel reads | 68 ms total, 24×200, 0 locks |
| Backup copy | 1.2 ms (40 KB) |
| Restore to healthy | 13.9 s |

### 6.4 Network verification

The subnet check is a simple, robust IP-membership test. Earlier designs used ARP scanning and
BSSID pinning, which were removed: ARP scanning only works on flat networks with client
isolation disabled, and on the campus network only the gateway was visible (client isolation /
VLAN segmentation). The current subnet check is deterministic and platform-independent. A scan
with multiple real phones on a flat hotspot remains **not measured yet**.

---

## 7. Testing and Quality Assurance

- **Automated tests:** 42 passing, covering schema contracts, QR session lifecycle, and QR
  attendance logic (identity binding, duplicate rejection, subnet enforcement, phase rules). ML
  inference is mocked, so the suite runs in seconds without model files.
- **Schema contract tests:** assert the exact six-table schema, idempotent initialization, refusal
  of legacy databases without data loss, and additive upgrade of an earlier QR database.
- **End-to-end smoke test:** drives a real server through class creation, both QR phases, session
  close, manual attendance, and roster CSV export (26/26).
- **Device testing:** the app was exercised on a real Android phone; the campus network blocked
  phone→PC HTTP, so the documented path is a controlled hotspot or `adb reverse`.

---

## 8. Security, Ethics, and Limitations

### 8.1 Security posture (current)

- Teacher actions require a bearer token; student endpoints do not (demo scope).
- No TLS in the current build; the demo runs on a network the team controls and is not exposed to
  the internet.
- Upload hardening (magic bytes, size cap) is enforced.
- Face data (crops, embeddings, database) is unencrypted at rest; real student photos are never
  committed to the repository.

### 8.2 Known limitations (stated honestly)

| # | Limitation | Impact | Plan |
|---|---|---|---|
| 1 | No validated anti-spoofing / liveness | a photo-of-a-photo might pass | evaluate passive heuristic; document FAR/FRR; active liveness in final phase |
| 2 | Network check = subnet membership | does not prove room presence | future room-level study (AP management plane / BLE) |
| 3 | SQLite single-writer | not multi-school scalable | acceptable at this scale; PostgreSQL is future work |
| 4 | Classroom pilot not yet run | real-world numbers pending | pilot with real students |
| 5 | Flat-hotspot multi-phone scan not measured | demo network unproven | measure with two phones |
| 6 | No TLS / student session token | acceptable on controlled network only | hardening in final phase |
| 7 | Student identity is claimed by `student_id` | a colluding pair could swap | per-student session token in final phase |

### 8.3 Ethics

Only consenting team members appear in enrollment and test data. Face images and embeddings are
kept out of version control, and demo data is deleted after the demonstration. The system records
*which* conditions held (audit columns such as `ip_address` and `faces_detected`) so that
attendance decisions are explainable.

---

## 9. Project Management

### 9.1 Team and roles (5 members)

| Member | Role |
|---|---|
| A | Lead; ML accuracy validation, threshold tuning, integration, code review |
| B | Backend, network validation, deployment, demo operations |
| C | Flutter app, teacher dashboard, device testing |
| D | Design, mockups, presentation, reporting |
| E | QA, test coverage, dry runs, demo operations |

Work is organised as four large work packages with fixed gates, and every member keeps a
`docs/<X>/DECISIONS.md` log (problem → options → evidence → decision → consequences). This
"measure before you decide" discipline is a graded part of the project.

### 9.2 Tools and workflow

- Git with per-member branches; one task = one small commit; tests must pass before commit.
- Documentation lives under `docs/`; the single source of truth for the system is `AGENTS.md`
  and `docs/PROJECT_CONTEXT.md`.
- A weekly progress log records what was measured, what was decided, and what is blocked.

### 9.3 Risks and mitigations

| Risk | Mitigation |
|---|---|
| Wi-Fi/network unreliable on demo day | subnet check is simple; run on a controlled network; seeded fallback |
| Camera/ML accuracy poor in classroom light | enroll in the actual room; measured threshold with a wide safe band |
| Demo-day hardware failure | backup database, seeded data, and a 30–60 s backup video |
| Scope creep before the final | hard scope lock; new features deferred to future work |

---

## 10. Mid-Year Progress Assessment

### 10.1 Against milestones

| Milestone | Status |
|---|---|
| M1 — Progress report | ✅ delivered (threshold report, network validation, device test log) |
| Core feature set | ✅ complete and demonstrable (rotating QR, two-stage face check, teacher auth, class enrollment, dashboard, CSV, manual attendance) |
| Mid-year demonstration | ✅ system runs end-to-end on a real phone + real server |
| Classroom pilot | ⏳ planned (next phase) |

### 10.2 What is done and verified

- Rotating QR session lifecycle with phases, grace window, and one-active-session rule.
- Two-stage face check-in with identity binding, duplicate/replay protection, and multi-face
  rejection.
- Teacher authentication, class creation, student enrollment, live roster, CSV export, and
  audited manual attendance.
- Measured thresholds and performance; 42 automated tests passing; smoke test 26/26.
- Flutter app flow on a real device; dashboard restyled and hardened.

### 10.3 What remains

- Classroom pilot with real students and real numbers.
- Anti-spoofing / liveness validation.
- Security hardening (TLS, per-student session token, scoped CORS).
- Room-level presence study (future scope).
- Final report and release build v1.0.

---

## 11. Remaining Work and Plan to Final Submission

| Phase | Work | Owner |
|---|---|---|
| Next | Classroom pilot; record linkage %, verified %, latency | A leads, all support |
| Next | Evaluate the passive liveness heuristic; document spoof FAR/FRR | A |
| Next | Measure the flat-hotspot multi-phone scan | B |
| Hardening | TLS, scoped CORS, per-student session token, rate-limit tuning | A + B |
| Final | Code freeze, regression pass, release build v1.0 | all |
| Final | Assemble the final report from all chapters | D + all |

Every open item above has an owner and is tracked in the project's decision logs and progress
log; nothing is silently dropped.

---

## 12. Conclusion

At the mid-year checkpoint the project has a complete, tested, and demonstrable attendance
system that requires three independent proofs of presence and records which conditions held.
The rotating QR defeats code sharing, the identity-bound face check defeats proxy selfies, and
the measured threshold gives a wide margin of safety. The remaining work is validation and
hardening, not core construction. The team has been careful to separate what is **measured**
from what is **not yet measured**, and that honesty is itself part of the result.

---

## References

- Project master reference: `docs/PROJECT_CONTEXT.md`
- System contract and endpoints: `AGENTS.md`
- Face threshold study: `docs/threshold_report.md`
- Detection tuning: `docs/A/yolo_tuning.md`
- Backend & deployment decisions: `docs/B/DECISIONS.md`, `docs/B/deployment_guide.md`
- Progress log: `docs/PLAN_TIMELINE.md`
- Schema contract tests: `backend/tests/test_schema.py`

---

## Appendix A — API Reference (current)

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/students/?nim=` | List students, or look up one by NIM (login) |
| POST | `/students/` | Create student |
| GET/DELETE | `/students/{id}` | Read / delete |
| PUT | `/students/{id}/mac` | Update MAC (legacy; unused by the QR flow) |
| POST | `/faces/enroll?student_id=` | Enroll face (upload) |
| POST | `/faces/recognize` | Recognize face (upload) |
| POST | `/teachers/login` | Teacher login → bearer token |
| POST | `/teachers/verify` | Check token validity |
| POST | `/teachers/logout` | Drop token |
| POST/GET | `/classes/` | Create / list classes |
| GET/POST | `/classes/{id}/students` | List / enroll class roster |
| DELETE | `/classes/{id}/students/{student_id}` | Remove one student |
| DELETE | `/classes/{id}` | Delete a class |
| POST | `/qr-sessions/start` | Start a class session (auto-closes any active one) |
| POST | `/qr-sessions/end` | End the session (returns total attendance) |
| POST | `/qr-sessions/phase` | Move phase: start / spot / end / closed |
| GET | `/qr-sessions/history` | Recent sessions |
| GET | `/qr-sessions/active` | Active session info (rotates token when stale) |
| GET | `/qr-sessions/active/token` | Current rotating token |
| GET | `/qr-sessions/active/qr.png` | QR image of the current token |
| POST | `/qr-sessions/validate` | Validate a scanned token |
| POST | `/attendance/check-qr?student_id=&token=` | QR check-in with selfie |
| GET | `/attendance/today?qr_session_id=` | Today's attendance |
| GET | `/attendance/student/{id}` | Student history (paginated) |
| GET | `/attendance/export/csv?qr_session_id=` | Roster CSV (or raw CSV without a session) |
| GET | `/attendance/roster?qr_session_id=` | Roster + status for one session |
| POST | `/attendance/manual` | Teacher manual attendance (audited) |
| GET | `/dashboard` | Teacher web dashboard |
| GET | `/health` | Health check (503 on DB failure) |

## Appendix B — Configuration (environment variables)

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_PATH` | `backend/attendance.db` | SQLite file |
| `DATA_DIR` | `backend/data` | Models, embeddings, faces |
| `SCHOOL_SUBNET` | `192.168.0.0/16` | Accepted client subnet |
| `QR_ROTATION_SECONDS` | `5` | Token rotation interval |
| `QR_GRACE_SECONDS` | `10` | Previous-token grace window |
| `QR_TOKEN_LENGTH` | `6` | Token length |
| `FINAL_CHECK_GRACE_MINUTES` | `5` | Auto-close window after `end` phase |
| `FACE_SIMILARITY_THRESHOLD` | `0.5` | Cosine match threshold |
| `YOLO_CONF_THRESHOLD` | `0.25` | Detection confidence |
| `YOLO_IMG_SIZE` | `640` | Detection input size |
| `LIVENESS_ENABLED` / `LIVENESS_MIN_SCORE` | `true` / `0.35` | Passive liveness heuristic |
| `MAX_CONCURRENT_RECOGNITIONS` | `4` | Concurrency cap (429 above) |
| `TEACHER_USERNAME` / `TEACHER_PASSWORD` | `teacher` / `attendance2026` | Teacher credentials |
| `TEACHER_TOKEN_HOURS` | `8` | Token lifetime |
| `MAX_UPLOAD_BYTES` | `10485760` | Upload cap (413 above) |
| `TIMEZONE` | system local | IANA name, e.g. `Asia/Jakarta` |
| `CORS_ORIGINS` | `*` | Allowed origins |

## Appendix C — Commands

```bash
# Backend
pip install -r backend/requirements.txt
uvicorn backend.main:app --reload            # API docs at http://localhost:8000/docs

# Tests (mocked ML, no models needed)
python -m pytest backend/tests -q

# End-to-end smoke test (server must be running)
python backend/scripts/smoke_test.py --base-url http://127.0.0.1:8000

# Seed demo data
python backend/scripts/seed_demo.py --reset --students 5

# Flutter
cd mobile && flutter pub get && flutter run
cd mobile && flutter build apk --release
```
