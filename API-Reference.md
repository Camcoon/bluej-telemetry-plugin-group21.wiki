This page describes every class in the project: what it is for and what its main public methods do. The classes are grouped by package. Each class name links to its source file on GitHub.
 
## About the JavaDoc
 
The source code can also be turned into JavaDoc web pages. To generate them, run this in the project folder:
 
```
mvn javadoc:javadoc
```
 
Then open `target/site/apidocs/index.html` in a browser.
 
JavaDoc link for the generated pages: TODO (add the link here once the JavaDoc has been generated and published).
 
## Package `core`
 
This package has the logic. It does not use any BlueJ classes.
 
### [TelemetryEvent](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/TelemetryEvent.java)
 
A Java `record` that stores one thing that happened. Once created, it cannot be changed.
 
| Field | Meaning |
|---|---|
| `timestamp` | When it happened (UTC time) |
| `type` | The kind of event, for example `COMPILE_FAILED` |
| `project` | The folder path of the project it belongs to |
| `target` | What the event was about, such as a class name or file names |
| `details` | Extra information for that kind of event, stored as key and value pairs |
 
The constructor rejects a missing `timestamp` or `type`, and it makes its own unmodifiable copy of `details`.
 
### [EventFactory](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/EventFactory.java)
 
A helper class with only static methods (it cannot be instantiated).
 
| Method | What it does |
|---|---|
| `event(Instant when, String type, String project, String target, Object... pairs)` | Builds a `TelemetryEvent`. The `pairs` are given as key, value, key, value and so on. It throws `IllegalArgumentException` if there is an odd number of items or a key is not a String. |
| `errorCategory(String message)` | Looks at a compiler error message and returns one of `MISSING_SYMBOL`, `TYPE_MISMATCH`, `MISSING_RETURN`, `SYNTAX`, `MISSING_IMPORT` or `OTHER`. A null message gives `OTHER`. |
 
### [EventObserver](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/EventObserver.java)
 
An interface with one method, `onEvent(TelemetryEvent event)`. Any class that wants to be told about new events implements it. This is the Observer interface in our [[Design]] page.
 
### [AnalyticsObserver](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/AnalyticsObserver.java)
 
Implements `EventObserver`. It keeps the running counters for compiling and running code.
 
| Method | What it returns |
|---|---|
| `onEvent(TelemetryEvent event)` | Nothing. Updates the right counter for the event type. |
| `compileAttempts()`, `compileSucceeded()`, `compileFailed()` | Number of compiles started, succeeded and failed |
| `errors()`, `warnings()` | Number of first errors and first warnings recorded |
| `errorsByCategory()` | A read-only map of error category to count |
| `executionOutcomes()` | A read-only map of `NORMAL`, `EXCEPTION`, `TERMINATED`, `UNKNOWN` to count |
| `successRate()` | Percentage of finished compiles that succeeded, or 0.0 if none finished |
 
### [IdleTracker](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/IdleTracker.java)
 
Works out how much of the session was active and how much was idle. The constant `THRESHOLD_MS` is 150000 (150 seconds).
 
| Method | What it does |
|---|---|
| `IdleTracker(Instant start)` | Starts tracking from the session start time |
| `activity(Instant at)` | Tells the tracker something happened at this time. If the gap since the last activity is 150 seconds or more, the whole gap is added to idle time. Times earlier than the last activity are ignored. |
| `idleMillis(Instant at)` | Total idle milliseconds up to this time, including a gap that is still open |
| `durationMillis(Instant at)` | Milliseconds since the start |
| `activeMillis(Instant at)` | Duration minus idle time |
| `isNonIdle(Instant at)` | True if less than 150 seconds have passed since the last activity |
 
### [TelemetrySession](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/TelemetrySession.java)
 
The main class. It receives everything that happens, stores the events, and keeps track of projects, classes, compiles and editors. All times are passed in as `Instant` values, which makes the class easy to test.
 
| Method | What it does |
|---|---|
| `TelemetrySession(Instant startedAt)` | Creates a session with a random session ID. A second constructor lets you provide the ID. |
| `sessionId()`, `studentId()` | Return the session ID and the Student ID |
| `setStudentId(String value)` | Saves the Student ID. A null or blank value becomes null. |
| `addObserver(EventObserver observer)` | Registers another observer |
| `projectDirectories()` | The list of project folders seen so far |
| `openPackage(String projectDir, String packageName, List<String> baseline, Instant now)` | Records a package opening. The `baseline` classes are remembered as already existing, so they are not reported as new. A project opening event is recorded the first time. |
| `closePackage(String projectDir, String packageName, Instant now)` | Records a package closing. Returns `true` only when the last open package of the project closed. |
| `classChanged(String projectDir, String className, Integer declaredMethods, Instant now)` | Records a class as new (inferred) or modified. If a method count is given and it changed, a method-sample event is recorded too. |
| `classRenamed(...)`, `classRemoved(...)` | Record a class being renamed or removed |
| `compilationStarted(String projectDir, String files, Instant now)` | Records the start of a compile and resets the "first error" and "first warning" flags |
| `compilationProblem(String projectDir, String file, String message, int line, boolean warning, Instant now)` | Records an error or warning, but only the first of each kind in a compile attempt |
| `compilationFinished(String projectDir, String files, boolean success, Instant now)` | Records that the compile succeeded or failed |
| `execution(String projectDir, String className, String method, String outcome, Instant now)` | Records how a method run ended. An unknown outcome is stored as `UNKNOWN`. |
| `editorSample(String projectDir, String className, int length, Integer wordCount, Instant now)` | Called with the editor text length (and sometimes the word count). Records edits and estimates new words. |
| `record(TelemetryEvent event)` | Stores an event, updates the idle timer and tells all the observers. Ignored once the session is finished. |
| `finish(Instant now)` | Marks the session as ended. After this no more events are accepted. |
| `snapshot(Instant at)` | Returns a frozen `SessionSnapshot` of the results |
 
### [SessionSnapshot](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/core/SessionSnapshot.java)
 
An unchangeable copy of the session results, used by the report writers. It has public final fields (session ID, times, compile counts, error breakdown, run outcomes, estimated words, edit windows and the list of events). It can only be created with its Builder.
 
| Method | What it does |
|---|---|
| `SessionSnapshot.builder(String sessionId, Instant startedAtUtc)` | Starts a new Builder |
| `Builder.studentId(String)`, `times(...)`, `compilations(AnalyticsObserver)`, `editor(...)`, `events(List)` | Each sets one group of values and returns the builder so calls can be chained |
| `Builder.build()` | Checks the values and creates the snapshot. Throws `IllegalStateException` if there is no snapshot time, or if active time plus idle time does not equal the total duration. |
 
## Package `export`
 
This package turns a snapshot into files.
 
### [ReportWriter](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/export/ReportWriter.java)
 
An interface with one method, `write(SessionSnapshot snapshot, Path destination)`, which writes a report to the given file. This is the Strategy interface in our [[Design]] page.
 
### [JsonReportWriter](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/export/JsonReportWriter.java)
 
Implements `ReportWriter`. Writes the JSON report. It has its own small JSON encoder, so no library is needed.
 
| Method | What it does |
|---|---|
| `write(SessionSnapshot, Path)` | Writes the JSON text to the file |
| `toJson(SessionSnapshot)` | Returns the JSON text as a String (used in tests) |
 
### [PdfReportWriter](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/export/PdfReportWriter.java)
 
Implements `ReportWriter`. Draws the two page PDF directly using PDF drawing commands. Page 1 is the overview and page 2 has the timeline and error table.
 
| Method | What it does |
|---|---|
| `write(SessionSnapshot, Path)` | Draws both pages and writes the PDF file |
 
### [ExportService](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/export/ExportService.java)
 
Decides where the reports go and saves them safely.
 
| Method | What it does |
|---|---|
| `ExportService()` | Uses the default backup folder in the user's home folder |
| `ExportService(Path backupRoot)` | Uses a different backup folder (the tests use this) |
| `exportJsonAutosave(SessionSnapshot snapshot, Path projectDir)` | Writes only the JSON file into the project's `Telemetry-Report` folder. Returns the path of the JSON file. |
| `exportAll(SessionSnapshot snapshot, Path projectDir)` | Writes the JSON and the PDF into `Telemetry-Report`, then copies both into a dated backup folder. Returns the `Telemetry-Report` folder path. |
 
## Package `bluej`
 
This package connects the plugin to BlueJ. It cannot run without BlueJ.
 
### [TelemetryRuntime](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/bluej/TelemetryRuntime.java)
 
Owns the background worker thread, the autosave timer and the shutdown export.
 
| Method | What it does |
|---|---|
| `TelemetryRuntime()` | Creates the session, the export service, the worker thread and a timer that autosaves every 60 seconds |
| `enqueue(Consumer<TelemetrySession> callback)` | Adds a job to the queue. The worker thread runs it on the session. Errors in a job are printed and do not stop the worker. |
| `packageOpened(String project, String pkg, List<String> classes, Instant at)` | Queues a package-opened update |
| `packageClosing(String project, String pkg, Instant at)` | Queues a package-closing update, and does a full export if it was the last package of the project |
| `manualExport(String project, String studentId, Consumer<Path> onSuccess, Consumer<Exception> onFailure)` | Queues a full export and calls one of the two callbacks when it is done |
| `terminate()` | Stops accepting events, finishes the session, exports every project, and waits up to 20 seconds |
 
### [TelemetryExtension](https://github.com/Camcoon/bluej-telemetry-plugin-group21/blob/main/src/main/java/edu/uwi/comp3607/telemetry/bluej/TelemetryExtension.java)
 
The class BlueJ loads. It extends BlueJ's `Extension` class and implements four BlueJ listener interfaces (package, class, compile and invocation-finished).
 
| Method | What it does |
|---|---|
| `isCompatible()` | True if BlueJ's Extensions API major version is 3 or higher |
| `startup(BlueJ bluej)` | Creates the runtime, registers the listeners, adds the Tools menu item and starts the 30 second editor polling |
| `terminate()` | Stops the timer and tells the runtime to do its final export |
| `getName()`, `getVersion()`, `getDescription()`, `getURL()` | Information BlueJ shows in its extensions list |
 
The listener methods (for example `compileStarted`, `compileError`, `classStateChanged` and `invocationFinished`) copy the details they need into plain values, take the current time, and call `TelemetryRuntime.enqueue`. Compile events from BlueJ's automatic background compiles are ignored, and only user-triggered compiles are recorded.