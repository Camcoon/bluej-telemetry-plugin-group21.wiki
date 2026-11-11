Requirements: JDK 17, Maven, BlueJ 6.0.1.

1. Run the `mvn install:install-file` command in the repository README to register the actual BlueJ `bluej.jar`.
2. Run `mvn clean verify` and check for a successful build and JaCoCo gate; include console evidence.
3. Copy `target/bluej-telemetry-plugin.jar` into `MyBlueJProject/extensions2/` or `%USERPROFILE%/bluej/extensions2/`.
4. Restart BlueJ; check the installed extensions list and the Tools menu.
5. Create/edit/compile/run a Java class, then use **Tools → Export Telemetry Report (JSON + PDF)**.
6. Verify the report files, metadata, timestamps and event counts. Record the actual output path and screenshots.
