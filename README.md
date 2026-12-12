# Calibration and Test Bench Database

A Microsoft Access application for an electronics test floor. It answers one question: **which instruments can be used right now, and where are they?**

![Main menu](screenshots/main-menu.png)

It tracks instruments, calibrations, repairs and bench assignments, then works out whether each instrument is usable and whether each test bench is ready. Statuses such as "Overdue" are calculated from today's date and never stored.

- 8 tables in fourth normal form, 11 queries, 7 data entry screens, 7 reports
- Data macros block overlapping assignments and other bad entries
- All sample data is made up

![Test bench readiness report](screenshots/bench-readiness.png)

## Schema

![Table relationships](screenshots/schema.png)

## Try it

1. Download `CalibrationBench.accdb` (Windows with desktop Microsoft Access).
2. Open it and, if you trust the file, click **Enable Content**.
3. Use the main menu.

The sample data was set up around November 30, 2026. On later dates more instruments show as due or overdue, so bench results will differ from the screenshot.

The [plain-language guide](GUIDE.md) explains the tables, rules, queries and testing.

## Credits

A three-person course project for IENG 3316, Design of Information Management Systems, at Dalhousie University (Fall 2026). The group designed the schema, and the Access application was built from that design with an AI coding assistant (Claude Code).
