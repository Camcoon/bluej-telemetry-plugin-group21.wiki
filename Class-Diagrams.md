# Class Diagrams

## Core package

```mermaid
classDiagram
    class EventObserver {
        <<interface>>
        +onEvent(TelemetryEvent event)
    }
    class AnalyticsObserver {
        -int compileAttempts
        -int compileSucceeded
        -int compileFailed
        -int errors
        -int warnings
        +onEvent(TelemetryEvent event)
        +successRate() double
    }
    class TelemetryEvent {
        <<record>>
        +Instant timestamp
        +String type
        +String project
        +String target
        +Map details
    }
    class EventFactory {
        <<utility>>
        +event(Instant, String, String, String, Object pairs) TelemetryEvent
        +errorCategory(String message) String
    }
    class IdleTracker {
        +long THRESHOLD_MS
        +activity(Instant at)
        +idleMillis(Instant at) long
        +activeMillis(Instant at) long
        +durationMillis(Instant at) long
        +isNonIdle(Instant at) boolean
    }
    class TelemetrySession {
        -String sessionId
        -Instant startedAt
        -Instant endedAt
        -String studentId
        +openPackage()
        +closePackage() boolean
        +classChanged()
        +classRenamed()
        +classRemoved()
        +compilationStarted()
        +compilationProblem()
        +compilationFinished()
        +execution()
        +editorSample()
        +record(TelemetryEvent event)
        +addObserver(EventObserver o)
        +finish(Instant now)
        +snapshot(Instant at) SessionSnapshot
    }
    class SessionSnapshot {
        +String sessionId
        +long durationMillis
        +long activeMillis
        +long idleMillis
        +int compileAttempts
        +List events
        +builder(String, Instant) Builder
    }
    class Builder {
        +studentId(String) Builder
        +times() Builder
        +compilations(AnalyticsObserver) Builder
        +editor() Builder
        +events(List) Builder
        +build() SessionSnapshot
    }

    EventObserver <|.. AnalyticsObserver
    TelemetrySession o-- EventObserver : notifies
    TelemetrySession *-- AnalyticsObserver
    TelemetrySession *-- IdleTracker
    TelemetrySession o-- TelemetryEvent : stores
    TelemetrySession ..> EventFactory : uses
    EventFactory ..> TelemetryEvent : creates
    TelemetrySession ..> SessionSnapshot : snapshot()
    Builder ..> SessionSnapshot : builds
    Builder ..> AnalyticsObserver : reads counters
```

`TelemetrySession` also contains three private nested classes for internal state: `ProjectInfo` (open packages, known classes, method counts), `EditorInfo` (last text length and word count) and `Compilation` (flags for first error and first warning of the current attempt).

## Integration and export packages

```mermaid
classDiagram
    class Extension {
        <<BlueJ API>>
    }
    class PackageListener {
        <<BlueJ API>>
    }
    class ClassListener {
        <<BlueJ API>>
    }
    class CompileListener {
        <<BlueJ API>>
    }
    class InvocationFinishedListener {
        <<BlueJ API>>
    }
    class TelemetryExtension {
        +startup(BlueJ bluej)
        +terminate()
        -pollVisibleJavaEditors()
        -manualExport(BPackage pkg)
    }
    class TelemetryRuntime {
        +enqueue(Consumer callback)
        +packageOpened()
        +packageClosing()
        +manualExport()
        +terminate()
    }
    class ExportService {
        +exportJsonAutosave(SessionSnapshot, Path) Path
        +exportAll(SessionSnapshot, Path) Path
        -atomicReport(ReportWriter, SessionSnapshot, Path)
    }
    class ReportWriter {
        <<interface>>
        +write(SessionSnapshot, Path)
    }
    class JsonReportWriter {
        +toJson(SessionSnapshot) String
    }
    class PdfReportWriter

    Extension <|-- TelemetryExtension
    PackageListener <|.. TelemetryExtension
    ClassListener <|.. TelemetryExtension
    CompileListener <|.. TelemetryExtension
    InvocationFinishedListener <|.. TelemetryExtension
    TelemetryExtension --> TelemetryRuntime : enqueues work
    TelemetryRuntime *-- TelemetrySession
    TelemetryRuntime *-- ExportService
    ExportService o-- ReportWriter
    ReportWriter <|.. JsonReportWriter
    ReportWriter <|.. PdfReportWriter
    ReportWriter ..> SessionSnapshot : reads
```
