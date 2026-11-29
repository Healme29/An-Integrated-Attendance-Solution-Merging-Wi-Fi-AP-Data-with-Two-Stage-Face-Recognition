# Network Validation — `SCHOOL_SUBNET` Client-IP Gate

> **Owner:** B · **Updated:** 2026-11-29 after merging `origin/main = 5086140`.
> **Source of truth:** `docs/B/current_system_qr.md` §1/§2 · decision: `DECISIONS.md` D-016.
> Presence is proved by the **HTTP client IP** inside `SCHOOL_SUBNET`. There is no device
> discovery, no MAC list and no AP-identity check in the running system. The former
> Wi-Fi/ARP measurements are archived on `wifi-backup-prepull` (`a9ca24d`) and in
> `evidence/2026-11-13-windows/`; they explain why the project moved to QR, but they are
> not evidence of current behaviour.

---

## 1. Rule implemented by the code

`backend/services/qr_service.py::is_school_subnet()`:

1. no IP / unparsable IP → `False`;
2. loopback (`127.0.0.1`, `::1`) → `True`, so local smoke tests work;
3. parse `SCHOOL_SUBNET` with `ipaddress.ip_network(..., strict=False)` → accept when the
   client IP is a member;
4. invalid `SCHOOL_SUBNET` value → fall back to `ip.is_private`, so a typo cannot lock
   everyone out.

`POST /attendance/check-qr` calls this gate **before** token validation and before any
face work. A failed gate returns `403 You are not connected to the school network.` and
**no attendance row** is written (`backend/routers/attendance.py`).

This is a subnet check, **not** room-level presence. The report must not claim that the
server knows which classroom a phone is in.

---

## 2. Test matrix

| # | Scenario | Expected | How to verify |
|---|---|---|---|
| 1 | Loopback check-in during a smoke test | accepted by the IP gate | `smoke_test.py --base-url http://127.0.0.1:8000` |
| 2 | Phone on the demo hotspot, `SCHOOL_SUBNET=192.168.137.0/24` | gate passes; scan → selfie → row | `demo_runbook.md` §3 |
| 3 | Phone on mobile data (outside subnet) | `403`, no row | optional negative test on stage |
| 4 | Invalid `SCHOOL_SUBNET` string | fallback to private-IP check | unit test in `backend/tests/test_qr_sessions.py` |
| 5 | Two phones on the same hotspot | both pass the gate, each one check-in | **not measured yet** — real-device run open |

Automated coverage: `python -m pytest backend/tests -q` → **42 passed** on 2026-11-29
(includes `test_schema.py` and the subnet tests). ML inference is mocked.

---

## 3. Quick verification on the demo machine

```powershell
# 1. server sees the configured subnet
Get-ChildItem Env:SCHOOL_SUBNET

# 2. server is healthy and a session is active
curl.exe http://127.0.0.1:8000/health
curl.exe http://127.0.0.1:8000/qr-sessions/active/token

# 3. phone network: confirm the phone's hotspot address is inside that subnet
#    (Windows hotspot host is usually 192.168.137.1, phones .2, .3, ...)

# 4. full accepted path: scan the QR, take ONE selfie, post to check-qr
# 5. full refused path: switch the phone to mobile data, scan again -> 403
```

If the phone is correctly on the hotspot but gets `403`, check the **client** address the
server sees (proxy/VPN or `adb reverse` can make it `127.0.0.1`, which is always allowed)
and the exact `SCHOOL_SUBNET` value. Do not widen the subnet on stage without saying so
in the narration.

---

## 4. Limits of this validation

- One laptop and one hotspot: results do not transfer to a campus VLAN without a re-run.
- A private address is not a proof of physical presence; a VPN can satisfy the fallback.
- Two-phone timing and accepted real-face latency are **not measured yet**
  (`demo_environment.md` §6).
- No AP association, BSSID or signal-strength data is collected or stored.

---

## 5. Where the archived evidence went

- Branch `wifi-backup-prepull` at `a9ca24d` keeps the old scanner and its tests.
- `evidence/2026-11-13-windows/` keeps the raw dated measurements, useful as validation
  *method* evidence (locale-independent parsing, concurrency, warm-up cost).
- `DECISIONS.md` D-001–D-011 describe that design; D-015 records the switch to QR and
  D-016 records the single-check-in documentation rule.
