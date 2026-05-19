# Wiimote (Wii Remote) / Input

This page documents the project's Wiimote support and how to troubleshoot it. The implementation is in src/main/java/com/example/birdgame3/*. Relevant files: `WiimoteInputManager`, `WiimoteController`, `WiimoteControlMapper`, `WiimoteMappedState`.

## Supported devices & libraries
- hid4java (HID access) is used to communicate with Wiimotes.
- Wiimote vendor ID: 0x057E (Nintendo)
- Product IDs handled: 0x0306 (old), 0x0330 (MotionPlus)
- Code supports up to 4 player Wiimote assignments.

## Modes
- OFF — Wiimote mode disabled for that player slot
- SIDEWAYS — Sideways Wiimote mapping (typical NES-style sideways remote)
- NUNCHUK — Wiimote + Nunchuk mapping

These modes are represented by the enum WiimoteControlMode (SIDEWAYS, NUNCHUK, OFF) and can be toggled in Settings → Input. Mode values are persisted per player under preferences `wiimote_mode_p1` ... `wiimote_mode_p4`.

## Status & diagnostics
- The Wiimote manager will report statuses like "Waiting for Wiimote", "Wiimote disconnected", or "Unable to configure Wiimote".
- If the Wiimote does not appear:
  - Ensure the device is paired and visible to the OS.
  - On some platforms, the game requires permission to access USB/HID devices.
  - Check the game's logs (ThrowableLogSupport / logging output) for "Wiimote HID unavailable" errors — this indicates hid4java/hid services failed to initialize.

## How the mapping works (menu navigation)
- In SIDEWAYS mode, menu directions map to Wiimote D-pad directions (up/down/left/right).
- In NUNCHUK mode, menu direction may use the nunchuk stick and centered stick calibration; the mapper tracks a stick center to let you press back to recenter.
- The Wiimote mapper includes debounce and hold detection; sometimes a brief press may be ignored if samples drop — try pressing more firmly or re-center the stick.

## Troubleshooting
- "Wiimote HID unavailable" — hid services failed. Reboot and re-pair, or try connecting via a different USB Bluetooth adapter.
- "Wiimote disconnected" — re-open the controller in the settings; unplug and re-pair the remote.
- MotionPlus-specific features require a MotionPlus-capable remote (product 0x0330).

Return to [Controls](https://github.com/Caleb-Guyer/BirdFight3/wiki/Controls) and [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)