# Mădălina Roxana Veliche · Project Portfolio

Three personal projects covering automotive simulation, vehicle diagnostics, and full-stack development. Each project includes a scenario you can try or walk through in an interview.

## VirtualECULab · CAN and CAPL Simulation Workbench

A browser-based lab for learning CAN communication, CAPL programming, and ADAS testing. The React workbench sends a CAPL program and its ordered inputs to a FastAPI simulator. An explicit virtual clock makes the simulation repeatable, so the same inputs produce the same trace and test verdict. The lab also includes a Romanian-language theory reference and a quiz with PostgreSQL-backed progress.

**Try it.** In **Workbench**, select **Start measurement**, then **Inject Rx** with the default values. The CAN trace shows the incoming and outgoing frames, and the decoded speed is **100 km/h**. Select **Run trace check** to see a **PASS** for the expected outgoing frame within the deadline.

**Testing.** The GitHub Actions workflow runs backend, frontend, and Playwright checks, including tests against PostgreSQL.

[Live demo](https://virtualeculab.onrender.com/) · [CI test runs](https://github.com/MadalinaRVeliche/VirtualECULab/actions)

![VirtualECULab CAN and CAPL simulation workbench](docs/screenshots/virtual-ecu-lab.png)

## Personal Finance Tracker · Full-Stack Web Application

A finance app that grew from a browser-only prototype into a React and TypeScript frontend backed by FastAPI and PostgreSQL. The API scopes queries to the authenticated user and validates transaction data. To make the app easy to try, the public demo creates a temporary account with fictional transactions, a 30-minute session, and automatic cleanup.

**Try it.** Select **Try Demo — No Account Needed**. Review the monthly totals and spending by category, then add a sample expense and see how it changes the dashboard.

**Testing.** pytest covers authentication, authorization, and validation, while Vitest and Playwright cover the frontend and end-to-end flows. GitHub Actions also checks the Docker build.

[Live demo](https://personal-finance-tracker-ac7w.onrender.com/) · [CI test runs](https://github.com/MadalinaRVeliche/PersonalFinanceTracker/actions)

![Finance dashboard showing monthly totals and a spending breakdown for fictional transactions](docs/screenshots/personal-finance-tracker.png)

## Vehicle Health Dashboard · Android Automotive OS

A Kotlin and Jetpack Compose dashboard that consumes simulated vehicle signals via Eclipse KUKSA. It calculates a health score, monitors eight ECUs, and stores service records and alert history on the device with Room. The app expires stale signals and preserves resolved incidents so users can review what happened after the vehicle returns to normal.

**Demo scenario.** On an Android Automotive OS emulator, run the app with the Docker Compose simulator. Follow a low tire pressure or ECU heartbeat-loss scenario from the dashboard reading to the active alert, then see the incident move into history after recovery.

**Testing.** The project includes Python simulator tests, Kotlin unit tests for health and maintenance rules, and Android instrumentation tests for Room persistence. The demo runs locally on an emulator.

[![Vehicle Health Dashboard showing the dashboard, maintenance tracker, alerts center, and ECU health monitor](docs/screenshots/vehicle-health-dashboard.png)](docs/screenshots/vehicle-health-dashboard.png)
