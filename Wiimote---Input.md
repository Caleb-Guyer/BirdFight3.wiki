# Wiimote (Wii Remote) / Input

This page documents how Wiimotes are handled and how to troubleshoot them. Implementation files: `WiimoteInputManager`, `WiimoteController`, `WiimoteControlMapper`, `WiimoteMappedState`.

Overview
- Wiimotes are supported using hid4java (HID).
- The manager supports up to 4 assigned Wiimotes (one per player slot).
- Recognized vendor/product: Nintendo vendor 0x057E; product 0x0306 (old), 0x0330 (MotionPlus).

Modes & configuration
- OFF — disabled for that player
- SIDEWAYS — sideways remote mapping (classic)
- NUNCHUK — Wiimote + Nunchuk mapping (stick & buttons)
- Change modes via Settings → Input (the UI stores mode strings under `wiimote_mode_p{n}`)

Mapping & UX details
- Menu navigation maps to D-pad or calibrated nunchuk stick depending on mode.
- The mapper debounces samples, tracks a centered stick position, and treats brief sample losses conservatively to avoid accidental repeated inputs.
- The code will present status strings like “Waiting for Wiimote”, “Wiimote disconnected”, or “Unable to configure Wiimote”.

Troubleshooting
- Wiimote HID unavailable:
  - Check hid4java initialization errors in logs. The app will set available=false and show an explanatory status.
  - On Linux/macOS, ensure appropriate Bluetooth pairing and permission (may require sudo or udev rules on Linux).
- Wiimote disconnected:
  - Re-pair, re-open in Settings, and check the HID device list.
- MotionPlus features require a MotionPlus-compatible remote (product 0x0330).
- If menu navigation is not responsive, try recalibrating by toggling Wiimote mode in Settings to force a re-center.

Developer note
- `WiimoteControlMode` enum: OFF, SIDEWAYS, NUNCHUK (in code).
- The manager scans devices at a fixed interval (approx 1500 ms as implemented in HidServices setup).

Return to [Controls](https://github.com/Caleb-Guyer/BirdFight3/wiki/Controls) and [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)