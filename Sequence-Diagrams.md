# Sequence Diagrams

## 1. A user-triggered compilation with an error

BlueJ fires one `compileError` callback per diagnostic, but only the **first error and first warning of each attempt** are recorded.

```mermaid
sequenceDiagram
    participant BJ as BlueJ
    participant EXT as TelemetryExtension
    participant RT as TelemetryRuntime
    participant SES as TelemetrySession
    participant AN as AnalyticsObserver

    BJ->>EXT: compileStarted(event)
    EXT->>EXT: ignore if not user generated
    EXT->>RT: enqueue(compilationStarted)
    RT->>SES: compilationStarted(project, files, time)
    SES->>AN: onEvent(COMPILE_STARTED)

    BJ->>EXT: compileError(event)
    EXT->>RT: enqueue(compilationProblem)
    RT->>SES: compilationProblem(project, file, message, line)
    Note over SES: first error of this attempt, so it is recorded
    SES->>SES: errorCategory(message)
    SES->>AN: onEvent(COMPILE_ERROR)

    BJ->>EXT: compileError(event) for a second error
    EXT->>RT: enqueue(compilationProblem)
    RT->>SES: compilationProblem(...)
    Note over SES: not the first error, so it is ignored

    BJ->>EXT: compileFailed(event)
    EXT->>RT: enqueue(compilationFinished)
    RT->>SES: compilationFinished(success = false)
    SES->>AN: onEvent(COMPILE_FAILED)
```

## 2. Editor polling, idle detection and word estimation

```mermaid
sequenceDiagram
    participant TM as Poll timer (30 s)
    participant FX as JavaFX thread
    participant EXT as TelemetryExtension
    participant RT as TelemetryRuntime
    participant SES as TelemetrySession
    participant IDL as IdleTracker

    TM->>FX: Platform.runLater(pollVisibleJavaEditors)
    FX->>EXT: pollVisibleJavaEditors()
    loop each open class with a visible editor
        EXT->>EXT: read text length
        opt 5 minutes since last word sample
            EXT->>EXT: read text and count words
        end
        EXT->>RT: enqueue(editorSample)
    end
    RT->>SES: editorSample(project, class, length, words, time)
    SES->>IDL: isNonIdle(time)
    alt length changed
        SES->>SES: count edit in five-minute window
        SES->>SES: record(EDITOR_LENGTH_CHANGED)
        SES->>IDL: activity(time)
    end
    opt word count supplied
        SES->>SES: add positive growth if non-idle
        SES->>SES: record(EDITOR_WORD_SAMPLE) with no idle reset
    end
```

## 3. Manual export from the Tools menu

```mermaid
sequenceDiagram
    actor User
    participant EXT as TelemetryExtension
    participant RT as TelemetryRuntime
    participant SES as TelemetrySession
    participant EXS as ExportService
    participant JW as JsonReportWriter
    participant PW as PdfReportWriter

    User->>EXT: Tools menu: Export Telemetry Report
    EXT->>User: Student ID dialog
    User->>EXT: enters ID (or leaves blank)
    EXT->>RT: manualExport(project, studentId, callbacks)
    RT->>SES: setStudentId(id)
    RT->>SES: snapshot(now)
    SES-->>RT: SessionSnapshot
    RT->>EXS: exportAll(snapshot, projectDir)
    EXS->>JW: write(snapshot, temp file)
    EXS->>EXS: atomic move to telemetry-session.json
    EXS->>PW: write(snapshot, temp file)
    EXS->>EXS: atomic move to telemetry-report.pdf
    EXS->>EXS: copy both files to backup folder
    EXS-->>RT: report folder path
    RT-->>EXT: onSuccess(path)
    EXT->>User: confirmation alert (on JavaFX thread)
```

## 4. Autosave and shutdown

```mermaid
sequenceDiagram
    participant TM as Autosave timer (60 s)
    participant RT as TelemetryRuntime
    participant W as Worker thread
    participant SES as TelemetrySession
    participant EXS as ExportService
    participant BJ as BlueJ

    loop every 60 seconds
        TM->>RT: enqueue(autosave)
        RT->>W: run autosave job
        W->>SES: snapshot(now)
        W->>EXS: exportJsonAutosave(snapshot, each project)
    end

    BJ->>RT: terminate()
    RT->>RT: stop accepting new events
    RT->>TM: shut down timer
    RT->>W: submit final job (queued behind pending events)
    W->>SES: finish(now)
    W->>SES: snapshot(now)
    W->>EXS: exportAll(snapshot, each project)
    RT->>RT: wait up to 20 seconds, then shut down worker
```
