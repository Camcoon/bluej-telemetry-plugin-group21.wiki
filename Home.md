# BlueJ Telemetry Plugin - Group 21

**UWI COMP 3607 Object Oriented Programming II - 2026/2027 Semester 1**

The BlueJ Telemetry Plugin is a Java 17 / Maven extension for the BlueJ IDE. It observes how a student works in BlueJ (compiling, running code, editing classes) and produces a report of that session as **JSON** and a **two-page PDF**.

Most figures are *observed events* (a compile started, a method finished). Editing figures (words typed, idle time, typing speed) are **estimates**, because BlueJ's extension API does not expose keystrokes. Every report labels which numbers are estimates.

## Team

<!-- Replace with the existing member list from this wiki. -->
| Member           | ID        |
|------------------|-----------|
| Kris Partapsingh | 816045792 |
| Cameron Ramesar        |      816044668     |
| Member 3     Jordan Riley    |   816035989        |

## Scope

The extension records, for one BlueJ launch:

- project open/close (inferred from package events) and class changes (modified, renamed, removed; creation is *inferred*)
- user-triggered compilations: start, success or failure, and the first error and first warning of each attempt
- completed method/constructor invocations: normal, exception, terminated or unknown
- editor activity by polling: text length every 30 seconds, word count every 5 minutes
- idle versus active time, estimated from gaps in activity

It exports automatically (autosave, last package close, BlueJ shutdown) and on demand from the **Tools** menu. See [[Limitations]] for what it does *not* do.

## Documentation Index

| Page | Contents |
|---|---|
| [[Requirements]] | Functional and non-functional requirements |
| [[Architecture]] | Layers, packages, threading model, key design decisions |
| [[Design Patterns]] | Observer, Builder, Strategy, Factory and others, with rationale |
| [[Class Diagrams]] | UML class diagrams |
| [[Sequence Diagrams]] | Compile, editor sampling, export and shutdown flows |
| [[Data Model]] | Event types, error categories, JSON report structure |
| [[Installation and Usage]] | Build, install, and use the extension |
| [[Testing]] | Test suite, coverage gate, demonstration scenarios |
| [[Limitations]] | Known limits and assumptions |
| [[References]] | Sources and third-party tools |

**Repository:** https://github.com/Camcoon/bluej-telemetry-plugin-group21
