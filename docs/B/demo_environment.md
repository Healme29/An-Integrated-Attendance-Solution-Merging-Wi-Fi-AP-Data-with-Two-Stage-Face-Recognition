# Demo Environment — Running the QR System on the Real Machine

> **Owner:** B · **Updated:** 2026-11-29 after merging `origin/main = 5086140`.
> **Source of truth:** `docs/B/current_system_qr.md` · decision: `DECISIONS.md` D-015/D-016.
> The 2026-11-02/13 measurements below were taken on Linux and Windows laptops for the
> original G1 gate. Their install, startup, model and recovery numbers are still useful;
> every endpoint and configuration line in this file describes the **current QR system**
> (`SCHOOL_SUBNET`, `/qr-sessions/*`, `/attendance/check-qr`). Raw historical output stays
> in `evidence/2026-11-13-windows/` and is labelled as dated evidence, not as current code.

---

## 1. What G1 requires, mapped to the QR system

| Requirement | Where it is shown here |
|---|---|
| `/health` returns ok | §2.1 |
| Data persists across a restart | §2.2 |
| `TIMEZONE`, `SCHOOL_SUBNET` and the face threshold are read | §2.3, §3 |
| Test suite passes | §4 |
| Settings are written down as the values actually used | §3 |

---

## 2. Measured results (install / start / persistence)

Environment for §2.1–§2.3: Linux laptop, Python 3.12.3, native `uvicorn`, isolated
`DATABASE_PATH`/`DATA_DIR` so the live database was never touched. The Windows repeat is
in §5.

### 2.1 Health and dashboard

| Check | Result |
|---|---|
| Cold start → first healthy `/health` | **5,926 ms** *(2026-11-02, Linux)* |
| `GET /health` | `{"status":"ok","database":"ok"}` |
| `GET /dashboard` | HTTP 200 in 81 ms |
| `GET /qr-sessions/active` before a session | `{"active": false}` — expected, not an error |

### 2.2 Persistence across a restart

1. `POST /students/` with `{"name":"G1 Persistence Check","nim":"G1CHECK01"}` → id 1.
2. Stop and restart `uvicorn` with the same `DATABASE_PATH`.
3. `GET /students/?nim=G1CHECK01` → the same row is returned.

The SQLite file survived the restart. With the current schema this is the same file that
holds `classes`, `class_students` and `qr_sessions`; no legacy table is rebuilt or dropped
at startup (`DECISIONS.md` D-017).

### 2.3 Timezone

`TIMEZONE=Asia/Shanghai` is applied on the server: a student row written with SQLite
`CURRENT_TIMESTAMP` and a QR session row written with `now_local()` differ by **+8.0 h**.
That difference proves the setting was read, not merely accepted. A wrong timezone is the
most likely cause of confusing session/timestamp behaviour on the demo machine.

---

## 3. Values locked for the demo machine

| Variable | Value | Source |
|---|---|---|
| `TIMEZONE` | `Asia/Shanghai` | server-side timestamps (`AGENTS.md`) |
| `FACE_SIMILARITY_THRESHOLD` | `0.5` | A's measured threshold |
| `YOLO_CONF_THRESHOLD` | `0.25` (default) | A's detector setting |
| `YOLO_IMG_SIZE` | `640` | A's G3 measurement (3.8× faster, same recall) |
| **`SCHOOL_SUBNET`** | `192.168.137.0/24` on the demo hotspot | client-IP presence gate; loopback always allowed |
| `QR_ROTATION_SECONDS` / `QR_GRACE_SECONDS` | `5` / `10` | token lifetime and previous-token grace |
| `LIVENESS_ENABLED` / `LIVENESS_MIN_SCORE` | `true` / `0.35` | passive anti-spoof |
| `CORS_ORIGINS` | `http://127.0.0.1:8000` | one origin; no wildcard on stage |
| Run mode | **native `uvicorn`**, Docker optional | demo-critical path stays native |

Verification after starting the server (QR checks, not a network scan):

```powershell
curl.exe http://127.0.0.1:8000/health
curl.exe http://127.0.0.1:8000/qr-sessions/active/token
# null until a session is started; a 6-character token afterwards
curl.exe http://127.0.0.1:8000/qr-sessions/active/qr.png -o active-qr.png
curl.exe -X POST http://127.0.0.1:8000/qr-sessions/validate -H "Content-Type: application/json" `
  -d '{"token":"<TOKEN FROM PREVIOUS CALL>"}'
```

A phone outside `SCHOOL_SUBNET` receives `403 You are not connected to the school
network.` — that is the gate working (`network_validation.md`).

---

## 4. Automated regression baseline (current)

```powershell
.\.venv\Scripts\python.exe -m pytest backend/tests -q
```

| Date | Branch state | Result |
|---|---|---|
| 2026-11-29 | `task-b` merged with `origin/main = 5086140` (`9775c49`) | **42 passed**, including `backend/tests/test_schema.py` |

Older suite counts (139, 171, 209, 38) belong to earlier branch states and must never be
quoted as the current result. ML inference is mocked; no real face photo is needed.

---

## 5. Physical Windows 11 laptop (still-valid cost measurements)

OS `Windows 11 10.0.22621`, Python **3.12.10** in a project-local `.venv`, native `uvicorn`,
isolated `DATABASE_PATH`/`DATA_DIR`. Raw output: `evidence/2026-11-13-windows/`.

| Check | Measured value |
|---|---|
| Clean `pip install -r backend/requirements.txt` | **577 s** (9 min 37 s), CPU `torch` wheel |
| Python 3.13 | cannot install the pinned wheels — use 3.12 |
| `dill==0.3.8` extra install | required; without it recognition returns 500 |
| Cold start → healthy | **17,313 ms**; restart **25,260 ms** |
| Warm `/health`, `/`, `/dashboard` (median of 3) | **5.4 ms** / **1.7 ms** / **6.2 ms** |
| First `/faces/recognize` after cold start | **13,435 ms**; warm calls **1,637 / 1,535 ms** |
| InsightFace `buffalo_l` load | **2.83–2.98 s**, +533 MB RSS |
| Backend RSS with both models resident | **1,001 MB** |
| `yolov8m-face.pt` | 52,028,566 bytes, sha256 `219f490a…be93` |
| `buffalo_l` unpacked | 341,268,726 bytes in 5 `.onnx` files |
| Backup copy / restore → healthy | **1.2 ms** / **13,912 ms** |
| Seed command | **695 ms** for 5 students |

The Windows cold start is ~3× the Linux number, dominated by importing `torch` on a cold
page cache; it still fits the T−30 min runbook window.

---

## 6. Still open (hardware/people-bound, not software)

| # | Item | Status | How to close it |
|---|---|---|---|
| 1 | Confirm this laptop is the one used on stage | team decision | if it changes, repeat §5 there |
| 2 | QR check-in with 1–2 real phones on the hotspot | **not measured yet** | run §3 of `demo_runbook.md` and time one selfie → row |
| 3 | Accepted real-face check-in latency | **not measured yet** | one enrolled real face + one live check-in |
| 4 | Docker on the demo laptop | optional, not on the critical path | only if the dashboard is demoed from Docker |
| 5 | `dill==0.3.8` in `backend/requirements.txt` | A-owned gap, still open at `5086140` | add the one line, then delete the extra install step |

Items 2 and 3 are reported as *not measured yet*; no estimate is presented as a result.
