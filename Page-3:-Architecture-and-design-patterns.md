
**Data path:** BlueJ listeners and editor polling → background queue → `TelemetrySession` → observers/analytics → `SessionSnapshot.Builder` → JSON/PDF `ReportWriter` implementations → `ExportService` → project and backup files.

**Observer:** `TelemetrySession` notifies `EventObserver` implementations, including `AnalyticsObserver`, when a normalized event is accepted.

**Builder:** `SessionSnapshot.Builder` constructs an immutable snapshot for both output formats, validating that active and idle durations sum to total duration.

**Strategy:** `ReportWriter` defines one report-writing operation. `JsonReportWriter` and `PdfReportWriter` implement alternative output strategies. `ExportService` coordinates their use.

**SOLID discussion:** Interface abstraction separates report production from callers (DIP); JSON and PDF classes each own one output responsibility (SRP); further formats could implement `ReportWriter` without rewriting consumers (OCP). Check these claims in actual code during the team presentation rather than treating labels as evidence.
