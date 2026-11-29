# Pilot plan — real classroom, Dec 7–13 2026

> Deliverable for M2 stage 4 (gate **G7**, then **G9/G10**). Owner: A (lead).
> Backup window: **Dec 14–20, 2026**. This plan is a draft until **G4** (teacher-confirmed
> date + roster, owner D) is written in `docs/D/teacher_requirements.md`.
>
> **Status: draft.** The class, room and network are placeholders until D and the teacher
> confirm them. Nothing in this file is a result — results belong in
> `docs/A/pilot_report.md`.
>
> **Design in force: v2 (rotating QR).** There is no schedule row, no AP BSSID and no MAC
> registration. The teacher creates a class, enrolls the roster, starts a session, and
> projects the rotating QR. Students scan it and take a selfie. The three conditions are:
> valid rotating QR token + identity-bound face match + client IP inside `SCHOOL_SUBNET`.

## 1. What the pilot is for

Prove, in a real class with real students, that the integrated flow works end to end:
rotating QR + identity-bound face check-in + subnet verification + teacher dashboard/CSV.
The pilot is not a feature demo; it is a measurement with a small, controlled group. It
produces the numbers for the final report and the fix list before the Jan 18 demo.

In scope:

- one real class session (one class roster, one room, one teacher, one network);
- 5–10 students who volunteered, each enrolled and carrying a phone with the app;
- start check-in and final check-in, subnet verification, dashboard and CSV export.

Out of scope (do not claim in the report):

- mask support (measured separately in `docs/A/robustness_test.md`, not promised);
- anti-spoofing (the passive heuristic is **not validated**; draft only in
  `docs/A/anti_spoofing.md`);
- authenticated student sessions (`student_id` is claimed today; M3 work, recorded in D-003);
- multi-room or multi-class scheduling, iOS devices, and any class larger than 10 students.

## 2. Dates and gates

| Date | Gate | What must be true |
|---|---|---|
| **Nov 22** | **G4** (owner D) | Teacher confirms the date, class, room and student roster in writing |
| Nov 29 | **G7** | ≥ 5 pilot students enrolled **in the real classroom**, 5 embeddings each, classroom lighting |
| Dec 6 | **G8** | Rehearsal passed: server on the pilot machine, phones on the pilot network, forms printed, one full start→final simulation with 2 people |
| **Dec 7–13** | **G9** | Pilot executed; raw attendance rows, `qr_sessions` rows, server log, timing sheet and forms stored |
| Dec 20 | **G10** | `docs/A/pilot_report.md` with real numbers; every finding has an owner and a fix-or-dismiss decision |
| Jan 3 | G11 | Pilot fixes merged, tests green (42 passing) |

If G4 slips, every later gate slips the same amount (critical chain). The backup week
Dec 14–20 exists for weather, illness, room conflicts and server failures — not for missing
preparation.

## 3. Class and participants

- One class session of a course whose teacher agrees. The class must already exist in the
  dashboard (`POST /classes/`) with the pilot students enrolled
  (`POST /classes/{id}/students`). A session cannot be started with an empty roster.
- 5–10 volunteer students. Each one:
  1. installs the app (C provides the APK and a 1-page install/help sheet);
  2. logs in with their NIM;
  3. is enrolled in the classroom at G7 (5 photos, one face per photo, good lighting);
  4. has their phone connected to the **classroom network**, and the server's
     `SCHOOL_SUBNET` must cover the addresses that network hands out. This is the most
     common reason a real student gets `403 You are not connected to the school network.`
- The teacher is told what the dashboard shows and that attendance rows are experimental for
  this session; the pilot does not replace the official attendance record unless the teacher
  chooses to use it.

## 4. Pre-pilot checklist

### G7 — enrollment in the real classroom (Nov 29)

| # | Item | Owner | Evidence |
|---|---|---|---|
| 1 | Room/date confirmed for enrollment visit | D | `docs/D/teacher_requirements.md` |
| 2 | Server running on the pilot machine with `YOLO_IMG_SIZE=640`, `TIMEZONE` set to the campus zone | B | `/health` output + env dump |
| 3 | 5–10 students enrolled **in the room**, 5 embeddings each, one face per photo | A | per-student `total_embeddings=5` log |
| 4 | Re-run `evaluate_threshold.py` on the new profiles | A | `docs/threshold_report.md` numbers still separate at 0.5 |
| 5 | Check-in works from a phone **on the classroom network**, not just localhost | C + B | one real start check-in (test session), screenshot |
| 6 | Classroom subnet recorded and matched against `SCHOOL_SUBNET` | B | `ipconfig` / router page screenshot in `docs/B/` |
| 7 | At least 3 pilot phones complete one full start→final cycle during the visit | C | dashboard screenshot showing **Verified** |

### G8 — rehearsal (Dec 6)

| # | Item | Owner | Evidence |
|---|---|---|---|
| 1 | Full flow with 2 people: login → scan start QR → selfie → final QR → selfie → history | A + C | timing sheet from rehearsal |
| 2 | Dashboard live roster + phase buttons + CSV export for the test class | B | exported CSV |
| 3 | Offline fallback proven (hotspot, no internet) | B | `docs/B/` fallback note |
| 4 | Phones charged, app installed, NIM login works on each pilot phone | C | checklist signed |
| 5 | Printed forms: consent, teacher feedback, student exit, timing sheet | A | files in `docs/A/pilot/` |
| 6 | Server log redirected to a file and rotated for the pilot day | B | log path in runbook |
| 7 | Backup plan agreed: backup date, backup room, who calls it off | A | this file, §8 |

## 5. Runbook — pilot day

Times are relative to the class start (`T`). The observer writes every timestamp on the
timing sheet; the server log is the source of truth afterwards.

| Time | Step | Owner | Notes |
|---|---|---|---|
| T−90 | Arrive, power the server laptop, start `uvicorn`, redirect log | B | do not use `--reload`; verify `/health` + `/docs` |
| T−75 | Connect server to the classroom network, confirm the client subnet | B | `/health` + one phone request must return 200, not 403 |
| T−60 | Teacher logs in to `/dashboard`, selects the class, confirms the roster is complete | A | screenshot of the roster before the session |
| T−45 | Phones: app open, logged in, camera permission granted, battery > 50% | C | fix NIM/URL issues now |
| T−30 | One throwaway test check-in from a spare phone to prove the network gate passes | B | delete or ignore the test row; record the IP |
| T−10 | Consent forms collected; students told what to do and that they may opt out | A | no photo/data without consent |
| **T+0** | Teacher presses **Start Class Session**; the rotating QR appears on the LCD | A | token must visibly change every 5 s |
| T+0–10 | **START check-in window**; students scan + selfie | C supports | observer records attempts, retries, duration |
| T+10 | Quick check: start rows exist for all expected students | A | dashboard roster shows **Partial** |
| T+45 | Teacher presses **Start Final Attendance**; new QR appears | A | phase changes to `end` |
| T+45–60 | **FINAL check-in window** | C supports | same observation |
| T+60 | Confirm final rows landed | A | dashboard shows **Verified**; `GET /attendance/roster?qr_session_id=` |
| T+70 | Export CSV, screenshot dashboard, copy DB + log to the evidence folder | B | no edits to the CSV |
| T+75 | Teacher presses **End Session** | A | session becomes `closed`; QR refused afterwards |
| T+80 | Teacher feedback form; 2-minute student exit form | D + A | forms in `docs/A/pilot/` |
| T+90 | Stop server, take a final backup of `attendance.db` | B | keep the file, do not prune |

Rules during the pilot:

- **No live fixes to the ML code or thresholds.** If something breaks, record it and use the
  fallback. A changed threshold invalidates the measurement.
- Every failed attempt gets a one-line note (student, phase, error, retry, time). The server
  log alone does not explain a student walking away.
- If more than half the group cannot check in, stop the pilot and reschedule to the backup
  week; partial data is still useful but must be labelled incomplete.

## 6. Data collection

| Data | Where | Owner | Purpose |
|---|---|---|---|
| `attendance` rows | `attendance.db` + CSV export | B | `check_type`, status, confidence, `ip_address`, `faces_detected`, timestamps |
| `qr_sessions` rows | `attendance.db` | B | session id, phase timeline, token rotation, start/end times |
| Server log | file on the pilot machine | B | 400/403/409/429 counts, stack traces, request timings |
| Timing sheet | paper → `docs/A/pilot/` (photos/scans, no student faces) | A | check-in duration per attempt |
| Teacher feedback | printed form → transcribed into `pilot_report.md` | D | usability and trust |
| Student exit form | 3 questions, anonymous | A | friction points, privacy comfort |
| Screenshots | dashboard + app states | C | evidence for the report/slides |

Names and NIMs are replaced with `S1..S10` in the report; the mapping stays local. Face
photos and raw selfies are not copied into the report, slides or git.

## 7. Success metrics (fixed before the pilot)

Let `started` = students with a `start` row, `ended` = students with an `end` row for the
same `qr_session_id`, `pairs` = students with both.

| Metric | Formula | Target | Why this target |
|---|---|---|---|
| Start→final linkage | `pairs / started` | ≥ 90% | A student who starts but never finishes gets no verdict |
| Verified share | students with an `end` row / enrolled roster | ≥ 80% | The final check-in is the premise of the project |
| Partial share | `start`-only students / enrolled roster | ≤ 20% | Each one is a network, QR or capture failure to explain |
| Identity errors | rows recorded for a student whose face was rejected | **0** | The system must never grant the wrong person |
| Retry rate | `(400 + 403 + 409) / check-in attempts` | ≤ 15% | Too high means capture guidance, enrollment or the network gate is wrong |
| Check-in duration | phone-side seconds per attempt, p50 / p95 | p50 ≤ 5 s, p95 ≤ 10 s | Keeps the two-phase flow usable between classes |
| Data completeness | CSV rows == expected check-ins | 100% | Export must be trustworthy for the teacher |
| Crash-free sessions | app sessions without a fatal error | ≥ 95% | One crash in a 10-student class is already disruptive |

These are targets, not pass/fail for G9 (G9 passes when the data is collected). Missed
targets become G10 findings with an owner.

## 8. Failure and fallback

| Failure | Symptom | Immediate action | Follow-up |
|---|---|---|---|
| Phone outside `SCHOOL_SUBNET` | every request returns 403 | B checks the phone's IP against `SCHOOL_SUBNET`; widen the subnet only if it is wrong, and record the change | B writes the cause in `pilot_report.md` |
| Phone cannot reach the server | request timeout / connection refused | switch to the hotspot + `adb reverse tcp:8000 tcp:8000` procedure | C documents which path worked |
| QR expired before the selfie | 400 `Invalid or expired QR code` | rescan the code currently on screen (5 s rotation, 10 s grace) | count these; a high rate means the projector or Wi-Fi is too slow |
| Token rotated during scan | 400 on validate | expected behaviour, not a bug — rescan | A records how often it happens |
| Server crash / laptop sleep | app errors | restart `uvicorn`, keep the same DB, ask students to retry; note the gap | B checks power settings before the demo |
| Model slow (> 10 s) | timeouts | confirm `YOLO_IMG_SIZE=640`, close other apps, retry once | A records p95 in the report |
| Duplicate check-in | 409 | expected; tell the student not to resend | count 409s, they are not errors |
| Final QR scanned before a start check-in | 409 `Complete the start check-in before this QR phase` | student does the start check-in first (teacher can reopen the `start` phase) | count them; a high rate means the phase instruction was unclear |
| Student not enrolled / face rejected repeatedly | 403 / 400 | remove from the pilot group for that session, record the reason; do not enroll on the spot | re-enroll at G7 with better photos |
| Teacher cancels | no session | use the backup window Dec 14–20; notify the group same day | update G9 date in the progress log |
| Classroom network down | no network at all | the pilot cannot measure anything; reschedule rather than run a face-only class | B investigates with campus IT |

## 9. Roles

| Person | During preparation | During the pilot |
|---|---|---|
| **A** | Owns this plan, G7 enrollment, metrics, analysis | Runbook lead, timing sheet, decides stop/continue |
| **B** | Server, network/subnet, dashboard operations, CSV, backups | Runs the server, fixes the network gate, exports data |
| **C** | App install, phone compatibility, capture guidance | Helps students one by one, records app errors |
| **D** | Teacher communication, date/roster (G4), forms | Collects teacher feedback, handles consent paperwork |
| **E** | Test coverage, dry runs, checklist verification | Second observer: retry counts, QR-expiry counts |

One person must be free to watch the clock and write notes — that is A. A does not debug
phones during the start window.

## 10. Ethics and privacy

- Participation is voluntary. A student may decline or withdraw at any point, including
  after the session; their rows are deleted on request. No academic consequence.
- The teacher knows what is stored and who can see the dashboard. The pilot does not replace
  the official attendance record unless the teacher explicitly chooses it.
- Raw selfies and face crops are stored only on the pilot machine, never in git, the group
  chat, slides or the report. The anonymised rows and score tables are what gets published.
- Delete raw pilot photos and unpublished logs after `pilot_report.md` is finalised
  (target Jan 10, 2027), keeping only the anonymised tables and the CSV with NIMs removed.
- No face data of anyone who did not consent, including bystanders in the background; photos
  with a second person are rejected by design (D-003), but do not keep them either.

## 11. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| G4 date/roster late (D/teacher) | medium | high — moves G7–G16 | D confirms by Nov 22; backup week reserved; A starts G7 paperwork before the date |
| Classroom network isolates clients (phone cannot reach the server) | high | high — no check-ins at all | B tests from the room at G7, not on the pilot day; hotspot + `adb reverse` fallback ready |
| `SCHOOL_SUBNET` does not cover the classroom range | medium | high — mass 403 | B records the real subnet at G7 and sets the env var before the pilot |
| Students forget the app/login | medium | medium — lost attempts | C sends a reminder the day before; spare phone with the app installed |
| Threshold too strict in classroom light | low–medium | high — mass 400 | robustness test before G7; retry guidance; fix list at G10, no live tuning |
| QR unreadable on the projector (too small / glare) | medium | high — nobody can scan | test the projected QR at the real distance during G8; enlarge on screen |
| One phone model behaves differently | medium | medium — one student blocked | C tests the app on each pilot phone at G8 |
| Raw data lost after the session | low | high — no report numbers | B copies DB + log + CSV immediately at T+70 and keeps a second copy |

## 12. After the pilot — analysis and reporting (G10, Dec 20)

1. Freeze the data: copy the DB, log and timing sheet into one evidence folder; compute the
   metrics from the copy, never from a live server.
2. Fill `docs/A/pilot_report.md`: linkage, verified vs partial share, retry rate, duration
   p50/p95, identity errors, per-student notes, failure list, teacher/student feedback.
3. Write the decision entries: is 0.5 still right (D-001 revisit), is the 0.10 multi-face
   ratio right (D-003 revisit), is 640 still the right `imgsz` under classroom light
   (D-002 revisit), are 5 s rotation / 10 s grace right for a full classroom (new entry).
   Use the pilot numbers, not opinions.
4. Every failure gets an owner and a fix-or-dismiss reason; fixes land before **G11**
   (Jan 3). Anything that cannot be fixed becomes a written limitation in the report and the
   demo scope (G12).
5. Update the progress log in `docs/PLAN_TIMELINE.md` with the gate result the same day.

## 13. Open items (blockers)

| # | Item | Owner | Needed by |
|---|---|---|---|
| 1 | Teacher-confirmed date, class, room, roster (G4) | D | Nov 22 |
| 2 | Two extra robustness volunteers (P4, P5) | A | Nov 22 |
| 3 | Classroom subnet range + confirmation that phones can reach the server | B | Nov 29 |
| 4 | Printed forms and consent text (English, 1 page) | A + D | Dec 6 |
| 5 | Spare phone with the app for the pilot day | C | Dec 6 |
