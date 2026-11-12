# Testing

## Approach

The logic that can run without BlueJ (`core` and `export`) is covered by automated JUnit 5 tests. The BlueJ integration layer (`TelemetryExtension`, `TelemetryRuntime`) needs a running IDE and is verified by manual scenarios in BlueJ. Tests are deterministic because every session method takes the time as a parameter, so tests supply fixed `Instant` values instead of the system clock.

**Test source:** `src/test/java/edu/uwi/comp3607/telemetry/TelemetryCoreTest.java`

## Running the tests

```powershell
mvn clean verify
```

- Surefire runs the JUnit 5 tests.
- JaCoCo writes an HTML coverage report to `target/site/jacoco/index.html`.
- The JaCoCo `check` step fails the build if line coverage is below 75%.

## Automated test suite

| Test | What it verifies |
|---|---|
| `retroactiveIdleIsEntireGapAndBalances` | A gap under 150 s is active. A gap of 150 s or more is counted entirely as idle. Active + idle equals duration. Out-of-order timestamps are ignored. |
| `baselineClassAndMethodTimelineAreNotFabricated` | Opening two packages of one project gives a single `PROJECT_OPENED`. Classes present at baseline are not reported as created. Method-count samples are recorded with changes. Closing the last package returns true; duplicate closes return false. |
| `observerFirstCompilerDiagnosticsAndExecutionOutcomes` | Only the first error and first warning of an attempt are recorded. Attempt, success, failure and error counts and the 50% success rate are correct. Error categories and execution outcomes are counted. An unrecognised outcome becomes `UNKNOWN`. An observer registered by lambda receives every event once. |
| `editorLengthChangesAreOnlyApproximateAndWordSamplesStayNonIdle` | Length changes are counted per five-minute window. Positive word growth counts while the user is active and is discarded when the editor was idle. Same-length edits are not detected. |
| `factoryEscapingAndDerivedCategories` | All error categories, including null input. Invalid event arguments are rejected. Event details are immutable. JSON output escapes quotes and shows `null` student ID and zero compile attempts. |
| `exportersPlaceOutputsUnderProjectAndBackupsOutside` | Using a temporary directory: autosave writes JSON under `Telemetry-Report`; full export writes a PDF starting with `%PDF-1.4`; the JSON contains the student ID and outcome counts; the backup folder contains exactly the two exported files; the end time is frozen after `finish()`. |

## Coverage

The JaCoCo gate requires **75% line coverage**, measured over the `core` and `export` packages. The `bluej` package is **excluded** from the gate because it cannot be executed without BlueJ and JavaFX. The gate is therefore *not* a measure of coverage for the whole plugin. The unfiltered HTML report in `target/site/jacoco/index.html` shows every package.

**Recorded result (fill in after running `mvn clean verify` on the team machine):**

| Item | Result |
|---|---|
| Date run | |
| Tests passed / total | |
| Line coverage (gate scope) | |
| Line coverage (all packages, from HTML report) | |

## Manual verification in BlueJ

These scenarios exercise the integration layer and produce reports for three kinds of interaction.

### Scenario 1: fully correct

1. Open a new BlueJ project and create a class with a simple method.
2. Compile once. It succeeds.
3. Create an object and call the method. It completes normally.
4. Export from the Tools menu.

**Expected report:** 1 compile attempt, 1 successful, 0 failed, 0 errors, 100% success rate, no error categories, `NORMAL` outcome count of 1.

### Scenario 2: partially correct

1. Introduce a syntax mistake (for example, remove a semicolon) and compile. It fails.
2. Fix it and compile again. It succeeds.
3. Call a method that throws an exception (for example, divide by zero or an invalid array index).
4. Export.

**Expected report:** 2 compile attempts, 1 successful, 1 failed, 1 first error recorded (category `SYNTAX`), 50% success rate, `EXCEPTION` outcome count of 1.

### Scenario 3: completely incorrect

1. Write code that cannot compile (for example, use an undeclared variable, assign a `String` to an `int`).
2. Compile three times, changing the error type between attempts. Every attempt fails.
3. Try to run a method (BlueJ will not allow invocation of an uncompiled class).
4. Export.

**Expected report:** 3 compile attempts, 0 successful, 3 failed, 3 first errors recorded (for example `MISSING_SYMBOL` and `TYPE_MISMATCH`), 0% success rate, no execution outcomes.

Check each exported JSON and PDF against the expected values and record the actual results here:

| Scenario | Matches expected? | Notes |
|---|---|---|
| 1. Fully correct | | |
| 2. Partially correct | | |
| 3. Completely incorrect | | |

## Known gaps in testing

- `TelemetryExtension` and `TelemetryRuntime` have no automated tests. Behaviour inside the IDE (listener registration, polling, dialogs, shutdown export) is verified manually.
- PDF tests check the header and file size, not visual layout. Open the PDF in a viewer to confirm layout.
- No continuous integration run has been verified for the main branch.
