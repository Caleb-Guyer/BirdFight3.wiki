# LAN & Networking

The repo includes LAN client/host code and a simple session protocol for local multiplayer.

Key code pieces
- `LanClient`, `LanHostServer`, `LanProtocol`, `LanPayloadRouter` — handle discovery, session creation and packet routing.
- Last host preference key: `lan_last_host` (used by settings to preload last host)

How to host and join
- Open Multiplayer → Host LAN Game (host will broadcast presence).
- Other clients select Join LAN and pick the listed host.
- Ensure all players are on the same local network/subnet.

Firewall & troubleshooting
- Ensure UDP and TCP rules for the host application are allowed through the firewall.
- If discovery fails, use direct connect by IP — enter host IP in the Join screen (if available).
- If you see inconsistent state, check logs for connection timeouts and packet drops.

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)