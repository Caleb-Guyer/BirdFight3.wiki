# Getting-Started — Build & Packaging

Requirements (exact)
- JDK 21 or newer (the project target in pom.xml is Java 21)
- JAVA_HOME must point to a JDK 21 installation
- No global Maven required — the repo includes the Maven wrapper `mvnw`

Clone
- git clone https://github.com/Caleb-Guyer/BirdFight3.git

Build & run commands
- Clean & compile:
  - Unix/macOS: `./mvnw clean compile`
  - Windows: `.\mvnw clean compile`
- Run the game:
  - Unix/macOS: `./mvnw javafx:run`
  - Windows: `.\mvnw javafx:run`
- Run unit tests:
  - `./mvnw test`

Packaging
- `./mvnw package`
- Output:
  - `target/BirdGame3-1.0-SNAPSHOT-dist.zip`
  - Expanded dir: `target/BirdGame3-1.0-SNAPSHOT-dist/`
- Windows packaged run example:
  - `.\target\BirdGame3-1.0-SNAPSHOT-dist\BirdGame3-1.0-SNAPSHOT\bin\birdfight3.cmd`

Common build troubleshooting
- Maven Enforcer: build fails on older JDKs — ensure JDK 21.
- `./mvnw` permission error on Unix: `chmod +x ./mvnw`
- Dependency download errors: check network or Maven mirror settings.

Heads-up for developers
- Main entrypoint: `Launcher.java` and `BirdGame3.java` in `src/main/java/com/example/birdgame3/`
- Useful utilities: `FrameRateLimiter`, `ThrowableLogSupport`, `DigitalHoldStabilizer`
- Input managers: `WiimoteInputManager`, `XboxInputManager`, preferences keys for bindings are written/read by `BirdGame3GlobalSettingsState`.

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)