# Deployment Guide — Rotating QR Backend (Docker or Native)

> **Owner:** B · **Updated:** 2026-11-29 after merging `origin/main = 5086140`.
> **Audience:** any team member, including non-technical members. **Source of truth:**
> `docs/B/current_system_qr.md` · decision: `DECISIONS.md` D-016.
> Output: backend at `http://<machine-ip>:8000`, teacher dashboard at `/dashboard`,
> rotating QR PNG at `/qr-sessions/active/qr.png`. Presence is the **client IP inside
> `SCHOOL_SUBNET`** plus a valid QR token and a matching face — no device scanning.

---

## 0. What is deployed

One FastAPI process owns the QR session lifecycle, face pipeline, SQLite database and the
teacher dashboard:

```
machine
├── native: uvicorn backend.main:app --port 8000          (demo path)
└── or docker compose                                     (optional)
    └── backend container ── 8000 ──▶ phone app / teacher browser
        ├── /app/data/models/yolov8m-face.pt (baked in, 52 MB)
        └── /app/data/dbdata (named volume): attendance.db + insightface/
```

The demo laptop runs natively; Docker is kept for anyone who wants a reproducible
dashboard/API environment. Container networking no longer disqualifies Docker, because
the network check reads the HTTP client IP rather than scanning the LAN.

---

## 1. Prerequisites

| Item | Notes |
|---|---|
| Python **3.12** | 3.13 has no wheels for the pinned numpy/onnxruntime/opencv versions (measured) |
| Repo checkout | `git clone` or the shared archive; model weights are not in git |
| Free port 8000 | override with `BACKEND_PORT` when using Docker |
| Docker Desktop (optional) | WSL2 backend on Windows, 8 GB RAM recommended |

---

## 2. China network note — configure a registry mirror FIRST (Docker only)

Docker Hub is often unreachable from campus/home networks here. Add mirrors to
`%USERPROFILE%\.docker\daemon.json` (Windows) or `~/.docker/daemon.json` (macOS) before
building:

```json
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://dockerproxy.com"
  ]
}
```

Restart the engine and confirm with
`docker info --format "{{.RegistryConfig.Mirrors}}"`. Mirrors go down occasionally; use
whichever `/v2/` URL answers 200/401 from a browser.

---

## 3. Start with Docker

From the repository root:

```powershell
docker compose up -d --build
docker compose ps
docker compose logs -f backend        # Ctrl+C to stop watching
```

`docker-compose.yml` passes only current variables: `DATABASE_PATH`, `INSIGHTFACE_HOME`,
`TIMEZONE`, `CORS_ORIGINS`, **`SCHOOL_SUBNET`**, `FACE_SIMILARITY_THRESHOLD`,
`QR_ROTATION_SECONDS` and `QR_GRACE_SECONDS`. Optional `.env` overrides:

```ini
BACKEND_PORT=8000
TIMEZONE=Asia/Shanghai
CORS_ORIGINS=http://192.168.137.1:8000
SCHOOL_SUBNET=192.168.137.0/24
FACE_SIMILARITY_THRESHOLD=0.5
QR_ROTATION_SECONDS=5
QR_GRACE_SECONDS=10
```

Re-create the container after changing `.env`: `docker compose up -d`.

**Legacy database warning:** a file from the removed schedule-based design is refused at
startup with a `RuntimeError` naming the offending tables. Archive it in `backups/`, let
the server create a fresh file, then run `seed_demo.py --reset` and re-enroll faces. There
is no silent rebuild or table drop (`DECISIONS.md` D-017).

---

## 4. Start natively (demo path)

```powershell
# once: Python 3.12 and dependencies (measured 577 s for the pinned set)
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
.\.venv\Scripts\python.exe -m pip install dill==0.3.8   # A-owned gap, D-012

# once: YOLO weights (52 MB, git-ignored)
New-Item -ItemType Directory -Force backend\data\models | Out-Null
Copy-Item backups\models\yolov8m-face.pt backend\data\models\yolov8m-face.pt
# or: curl.exe -L -o backend\data\models\yolov8m-face.pt `
#   https://github.com/YapaLab/yolo-face/releases/download/1.0.0/yolov8m-face.pt

# every demo: QR settings, then start
$env:TIMEZONE="Asia/Shanghai"
$env:SCHOOL_SUBNET="192.168.137.0/24"
$env:QR_ROTATION_SECONDS="5"; $env:QR_GRACE_SECONDS="10"
$env:TEACHER_USERNAME="teacher"; $env:TEACHER_PASSWORD="attendance2026"
$env:LIVENESS_ENABLED="true"; $env:CORS_ORIGINS="http://127.0.0.1:8000"
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

Open port 8000 for phones (once, as administrator):

```powershell
New-NetFirewallRule -DisplayName "Attendance backend 8000" -Direction Inbound `
  -Protocol TCP -LocalPort 8000 -Action Allow
Get-NetIPAddress -AddressFamily IPv4 | Where-Object {$_.InterfaceAlias -like "*Wi-Fi*"} |
  Select-Object IPAddress, PrefixLength
```

Startup only runs `init_db()`; there is **no eager model warm-up**. Measured cold start on
the Windows laptop: **17.3 s**. Make one throwaway face request before the audience
arrives (cold **13.4 s** → warm **1.5 s**; both models resident ≈ 1 GB RSS).

---

## 5. Verify the QR deployment

Run in PowerShell: use `curl.exe` (PowerShell's `curl` is an alias) and single-quote JSON.

```powershell
curl.exe http://127.0.0.1:8000/health
# {"status":"ok","database":"ok"}

Start-Process http://127.0.0.1:8000/dashboard
Start-Process http://127.0.0.1:8000/docs

# no session yet: null is correct
curl.exe http://127.0.0.1:8000/qr-sessions/active/token

# start a session (teacher login first, then use the bearer token)
$login = Invoke-RestMethod -Uri http://127.0.0.1:8000/teachers/login -Method Post `
  -ContentType 'application/json' `
  -Body '{"username":"teacher","password":"attendance2026"}'
$headers = @{ Authorization = "Bearer $($login.token)" }
Invoke-RestMethod -Uri http://127.0.0.1:8000/classes/ -Method Post -Headers $headers `
  -ContentType 'application/json' -Body '{"class_name":"Demo Class","room":"Demo Room A"}'

$token = (Invoke-RestMethod -Uri http://127.0.0.1:8000/qr-sessions/active/token)
# 6-character token; repeat after >5 s to see it rotate
Invoke-RestMethod -Uri http://127.0.0.1:8000/qr-sessions/validate -Method Post `
  -ContentType 'application/json' -Body "{`"token`":`"$token`"}"

curl.exe http://127.0.0.1:8000/qr-sessions/active/qr.png -o active-qr.png

# full no-real-face E2E check (host Python):
python backend/scripts/smoke_test.py --base-url http://127.0.0.1:8000
```

Persistence check: create a student, `docker compose restart backend` (or restart
`uvicorn`), then `GET /students/?nim=DEPLOY01` — the row must still be there. A fresh
clone has no database file; the first start creates it.

Phone access: allow port 8000, join the same hotspot, set the app URL to
`http://<machine-ip>:8000`. A phone outside `SCHOOL_SUBNET` gets `403` at check-in;
that is the presence gate working, not a deployment fault (`network_validation.md`).

---

## 6. Offline readiness and demo data

Both model artefacts must be local before the presentation; InsightFace lives outside
`DATA_DIR` (`%USERPROFILE%\.insightface\models\buffalo_l` on Windows). The wheelhouse was
validated with
`pip install --no-index --find-links wheelhouse -r backend\requirements.txt` →
**79 packages resolved** against the current requirements. `dill==0.3.8` is still a
manual extra step until A adds it.

```powershell
# server stopped on Windows
python backend\scripts\seed_demo.py --reset --students 5
```

The seed creates `Demo Class`, an active QR session, sample students and sample check-in
rows. Seed students have no enrolled faces; demonstrate an accepted check-in with a real
enrolled student. `--reset` also deletes stale embedding files and crops of the students
it removes, so reused ids cannot match an old face.

---

## 7. Backup and restore

**Docker:**

```powershell
docker compose exec backend python -c "import shutil; shutil.copy('/app/data/dbdata/attendance.db', '/app/data/dbdata/attendance.backup.db')"
docker compose cp backend:/app/data/dbdata/attendance.backup.db ./attendance-backup.db
# restore:
docker compose cp ./attendance-backup.db backend:/app/data/dbdata/attendance.db
docker compose restart backend
```

**Native (demo machine):**

```powershell
# stop the server first on Windows
Copy-Item backend\attendance.db "backups\attendance-$(Get-Date -Format yyyyMMdd-HHmm).db"
# restore:
Copy-Item backups\attendance-20270118-0900.db backend\attendance.db -Force
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

Measured restore on the Windows laptop: **13.9 s** from copy to healthy (the older 6.2 s
figure came from the Linux machine). Keep a copy on USB/phone as well.

---

## 8. Troubleshooting

| Symptom | Fix |
|---|---|
| `failed to fetch anonymous token` / registry timeout | configure mirrors (§2) |
| `port is already allocated` | set `BACKEND_PORT=8001` or stop the local server |
| `/qr-sessions/active/token` is `null` | no active session; start one with teacher auth |
| `Invalid or expired QR code` / `400` | tokens rotate every 5 s; reload `/qr-sessions/active` and rescan; a phase/end change kills the old token |
| `403 You are not connected to the school network.` | phone outside `SCHOOL_SUBNET`; check its hotspot IP; loopback remains allowed |
| `409 Already checked in` | one check-in per student per session; expected on a repeat scan |
| `403 identity mismatch` | logged-in NIM does not match the face; no row is written |
| `429` on check-in | four recognitions running; retry after ~3 s |
| `RuntimeError: Legacy database detected` | archive the old file, start with a fresh DB, reseed and re-enroll (§3, D-017) |
| Server refuses connections, log ends with `sqlite3.DatabaseError` | kill the lingering process, then restore the backup (§7) |
| Every recognition returns `500` with `No module named 'dill'` | `pip install dill==0.3.8` |
| Every recognition returns `500 FileNotFoundError` | restore `yolov8m-face.pt` to `backend/data/models/` |
| First recognition takes 10–15 s, later ones ~1.5 s | expected lazy model load; warm before the audience |
| Phone cannot connect | firewall port 8000, same hotspot, use the machine's LAN IP or USB `adb reverse` |

---

## 9. Measured environment notes (dated, still valid for cost)

- 2026-11-02 Linux: cold start **5.9 s**, smoke test at that branch state 14/14.
- 2026-11-13 Windows 11: clean install **577 s** with Python 3.12.10; cold start **17.3 s**;
  warm `/health` **5.4 ms**; seed **0.7 s**; backup/restore **13.9 s**.
- 2026-11-29: `task-b` merged with `origin/main = 5086140`; **42 tests passed** including
  the schema contract test. Old suite counts and old endpoint lists belong to archived
  branch states (`wifi-backup-prepull`) and must not be quoted as current.

Raw output: `evidence/2026-11-13-windows/`. Current steps: `current_system_qr.md` §6.
