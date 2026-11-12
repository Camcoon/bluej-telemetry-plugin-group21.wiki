# Limitations and Assumptions

## What is measured and what is estimated

| Measured (observed events) | Estimated (inferred) |
|---|---|
| Compile start, success and failure | Active and idle time |
| First error and first warning per compile attempt | Edit frequency per five-minute window |
| Invocation outcomes (normal, exception, terminated, unknown) | Estimated new words and words per active minute |
| Class renamed and removed | Project open and close (from package events) |
| Compiled method counts (when a class is compiled) | Class creation (inferred after baseline) |

## Known limitations

- **Project creation and deletion are not reliably detected.** BlueJ's API has no such events. Projects are inferred from package open and close callbacks.
- **Same-length edits are invisible.** Editor activity is detected by comparing text length between 30-second polls. Replacing text with text of the same length, or an edit and undo between two polls, is not seen.
- **Word counts are net, not exact.** Words are sampled every 5 minutes, and only positive growth during non-idle time is counted. Deleted words are not subtracted, so retyping deleted text counts again. Pasted text counts as new words.
- **No keystroke-level data,** raw console output or stack traces. The related fields are always `null`.
- **Error codes are derived.** BlueJ gives no numeric codes. Categories come from keyword matching on compiler messages, and anything unmatched is `OTHER`.
- **Only the first error and first warning of each compile attempt are recorded,** not every diagnostic.
- **Method counts come from compiled classes only,** not from parsing source, so they lag behind unsaved or uncompiled edits.
- **Idle time is retroactive.** A quiet interval is only classified as idle after 150 seconds have passed.
- **Only visible editors are sampled.** Classes whose editor is closed or hidden are not polled.
- **One session per BlueJ launch.** If several projects are open, they share one session. Each project's report folder contains the whole session, and project paths on events distinguish them.
- **Events may be attributed to the most recent project** when BlueJ gives no way to tell which project they belong to.
- **PDF is fixed-size.** Page 1 charts show the first four entries of each category; page 2 shows the first 15 timeline events and 8 errors. The JSON has the complete data.
- **PDF text is ASCII only.** Non-ASCII characters are shown as `-`.
- **Time zone:** all timestamps are UTC.

## Assumptions

- The user works in BlueJ 6.0.1 with Extensions API major version 3 or higher.
- The system clock is monotonic enough for gaps to be meaningful. Out-of-order timestamps are ignored by the idle tracker.
- The project folder is writable. If it is not, the export fails, an error is logged, and a dialog is shown for manual exports.
- The 150 s idle threshold, 30 s poll interval, 5-minute word sampling interval and 60 s autosave interval are fixed design parameters, not user settings.
