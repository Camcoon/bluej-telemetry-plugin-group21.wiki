# Testing

We tested the project in two ways: automated tests for the code that does not depend on BlueJ, and manual tests inside BlueJ.

## Automated tests

Our tests are in `src/test/java/edu/uwi/comp3607/telemetry/TelemetryCoreTest.java` and use JUnit 5. To run them, use:

```
mvn clean verify
```

The tests only cover the `core` and `export` packages, because the `bluej` package needs BlueJ running and cannot be tested by plain JUnit. Our tests are written so that we give the code fixed times (like "12:00:00 plus 30 seconds") instead of using the real clock, which means the results are the same every time.

Here is what each test checks:

1. **Idle time test.** A gap shorter than 150 seconds counts as active, and a gap of 150 seconds or more counts completely as idle. It also checks that active time plus idle time always equals total time, and that events with out-of-order times are ignored.
2. **Project and class test.** Opening two packages of one project should only count as one project opening. Classes that already existed are not wrongly counted as newly created. Renaming and removing classes works, and closing the last package is detected (and closing the same package twice does nothing).
3. **Compile and run test.** If a compile has several errors, only the first one is recorded. The test checks the counts of attempts, successes and failures, the success rate (50% in the test), the error category, and that an unknown run outcome becomes `UNKNOWN`. It also checks that an observer added to the session is told about every event.
4. **Editor test.** Edits are counted in five-minute windows, new words are counted when the student is active, and new words are ignored when the student has been idle.
5. **Factory and JSON test.** Every error category is checked, bad input is rejected, events cannot be changed after they are made, and special characters like quotes are handled properly in the JSON.
6. **Export test.** Using a temporary folder, it checks that the JSON and PDF are made in the right place, that the PDF is a real PDF file, that the Student ID appears in the JSON, and that the backup folder gets exactly the two files.

## Code coverage

We use a tool called JaCoCo, which measures how many lines of code our tests run. Our build is set up to fail if less than 75% of lines are covered. This 75% only counts the `core` and `export` packages. The `bluej` package is left out because we cannot run it without BlueJ. This means **75% is not the coverage for the whole plugin**; the full report (which includes everything) is at `target/site/jacoco/index.html` after you build.