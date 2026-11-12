# Design Patterns

| Pattern | Where | Why it is used |
|---|---|---|
| Observer | `EventObserver`, `AnalyticsObserver`, `TelemetrySession` | Analytics are updated as events are recorded, without the session knowing what analytics exist |
| Builder | `SessionSnapshot.Builder` | Constructs an immutable report input with many fields and validates it on `build()` |
| Strategy | `ReportWriter`, `JsonReportWriter`, `PdfReportWriter` | Output formats are interchangeable; `ExportService` depends only on the interface |
| Factory (static factory) | `EventFactory` | Creates normalised events from key/value pairs and derives error categories |
| Immutable value object | `TelemetryEvent` (Java record), `SessionSnapshot` | Safe to share between threads; cannot change after creation |
| Work queue (producer/consumer) | `TelemetryRuntime.enqueue` | Many producer threads submit tasks; one consumer thread executes them in order |

## Observer

**Participants**

- Subject: `TelemetrySession` keeps a `List<EventObserver>` and calls `onEvent(event)` on each one inside `record(event)`.
- Observer interface: `EventObserver` has one method, `onEvent(TelemetryEvent)`. It is a `@FunctionalInterface`, so lambdas can be used as observers (the tests do this).
- Concrete observer: `AnalyticsObserver` counts compile attempts, successes, failures, errors, warnings, errors by category and execution outcomes. It is registered in the session constructor.

**Why:** the session records *what happened*; the observer decides *what to count*. A new statistic can be added as a new observer without changing the session.

## Builder

`SessionSnapshot` has around twenty fields. A constructor with that many parameters would be error-prone, since many are the same type (`int`, `long`). The nested `Builder` groups them by concern:

```java
SessionSnapshot.builder(sessionId, startedAt)
    .studentId(studentId)
    .times(effective, endedAt, duration, active, idle)
    .compilations(analytics)
    .editor(positiveWordDelta, cadence, editWindows)
    .events(events)
    .build();
```

`build()` validates the result: a snapshot time must exist, and `active + idle` must equal `duration`. The private constructor makes defensive, unmodifiable copies of all maps and lists.

## Strategy

`ReportWriter` declares `write(SessionSnapshot, Path)`. `JsonReportWriter` and `PdfReportWriter` each implement it. `ExportService` calls them through the interface, so a new format (CSV, Markdown) needs only a new class and one extra call in `ExportService`.

## Factory

`EventFactory.event(when, type, project, target, Object... pairs)` accepts alternating keys and values, validates them (even count, String keys) and returns an immutable `TelemetryEvent`. `EventFactory.errorCategory(message)` maps compiler message text to one of: `MISSING_SYMBOL`, `TYPE_MISMATCH`, `MISSING_RETURN`, `SYNTAX`, `MISSING_IMPORT`, `OTHER`.

## Immutability

`TelemetryEvent` is a Java `record` whose compact constructor validates required fields and copies `details` into an unmodifiable `LinkedHashMap`. `SessionSnapshot` fields are `final` and its collections are unmodifiable.
