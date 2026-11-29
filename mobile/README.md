# 真到 / ATTEND — Flutter Mobile App

The student-facing app for the integrated attendance system. It scans the rotating QR code that
the teacher projects in the classroom, captures a selfie, and shows the attendance result.

- **Package:** `zhen_dao` · **Version:** 2.0.0+1
- **Platforms:** Android + iOS
- **Talks to:** the FastAPI backend in `../backend` (see the root `README.md`)

---

## What the app does

| Screen | File | Purpose |
|---|---|---|
| Login | `lib/screens/login_screen.dart` | Log in by **NIM** (student ID number) via `GET /students/?nim=` |
| Home | `lib/screens/home_screen.dart` | Shows the live class session and its phase; polls every 5 s; presents the correct action button for the current phase |
| QR scanner | `lib/screens/qr_scanner_screen.dart` | Scans the projected QR and validates the token server-side **before** opening the camera |
| Selfie camera | `lib/screens/camera_screen.dart` | Captures the selfie and uploads it with the token |
| Result | `lib/screens/attendance_screen.dart` | Shows `Partial` / `Verified`, or the exact reason the check-in failed |
| Enrollment | `lib/screens/enroll_screen.dart` | Registers the student's face (`POST /faces/enroll`) |
| History | `lib/screens/history_screen.dart` | Paginated attendance history (`GET /attendance/student/{id}`) |
| Settings | `lib/screens/settings_screen.dart` | Sets the backend base URL |

### Phase-aware check-in

The home screen reacts to the phase the teacher has set on the dashboard:

```
start   → "Scan Start QR"        → selfie → status partial
spot    → "Scan Spot Check QR"   → selfie → spot evidence
end     → "Scan Final QR"        → selfie → status verified
closed  → no button, session over
```

Once a student completes the final check-in, the button is hidden — no accidental resubmission.

### What the QR contains

The dashboard does not encode a bare token — it encodes JSON:

```json
{"session_id": 12, "token": "K7M2QX", "class_name": "Mathematics A", "phase": "start", "spot_round": 0}
```

The app decodes it with `jsonDecode` and uses **only** `payload["token"]`; the other fields are
display data (the server re-derives everything from the token). If the QR is a plain token instead
of JSON, the app falls back to the raw scanned string.

Detection uses `mobile_scanner` with `DetectionSpeed.noDuplicates`, so one code is not reported
dozens of times per second.

### Why the QR is validated first

The scanner calls `POST /qr-sessions/validate` as soon as a code is detected. Only a valid,
non-expired token opens the selfie camera, so a stale or photographed code fails in under a second
instead of after a photo upload and a face-recognition round trip.

The scanner also **releases its camera before the selfie screen opens**: `mobile_scanner` and
`camera` both use the Android CameraX provider, and holding both open crashes the app on some
devices. This was found during real-device testing and is fixed.

---

## Requirements

- Flutter SDK 3.x (Dart SDK `>=3.0.0 <4.0.0`)
- Android SDK (platform 36, build-tools 36.0.0) + JDK 17, or Xcode for iOS
- A running backend with the school network reachable

Dependencies (`pubspec.yaml`): `http`, `camera`, `mobile_scanner`, `path_provider`,
`shared_preferences`, `intl`.

---

## Run it

```bash
flutter pub get
flutter run
```

On first launch the app asks for the **backend URL** (Settings screen). Use the right address for
your setup:

| Setup | Base URL |
|---|---|
| Android emulator | `http://10.0.2.2:8000` |
| Real phone on the same Wi-Fi | `http://<server-lan-ip>:8000` |
| Real phone over USB (`adb reverse tcp:8000 tcp:8000`) | `http://127.0.0.1:8000` |
| iOS simulator | `http://127.0.0.1:8000` |

> **Network requirement.** `POST /attendance/check-qr` only accepts requests whose client IP is
> inside `SCHOOL_SUBNET` (default `192.168.0.0/16`; loopback is always allowed). If the phone is on
> mobile data, or on a campus network that isolates clients, the server answers
> `403 You are not connected to the school network.` — that is the gate working, not a bug. Use a
> controlled hotspot or `adb reverse` for demos.

> **Plain HTTP on Android.** Cleartext traffic is allowed for local development. For a real
> deployment, serve the backend over TLS.

---

## Build a release APK

```bash
flutter build apk --release
```

The APK lands in `build/app/outputs/flutter-apk/app-release.apk`.

```bash
flutter build appbundle --release    # Play Store bundle
flutter build ios --release          # iOS (needs a Mac + signing)
```

---

## Permissions

| Permission | Why |
|---|---|
| `CAMERA` | Selfie capture and QR scanning |
| `INTERNET` | Calls the attendance API |
| `ACCESS_NETWORK_STATE` | Network availability checks |

The app does **not** read the Wi-Fi SSID, MAC address, or location: the network condition is
enforced server-side from the client IP, so the app needs no location permission.

---

## Error messages you will see

| Message | Meaning |
|---|---|
| `You are not connected to the school network.` | Phone is outside `SCHOOL_SUBNET` |
| `Invalid or expired QR code` | Token rotated past its grace window, or no active session |
| `You are not enrolled in this class` | Student is not on the session's class roster |
| `Already checked in for this start/final check` | Duplicate check-in for the same phase |
| `Complete the start check-in before this QR phase` | Tried the final QR without a start check-in |
| `Multiple faces detected` | More than one person in the frame |
| `Identity mismatch: this face does not belong to the logged-in student` | The face is not the logged-in student's |
| `This exact photo was already used. Capture a fresh selfie in the app.` | Replay of the same image bytes |
| `Server is busy processing other selfies...` | More than `MAX_CONCURRENT_RECOGNITIONS` jobs at once — retry in a few seconds |

---

## Project layout

```
lib/
├── main.dart                  # Login-state routing, Material 3 theme
├── models/
│   └── student.dart
├── screens/
│   ├── login_screen.dart      # NIM login
│   ├── home_screen.dart       # Live session + phase action button
│   ├── qr_scanner_screen.dart # Rotating QR scan + token validation
│   ├── camera_screen.dart     # Selfie capture + upload
│   ├── attendance_screen.dart # Result screen
│   ├── enroll_screen.dart     # Face enrollment
│   ├── history_screen.dart    # Attendance history
│   └── settings_screen.dart   # Backend URL
└── services/
    ├── api_service.dart       # All HTTP calls to the backend
    └── session_service.dart   # Persisted login session (shared_preferences)
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| "Server unreachable" on login | Check the base URL in Settings; confirm `curl http://<ip>:8000/health` works from the phone's network |
| Camera shows black on the selfie screen | Another app is holding the camera; the scanner releases it automatically — force-close and reopen the app |
| QR scans but nothing happens | The token expired (5 s rotation + 10 s grace) — rescan the code currently on screen |
| 403 on every check-in | The phone is not on `SCHOOL_SUBNET`; use the school Wi-Fi or `adb reverse` |
| Face never matches | Re-enroll in good, even lighting, facing the camera, one person in frame |

---

## Related documentation

| Path | Contents |
|---|---|
| `../README.md` | Project overview, API reference, configuration |
| `../AGENTS.md` | System contract (source of truth) |
| `../docs/PROJECT_CONTEXT.md` | Full project context |
| `../docs/B/interface_design/` | UI palette, mockups, design notes |
