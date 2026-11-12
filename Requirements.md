# Requirements

## Functional requirements

| ID | Requirement | Implemented in |
|---|---|---|
| FR1 | Keep one telemetry session per extension start (normally one BlueJ launch), even with several projects open. | `TelemetryRuntime`, `TelemetrySession` |
| FR2 | Infer project open and close from BlueJ package open/closing callbacks, including projects already open when the extension loads. | `TelemetryExtension`, `TelemetrySession.openPackage/closePackage` |
| FR3 | Record class modified, renamed and removed events. Infer class creation after baseline registration. Sample declared method counts from compiled classes. | `TelemetrySession.classChanged/classRenamed/classRemoved` |
| FR4 | Record each user-triggered compilation: start, success or failure, and the first error and first warning with message, file, line and derived category. | `TelemetrySession.compilation*`, `EventFactory.errorCategory` |
| FR5 | Record each completed invocation as NORMAL, EXCEPTION, TERMINATED or UNKNOWN with class and method name where available. | `TelemetrySession.execution` |
| FR6 | Poll visible Java editors every 30 s (text length) and sample word counts every 5 minutes. Estimate edit frequency per five-minute window, positive net new words and words per active minute. | `TelemetryExtension.pollVisibleJavaEditors`, `TelemetrySession.editorSample` |
| FR7 | Classify a quiet interval of 150 s or more as idle, retroactively. Active time = session duration - idle time. | `IdleTracker` |
| FR8 | Autosave the JSON report about every 60 seconds. | `TelemetryRuntime` constructor |
| FR9 | Export JSON plus a two-page PDF from the Tools menu, when a project's last package closes, and at extension shutdown. | `TelemetryExtension.manualExport`, `TelemetryRuntime`, `ExportService` |
| FR10 | Allow an optional Student ID at manual export. It is kept in memory for the rest of the BlueJ session. Before entry it is `null` in JSON and `NULL` in the PDF. | `TelemetryExtension.manualExport`, `TelemetrySession.setStudentId` |
| FR11 | Keep a timestamped backup of each full export outside the project folder. | `ExportService.exportAll` |

## Non-functional requirements

| ID | Requirement | How it is met |
|---|---|---|
| NFR1 | **Platform:** Java 17, Maven, BlueJ 6.0.1 (Extensions API major version 3 or higher). | `pom.xml`; `isCompatible()` checks the API version |
| NFR2 | **No runtime dependencies** beyond BlueJ and JavaFX, which BlueJ supplies. | JSON and PDF writers are hand-written; BlueJ and JavaFX use `provided` scope |
| NFR3 | **Must not slow or block the IDE.** | Callbacks only capture data and enqueue work; one background worker thread does all processing and file I/O; all threads are daemon threads |
| NFR4 | **Must not corrupt reports** if the IDE crashes during a write. | Reports are written to a temp file then moved into place (atomic move where supported) |
| NFR5 | **Data safety:** keep copies outside the project folder. | Backups in `<user-home>/.bluej-telemetry/backups/` |
| NFR6 | **Privacy:** do not store source code, console output or stack traces. | Events hold names, counts, timestamps, paths and compiler message text only; console output and stack trace fields are explicitly `null` |
| NFR7 | **Honesty:** estimates must be labelled as estimates. | JSON field names and PDF captions say "estimated"; JSON includes a `limitations` list |
| NFR8 | **Testability:** core logic must be testable without BlueJ. | `core` and `export` packages import no BlueJ classes |
| NFR9 | **Quality gate:** at least 75% line coverage on tested code. | JaCoCo check in `mvn verify` (excludes the `bluej` package; see [[Testing]]) |
