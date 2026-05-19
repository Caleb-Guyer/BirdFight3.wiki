# Controls

This page reflects the actual control model in the codebase. Defaults may be remapped in Settings → Input in-game. The game supports multiple players (4 slots) and per-player bindings.

## Default device types
- Keyboard
- Gamepad (Xbox/XInput and other controllers)
- Wiimote (Wii Remote) — native support with two modes: SIDEWAYS and NUNCHUK.
- Multiple devices may be assigned to player slots independently.

## Typical keyboard defaults (per player can be remapped)
- Movement: Arrow keys or WASD
- Flap / Jump: Up or W (depends on binding)
- Attack: (varies by player; default mapping is configurable)
- Special: (configurable)
- Pause / Menu: Esc

> Note: exact per-player default key strings are stored in preferences under keys like `bind_p1_<action>`; the settings UI writes and reads those keys.

## Gamepad (Xbox-style) mapping
- Left stick / D-pad: Move
- A / Cross / primary face button: Flap / Jump
- B / Circle / secondary face button: Attack
- X / Square / tertiary face button: Special
- Triggers: Charge / hold actions where supported
- Start / Menu: Pause

The code uses an Xbox input manager (XInput) and attempts several xinput DLLs on Windows.

## Wiimote (Wii Remote) support
- The project includes Wiimote support via hid4java and custom mapping code (see Wiimote page).
- Wiimote supports two modes: SIDEWAYS (classic sideways remote mapping) and NUNCHUK (Wiimote + Nunchuk). You can set each of the up-to-4 player slots to one of these modes or OFF.
- Menu navigation: depending on mode, menuUp/menuDown/menuLeft/menuRight map to dpad or centered nunchuk stick (see input settings).

## Input behavior details (accurate)
- Directional hold / stabilization: the code includes a DigitalHoldStabilizer / directional stabilization; adjust deadzones in input settings if movement feels unstable.
- Per-player bindings: settings are saved under preference keys like `bind_p{n}_{action}` (the UI and settings code read/write these).
- Wiimote mode preference keys are `wiimote_mode_p1` … `wiimote_mode_p4` (the UI stores the mode names).

## Troubleshooting & tips
- If controllers aren’t recognized, check OS driver type (XInput vs DirectInput) and re-plug the device.
- For Wiimote pairing and detection, ensure hid4java drivers are available and game has permission to use HID devices on your OS.
- To reset bindings: open Settings → Input and reassign the action, or delete the `bind_p*` preference for the slot to clear.

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)