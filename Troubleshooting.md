# Troubleshooting — Expanded

Collect logs
- The project includes `ThrowableLogSupport` to help capture exceptions. If you report a bug, include:
  - Platform (OS, version)
  - Java version (`java -version`)
  - Steps to reproduce
  - The most recent logs / any stack traces shown in the launcher or console

Common problems & fixes
- "JAVA_HOME not found" / wrong Java version
  - Install JDK 21+ and set `JAVA_HOME` to the JDK path.
  - Verify: `java -version` and `echo $JAVA_HOME` (Unix) or `echo %JAVA_HOME%` (Windows)

- `./mvnw` fails on Unix
  - `chmod +x ./mvnw`

- Controller or Wiimote not detected
  - Check OS drivers and XInput availability
  - For Wiimotes: verify hid4java initialization, pairing, and permissions

- Packaging errors
  - Network or Maven Central issues — try again or use an alternative mirror

Reporting a bug
- Create an issue and include:
  - Version / commit (if built locally)
  - Platform & Java version
  - Brief reproduction steps
  - Attach logs (from console or ThrowableLogSupport)

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)