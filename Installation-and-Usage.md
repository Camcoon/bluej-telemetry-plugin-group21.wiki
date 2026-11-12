# Installation and Usage

## What you need

- JDK 17
- Apache Maven
- BlueJ 6.0.1

## Building the plugin

BlueJ's jar file is not on the public Maven website, so we have to add it to Maven ourselves first. Open PowerShell and run this, changing the path if BlueJ is installed somewhere else on your computer:

```
mvn install:install-file -Dfile="C:\Program Files\BlueJ\lib\bluej.jar" "-DgroupId=org.bluej" "-DartifactId=bluej" "-Dversion=6.0.1" "-Dpackaging=jar"
```

Then, in the project folder, run:

```
mvn clean verify
```

This compiles the code, runs our tests, and checks code coverage. If it works, it makes the plugin file `target/bluej-telemetry-plugin.jar`.

## Installing it in BlueJ

Copy `bluej-telemetry-plugin.jar` into an `extensions2` folder and restart BlueJ. You can choose where:

- inside a project: `MyBlueJProject\extensions2\` (only works for that project)
- for your Windows user: `%USERPROFILE%\bluej\extensions2\` (works for all your projects)

## Using it

The plugin starts working on its own as soon as BlueJ loads it. Just work as normal: write code, compile it, and run it.

To get a report whenever you want, go to the **Tools** menu in BlueJ and click **Export Telemetry Report (JSON + PDF)**. A box will ask for a Student ID. You can type one or leave it blank. If you type one, it is remembered until BlueJ is closed. A message then tells you where the files were saved.

The plugin also saves by itself:

- about every minute, it updates the JSON file
- when you close the last part of a project, it makes the JSON and PDF
- when BlueJ closes, it makes the JSON and PDF again

## Where the files go

The reports are saved in a folder called `Telemetry-Report` inside your BlueJ project:

```
MyBlueJProject/
    package.bluej
    MyClass.java
    Telemetry-Report/
        telemetry-session.json
        telemetry-report.pdf
```

Every full export also saves a backup copy in your user folder under `.bluej-telemetry/backups/`. This is outside the project, so the backup survives even if the project folder gets deleted.

## What is in the reports

The **JSON file** has the session details (times, student ID), a summary of compiles, the estimated editing figures, the run outcomes, and a full list of every event.

The **PDF** has two pages. Page 1 shows the overview: active versus idle time, compile results, a chart of error types, a chart of edits over time, and run outcomes. Page 2 shows a timeline of project and class events and a table of the first compile errors. If there are more events than fit on the page, the PDF says so, and the JSON has all of them.
