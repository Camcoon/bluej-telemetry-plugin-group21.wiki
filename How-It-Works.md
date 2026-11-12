# How It Works

This page explains how our code is organised and how the pieces fit together.

## The big idea

BlueJ lets extensions "listen" for things that happen, like a compile starting or a class being renamed. Each time something happens, our plugin turns it into an **event** (a small record with a time, a type and some details) and stores it. At the same time, it keeps running totals, like how many compiles failed. When it is time to make a report, it takes a copy of everything and writes it out as JSON and PDF.

Here is the flow in simple form:

```
BlueJ  ->  our extension  ->  session (stores events and totals)  ->  report writers  ->  JSON + PDF
```

## The three packages

We split the code into three packages so each one has one job.

**bluej** is the part that talks to BlueJ. It has two classes. `TelemetryExtension` is the entry point that BlueJ loads. It signs up to listen for compile, class, package and run events, and it also checks the open editors every 30 seconds. `TelemetryRuntime` handles the background work: it runs a worker thread, saves the JSON every minute, and does a final export when BlueJ closes.

**core** is where the real logic lives, and it does not use any BlueJ code. This means we could test it without opening BlueJ. The main classes are:

- `TelemetryEvent` - one thing that happened (for example "compile failed at 12:03:10").
- `EventFactory` - a helper that builds events, and also sorts compiler error messages into categories like `SYNTAX` or `MISSING_SYMBOL`.
- `TelemetrySession` - the main class. It receives everything that happens, stores the events, and keeps track of projects, classes, compiles and editors.
- `AnalyticsObserver` - keeps the counters (compile attempts, successes, failures, errors, and run outcomes).
- `IdleTracker` - works out how much time was active and how much was idle.
- `SessionSnapshot` - a frozen copy of all the results, used for making reports.

**export** turns a snapshot into files. `JsonReportWriter` writes the JSON, `PdfReportWriter` draws the PDF, and `ExportService` decides where the files go, saves them safely, and makes a backup copy.

## Working out idle time

We count a gap of **150 seconds (2.5 minutes) or more** with no activity as idle time. We can only know someone was idle after they come back, so the idle time is worked out afterwards. For example, if a student does nothing for four minutes and then compiles, the whole four minutes is counted as idle. Active time is the total session time minus the idle time.

## Estimating how much was typed

BlueJ does not tell extensions about individual key presses, so we have to estimate. Every 30 seconds we look at each open editor and check how long its text is. If the length changed, we count that as an edit. Every 5 minutes we also count the words in the editor. If the word count went up since last time and the student was not idle, we add the increase to our "estimated new words" total. This is only a rough estimate, and the Limitations page explains why.

## Threads (running things in the background)

BlueJ's window must never freeze because of our plugin. So when BlueJ tells us something happened, our extension just grabs the details and puts a job in a queue. A single background worker thread takes jobs from the queue one at a time and updates the session. Because only one thread touches the session, we do not need locks to keep it safe. Saving files also happens on this worker thread, so BlueJ stays responsive.

## Design patterns we used

**Observer.** `TelemetrySession` is the thing being watched and `AnalyticsObserver` is the watcher. Every time the session records an event, it tells all its observers. The observer decides what to count. This means the session does not need to know anything about the statistics, and we could add a new observer later without changing the session.

**Builder.** A `SessionSnapshot` has a lot of fields, which would make for a very long and confusing constructor. Instead, we use a `Builder` where we set the fields step by step and then call `build()`. The builder also checks that the numbers make sense, for example that active time plus idle time equals total time.

**Strategy.** `ReportWriter` is an interface with one method, `write`. `JsonReportWriter` and `PdfReportWriter` both implement it. `ExportService` uses them through the interface, so adding another format later (like CSV) just means writing one new class.

**Factory.** `EventFactory` is the one place that creates events, so all events are built in the same way.

We also made `TelemetryEvent` an immutable Java `record`, so once an event is created nobody can change it by accident.

## Saving files safely

When we save a report, we first write it to a temporary file and then rename it over the real one. That way, if BlueJ crashes halfway through writing, the old report is still intact instead of being replaced by a half-written file.
