# BirdFight3

Welcome to the BirdFight3 wiki — the living documentation for the BirdFight3 game.

## What is BirdFight3?
BirdFight3 is a fast-paced, physics-driven arena game where players control birds with unique abilities and compete in aerial combat. This wiki contains player-facing guides, developer documentation, design notes, and the project roadmap.

## Quick Start (Players)
1. Download or build the latest release from the Releases page on the repository.
2. Controls (default):
   - Move / Thrust: WASD or Arrow keys
   - Flap / Boost: Space
   - Primary Attack: Left Click / Z
   - Secondary Attack: Right Click / X
   - Pause / Menu: Esc
3. Recommended settings: enable VSync off for input responsiveness; set resolution to native display size.

## Game Overview
- Genre: 2D/2.5D aerial combat
- Players: Local and online multiplayer support (see Multiplayer page)
- Art style: Stylized pixel/low-poly birds and arenas
- Platforms: Windows (initial), Linux/macOS (planned)

## Features
- Multiple bird classes with distinct playstyles
- Physics-based flight and collision handling
- Power-ups and environmental hazards
- Local play + online matchmaking (alpha)

## Development
This section is for contributors and maintainers.

### Building the Game
- Requirements:
  - Unity 2020.3 LTS (or the version noted in ProjectSettings)
  - Git
  - Optional: Visual Studio / Rider for code editing

- Build steps (example):
  1. Clone the repository: `git clone https://github.com/Caleb-Guyer/BirdFight3.git`
  2. Open the project in Unity.
  3. Let Unity import assets and complete the first-time setup.
  4. In Unity: File → Build Settings → Select target platform → Build.

### Project Structure (high level)
- Assets/: Unity project assets and scenes
- ProjectSettings/: Unity configuration files
- Docs/: design docs and external references
- Tools/: build and helper scripts

### Contributing
- Please read CONTRIBUTING.md in the repo root before submitting pull requests.
- Coding style: follow existing conventions. Keep changes small and well-documented.
- Branches: use feature/bugfix branches and open a Pull Request when ready.

## Design & Art
- Art assets live under `Assets/Art/`.
- Naming convention: `bird_<type>_<variation>.png` or model files under `Assets/Art/Models/`.
- Animations: use Unity Animator with parameter-driven blend trees where appropriate.

## Roadmap
- v0.2: Improved matchmaking, 3 new bird classes, optimized physics
- v0.3: Dedicated server support, ranked mode, more arenas

## FAQ
Q: Where can I report bugs?
A: Open an issue in the repository's Issues tab and label it with `bug`.

Q: Can I contribute art or music?
A: Yes — please follow the asset submission guidelines in CONTRIBUTING.md.

## Contact
- Owner / Lead: Caleb-Guyer
- For quick questions, open an Issue or use Discussions in the repo.

---
If you'd like, I can add more pages (Controls, Multiplayer, Design Notes, Changelog) or create a table of contents and navigation links. Tell me which page to add next.