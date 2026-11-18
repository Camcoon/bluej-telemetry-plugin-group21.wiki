# Design
 
This page explains how our code is organised, which design patterns we used and where, and how we followed (and did not fully follow) the SOLID principles.
 
Source code links on this page go to our GitHub repository. File links use this folder:
`https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/`
 
## 1. Overall structure
 
We split the code into three packages so that each one has one job.
 
- **bluej** talks to BlueJ. [`TelemetryExtension`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/bluej/TelemetryExtension.java) is the entry point BlueJ loads. It listens for BlueJ events and checks the editors every 30 seconds. [`TelemetryRuntime`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/bluej/TelemetryRuntime.java) runs the background thread and the timers.
- **core** holds the logic and does not use any BlueJ classes, so it can be tested without BlueJ. It has the events, the session, the counters, the idle timer and the snapshot.
- **export** turns a snapshot into files. It has the JSON writer, the PDF writer and the service that decides where files go.
Flow of data:
 
```
BlueJ -> TelemetryExtension -> TelemetryRuntime (queue + one worker thread)
      -> TelemetrySession (events + counters) -> SessionSnapshot -> ExportService -> JSON + PDF
```
 
### Overall class diagram
 
```mermaid
classDiagram
    class Extension {
        <<BlueJ API>>
    }
    class TelemetryExtension {
        +startup(BlueJ bluej)
        +terminate()
    }
    class TelemetryRuntime {
        +enqueue(Consumer callback)
        +manualExport(...)
        +terminate()
    }
    class TelemetrySession {
        +record(TelemetryEvent event)
        +addObserver(EventObserver o)
        +snapshot(Instant at) SessionSnapshot
    }
    class IdleTracker {
        +activity(Instant at)
        +idleMillis(Instant at) long
    }
    class EventObserver {
        <<interface>>
        +onEvent(TelemetryEvent e)
    }
    class AnalyticsObserver {
        +onEvent(TelemetryEvent e)
        +successRate() double
    }
    class TelemetryEvent {
        <<record>>
    }
    class EventFactory {
        +event(...) TelemetryEvent
        +errorCategory(String) String
    }
    class SessionSnapshot {
        +builder(...) Builder
    }
    class ExportService {
        +exportAll(SessionSnapshot, Path) Path
        +exportJsonAutosave(SessionSnapshot, Path) Path
    }
    class ReportWriter {
        <<interface>>
        +write(SessionSnapshot, Path)
    }
    class JsonReportWriter
    class PdfReportWriter
 
    Extension <|-- TelemetryExtension
    TelemetryExtension --> TelemetryRuntime : enqueues work
    TelemetryRuntime *-- TelemetrySession
    TelemetryRuntime *-- ExportService
    TelemetrySession *-- IdleTracker
    TelemetrySession *-- AnalyticsObserver
    TelemetrySession o-- EventObserver : notifies
    EventObserver <|.. AnalyticsObserver
    TelemetrySession o-- TelemetryEvent : stores
    TelemetrySession ..> EventFactory : uses
    TelemetrySession ..> SessionSnapshot : creates
    ExportService o-- ReportWriter
    ReportWriter <|.. JsonReportWriter
    ReportWriter <|.. PdfReportWriter
    ReportWriter ..> SessionSnapshot : reads
```
 
### How BlueJ's events reach the session (threads)
 
BlueJ's window must not freeze because of our plugin. When BlueJ tells `TelemetryExtension` that something happened, the extension copies the details it needs (plain text and numbers) and puts a job on a queue by calling `TelemetryRuntime.enqueue(...)`. One background worker thread takes jobs from the queue one at a time and updates the `TelemetrySession`. Because only that one thread changes the session, we do not need locks. The file saving also happens on that thread.
 
```java
public void enqueue(Consumer<TelemetrySession> callback) {
    if (terminated) return;
    try { worker.execute(() -> {
        try { callback.accept(session); }
        catch (Exception ex) { System.err.println("[telemetry] event failed: " + ex); }
    }); } catch (java.util.concurrent.RejectedExecutionException ignored) { }
}
```
 
(from `TelemetryRuntime.enqueue`)
 
## 2. Design patterns
 
We used three main design patterns: **Observer**, **Builder** and **Strategy**. We did not use Singleton.
 
### Pattern 1: Observer
 
**What it is:** one object (the subject) keeps a list of other objects (observers) and tells them whenever something happens. The subject does not need to know what the observers do with the information.
 
**Where we use it:**
 
| Role | Class |
|---|---|
| Subject | [`TelemetrySession`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/TelemetrySession.java), methods `addObserver` and `record` |
| Observer interface | [`EventObserver`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/EventObserver.java), method `onEvent` |
| Concrete observer | [`AnalyticsObserver`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/AnalyticsObserver.java), method `onEvent` |
 
```mermaid
classDiagram
    class TelemetrySession {
        -List observers
        +addObserver(EventObserver o)
        +record(TelemetryEvent e)
    }
    class EventObserver {
        <<interface>>
        +onEvent(TelemetryEvent e)
    }
    class AnalyticsObserver {
        -int compileAttempts
        -int compileSucceeded
        -int compileFailed
        +onEvent(TelemetryEvent e)
        +successRate() double
    }
    TelemetrySession o-- EventObserver : notifies
    EventObserver <|.. AnalyticsObserver
```
 
**Code:** the interface has a single method.
 
```java
@FunctionalInterface
public interface EventObserver {
    void onEvent(TelemetryEvent event);
}
```
 
The session stores every event, then tells every observer. `record` is the only place events are stored, so every kind of event reaches the observers.
 
```java
public void record(TelemetryEvent event) {
    if (endedAt != null) return;           // session is finished, ignore new events
    events.add(event);                     // 1. store the event
    switch (event.type()) {                // 2. update the idle timer
        case "EDITOR_WORD_SAMPLE", "METHODS_SAMPLED" -> { }
        default -> idle.activity(event.timestamp());
    }
    for (EventObserver observer : observers) observer.onEvent(event);   // 3. notify observers
}
```
 
(from `TelemetrySession.record`, which uses the `observers` list that `addObserver` and the constructor fill)
 
The `AnalyticsObserver` is added to the list in the session's constructor. It reads each event and updates its counters:
 
```java
@Override public void onEvent(TelemetryEvent event) {
    switch (event.type()) {
        case "COMPILE_STARTED" -> compileAttempts++;
        case "COMPILE_SUCCEEDED" -> compileSucceeded++;
        case "COMPILE_FAILED" -> compileFailed++;
        case "COMPILE_ERROR" -> {
            errors++;
            String code = String.valueOf(event.details().getOrDefault("errorCode", "OTHER"));
            errorsByCategory.merge(code, 1, Integer::sum);
        }
        ...
    }
}
```
 
(from `AnalyticsObserver.onEvent`)
 
**Benefits:**
 
- `TelemetrySession` only records what happened. It does not contain any code for compile statistics. All the counting is in `AnalyticsObserver`.
- We can add a new kind of statistic by writing a new observer and calling `addObserver`, without changing the session.
- Because `EventObserver` has only one method, our tests can pass a lambda as an observer (for example `session.addObserver(event -> observed.incrementAndGet())` in `TelemetryCoreTest`) to check that every event is delivered once.
### Pattern 2: Builder
 
**What it is:** a way to build a complex object step by step, and then finish with a `build()` call. It avoids a constructor with a huge list of parameters.
 
**Where we use it:** [`SessionSnapshot`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/SessionSnapshot.java) is the finished product. Its nested class `SessionSnapshot.Builder` collects the values. `TelemetrySession.snapshot(...)` is the code that uses the builder.
 
```mermaid
classDiagram
    class TelemetrySession {
        +snapshot(Instant at) SessionSnapshot
    }
    class SessionSnapshot {
        +sessionId String
        +durationMillis long
        +activeMillis long
        +idleMillis long
        +builder(String, Instant) Builder
    }
    class Builder {
        +studentId(String) Builder
        +times(...) Builder
        +compilations(AnalyticsObserver) Builder
        +editor(...) Builder
        +events(List) Builder
        +build() SessionSnapshot
    }
    TelemetrySession ..> Builder : uses
    Builder ..> SessionSnapshot : builds
```
 
**Code:** the static `builder` method starts the process. Each setter returns `this`, so the calls can be chained. The constructor of `SessionSnapshot` is private, so the builder is the only way to create one.
 
```java
public static Builder builder(String sessionId, Instant startedAtUtc) {
    return new Builder(sessionId, startedAtUtc);
}
...
public Builder studentId(String value) { studentId = value; return this; }
```
 
`build()` checks the values before creating the snapshot:
 
```java
public SessionSnapshot build() {
    if (snapshotAtUtc == null) throw new IllegalStateException("snapshot time required");
    if (activeMillis < 0 || idleMillis < 0 || activeMillis + idleMillis != durationMillis)
        throw new IllegalStateException("active + idle must equal duration");
    return new SessionSnapshot(this);
}
```
 
(from `SessionSnapshot.Builder.build`)
 
**Benefits:**
 
- A snapshot has about twenty fields, many of them the same type (`int`, `long`). A constructor with that many parameters is easy to get wrong by swapping two values. The builder names each group (`times`, `compilations`, `editor`, `events`).
- `build()` is one place to check that the data makes sense. If our idle time calculation ever produced numbers that do not add up, the export would fail with a clear error instead of writing a wrong report.
- The finished snapshot is a frozen copy. The report writers read the snapshot, not the live session, so the session can keep changing while a report is being written.
### Pattern 3: Strategy
 
**What it is:** a family of interchangeable ways of doing the same job, each in its own class behind one interface. The code that needs the job done uses the interface, not a specific class.
 
**Where we use it:**
 
| Role | Class |
|---|---|
| Strategy interface | [`ReportWriter`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/export/ReportWriter.java), method `write` |
| Concrete strategies | [`JsonReportWriter`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/export/JsonReportWriter.java) and [`PdfReportWriter`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/export/PdfReportWriter.java) |
| Context (the user of the strategy) | [`ExportService`](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/export/ExportService.java), method `atomicReport` |
 
```mermaid
classDiagram
    class ExportService {
        -ReportWriter json
        -ReportWriter pdf
        +exportAll(SessionSnapshot, Path) Path
        -atomicReport(ReportWriter, SessionSnapshot, Path)
    }
    class ReportWriter {
        <<interface>>
        +write(SessionSnapshot, Path)
    }
    class JsonReportWriter {
        +write(SessionSnapshot, Path)
        +toJson(SessionSnapshot) String
    }
    class PdfReportWriter {
        +write(SessionSnapshot, Path)
    }
    ExportService o-- ReportWriter
    ReportWriter <|.. JsonReportWriter
    ReportWriter <|.. PdfReportWriter
```
 
**Code:** the interface is one method.
 
```java
public interface ReportWriter {
    void write(SessionSnapshot snapshot, Path destination) throws IOException;
}
```
 
`ExportService` holds the two writers as `ReportWriter` and passes whichever one it wants to a helper method. The helper does not know or care whether it is writing JSON or a PDF:
 
```java
private final ReportWriter json = new JsonReportWriter();
private final ReportWriter pdf = new PdfReportWriter();
...
atomicReport(json, snapshot, jsonFile);
atomicReport(pdf, snapshot, pdfFile);
...
private static void atomicReport(ReportWriter writer, SessionSnapshot snapshot, Path path) throws IOException {
    Path tmp = Files.createTempFile(path.getParent(), "telemetry-", ".part");
    try {
        writer.write(snapshot, tmp);      // the chosen strategy does the writing
        Files.move(tmp, path, ...);       // then the file is moved into place
    } finally { Files.deleteIfExists(tmp); }
}
```
 
(from `ExportService.exportAll` and `ExportService.atomicReport`; the `Files.move` call is shortened here)
 
**Benefits:**
 
- The "write to a temporary file, then move it" safety logic is written once in `atomicReport` and works for every format.
- To add a new format, such as CSV, we write one new class that implements `ReportWriter` and add one call in `ExportService`. Nothing in the `core` package changes.
- We can test a writer on its own. For example, `JsonReportWriter.toJson` returns a `String`, which our tests check directly.
One honest note: `ExportService` chooses its two writers itself (it creates them with `new`), so it does not pick a strategy while the program runs. It still follows the pattern, because the code that does the saving only depends on the interface.
 
### Other techniques we used (not counted as our three patterns)
 
- **Static factory method:** `EventFactory.event(...)` builds events from key and value pairs and checks them, so every event is created the same way. `EventFactory.errorCategory(...)` sorts a compiler message into a category such as `SYNTAX` or `MISSING_SYMBOL`.
- **Immutable value object:** `TelemetryEvent` is a Java `record`. Its constructor copies the `details` map and makes it unmodifiable, so an event cannot be changed after it is created.
## 3. SOLID principles
 
We tried to follow the SOLID principles. Below is where we think we did, and where we did not fully.
 
**S - Single Responsibility.** Followed well in many classes: `IdleTracker` only works out idle and active time. `EventFactory` only builds events and sorts errors. `AnalyticsObserver` only counts. `JsonReportWriter` and `PdfReportWriter` each write one format. `ExportService` only decides where files go and how they are saved safely. *Not followed well:* `TelemetrySession` does too much. It tracks projects, classes, compiles, editors and executions, and it also builds the snapshot. If we had more time we would split it into smaller classes (for example one for compile tracking and one for editor tracking).
 
**O - Open/Closed.** Mostly followed. We can add a new statistic by adding an `EventObserver`, and a new file format by adding a `ReportWriter`, without editing the existing writer and observer classes. It is not perfect: a new format still needs one extra call inside `ExportService`, and `AnalyticsObserver` uses a `switch` on event type text that we must edit when we want to count a new event type.
 
**L - Liskov Substitution.** Followed. Any `ReportWriter` can be used wherever a `ReportWriter` is expected, and any `EventObserver` can be given to `addObserver` (the tests use both `AnalyticsObserver` and a lambda). All implementations keep the same behaviour as their interface says.
 
**I - Interface Segregation.** Followed. Our interfaces are tiny: `EventObserver` has one method and `ReportWriter` has one method. No class is forced to implement a method it does not need. (`TelemetryExtension` implements four BlueJ listener interfaces, but those come from BlueJ's API, not from us.)
 
**D - Dependency Inversion.** Partly followed. `ExportService` uses the `ReportWriter` interface and `TelemetrySession` uses the `EventObserver` interface, so the high-level code depends on abstractions. *Not fully:* `ExportService` creates `new JsonReportWriter()` and `new PdfReportWriter()` itself, and `TelemetryRuntime` creates its own `TelemetrySession` and `ExportService`. A better design would pass these in through the constructor so they could be swapped easily. (`ExportService` already allows the backup folder to be passed in, which our tests use.)
 
## 4. Other design decisions
 
- **BlueJ code is kept thin.** All the logic is in `core`, which has no BlueJ imports. This is why we can unit test it.
- **Timestamps are taken in the BlueJ callback,** not later on the worker thread, so each event has the time it really happened.
- **Idle time is worked out afterwards.** We cannot know someone is idle until they come back, so a gap of 150 seconds or more is counted fully as idle once the next activity arrives (or when the report is made).
- **No extra libraries.** The JSON and PDF are written by our own code, so the plugin jar stays small and does not clash with anything inside BlueJ.
- **Safe saving.** Reports are written to a temporary file and then moved over the real file, so a crash in the middle of a save cannot leave a half-written report.
