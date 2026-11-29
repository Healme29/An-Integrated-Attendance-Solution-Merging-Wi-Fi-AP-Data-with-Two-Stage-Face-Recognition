# Production Hardening Checklist — Backend

> **Owner:** B · **Updated:** 2026-11-29 after merging `origin/main = 5086140`.
> **Source of truth:** `docs/B/current_system_qr.md` · decisions: `DECISIONS.md` D-016/D-017.
> Rule for this page: mark ✅ only when a test, config line or measured number can be
> re-run. A missing control is ❌ with its concrete risk and the smallest honest mitigation.
> This is the M3 hardening backlog; it does not block a demo on a private hotspot.

---

## 1. Summary

| Area | Status | Demo blocker? | Evidence / action |
|---|---|---|---|
| Upload size and file type | ✅ enforced | no | `MAX_UPLOAD_BYTES` (413), JPEG/PNG magic bytes, tests in `backend/tests/` |
| Face count / identity binding | ✅ enforced | no | identity-binding tests; second significant face → `400` |
| Duplicate check-in | ✅ enforced | no | **one check-in per student per session (`409`)** on `/attendance/check-qr` |
| Replay guard | ✅ enforced | no | SHA-256 of the exact photo once per day (`409`) |
| Teacher authentication | ✅ bearer token | no | `/teachers/login` / `verify` / `logout`; demo password must change for a pilot |
| School-network gate | ✅ enforced | no | `SCHOOL_SUBNET` client-IP check → `403`, no row |
| Database schema contract | ✅ tested | no | `backend/tests/test_schema.py`; legacy DB refused at startup (D-017) |
| SQLite durability | ✅ configured | no | WAL + busy timeout in `models/database.py` |
| CORS | ⚠️ default `*` | no | demo sets one origin; wildcard is still the default |
| Transport encryption (TLS) | ❌ none | no | HTTP on a private hotspot only |
| Rate limiting / abuse | ⚠️ partial | no | 4 concurrent recognitions → `429` + `Retry-After: 3`; no per-IP token bucket |
| Dependency pinning | ⚠️ partial | no | direct deps pinned except `insightface>=2.0`; **`dill` missing entirely** (§5) |
| Model availability at runtime | ⚠️ fails loudly, late | yes, if unprepared | missing `.pt` / `dill` → 500 on recognition; no startup check |
| Data at rest (faces, embeddings) | ❌ unencrypted | no | pilot data only; delete after the demo |
| Error message leakage | ⚠️ low | no | `/health` returns exception text on DB failure (503) |
| Docker runs as root | ⚠️ not fixed | no | optional path, not on the demo critical path |

Legend: ✅ done and tested · ⚠️ partly done / needs a decision · ❌ absent, documented.

---

## 2. Controls already enforced (do not regress)

1. **Upload cap** — `MAX_UPLOAD_BYTES` (default 10 MiB) rejects oversized enrollment
   uploads with `413`.
2. **File type** — JPEG/PNG magic bytes only; other formats → `400`. The extension is not
   trusted.
3. **Small-face filter** — boxes below `MIN_FACE_BBOX_PX` (40 px) are rejected at enrollment.
4. **Embedding cap** — at most `MAX_EMBEDDINGS_PER_STUDENT` (5) samples per student.
5. **Multiple faces / liveness** — a second significant face (≥10% of the largest) → `400`;
   nested duplicate boxes are merged first; passive liveness runs before embedding compare.
6. **Identity binding** — the accepted face must match the logged-in `student_id` in
   `/attendance/check-qr`; otherwise `403` and **no row is written**.
7. **One check-in per student per session** — a repeat to `/attendance/check-qr` for the
   same student and session returns `409`. There is no start/end pair of selfies and no
   `face_only` status.
8. **Replay guard** — the same photo bytes cannot be reused the same day (`409`).
9. **Network gate** — a client IP outside `SCHOOL_SUBNET` receives
   `403 You are not connected to the school network.`, before token or face work.
10. **Token rotation** — 6-character token rotates every 5 s, previous token valid 10 s;
    a phase/session change issues a new token and invalidates the old one.
11. **Teacher-only actions** — class, session, roster and manual endpoints require a
    bearer token; unauthenticated requests get `401` with `WWW-Authenticate: Bearer`.
12. **Schema guard** — additive migrations only; legacy databases refused at startup with
    an actionable `RuntimeError`; contract test `backend/tests/test_schema.py` passes.

Current suite: `python -m pytest backend/tests -q` → **42 passed** (2026-11-29).
ML inference is mocked; this is behaviour coverage, not an accuracy measurement.

---

## 3. Gaps found during this pass

| # | Gap | Risk | Owner / file |
|---|---|---|---|
| 1 | `dill==0.3.8` is still missing from `backend/requirements.txt` and `backend/Dockerfile` | clean install → 500 on every recognition (measured 2026-11-13); B documents the extra command | **A** — requirements/Dockerfile |
| 2 | Model files are validated only on first recognition | a mis-provisioned machine fails on stage instead of at startup | A + B — M3: deep health probe |
| 3 | Teacher password is a demo default and bearer tokens are process-local | restarting the server logs everyone out; a public deployment needs real credentials | A — before any pilot |
| 4 | `/health` returns the exception text on DB failure | useful locally, too verbose publicly | A — generic message + server log |
| 5 | No per-IP token bucket; only a 4-request recognition semaphore | a loop can still occupy the face pipeline | B — M3 |
| 6 | `/docs` and `/redoc` are enabled | acceptable for the demo; disable for a public deployment | B — M3 |
| 7 | Face crops, embeddings and SQLite are unencrypted | acceptable for consenting pilot data only | B — before submission |

Historical measurements from the pre-QR branch (upload cap applied late on two routes,
oversized-body reads, lingering process on a corrupt DB) are **not assumed fixed or still
present**; re-check them at HEAD before reporting. They live in
`evidence/2026-11-13-windows/` as dated evidence only.

---

## 4. Authentication, transport and abuse

**Authentication:** teacher login exists (`/teachers/login`, `/teachers/verify`,
`/teachers/logout`) and protects mutating teacher endpoints. Student check-in stays
public but is bound to the NIM supplied at login and to the face in the selfie.
For the demo: private hotspot, demo credentials changed for any real pilot, server
stopped afterwards.

**Transport:** HTTP only. On a WPA2 hotspot the link is encrypted but there is no server
authentication. M3 options: `uvicorn --ssl-keyfile/--ssl-certfile` with a certificate the
app trusts, or a TLS reverse proxy. Coordinate with C before changing the APK trust store.

**Abuse:** the relevant endpoint is `/attendance/check-qr`, not the old `/attendance/check`.
Abuse cases answered today: another student's face → `403 identity mismatch`; printed
photo/screen → passive liveness; stale token → rotation + grace; duplicate → `409`;
oversized/non-image upload → `413`/`400`; four recognitions already running → `429`.

---

## 5. Dependencies and build

- Direct dependencies are pinned except `insightface>=2.0`; no hash-verified lock file.
- **`dill==0.3.8` is the concrete reproducibility gap** (gap 1): `yolov8m-face.pt` is
  dill-pickled and a clean install otherwise returns 500 on recognition.
- Python 3.11/3.12 work; 3.13 does not (no wheels for pinned numpy/onnxruntime/opencv).
- Wheelhouse offline install (79 packages resolved) is documented in
  `current_system_qr.md` §6.1; re-validate after A adds `dill`.
- Docker image runs as root with no `HEALTHCHECK`; add both and re-verify with §5 of the
  deployment guide if Docker becomes part of the demo path.

---

## 6. Operations checklist for the pilot day

1. `SCHOOL_SUBNET`, `TIMEZONE`, `CORS_ORIGINS` and QR rotation settings explicit; no wildcard CORS.
2. Server bound to the hotspot interface; inbound firewall rule limited to the hotspot.
3. Teacher credentials changed from the demo defaults; tokens issued after login.
4. Models present and warmed before the audience arrives.
5. Database backup taken after enrollment and before the first check-in.
6. Server stopped and face crops of non-consenting people deleted after the demo.

---

## 7. Open items and owners

| # | Item | Owner | When |
|---|---|---|---|
| 1 | Add `dill==0.3.8` to requirements and Dockerfile | **A** | immediately |
| 2 | Startup/deep health validation of model files | A + B | M3 |
| 3 | Real teacher credentials and token lifetime policy | A | before pilot |
| 4 | Per-IP rate limit decision (token bucket vs current semaphore) | B | M3 |
| 5 | TLS decision (or written "private hotspot only") | B + C | M3 |
| 6 | Disable `/docs` for a public deployment | B | M3 |
| 7 | Docker non-root + healthcheck, then re-verify | B | M3 |
| 8 | Deletion procedure for pilot face data | B | before submission |
