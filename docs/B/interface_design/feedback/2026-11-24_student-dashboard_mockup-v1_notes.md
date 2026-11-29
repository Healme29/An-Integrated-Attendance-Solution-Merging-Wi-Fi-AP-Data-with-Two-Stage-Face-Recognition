# Review notes — `2026-11-24_student-dashboard_mockup-v1.html`

> **Owner:** B · **Status:** proposal for C, not an implementation.
> **Scope:** the student's own view only. The public intro is
> `2026-11-24_landing_mockup-v1.html`; the teacher console is
> `2026-11-24_teacher-dashboard_mockup-v1.html`.
> Palette and text hierarchy: `2026-11-24_design-system_notes.md` (identical in all three).
> Current backend facts: `docs/B/current_system_qr.md` · decisions `docs/B/DECISIONS.md` D-015–D-017.

## Revision 4 (2026-11-29) — accessibility polish

- Wrapped the page body in a focusable `main` landmark and added a skip link before the mobile
  bar; the primary `nav` is now labelled.
- Promoted the two card titles and "Today's rows" from `h3` to `h2`, giving one `h1` followed by
  four `h2` elements and no skipped level.
- Darkened `--muted` from `#5A6B82` to `#42536C` (4.35:1 → 6.26:1 on cards) and the record
  display word from `#9AAEC2` to `#566B85` (2.04:1 → 4.91:1). Added a visible focus ring.
- No QR flow text changed: one selfie, one check-in per session, `409` on a repeat.
- Measured Lighthouse: **accessibility 1.00 / best practices 1.00 / SEO 0.80**, no console
  errors, no horizontal overflow. The only remaining SEO failure is `robots.txt`, a `file://`
  preview artefact; see the shared design-system note §"Accessibility baseline".

## Revision 2 (2026-11-25) — phone layout and persistent navigation markers

The same revision applied to the teacher dashboard is applied here, using the student's
horizontal top nav instead of a sidebar:

- **Phone layout:** below 900 px a fixed navy top bar carries the logo, overview link and a
  hamburger button; the nav becomes a right-side drawer with overlay, `Escape` to close and
  `aria-expanded`. Stats become two columns (one below 420 px), QR artwork shrinks to 140 px,
  buttons go full width, and each "Today's rows" entry becomes a labelled two-line card
  (check-in / time / status) below 600 px. Verified at a 390 px viewport: no horizontal overflow.
- **Persistent state:** the active section keeps an ink pill with lime text and a `●` marker;
  visited sections keep a soft `✓`. Both are stored in `sessionStorage`, so they survive a
  reload. Hover still lifts the item 2 px with a light ink wash. The legend
  `● CURRENT · ✓ VISITED` sits at the bottom of the drawer.
- **Scroll sync:** scrolling updates the active item automatically; clicking an item suppresses
  that sync briefly so the marker does not jump during the smooth scroll. Deep links
  `#top`, `#checkin`, `#rows`, `#record` work on load.
- **Terminology:** the stat "Roster status" became **Attendance status** and the caption
  "ROSTER VALUES" became **STATUS VALUES**, for consistency with the teacher view. The API
  endpoint `GET /attendance/roster` is unchanged.

## What this view shows

1. **Header** — signed-in demo student and demo NIM, plus the network verdict (`IN SUBNET`).
2. **Three stats** — active session, rows today, attendance status (`Present`).
3. **Projected QR card** — active-session/token context, CSS QR placeholder, and the
   `SCAN & CHECK IN` action. The real image is `GET /qr-sessions/active/qr.png`.
4. **Three-signal card** — school network, current QR token, face + liveness, identity binding
   and the resulting present/pending/absent status.
5. **Today's rows** — one successful QR check-in and two rejected attempts (`409` repeat,
   `403` off-hotspot); no row is written for a rejection.
6. **My record** — points at `GET /attendance/student/{id}` and notes that a teacher correction
   only appears after the session closes.

## Copy accuracy checked against `5086140`

- Token: 6 characters, rotates every 5 s, previous token valid 10 s. Ending the session
  invalidates the token.
- A failed condition writes **no row**: outside `SCHOOL_SUBNET` → 403, invalid/expired token →
  400, wrong face or identity mismatch → 403, repeat check-in in the same session → 409.
- `face_only`, `partial` and `verified` do not exist in the documented flow; they must not be
  reintroduced as statuses (D-016).
- "SCAN & CHECK IN" is a visual affordance only. This page does not implement a scanner; the
  student flow lives in the Flutter app: `POST /qr-sessions/validate` validates the token, then
  `POST /attendance/check-qr?student_id=&token=` accepts **one** multipart selfie.
- Liveness is passive and on by default (`LIVENESS_ENABLED=true`, minimum score 0.35).

## What C needs to decide

1. Link this from `/dashboard` as a companion page, or treat it only as a design reference for
   the Flutter student screens.
2. Make the `127.0.0.1:8000` API-docs link relative before anything ships outside the demo laptop.
3. Confirm the student-facing wording of the 403 cases with A, since the exact `detail` strings
   come from the backend.
