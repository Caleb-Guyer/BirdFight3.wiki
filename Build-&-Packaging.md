# Getting-Started (expanded: Build & Packaging)

## Requirements (accurate)
- JDK 21 or newer (project targets Java 21 in `pom.xml`)
- JAVA_HOME must point to your JDK 21 installation
- The project ships a Maven wrapper (`mvnw`); you don’t need a global Maven install.

## Common commands
- Clean & compile:
  - Unix/macOS: `./mvnw clean compile`
  - Windows: `.\mvnw clean compile`
- Run the game:
  - Unix/macOS: `./mvnw javafx:run`
  - Windows: `.\mvnw javafx:run`
- Run tests:
  - `./mvnw test`

## Packaging (exact artifact names)
- Create distribution:
  - `./mvnw package`
- The packaging step produces:
  - `target/BirdGame3-1.0-SNAPSHOT-dist.zip`
  - Expanded directory `target/BirdGame3-1.0-SNAPSHOT-dist/`
- On Windows, run the packaged app with:
  - `.\target\BirdGame3-1.0-SNAPSHOT-dist\BirdGame3-1.0-SNAPSHOT\bin\birdfight3.cmd`

## Troubleshooting packaging / Java version
- If Maven Enforcer fails, the build requires JDK 21+. Confirm with:
  - `java -version`
  - `echo $JAVA_HOME` (Unix/macOS) or `echo %JAVA_HOME%` (Windows)

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)