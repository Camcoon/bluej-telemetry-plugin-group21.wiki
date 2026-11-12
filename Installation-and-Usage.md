# Installation and Usage

## Prerequisites

- JDK 17
- Apache Maven
- BlueJ 6.0.1, with its `bluej.jar` available locally

## Build (Windows PowerShell)

1. Install the BlueJ jar into your local Maven repository. It is not on Maven Central. Adjust the path to your BlueJ installation:

   ```powershell
   mvn install:install-file -Dfile="C:\Program Files\BlueJ\lib\bluej.jar" "-DgroupId=org.bluej" "-DartifactId=bluej" "-Dversion=6.0.1" "-Dpackaging=jar"
   ```

2. Build and test:

   ```powershell
   mvn clean verify
   ```

   A successful build produces `target/bluej-telemetry-plugin.jar`. `verify` also runs the unit tests and the JaCoCo coverage check.

## Install into BlueJ

Copy `bluej-telemetry-plugin.jar` into one of these `extensions2` folders, then restart BlueJ:

| Location | Scope |
|---|---|
| `MyBlueJProject\extensions2\` | That project only |
| `%USERPROFILE%\bluej\extensions2\` | The current user |
| `lib\extensions2` inside the BlueJ installation | All users of that installation |

BlueJ's own documentation: https://www.bluej.org/extensions/writingextensions2.html

## Use

1. Open a project in BlueJ and work as normal. Collection starts automatically when BlueJ loads the extension.
2. To export on demand, choose **Tools > Export Telemetry Report (JSON + PDF)**.
3. Enter a **Student ID** when prompted, or leave it blank. The ID is remembered for the rest of the BlueJ session. Before one is entered it appears as `null` in the JSON and `NULL` in the PDF.
4. A confirmation dialog shows the folder that was written.

Exports also happen automatically:

| Trigger | Output |
|---|---|
| About every 60 seconds | JSON only (autosave) |
| Last package of a project closes | JSON + PDF + backup |
| BlueJ shuts down / extension terminates | JSON + PDF + backup |

## Output files

```
MyBlueJProject/
├── package.bluej
├── MyClass.java
└── Telemetry-Report/
    ├── telemetry-session.json
    └── telemetry-report.pdf
```

Every full export also writes a timestamped backup **outside** the project:

```
<user-home>/.bluej-telemetry/backups/<sessionId>/<projectName>/<timestamp>/
```

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Menu item missing | The jar is not in an `extensions2` folder, or BlueJ was not restarted |
| `bluej.jar` not found during build | The `install:install-file` step was skipped or the path was wrong |
| Build fails at `verify` | A test failed or line coverage on the tested packages is under 75%; see `target/site/jacoco/index.html` |
| Warnings on the BlueJ console starting with `[telemetry]` | A non-fatal problem (for example an export failure); the extension logs and continues |
