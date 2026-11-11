## Page 1: Home

### COMP 3607 — Group 21 — BlueJ Telemetry Plugin v1.0.3

**Team:** 
**Member 1:** Cameron Ramesar - 816044668  
**Member 2:** Kris Partapsingh - 816045792  
**Member 3:** Jordan Riley - 816035989
  
**Repository:** https://github.com/Camcoon/bluej-telemetry-plugin-group21  
**Purpose:** Collect estimated editor activity, BlueJ lifecycle, compilation and execution telemetry, and export reports.

The extension records one telemetry session per BlueJ launch and produces `Telemetry-Report/telemetry-session.json` and `Telemetry-Report/telemetry-report.pdf` in each project. Exports are available manually, when the last package of a project closes, or when BlueJ shuts down. Background JSON autosaving occurs approximately every minute.

### Navigation

- Installation and usage
- Architecture and design patterns
- Data model and limitations
- Testing, results and demonstrations
- Team contributions and references

## Page 2: Installation and usage

Requirements: JDK 17, Maven, BlueJ 6.0.1.

1. Run the `mvn install:install-file` command in the repository README to register the actual BlueJ `bluej.jar`.
2. Run `mvn clean verify` and check for a successful build and JaCoCo gate; include console evidence.
3. Copy `target/bluej-telemetry-plugin.jar` into `MyBlueJProject/extensions2/` or `%USERPROFILE%/bluej/extensions2/`.
4. Restart BlueJ; check the installed extensions list and the Tools menu.
5. Create/edit/compile/run a Java class, then use **Tools → Export Telemetry Report (JSON + PDF)**.
6. Verify the report files, metadata, timestamps and event counts. Record the actual output path and screenshots.

## Page 3: Architecture and design patterns

**Data path:** BlueJ listeners and editor polling → background queue → `TelemetrySession` → observers/analytics → `SessionSnapshot.Builder` → JSON/PDF `ReportWriter` implementations → `ExportService` → project and backup files.

**Observer:** `TelemetrySession` notifies `EventObserver` implementations, including `AnalyticsObserver`, when a normalized event is accepted.

**Builder:** `SessionSnapshot.Builder` constructs an immutable snapshot for both output formats, validating that active and idle durations sum to total duration.

**Strategy:** `ReportWriter` defines one report-writing operation. `JsonReportWriter` and `PdfReportWriter` implement alternative output strategies. `ExportService` coordinates their use.

**SOLID discussion:** Interface abstraction separates report production from callers (DIP); JSON and PDF classes each own one output responsibility (SRP); further formats could implement `ReportWriter` without rewriting consumers (OCP). Check these claims in actual code during the team presentation rather than treating labels as evidence.

## Page 4: Telemetry schema and limitations

Describe `sessionId`, `studentId`, `startedAtUtc`, snapshot/end timestamps, session duration, active/idle times, compile counts, error categories, execution-outcome counts, five-minute edit windows and timestamped event objects. Use an **actual JSON example** from BlueJ after testing.

**Important limitations:** no direct project creation/deletion observation; class creation inferred; declared method totals sampled only for compiled classes; visible-editor length changes only; no exact keys, words or same-length modifications; after 150 seconds quiet, the whole interval is classified idle; no console text or exception stack traces; compile error codes are classified from messages, not supplied by BlueJ.

## Page 5: Testing, evaluation and evidence

Show the JUnit 5 test classes and explain their assertions. Add the actual `mvn clean verify` results, passed/failed totals, `target/site/jacoco/index.html` coverage, and note that JaCoCo's `bluej` package is excluded from the configured 75% line gate.

Add test scenarios and screenshots for: (1) correct program; (2) partially correct program with error then fix; (3) incorrect program with compilation error. In each case, show how the JSON and PDF correspond to performed actions. Include a real BlueJ screenshot, sample JSON snippet and PDF pages. Document any defects and resolutions truthfully.

## Page 6: References

Include contributions, screenshots and dated commit evidence. Link the [BlueJ Extensions documentation](https://www.bluej.org/extensions/writingextensions2.html) and the COMP 3607 course project handout. Where the team actually reused or adapted third-party code, disclose it accurately and retain applicable license notices.
