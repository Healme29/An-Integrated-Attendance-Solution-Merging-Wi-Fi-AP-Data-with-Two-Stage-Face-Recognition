# Shared design system — three views, one visual language (2026-11-24)

> **Owner:** B · **Applies to:** all three `2026-11-24_*_mockup-v1.html` files in `../mockups/`.
> **Updated:** 2026-11-29, revision 4 (accessibility polish).
> This note is the single authoritative reference for the palette and text hierarchy. The
> per-mockup notes only describe content and accuracy.
> **Continuity:** this is the v2 system introduced on 2026-11-18 and rolled out to the live
> dashboard; no colour, font or size was invented for the QR redesign. See
> `2026-11-18_student-attendance_mockup-v1_notes.md` §"Design system v2" for the original
> decision (that file is historical only for its Wi-Fi copy, not for these tokens).

## File map

| View | File | Purpose |
|---|---|---|
| Project opening website | `../mockups/2026-11-24_landing_mockup-v1.html` | public intro: three conditions, the flow, links to both views |
| Student dashboard | `../mockups/2026-11-24_student-dashboard_mockup-v1.html` | student's active session, QR, check-in status, own rows |
| Teacher dashboard | `../mockups/2026-11-24_teacher-dashboard_mockup-v1.html` | session control, one-check-in flow, live attendance, export |

Each file is standalone: one `.html`, inline CSS and JS, no build step. The `:root` block is
identical in all three.

## Palette (identical to the 2026-11-18 v2 system)

| Token | Hex / value | Role |
|---|---|---|
| `--bg` / Canvas | `#ECF4F7` | page background |
| `--ink` / Structure | `#192853` | sidebar, headings, body copy, primary buttons, marquee, table structure |
| `--lime` / Signal | `#FFE14F` | active navigation, focus accent, "pass" tag, Live badge, lime band, key marker |
| `--muted` | `#42536C` | supporting copy, eyebrows, captions, table headers (darkened in rev 4 for WCAG AA) |
| `--line` | `rgba(25,40,83,.16)` | dividers |
| `--surface` | `#DCE8EE` | cards and panels (was `#DCE8EE` in v1) |
| `--font` | Space Grotesk → Segoe UI → system-ui → Arial | headings and body |
| `--mono` | DM Mono → SFMono-Regular → Consolas | eyebrows, labels, chips, captions |
| Supporting | `#12624F` success · `#B45309` warning · `#C4323C` danger · `#A88600` logo dot · `#566B85` muted display word | statuses and small accents only |

Yellow is never used behind white text. Semantic chips keep green / amber / red. Fonts are
used only when installed locally; the fallback stack is deliberate so the demo works offline.

## Text hierarchy (identical scale in all three)

| Element | Size and treatment |
|---|---|
| Display heading | `clamp(70px, 11.5vw, 166px)` / 700 / `.86` / −.095em; middle word outlined with a 1.5 px ink stroke (landing only) |
| Page / section heading | `clamp(42px, 6vw, 76px)` / −.07em / `.95` (landing + student) |
| Lime-band copy | `clamp(30px, 4.5vw, 59px)` / −.06em / 1.12 (landing) |
| Dashboard page title | 30 px / −.05em (teacher — the established dashboard heading size) |
| Contact / record heading | `clamp(42px, 6vw, 76px)` / −.09em / `.9`, muted final word |
| Card title | 19 px / 600 |
| Stat value | 36 px / 700 / tabular numerals |
| Field value / body row | 15 px / 600 and 13 px |
| Eyebrow, section label, nav link, table header, flow pill | 11 px DM Mono, uppercase |
| Caption, chip, field key, table mono cell, footer | 10 px DM Mono, uppercase |

Reusable conventions: 8 px navy dot with a yellow glow before eyebrows; inverted navy marquee
with yellow `✳`; asymmetric `1.25fr / .75fr` two-column grid; 9 px yellow square before every
stat label; 1 px `--line` dividers; pill buttons (40 px radius); `IntersectionObserver` reveal
on the landing page; navy sidebar with a yellow active rail on the teacher view; mobile
navigation collapse; and a `prefers-reduced-motion` fallback.

## Navigation state (teacher + student views, revision 2)

A hover effect is temporary by design, so both dashboards now keep two permanent states that
use only existing tokens. The marker shape and the legend are the same; only the container
changes (sidebar rail on the teacher view, ink pill on the student view).

| State | Teacher | Student | Persistence |
|---|---|---|---|
| Current page | yellow left rail + lime text + `●` | ink pill + lime text + `●` | `aria-current="page"`; deep links `#session` / `#rows` etc. |
| Visited page | soft `✓` in lime at 55 % | soft `✓` in muted grey | `sessionStorage`, survives reloads |
| Hover | 3 px slide + 10 % lime wash | 2 px lift + 8 % ink wash | pointer only |

Both views show the legend `● CURRENT · ✓ VISITED` (sidebar footer / drawer footer). Teacher
page content fades/slides in over 0.28 s; the animation is skipped under
`prefers-reduced-motion`. The student top nav also syncs with scroll position.

## Phone layout check (390 px viewport, 2026-11-25)

All three files were measured at a 390 px viewport: no horizontal overflow; the landing and
student navigation drawers collapse; the landing hero drops to 64 px; student stats become two
columns (one below 420 px) and row entries become labelled cards; teacher stats become two
columns (one below 420 px) and the roster table becomes labelled cards; both dashboards use a
fixed navy top bar with a hamburger drawer. No colour, font or size token was changed for this
revision. Revision 4 changed two text tokens only (see below); the layout rules still hold.

## Accessibility baseline (revision 4, 2026-11-29)

All three standalone mockups were re-audited in Chrome/Lighthouse from their `file://` previews.
The visual composition, QR copy and responsive breakpoints were kept; only semantics and text
contrast changed.

| Item | Revision 4 rule | Reason |
|---|---|---|
| Page metadata | One `<meta name="description">` per file | Lighthouse SEO; no file-name-only pages |
| Landmarks | One `<main id="main" tabindex="-1">` per file; labelled `nav` / `aside` | Skip link target is focusable; screen-reader navigation |
| Skip link | `Skip to main content` before the first bar, visible on focus | Keyboard users can bypass repeated navigation |
| Focus ring | `:focus-visible` = 2 px lime outline, 3 px offset | Consistent with the lime signal token |
| Headings | One `h1` per page; card/section titles are `h2`; no `h3` before `h2` | Fixes the heading-order failure in both dashboards |
| Teacher page title | The single `h1` is visually hidden and updated by `showPage()`; the five page titles are `h2` | Five visible `h1` elements were duplicates |
| Hash targets | Every `href="#..."` resolves to a real element ID | Axe treated broken teacher page links as failed skip links |
| Small text | `--muted = #42536C` (6.26:1 on `--surface`, 7.02:1 on `--bg`) | Old `#5A6B82` was 4.35:1 at 10 px |
| Display accent | `#566B85` for the muted record word (4.91:1 on `--bg`) | Old `#9AAEC2` was 2.04:1 and failed the 3:1 large-text rule |

Measured result after the fix: **accessibility 1.00, best practices 1.00, SEO 0.80** on all
three files; no console errors and no horizontal overflow at the preview widths. The only
remaining audit failure is `robots.txt`, which cannot be fixed for a standalone `file://`
preview — there is no site root. It is not a mockup content defect and must be re-checked when
the designs are published over HTTP. C should keep this baseline when implementing the real
dashboard; these files remain proposals only.

## What is deliberately NOT in these mockups

- No Wi-Fi/AP/BSSID/ARP language, no `wifi_scanner`, no `REQUIRE_CLASSROOM_WIFI`, no
  `face_only`, no `/schedules/*` or `/wifi/*` (D-015 archived them).
- No `partial`, `verified`, `spot` or two-stage start/end selfie wording; the current flow is
  one QR check-in per student per session with `409` on a repeat (D-016).
- No real student data: names are `Demo Student N`, NIM values are demo values, the six-character
  token `A7K2Q9` is illustrative, and the QR artwork is a CSS placeholder labelled as such.
- No external images or embedded face photos. Google Fonts are optional and have local fallbacks.
- No claim of room-level presence: the network condition is a client-IP subnet gate.
- Current endpoint names are `GET /qr-sessions/active`, `POST /qr-sessions/validate` and
  `POST /attendance/check-qr` only.
