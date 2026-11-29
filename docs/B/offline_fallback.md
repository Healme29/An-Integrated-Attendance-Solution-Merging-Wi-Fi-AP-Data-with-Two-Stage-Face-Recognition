# Offline Fallback — One Page

> **Owner:** B · **Updated:** 2026-11-29 after merging `origin/main = 5086140`.
> **Source of truth:** `docs/B/current_system_qr.md` §6.4 · decision: `DECISIONS.md` D-016.
> The demo runs with **no internet**: no model download, no package install, no QR service
> other than the local FastAPI backend. The flow is one rotating QR token → one selfie →
> `POST /attendance/check-qr`; there is no two-stage check-in and no `face_only` status.
> Print this page; do not rely on reading it from the laptop running the demo.

---

## 0. The three things that need internet (prepare the day before)

| Needs internet | Do this once, while online | Proof it is local afterwards |
|---|---|---|
| YOLO weights — **52,028,566 bytes** | place them at `backend/data/models/yolov8m-face.pt` | file size matches; recognition works with the network off |
| InsightFace `buffalo_l` — **341,268,726 bytes**, 5 `.onnx` files | one warm-up `/faces/recognize` call so InsightFace caches it | `%USERPROFILE%\.insightface\models\buffalo_l` exists |
| Python packages + APK | `pip install -r backend/requirements.txt` **and** `pip install dill==0.3.8` | `uvicorn` starts; app opens offline |

`dill` is still absent from the A-owned requirements file (D-012). InsightFace 2.1
hard-codes `~/.insightface`, so on Windows the models are in `%USERPROFILE%\.insightface`,
**not** in `DATA_DIR`. Both models load lazily on the first face request: measured cold
**13.4 s**, warm **1.5–1.6 s**. Warm them before the audience arrives.

---

## 1. Fallback ladder (use the first rung that works)

| Rung | Situation on stage | What you do | Time to switch |
|---|---|---|---|
| **1. Normal** | hotspot, laptop serves the QR dashboard, phone scans and uploads one selfie | keep going | — |
| **2. IP gate refuses** | `403 You are not connected to the school network.` | check the phone's hotspot IP against `SCHOOL_SUBNET`; this is the gate working. Do **not** widen the subnet on stage without saying so | < 1 min |
| **3. Face path broken** | recognition returns an error repeatedly | show the seeded session, dashboard, roster and CSV; never fabricate an accepted row | ~10 s |
| **4. Backend will not start** | corrupt DB, port taken, crash | restore `attendance.db` from `backups\`, or stop the server and run `seed_demo.py --reset` | < 1 min |
| **5. Laptop unusable** | hardware failure | D plays the 30–60 s backup video; slides contain screenshots | 0 s |

Every rung keeps the claim honest: **three conditions, one selfie, one check-in**, no
fake accepted row. A repeat check-in for the same student and session is refused (`409`).

**Rung 4 trap:** a corrupt `attendance.db` may leave the old process alive without binding
port 8000. Kill that process first, then restore the backup. With the current schema a
legacy database is refused at startup with a clear `RuntimeError` (D-017) — archive it,
start with a fresh file, reseed and re-enroll; do not try to "repair" it on stage.

---

## 2. Hotspot setup (no internet required)

1. Windows → Network & Internet → **Mobile hotspot**: share the Wi-Fi adapter, 2.4 GHz,
   name `Attendance-Demo`, password from the printed sheet.
2. Laptop host IP is usually `192.168.137.1`; phone joins the hotspot and receives an
   address in the same subnet.
3. Start the backend with `SCHOOL_SUBNET=192.168.137.0/24` (see `demo_runbook.md` §2).
4. Verify the QR path, not a network scan:
   ```powershell
   curl.exe http://127.0.0.1:8000/health
   curl.exe http://127.0.0.1:8000/qr-sessions/active/token
   curl.exe http://127.0.0.1:8000/qr-sessions/active/qr.png -o active-qr.png
   ```
5. Phone check: scan the projected QR in the app, confirm `POST /qr-sessions/validate`
   accepts the token, then submit one selfie. A `403` means the client IP is outside
   `SCHOOL_SUBNET`.

The hotspot rung with **two real phones is not measured yet** — record token validation
time, one-selfie check-in time and whether both phones pass the gate when it is run.

---

## 3. Phone ↔ laptop connectivity, in order of preference

| Option | When | Notes |
|---|---|---|
| Same hotspot, `http://192.168.137.1:8000` | demo room, network we control | needs inbound firewall rule for port 8000 |
| `adb reverse tcp:8000 tcp:8000` + app URL `http://127.0.0.1:8000` | laptop/phone network blocks direct connections | loopback is always allowed by the IP gate |
| Phone hotspot, laptop as client | no other network | laptop IP changes; check with `ipconfig` |

The app side (server URL, `adb reverse`) is C's checklist; B only guarantees that the
backend answers on port 8000.

---

## 4. The sentence to say when the IP gate refuses a check-in

> "The phone is not on the school network from the server's point of view, so the backend
> refused the check-in before it used the QR token or the selfie. That is the network
> condition working: no attendance row was written. We can repeat it from the demo hotspot
> to show the accepted path."

Do **not** say that the face check passed but the network check failed: the current code
stops at the gate and never evaluates the face. There is no partial/`face_only` row to
show, because no row is written.

---

## 5. Pre-demo checklist (10 minutes, offline)

| # | Check | Command / action | Expected |
|---|---|---|---|
| 1 | Backend starts | `python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000` | healthy (cold start measured **17.3 s**) |
| 2 | Health | `curl.exe http://127.0.0.1:8000/health` | `{"status":"ok","database":"ok"}` |
| 3 | Models on disk | size/`Get-ChildItem` checks in §0, network already off | 52,028,566 bytes and 5 `.onnx` files |
| 4 | Models warm | one throwaway `POST /faces/recognize` | first **13.4 s**, second **1.5 s** |
| 5 | Session active | `GET /qr-sessions/active/token` | 6-character token, rotates in ~5 s |
| 6 | Token validates | `POST /qr-sessions/validate` with that token | `valid: true` |
| 7 | Dashboard | open `/dashboard` | QR + roster render |
| 8 | CSV | `/attendance/export/csv?qr_session_id=<id>` | downloads with header and rows |
| 9 | IP gate | phone on hotspot, one selfie → row | row appears; repeat → `409` |
| 10 | Backup | copy `attendance.db` to `backups\` and USB | file exists |
| 11 | Clock | compare stored timestamps to the wall clock | `TIMEZONE=Asia/Shanghai`, no 8 h shift |

If a model file is missing, go straight to rung 3 (seeded dashboard + CSV). A missing
`.pt` fails loudly at check-in; a missing `buffalo_l` only fails once a face is detected,
which is why step 3 exists.
