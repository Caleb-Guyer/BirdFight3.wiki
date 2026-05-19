# Controls

Accurate control information pulled from the codebase. You can remap keys in Settings → Input. The game supports up to 4 player slots, each with their own input bindings.

Supported input devices
- Keyboard
- Gamepad (Xbox/XInput and other controllers)
- Wiimote (Wii Remote) — two mapping modes supported
- Multiple input devices can be assigned to different player slots

Keyboard hints (defaults depend on your preferences saved in-game)
- Movement: Arrow keys or WASD
- Flap / Jump: Up arrow or W (binding may differ)
- Attack: configurable (default left-side keys like Z/X for player 1)
- Special: configurable (default right-side keys like X/C for player 1)
- Pause / Menu: Esc

Gamepad (Xbox-style) mapping
- Left stick / D-pad = Move
- A / Cross = Flap / Jump
- B / Circle = Attack
- X / Square = Special
- Left/Right Trigger = Charge / Hold actions (if supported)
- View/Start = Menu / Pause

Wiimote / special controllers
- Supports Wiimote via hid4java (see Wiimote-Input page).
- Wiimote modes: OFF, SIDEWAYS, NUNCHUK
- Each player has a preference key `wiimote_mode_p{n}` in settings (n = 1..4)
- Menu navigation and in-game actions depend on the selected mode.

Behavioral details (from code)
- Directional smoothing & hold detection: `DigitalHoldStabilizer` and `DirectionalSecretCode` utilities implement press/hold behavior and input patterns.
- Binding persistence: control bindings persist in Preferences under keys like `bind_p{n}_<action>`; resetting or deleting those prefs will clear custom bindings.
- XInput handling: the Xbox manager tries multiple xinput DLLs to find a working controller on Windows.

Tips
- Use Settings → Input to test and remap if buttons don’t match your controller.
- If a controller is detected but unresponsive, check OS-level drivers and XInput vs DirectInput compatibility (use Xbox mode where possible).
- For Wiimote pairing, ensure Bluetooth adapter supports HID and that OS/HID permissions are granted.

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)