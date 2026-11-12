# Data Model

## TelemetryEvent

Every observation is stored as an immutable `TelemetryEvent`:

| Field | Type | Meaning |
|---|---|---|
| `timestamp` | `Instant` (UTC) | When the event happened (captured in the BlueJ callback) |
| `type` | `String` | Event type, from the table below |
| `project` | `String` | Absolute path of the project directory |
| `target` | `String` | The thing acted on: class name, file names, package name or the project path |
| `details` | `Map<String,Object>` | Extra data specific to the event type (insertion-ordered, unmodifiable) |

## Event types

| Event type | Raised when | `details` keys |
|---|---|---|
| `PROJECT_OPENED` | First package of a project opens (or reopens after all packages closed) | `basis` = "packageOpened" |
| `PACKAGE_OPENED` | A package opens | none |
| `PACKAGE_CLOSING` | A package is closing | none |
| `PROJECT_CLOSED` | The last open package of a project closes | `basis` = "last package closing" |
| `CLASS_CREATED_INFERRED` | A class not seen at baseline appears | none |
| `CLASS_MODIFIED` | A known class changes state | none |
| `CLASS_RENAMED` | A class is renamed | `oldName` |
| `CLASS_REMOVED` | A class is removed | none |
| `METHODS_SAMPLED` | Declared method count of a compiled class is new or changed | `declaredMethodCount`, `delta` (null on first sample), `compiledOnly` |
| `COMPILE_STARTED` | A user-triggered compilation starts | `userTriggered` |
| `COMPILE_ERROR` | First error of a compile attempt | `class`, `message`, `line`, `errorCode`, `derivedErrorCode` |
| `COMPILE_WARNING` | First warning of a compile attempt | same keys as `COMPILE_ERROR` |
| `COMPILE_SUCCEEDED` | A compile attempt succeeds | none |
| `COMPILE_FAILED` | A compile attempt fails | none |
| `EXECUTION_FINISHED` | A method or constructor invocation completes | `method`, `outcome`, `consoleOutput` (always null), `stackTrace` (always null) |
| `EDITOR_LENGTH_CHANGED` | Polled text length of an editor differs from the previous sample | `previousLength`, `currentLength`, `fiveMinuteWindowIndex` |
| `EDITOR_WORD_SAMPLE` | A word count was sampled | `sampledWordCount`, `estimatedPositiveNetNewWords`, `acceptedAsNonIdle` |

`EDITOR_WORD_SAMPLE` and `METHODS_SAMPLED` are *passive measurements* and do not count as user activity for idle detection. All other events do.

## Derived error categories

BlueJ does not supply numeric error codes. `errorCode` is derived by checking the compiler message text, in this order:

| Category | Message contains |
|---|---|
| `MISSING_SYMBOL` | "cannot find symbol" or "cannot resolve symbol" |
| `TYPE_MISMATCH` | "incompatible types" or "cannot be converted" |
| `MISSING_RETURN` | "missing return" |
| `SYNTAX` | "expected", "illegal start" or "reached end of file" |
| `MISSING_IMPORT` | "does not exist" or "package " |
| `OTHER` | anything else, or no message |

## Execution outcomes

`NORMAL`, `EXCEPTION`, `TERMINATED`, `UNKNOWN`. Any unrecognised value is stored as `UNKNOWN`.

## Time calculations

- **Idle:** if the gap between two consecutive activities is at least **150 seconds**, the whole gap is counted as idle (retroactively). A gap still open at report time counts if it has reached 150 s.
- **Active time** = total duration - idle time. The snapshot builder rejects any snapshot where active + idle does not equal duration.
- **Edit window index** = whole minutes since session start divided by 5 (0 = first five minutes).
- **Estimated new words:** at each word sample, if the word count increased since the previous sample *and* the editor was non-idle, the increase is added to the total. Decreases are not subtracted.
- **Words per active minute** = estimated new words x 60000 / active milliseconds (0 if no active time).
- **Compile success rate** = succeeded / (succeeded + failed) x 100 (0 if none completed).

## JSON report structure

Written to `Telemetry-Report/telemetry-session.json`.

```json
{
  "sessionMetadata": {
    "schemaVersion": "1.0.3",
    "sessionId": "uuid",
    "studentId": null,
    "startedAtUtc": "2026-11-09T12:00:00Z",
    "snapshotAtUtc": "...",
    "endedAtUtc": null,
    "totalDurationMillis": 0,
    "activeCodingTimeMillisEstimated": 0,
    "idleTimeMillisEstimated": 0,
    "totalCompilationAttempts": 0
  },
  "compilationSummary": {
    "successful": 0,
    "failed": 0,
    "firstErrorsRecorded": 0,
    "firstWarningsRecorded": 0,
    "successRatePercent": 0.0,
    "errorCategoriesDerived": {}
  },
  "editorActivityEstimated": {
    "pollIntervalSeconds": 30,
    "wordSampleIntervalSeconds": 300,
    "idleThresholdSeconds": 150,
    "editFrequencyByFiveMinuteWindow": {},
    "estimatedPositiveNetNewWords": 0,
    "estimatedWordsPerActiveMinute": 0.0,
    "limitations": ["..."]
  },
  "executionOutcomeSummary": { "NORMAL": 0, "EXCEPTION": 0, "TERMINATED": 0, "UNKNOWN": 0 },
  "events": [
    {
      "timestampUtc": "...",
      "eventType": "COMPILE_ERROR",
      "projectPath": "...",
      "target": "MyClass.java",
      "details": { "class": "MyClass", "message": "...", "line": 7, "errorCode": "SYNTAX", "derivedErrorCode": true }
    }
  ]
}
```

`endedAtUtc` is `null` until the session finishes (extension shutdown).

## PDF report

`Telemetry-Report/telemetry-report.pdf` has two A4 pages:

- **Page 1, Overview:** session details, active versus idle bar, compilation statistics, error frequency chart, edit frequency chart, execution outcomes and word estimates.
- **Page 2, Detail:** timeline of project, package and class events (first 15 shown) and a table of first compilation errors (first 8 shown). Anything beyond these limits is in the JSON.
