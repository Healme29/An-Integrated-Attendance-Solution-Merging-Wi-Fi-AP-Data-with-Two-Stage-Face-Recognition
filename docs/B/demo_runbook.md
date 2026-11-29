# Demo Runbook — Rotating QR Attendance (printed copy)

> **Owner:** B · **Applies to:** A (backend), C (phone), D (narration), B (fallback).
> **Updated:** 2026-11-29, after merging `origin/main = 5086140` into `task-b`.
> **Source of truth:** `docs/B/current_system_qr.md` · decision: `DECISIONS.md` D-016.
> This runbook describes the current system only: a rotating QR session, a scanned token,
> **one selfie per check-in** and `POST /attendance/check-qr`. Numbers marked *(measured)*
> come from `evidence/2026-11-13-windows/` and remain valid for install/start cost; the
> Wi-Fi/ARP procedures from that era are archived and are not part of this demo.

---

## 0. Roles and who to call

| Person | Owns during the demo | If their part breaks |
|---|---|---|
| **A** | backend process, face recognition, threshold questions | decides "keep going" vs "use fallback"; B executes |
| **C** | phone, app, camera framing, `adb reverse` | swaps to the backup phone; if both fail → rung 5 |
| **D** | narration, timing, slides, backup video | keeps talking, plays the video |
| **B** | `SCHOOL_SUBNET` gate, database, fallback ladder | calls the rung, does the restore |

B and A sit together: only B touches the database, only A touches the ML configuration.
The demo must stay on a password-protected hotspot the team controls; never expose the
server to the campus VLAN or the internet (`hardening_checklist.md`).

---

## 1. Ports and addresses

| Thing | Value |
|---|---|
| Backend (host) | `http://127.0.0.1:8000` |
| Backend (phones) | `http://192.168.137.1:8000` on the Windows Mobile Hotspot |
| Dashboard | `http://127.0.0.1:8000/dashboard` |
| QR image for the LCD | `http://127.0.0.1:8000/qr-sessions/active/qr.png` |
| API docs (only if asked) | `http://127.0.0.1:8000/docs` |
| Hotspot | SSID `Attendance-Demo`, 2.4 GHz, password on the printed sheet (not in git) |
| Phone connection | join `Attendance-Demo`; no cable needed |
| Alternative (USB only) | `adb reverse tcp:8000 tcp:8000`, then set the app URL to `http://127.0.0.1:8000` |

---

## 2. Startup order (T−30 min)

0. **Environment, done the day before (needs internet).** Python **3.12**; install
   `pip install -r backend\requirements.txt` *(measured: 577 s on this laptop)* and the
   extra `pip install dill==0.3.8` (still missing from the A-owned requirements file,
   D-012). `backend\data\models\yolov8m-face.pt` and
   `%USERPROFILE%\.insightface\models\buffalo_l` must already exist (step 6).
1. **Hotspot first.** Windows Mobile Hotspot, SSID `Attendance-Demo`, band 2.4 GHz.
   The host normally gets `192.168.137.1`; write it on the printed sheet. The server and
   student phones must share this network because the client-IP gate uses `SCHOOL_SUBNET`.
2. **Backend** (native `uvicorn` is the demo path; Docker is optional):
   ```powershell
   $env:TIMEZONE="Asia/Shanghai"
   $env:SCHOOL_SUBNET="192.168.137.0/24"        # hotspot subnet; NOT an old Wi-Fi variable
   $env:QR_ROTATION_SECONDS="5"; $env:QR_GRACE_SECONDS="10"
   $env:TEACHER_USERNAME="teacher"; $env:TEACHER_PASSWORD="attendance2026"
   $env:LIVENESS_ENABLED="true"; $env:CORS_ORIGINS="http://127.0.0.1:8000"
   .\.venv\Scripts\python.exe -m uvicorn backend.main:app --host 0.0.0.0 --port 8000
   ```
   Cold start to healthy: **17.3 s** *(measured 2026-11-13; a restart took 25.3 s)*.
3. **Health and token** in a second terminal:
   ```powershell
   curl.exe http://127.0.0.1:8000/health
   # {"status":"ok","database":"ok"}
   curl.exe http://127.0.0.1:8000/qr-sessions/active/token
   # null until a teacher starts a session — that is correct
   ```
4. **Models present, then warm them.** Both models load lazily on the first face request:
   ```powershell
   Get-Item backend\data\models\yolov8m-face.pt | Select-Object Length        # 52028566
   Get-ChildItem "$env:USERPROFILE\.insightface\models\buffalo_l"             # 5 .onnx files
   curl.exe -F "file=@C:\path\to\any\photo.jpg" http://127.0.0.1:8000/faces/recognize
   ```
   Measured: cold **13.4 s**, warm **1.5–1.6 s**, both models resident ≈ **1.0 GB RSS**.
   A missing `dill` returns `500 ModuleNotFoundError: No module named 'dill'` — fix it here,
   not on stage.
5. **Database backup** (stop the server first on Windows):
   ```powershell
   New-Item -ItemType Directory -Force backups | Out-Null
   Copy-Item backend\attendance.db "backups\attendance-prerun.db"
   ```
6. **Seed and rehearse** (server stopped):
   ```powershell
   .\.venv\Scripts\python.exe backend\scripts\seed_demo.py --reset --students 5
   ```
   `--reset` creates `Demo Class`, an active QR session and sample rows. Seed students
   have no enrolled faces; demonstrate the accepted path with a real enrolled student.
   `python backend/scripts/smoke_test.py --base-url http://127.0.0.1:8000` performs a
   no-real-face E2E check of health → login → class → session → active/token/validate/PNG →
   check-in error paths → roster/CSV → cleanup.
7. **Phone and dashboard**: join the hotspot, open the app, log in by NIM, confirm the
   server URL. Open `/dashboard` in a browser tab and zoom it for the projector.

---

## 3. On-stage sequence — one QR, one selfie

| Time | Who | Action | Expected visible result |
|---|---|---|---|
| 0:00 | D | problem + three-condition rule | slide: school network + valid QR + matching face |
| 0:30 | B | show `GET /qr-sessions/active/token` | current 6-character token, changes every 5 s |
| 1:00 | C | student app logs in with NIM | student identity bound to the check-in |
| 1:30 | C | tap "Scan QR"; app calls `POST /qr-sessions/validate` | fast valid/invalid feedback; token grace 10 s |
| 2:00 | C | take **one selfie**; app posts to `POST /attendance/check-qr?student_id=&token=` | row appears on the dashboard; confidence shown |
| 2:45 | A | explain subnet, token and face gates | three conditions on the slide, one accepted row |
| 3:15 | C | *optional negative test*: leave the hotspot and scan again | `403 You are not connected to the school network.`, no row written |
| 3:45 | B | `GET /attendance/roster?qr_session_id=1` | present / pending per enrolled student |
| 4:15 | D | CSV export / history | spreadsheet opens with the check-in rows |
| 5:00 | D | limitations + future work | slides |

A second check-in by the same student in the same session is refused (`409`) — say that
this is the one-check-in-per-student-per-session rule, not a start/end pair.

---

## 4. Fallback triggers (B decides, A confirms)

| Trigger | Threshold | Action |
|---|---|---|
| `/health` does not answer | 2 attempts, 5 s apart | rung 4: kill the stuck window, restore the backup or `seed_demo.py --reset` |
| `403 You are not connected to the school network.` | first occurrence | check the phone's hotspot IP against `SCHOOL_SUBNET`; do **not** widen the subnet on stage without saying so |
| `400 No active class session` / `Invalid or expired QR code` | once | start a session; if the token is stale, refresh `/qr-sessions/active` and rescan |
| `409 Already checked in` | once | expected on a repeat scan; do not delete rows to force a second check-in |
| `403 identity mismatch` | once | wrong student logged in — C fixes the login; no row is written |
| `429` on check-in | once | four recognitions already running; wait ~3 s (`Retry-After`) |
| Recognition error twice | 2 attempts | rung 3: seeded session + dashboard + roster + CSV; never fake an accepted row |
| Laptop dies | — | rung 5: D plays the backup video |

The full QR fallback ladder is in `offline_fallback.md` §1.

---

## 5. Shutdown / reset after the demo

```powershell
Copy-Item backend\attendance.db "backups\attendance-after-demo.db"
# stop the server with Ctrl+C in its terminal; then:
adb reverse --remove tcp:8000
```

Before the next run: stop the server, `python backend/scripts/seed_demo.py --reset --students 5`,
restart, then start a fresh QR session. A reset removes old embeddings and crops of the
seeded students; re-enroll any real face used on stage.

---

## 6. Dry-run log (fill in at G13/G15)

| Item | Dry run #1 | Dry run #2 |
|---|---|---|
| `SCHOOL_SUBNET` set to the hotspot subnet | | |
| Active token visible before the audience arrives | | |
| `POST /qr-sessions/validate` accepts the scanned token | | |
| One selfie → row on the dashboard (s) | | |
| Repeat check-in returns `409` | | |
| Negative test: off-hotspot check-in returns `403` | | |
| Cold start → healthy (s) | | |
| Full run wall time (min) | | |
| Fallback used (which rung) | | |
| Surprises | | |
