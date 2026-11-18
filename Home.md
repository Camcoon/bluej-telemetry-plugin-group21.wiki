# BlueJ Telemetry Plugin - Group 21
 
Documentation for our COMP 3607 (Object Oriented Programming II) group project, 2026/2027 Semester 1.
 
Repository: https://github.com/Camcoon/bluej-telemetry-plugin-group21
 
## Project purpose
 
BlueJ is a Java editor that many beginner programmers use. Teachers often want to know how a student worked on an assignment, not only whether the final code was correct. For example: how many times did they compile, what errors did they get, and did they work steadily or leave it to the last minute?
 
Our project is a **BlueJ extension** (a plugin) that answers those questions. While a student works, the plugin quietly listens to what BlueJ reports, such as compiles starting and failing, methods being run, and classes being edited. When the student is done, it writes a report as a **JSON file** (easy for programs to read) and a **two page PDF** (easy for people to read).
 
## Team members and roles
 
| Member | Role | Contributions |
|---|---|---|
| Kris Partapsingh |Documentation, Coder| BlueJ main coder, wiki |
| Cameron Ramesar |Coder |Export Code|
| Jordan Riley |Coder |Core functions|
 
## Scope
 
### What we set out to do
 
1. Collect telemetry while a student works in BlueJ:
   - project and class events (opened, closed, class modified, renamed or removed)
   - compile events (started, succeeded, failed, the first error and first warning with line numbers)
   - run events (whether a method finished normally, with an exception, or was terminated)
   - editor activity (how often the code changes, estimated typing amount, estimated idle time)
2. Export all the data as a time-stamped JSON file inside the project folder.
3. Export a two page PDF report that shows active versus idle time, an error breakdown, an edit-frequency chart and a timeline of class and project events.
4. Save automatically (about every minute, when a project closes, and when BlueJ closes) and also let the student export from the **Tools** menu.
5. Test the core code with JUnit and keep line coverage at 75% or higher for the tested packages.
### What we did not do
 
- We do not record keystrokes, the student's actual code, console output or stack traces.
- We do not judge or grade the student's code. The report only describes what happened.
- We do not detect when a project is created or deleted, because BlueJ does not report that. We infer opening and closing from package events.
- We do not make a separate report for each project. One BlueJ session produces one session record.
- We do not let the user change settings like the idle time limit. Those are fixed in the code.
More detail on these limits is on the [[Limitations]] page.
 
## Pages in this wiki
 
- [[API Reference]] - every class and its main methods, and how to generate the JavaDoc
- [[Design]] - class diagrams, design patterns with code, and SOLID principles
- [[How to Run]] - building, installing and using the plugin
- [[Testing and Evaluation]] - the test suite, coverage, test data and the demo video
- [[Limitations]] - what the plugin cannot do