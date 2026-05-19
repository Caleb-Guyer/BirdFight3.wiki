# Troubleshooting

Common issues and fixes

## "JAVA_HOME not found" or wrong Java version
- Install JDK 21+ and set `JAVA_HOME` to the JDK root.
- Verify with:
  - `java -version`
  - `echo $JAVA_HOME` (Unix/macOS) or `echo %JAVA_HOME%` (Windows)

## mvnw fails to run (Unix)
- Make it executable:
  - `chmod +x ./mvnw`

## Controller not detected
- Check OS driver (XInput vs DirectInput). Try re-plugging the controller or test with a controller diagnostic app.

## WiFi remote not connecting
- Ensure the remote and host are on the same network and firewall allows communication. Configure mappings in Settings → Input.

## Packaging errors / dependencies failing to download
- Ensure network access and that the Maven wrapper can reach Maven Central (or your configured mirror). Retry if intermittent.

If you hit an error not listed here, please open an issue with steps to reproduce, platform, Java version, and any logs you can gather.

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)