# Getting-Started

## Requirements
- JDK 21 (or newer). Set JAVA_HOME to the JDK install directory.
- A shell that can run the included Maven wrapper (`mvnw`). On Unix/macOS mark `./mvnw` executable: `chmod +x ./mvnw` if needed.

## Build & run from source
1. Clone the repo:
   - `git clone https://github.com/Caleb-Guyer/BirdFight3.git`
2. Build:
   - Unix / macOS:
     - `./mvnw clean compile`
   - Windows (PowerShell / CMD):
     - `.\mvnw clean compile`
3. Run:
   - Unix / macOS:
     - `./mvnw javafx:run`
   - Windows:
     - `.\mvnw javafx:run`

## Run tests
- `./mvnw test`

## Package
- `./mvnw package`
- Packaged artifacts and distributions appear under `target/` when packaging profiles are used.

## Notes
- The project targets Java 21 and fails on older JDKs (Maven Enforcer). If you see `JAVA_HOME not found` or the app runs under a different Java version, set `JAVA_HOME` to a JDK 21+ installation and re-run.
- For controller support on your OS, ensure appropriate gamepad drivers are installed.

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)