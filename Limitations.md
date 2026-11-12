# Limitations

Our plugin is built on what BlueJ lets extensions see. Some things BlueJ does not tell us, so the report is partly measured and partly estimated. The reports label the estimated numbers.

## What is measured

Compiles starting, succeeding and failing, the first error and first warning of each compile, how each method run ended (normal, exception, terminated or unknown), and classes being renamed or removed. These come directly from BlueJ events.

## What is estimated

**Idle and active time.** We guess that a student was idle if nothing happened for 150 seconds. Someone could be reading or thinking, and we would count that as idle.

**Typing.** We cannot see key presses. We check editor text length every 30 seconds and count words every 5 minutes, so the numbers are rough. If a student changes some text to something of the same length, or makes a change and undoes it between two checks, we will not notice. We also only count words going up, so deleting text does not reduce the total, and retyping deleted text counts again. Pasted text counts as new words.

**Projects and new classes.** BlueJ does not tell us when a project is created or deleted. We work out that a project opened or closed from package events. A class is "inferred" as new if we did not see it when the project opened.

## Other limits

- Error codes are not real codes. BlueJ does not give us any, so we sort errors into categories by looking for key phrases in the message. If none match, it is put in `OTHER`.
- We only save the first error and first warning of each compile, not all of them.
- We do not save console output, stack traces, or the student's actual code.
- Method counts only come from classes that have been compiled.
- We only check editors that are open and visible.
- There is one session for each time BlueJ is opened. If several projects are open at once, they share the session, so each project's report folder contains the whole session.
- The PDF has a fixed layout. Its charts show only the first four entries, its timeline shows the first 15 events, and its error table shows the first 8 errors. The JSON file always has everything. Characters that are not plain English letters and symbols show up as dashes in the PDF.
- All times are in UTC.
- The settings (150 second idle time, 30 second editor checks, 5 minute word counts, 1 minute autosave) are fixed in the code and cannot be changed by the user.
