# Mid-Year Presentation — Complete Guide & Slide Deck Specification

> **Purpose of this file:** a single, self-contained brief that an AI assistant (or a human)
> can turn directly into a slide deck (PPT/PPTX). Every slide below is specified: title,
> on-slide content, suggested visual, speaker notes, and timing.
>
> **Audience:** course supervisor / examination panel.
> **Language:** English (project rule — see `AGENTS.md`).
> **Owner:** the presentation team (D leads, with C on the live demo and A on technical Q&A).
> **Status date:** 2026-11-28.
>
> **How to use this file with an AI slide generator:** paste this whole file and instruct the
> model to "produce a PPT with one slide per `### Slide` section, using the on-slide content
> verbatim or lightly condensed, and place the speaker notes into the notes pane."

---

## 0. Presentation metadata

| Field | Value |
|---|---|
| Project title | An Integrated Attendance Solution Merging Wi-Fi AP Data with Two-Stage Face Recognition |
| Short name | **真到 / ATTEND** — Student Attendance System |
| Presenter format | 5 members (A, B, C, D, E); 1 narrator + 1 operator on stage |
| Target duration | **12–15 minutes** + 5 minutes Q&A |
| Slide count | **16 slides** (13 content + title + demo + closing) |
| Live demo | Yes — projected rotating QR + phone check-in (see §3) |
| Backup | Pre-recorded 30–60 s video + seeded dashboard (see §4) |
| Delivery format | PPTX, 16:9, printed handout of the deck |

### The one-sentence thesis (say it twice — opening and closing)

> "Attendance is granted only when three independent conditions agree — a valid rotating QR
> code for the live class, a selfie that matches the enrolled face, and a device on the school
> network — and the system records which conditions actually held instead of collapsing them
> into a single 'present' flag."

---

## 1. Visual design system (apply to every slide)

Reuse the palette already defined in the project dashboard (`docs/B/interface_design/`):

| Token | Hex | Use |
|---|---|---|
| Structure (deep navy) | `#192853` | Titles, headings, primary blocks, body text |
| Signal (gargoyle gas) | `#FFE14F` | Accent bars, key numbers, highlights, "live" badges |
| Canvas (pale blue) | `#ECF4F7` | Slide background, table surfaces |
| Secondary text | `#5A6B82` | Captions, labels, footnotes |
| Success | `#12624F` | "verified" / pass |
| Warning | `#B45309` | "partial" / caution |
| Danger | `#C4323C` | "absent" / failure |

Typography: **Space Grotesk** (headings) + **DM Mono** (labels, numbers, code). Fallback to
Segoe UI / Consolas if the fonts are not installed. Never place white text on the yellow accent.
Keep diagrams monochrome and text-labelled so the deck still reads in black-and-white print.

---

## 2. Slide-by-slide deck

### Slide 1 — Title

**On-slide:**
- Title: **An Integrated Attendance Solution Merging Wi-Fi AP Data with Two-Stage Face Recognition**
- Subtitle: **真到 (ATTEND) — a rotating-QR + face-recognition attendance system**
- Course / supervisor line, team names (A, B, C, D, E), date (November 2026)
- One line at the bottom: "Mid-year progress presentation"

**Visual:** navy background, one large yellow accent bar, a small QR icon.
**Speaker notes:** Greet the panel, name the project in one breath, and state that this is the
mid-year checkpoint: the core system is complete and demonstrable, and we will show it live.
**Timing:** 0:00–0:30.

---

### Slide 2 — The problem

**On-slide:**
- Manual roll-call wastes class time and is easy to fake.
- A student can answer "present" for a friend, or leave after being marked.
- Proxy attendance ("titip absen") is the specific problem this project attacks.
- Existing solutions: card tapping (shareable), fixed QR (photographable, shareable), pure
  face scan (a photo of a photo can pass).

**Visual:** simple two-column "today vs the cheat" sketch; one red cross on "photo of a photo".
**Speaker notes:** Frame it as a *trust* problem, not a convenience problem. Every single-factor
method is trivially shareable; the project's answer is to require several independent factors.
**Timing:** 0:30–1:30.

---

### Slide 3 — The core rule (three conditions)

**On-slide:**
- **Condition 1 — Live class QR:** the teacher's screen shows a token that rotates every 5 s;
  the student must scan the token that is valid *now*.
- **Condition 2 — Face match:** a live selfie must match the student's enrolled face
  (ArcFace cosine similarity ≥ 0.5), and the matched face must belong to the logged-in student.
- **Condition 3 — School network:** the request must arrive from the school subnet.
- **ALL THREE required.** Miss one and no attendance row is written.

**Visual:** three labelled circles (QR / Face / Network) feeding into one "VERIFIED" box.
**Speaker notes:** This is the heart of the project. Emphasise that the QR rotates, so a
screenshot of a friend's code is useless a few seconds later; and that the face is bound to the
logged-in identity, so holding up a friend's photo fails the identity check.
**Timing:** 1:30–2:45.

---

### Slide 4 — System architecture

**On-slide (three tiers):**
- **Backend:** Python + FastAPI 2.1.0, six routers (`students`, `faces`, `attendance`,
  `qr_sessions`, `teachers`, `classes`), single process, SQLite via `aiosqlite`.
- **Mobile app:** Flutter (Android + iOS) — login by NIM, QR scan, selfie camera, history.
- **Teacher dashboard:** single-file HTML/JS at `/dashboard` — start/stop session, project the
  rotating QR, live roster, CSV export.
- **ML pipeline:** YOLOv8-face (detection) → InsightFace ArcFace `buffalo_l` (512-D embeddings).

**Visual:** a clean box diagram: Phone + Browser → FastAPI → {SQLite, YOLO, ArcFace}.
**Speaker notes:** Stress the *single enforcement point*: all three conditions are combined in
one service (`services/attendance.py` + `services/qr_service.py`), so there is exactly one place
where attendance can be granted — easy to audit.
**Timing:** 2:45–4:00.

---

### Slide 5 — The rotating QR session (the innovation)

**On-slide:**
- The teacher starts a class session → the server issues a **6-character token** from an
  unambiguous alphabet (no `0/O`, no `1/I`), rendered server-side as a QR PNG.
- The token **rotates every 5 seconds**; the previous token stays valid for a **10-second grace
  window** so a slow scan does not fail.
- The QR payload carries `{session_id, token, class_name, phase}`.
- Only **one active session at a time** — starting a new one auto-closes the previous.
- The session moves through phases: **start → (spot) → end → closed**.

**Visual:** a filmstrip of 3 QR frames with timestamps, a crossed-out "expired" frame.
**Speaker notes:** Explain *why* rotation matters: a static QR can be photographed and shared on
WhatsApp. A rotating token forces the student to be physically present at scan time. The grace
window is a deliberate usability/security trade-off (measured decision, not a guess).
**Timing:** 4:00–5:30.

---

### Slide 6 — The face pipeline

**On-slide:**
- **Detection:** YOLOv8-face (`yolov8m-face.pt`, 52 MB) locates faces.
- **Recognition:** InsightFace ArcFace `buffalo_l` → **512-D embedding**; match by **cosine
  similarity**, threshold **0.5**.
- **Two-stage proof:** a `start` selfie → status `partial`; an `end` selfie → status `verified`.
- **Identity binding:** the recognised face must equal the logged-in `student_id`, otherwise
  **403 identity mismatch** (no row written).
- **One face only:** a second significant face in frame → **400 multiple faces detected**
  (nested duplicate boxes of one face are merged first).

**Visual:** a pipeline arrow: image → YOLO box → ArcFace 512-D vector → cosine vs stored.
**Speaker notes:** Emphasise that detection and recognition are separate, and that the identity
binding closes the "friend in front of my camera" hole. Mention the duplicate-box merging detail
only if asked — it is a real engineering subtlety.
**Timing:** 5:30–7:00.

---

### Slide 7 — Why we chose these thresholds (measured, not guessed)

**On-slide:**
- **Recognition threshold 0.5:** evaluated on real enrolled embeddings (3 people, 15 samples,
  30 genuine + 75 impostor pairs). **FAR = FRR = 0.00** across the whole 0.25–0.65 band; 0.5 sits
  in the middle of the fully-separated region and was live-proven on a real phone.
- **Detection input size 640 (not 1280):** measured **3.8× faster** (median 481 ms vs 1816 ms)
  with **identical recall** on 52 photos.
- **Detection confidence 0.25:** changing it across 0.25–0.35 changed nothing on well-lit selfies.

**Visual:** the FAR/FRR table (0.5 row highlighted) + a speed bar chart (640 vs 1280).
**Speaker notes:** This slide answers "how do you know 0.5 is right?" — because we measured it,
not because it is a common default. A band this wide means the choice is robust.
**Timing:** 7:00–8:15.

---

### Slide 8 — The network condition

**On-slide:**
- A check-in is accepted only when the client IP is inside **`SCHOOL_SUBNET`**
  (default `192.168.0.0/16`; loopback always allowed for on-server testing).
- This proves the **device is on the school network** — it is *not* proof the person sat in the
  room (stated honestly as a limitation).
- Rotating QR + teacher-present session already pin the student to the live class; the subnet
  check adds the "physically on campus Wi-Fi" factor.

**Visual:** a small network diagram: phone on school Wi-Fi → allowed; phone on mobile data →
403 with the message "You are not connected to the school network."
**Speaker notes:** Be honest here — we deliberately do **not** claim room-level presence. The
honest claim is "device seen on the school network." This is the kind of scoping an examiner
rewards.
**Timing:** 8:15–9:15.

---

### Slide 9 — Teacher workflow

**On-slide:**
- Log in (`POST /teachers/login` → bearer token, valid 8 h).
- Create a class and enroll students (roster).
- **Start session** → project the rotating QR on the classroom LCD.
- Watch the **live roster**: Verified / Partial / Pending / Absent, refreshed automatically.
- Move phases: **Start → (optional Spot Check) → Start Final Attendance → End Session**.
- After class: mark **manual attendance** (audited) or **export the roster CSV**.

**Visual:** annotated screenshot of the dashboard (QR panel + roster table + phase buttons).
**Speaker notes:** Walk the audience through the teacher's screen as if it were the classroom
projector. Mention that manual overrides are audited (who, when, why) — attendance is never
silently changed.
**Timing:** 9:15–10:30.

---

### Slide 10 — Student workflow (the app)

**On-slide:**
- Log in with NIM.
- Home screen shows the live session and phase, with a clear button:
  "Scan Start QR" → "Scan Final QR" (spot check when the teacher opens one).
- Scan the projected QR → the server validates the token → the selfie camera opens.
- Take the selfie → server checks face + identity + network + duplicate → result screen.
- The app polls every 5 s so it reacts when the teacher changes phase.

**Visual:** 3 phone mockups: login → scan → result ("Attendance complete").
**Speaker notes:** The QR is validated *before* the camera opens, so a wrong/expired code fails
fast and cheaply. The final check-in hides the button once done, preventing double submissions.
**Timing:** 10:30–11:30.

---

### Slide 11 — Live demonstration

**On-slide:**
- Big text: **"Live demo — watch the three conditions agree."**
- Small checklist: start session → project QR → scan → selfie → row turns Verified → CSV export.

**Visual:** full-bleed navy slide with one yellow arrow.
**Speaker notes:** Hand over to the demo operator (see §3 for the exact script). Keep talking
through the demo; do not go silent while the phone is being used.
**Timing:** 11:30–14:00 (the demo itself; see §3).

---

### Slide 12 — Testing and reliability (measured)

**On-slide:**
- **Automated test suite: 42 passed** (`pytest backend/tests`, mocked ML, ~3.5 s).
- **End-to-end smoke test: 26/26 checks** against a live server.
- **Cold start:** 17.3 s (Windows 11) / 5.9 s (Linux); models load lazily.
- **Recognition latency:** first call 13.4 s (cold model load) → **1.5–1.6 s warm**.
- **SQLite concurrency:** 24 parallel writes (823 ms) + 24 parallel reads (68 ms), **0 locks**.
- **Backup/restore:** copy 1.2 ms, restore-to-healthy **13.9 s**.
- **Held-out photos** recognised as the correct student at **0.78 / 0.96 / 0.81** similarity.

**Visual:** a stat strip with large yellow numbers.
**Speaker notes:** These are measured numbers with a re-runnable command behind each one — say
that explicitly. Contrast "measured" with "not measured yet" (next slide).
**Timing:** 14:00–15:00.

---

### Slide 13 — Honest limitations & risks

**On-slide:**
- **No active liveness/anti-spoofing** proven yet (a passive heuristic exists, unvalidated on
  real spoof attempts).
- **Network check = subnet membership**, not room-level presence.
- **SQLite single-writer** — fine for one school server, not a multi-school SaaS.
- **Classroom pilot not yet run**; the flat-hotspot multi-phone scan is **not measured yet**.
- **No TLS / student session token** in the current build (demo runs on a controlled network).
- The student identity is *claimed* by `student_id` at check-in (a colluding pair could still
  swap phones).

**Visual:** two columns — "what we claim" vs "what we do NOT claim yet".
**Speaker notes:** This is the credibility slide. Name each gap, name the owner, and say when it
will be closed. An examiner will probe exactly these; owning them first is the strongest move.
**Timing:** 15:00–16:00.

---

### Slide 14 — Progress against the plan

**On-slide:**
- **M1 (progress report):** ✅ delivered — threshold report, Wi-Fi validation, device test log.
- **Core feature set:** ✅ complete and demonstrable — rotating QR, two-stage face check,
  teacher auth, class enrollment, dashboard, CSV export, manual attendance.
- **Mid-year checkpoint (now):** ✅ system runs end-to-end on a real phone + real server.
- **Next:** classroom pilot → robustness study → hardening (TLS, rate limiting, anti-spoofing).

**Visual:** a simple Gantt/roadmap bar: Done | Now | Next.
**Speaker notes:** Keep it factual. The point is "the foundation is finished; the remaining work
is validation, hardening, and the final report."
**Timing:** 16:00–16:45.

---

### Slide 15 — Future work (to the final submission)

**On-slide:**
- Run the **classroom pilot** with real students and record real numbers.
- **Liveness / anti-spoofing**: evaluate the passive heuristic, document FAR/FRR for spoofs.
- **Security hardening**: TLS, per-student session token, scoped CORS, rate limiting.
- **Room-level presence** study (AP management plane / BLE beacon) — future scope.
- **Final report** and **release build v1.0**.

**Visual:** a roadmap with four milestones.
**Speaker notes:** Tie future work back to the limitations slide — every limitation has a plan.
**Timing:** 16:45–17:30.

---

### Slide 16 — Closing / thank you

**On-slide:**
- Restate the thesis in one line.
- "The system is complete, tested, and demonstrable today."
- Contact / repository line.
- **"Questions?"**

**Visual:** navy slide, yellow accent, small QR icon echoing slide 1.
**Speaker notes:** Close by inviting the panel to try the demo themselves, then open Q&A.
**Timing:** 17:30–18:00 (then Q&A).

---

## 3. Live demonstration script (operator + narrator)

| Time | Actor | Action | Expected on screen |
|---|---|---|---|
| T+0 | Narrator | "Watch the three conditions agree." | Dashboard open, no session |
| T+5 s | Operator (teacher browser) | Select class → **Start Class Session** | QR appears, rotates every 5 s |
| T+15 s | Operator | Point to the QR token changing | token flips every 5 s |
| T+25 s | Student phone | Log in with NIM | Home screen shows "Start attendance is open" |
| T+35 s | Student phone | Tap **Scan Start QR** → scan the projected QR | camera opens after token validated |
| T+45 s | Student phone | Take the selfie | result: **Partial** recorded |
| T+60 s | Narrator | Point at the dashboard roster | that student now shows **Partial** |
| T+70 s | Operator | Press **Start Final Attendance** | phase changes, new QR |
| T+80 s | Student phone | Scan final QR → final selfie | result: **Attendance complete / Verified** |
| T+95 s | Narrator | Point at the roster | student turns **Verified** |
| T+105 s | Operator | Press **Download CSV** | spreadsheet opens with the row |
| T+115 s | Operator | Press **End Session** | session closes, roster final |

**Optional negative test (only if time allows):** turn the phone's Wi-Fi off (mobile data only),
tap check-in → the server returns **403 "You are not connected to the school network."** and no
row is written. Say: "That is the gate working, not a failure."

---

## 4. Fallback plan (if the live demo fails)

Use the first rung that works. Decide *before* the audience notices; never debug on stage.

| Rung | Situation | What you do |
|---|---|---|
| 1 | Everything works | Run the live script in §3 |
| 2 | QR expired / no active session | Restart the session on the dashboard; re-scan |
| 3 | Face recognition fails (camera/model) | Switch to **seeded demo data**: `python backend/scripts/seed_demo.py --reset --students 5`, show the dashboard + CSV with real rows |
| 4 | Backend will not start (DB damaged) | Restore the backup copy of `attendance.db` (measured 13.9 s to healthy); if none, re-seed |
| 5 | Laptop unusable | Play the **30–60 s backup video**; the slides already contain the screenshots |

**The sentence if Wi-Fi fails:** "The face check passed; the network check did not, because this
network isolates clients. That is the documented behaviour — the system records that it could not
verify the network instead of pretending it did."

---

## 5. Anticipated questions & suggested answers

| Question | Suggested answer |
|---|---|
| How is this better than a fixed QR code? | The QR token rotates every 5 s with a 10 s grace window, so a screenshot shared to a friend is useless by the time they scan it. |
| Can a student hold up a photo of a friend? | The recognised face must equal the logged-in `student_id`; a friend's face gives **403 identity mismatch** and no row. Two faces in frame gives **400 multiple faces detected**. |
| How accurate is recognition? | On real enrolled embeddings, FAR = FRR = 0.00 across a wide 0.25–0.65 band at threshold 0.5. Held-out photos matched at 0.78–0.96. Sample size is small (3 people) — the classroom pilot will expand it. |
| What about a photo-of-a-photo (spoofing)? | This is our main open limitation. A passive liveness heuristic exists but is **not yet validated**; full anti-spoofing is planned for the final phase. We state this honestly. |
| Does it prove the student is in the room? | No — and we do not claim that. The network check proves the device is on the school network; the rotating QR + live session pin the check-in to the class. Room-level presence is future work. |
| Why SQLite and not a bigger database? | The target is one school server with a classroom-scale load; we measured 24 concurrent writers with zero lock errors. A larger database is unnecessary complexity at this scale. |
| Is the API secure? | Teacher actions require a bearer token. TLS and a per-student session token are planned; the current demo runs on a controlled network with the API not exposed to the internet. |
| What is left before the final submission? | Classroom pilot, robustness/liveness study, security hardening, final report, and a release build v1.0. |

---

## 6. One-page cheat sheet (print for the day)

- **Thesis:** three conditions must agree — QR token, face match, school network.
- **QR:** rotates 5 s, grace 10 s, 6-char unambiguous token, one active session.
- **Face:** YOLO detect → ArcFace 512-D → cosine ≥ 0.5; identity-bound; one face only.
- **Phases:** start → (spot) → end → closed.
- **Numbers:** 42 tests passed · smoke 26/26 · warm recognition 1.5 s · restore 13.9 s.
- **Honest gaps:** no validated anti-spoofing · subnet ≠ room presence · no TLS yet · pilot pending.
- **Fallback:** live → seeded data → backup DB → backup video.
