# BlueJ Telemetry Plugin - Group 21

This is the documentation for our COMP 3607 (Object Oriented Programming II) group project, 2026/2027 Semester 1.

## Team members

- Cameron Ramesar 
- Kris Partapsingh
- Jordan Riley

## What is this project?

BlueJ is a beginner-friendly Java editor that many students use. We built an **extension** (a plugin) for BlueJ that quietly keeps track of what a student does while they work. When the student is finished, the plugin makes a report that shows things like:

- how many times they compiled their code, and how many of those compiles worked
- what kinds of errors they ran into
- whether their programs ran normally or crashed with an exception
- roughly how much time they spent actively working compared to sitting idle
- roughly how much code they typed

The report is saved as a **JSON file** (good for computers to read) and a **two page PDF** (good for people to read).

## Pages in this wiki

- [[How It Works]] - the structure of our code and the design patterns we used
- [[Installation and Usage]] - how to build the plugin, install it, and get a report
- [[Testing]] - how we tested the project and what the three demo scenarios are
- [[Limitations]] - what the plugin cannot do

Our code is in the main repository: https://github.com/Camcoon/bluej-telemetry-plugin-group21
