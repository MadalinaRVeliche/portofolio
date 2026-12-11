# Mădălina Roxana Veliche | Project Portfolio

**Automotive Software · Full-Stack Development · Test Automation**

A collection of hands-on projects focused on vehicle simulation, Android Automotive applications, full-stack development and software quality. Each project includes a practical demo and automated testing.

## Featured projects

| Project | Focus | Explore |
| --- | --- | --- |
| **[Vehicle Health Dashboard](#vehicle-health-dashboard)** | Android Automotive, KUKSA & ECU diagnostics | [Repository](https://github.com/MadalinaRVeliche/VehicleHealthDashboard) · [Video demo](https://github.com/MadalinaRVeliche/VehicleHealthDashboard/blob/main/docs/demo/vehicle-health-demo.mp4) · [CI results](https://github.com/MadalinaRVeliche/VehicleHealthDashboard/actions) |
| **[VirtualECULab](#virtualeculab)** | CAN, CAPL & ADAS simulation | [Repository](https://github.com/MadalinaRVeliche/VirtualECULab) · [Live demo](https://virtualeculab.onrender.com/) · [CI results](https://github.com/MadalinaRVeliche/VirtualECULab/actions) |
| **[Personal Finance Tracker](#personal-finance-tracker)** | Full-stack web application | [Repository](https://github.com/MadalinaRVeliche/PersonalFinanceTracker) · [Live demo](https://personal-finance-tracker-ac7w.onrender.com/) · [CI results](https://github.com/MadalinaRVeliche/PersonalFinanceTracker/actions) |

---

## Vehicle Health Dashboard

**Android Automotive OS | Vehicle Monitoring & Diagnostics**

An Android Automotive proof of concept that reads vehicle telemetry from Eclipse KUKSA, evaluates vehicle health and presents maintenance information, alerts and ECU diagnostics in a Jetpack Compose interface.

**Kotlin · Jetpack Compose · MVVM · Hilt · Room · Eclipse KUKSA · gRPC · Docker**

[**Repository**](https://github.com/MadalinaRVeliche/VehicleHealthDashboard) · [**Watch video demo**](https://github.com/MadalinaRVeliche/VehicleHealthDashboard/blob/main/docs/demo/vehicle-health-demo.mp4) · [Automated test runs](https://github.com/MadalinaRVeliche/VehicleHealthDashboard/actions)

[![Vehicle Health Dashboard — four automotive application screens](docs/screenshots/vehicle-health-dashboard.png)](https://github.com/MadalinaRVeliche/VehicleHealthDashboard)

**Key features**

- Vehicle health score and live telemetry dashboard.
- Maintenance tracking and persistent service history.
- Alert lifecycle with acknowledgment, recovery and history.
- Monitoring of eight ECUs, including heartbeat and diagnostic trouble codes.
- Docker-based simulator with repeatable fault and recovery scenarios.

**Demo scenario:** Follow a low tire pressure or ECU heartbeat-loss event from the dashboard to an active alert, then observe recovery and the retained incident history. The application runs locally on an Android Automotive emulator.

**Quality engineering:** Kotlin/JUnit tests, Python simulator checks, SQLite validation and Android instrumentation tests. CI produces a consolidated Markdown and HTML test report; open a run's Summary to inspect actual results.

---

## VirtualECULab

**CAN & CAPL Simulation Workbench**

A browser-based automotive lab for exploring CAN communication, CAPL programming and ADAS testing through deterministic simulation.

**React · FastAPI · Python · PostgreSQL · CAN · CAPL · Playwright**

[**Repository**](https://github.com/MadalinaRVeliche/VirtualECULab) · [**Launch live demo**](https://virtualeculab.onrender.com/) · [Automated test runs](https://github.com/MadalinaRVeliche/VirtualECULab/actions)

[![VirtualECULab — CAN and CAPL simulation workbench](docs/screenshots/virtual-ecu-lab.png)](https://virtualeculab.onrender.com/)

**Key features**

- Interactive CAPL workbench with CAN frame injection and trace inspection.
- Deterministic execution using an explicit virtual clock.
- Trace checks with expected frames, timing constraints and PASS/FAIL verdicts.
- Romanian-language theory reference and quizzes with persistent progress.

**Try it:** Open Workbench → Start measurement → Inject Rx. Inspect the decoded speed of **100 km/h**, then select Run trace check to verify the expected outgoing frame and timing.

**Quality engineering:** Backend, frontend and Playwright checks run in GitHub Actions, including tests against PostgreSQL.

---

## Personal Finance Tracker

**Full-Stack Web Application | Personal Finance Management**

A finance application with a React and TypeScript frontend, a FastAPI backend and PostgreSQL persistence. The public demo provides an isolated temporary account with fictional transactions, a 30-minute session and automatic cleanup.

**React · TypeScript · FastAPI · Python · PostgreSQL · Docker · pytest · Vitest · Playwright**

[**Repository**](https://github.com/MadalinaRVeliche/PersonalFinanceTracker) · [**Launch live demo**](https://personal-finance-tracker-ac7w.onrender.com/) · [Automated test runs](https://github.com/MadalinaRVeliche/PersonalFinanceTracker/actions)

[![Personal Finance Tracker — monthly totals and spending breakdown](docs/screenshots/personal-finance-tracker.png)](https://personal-finance-tracker-ac7w.onrender.com/)

**Key features**

- Monthly financial overview and spending by category.
- Transaction management with validated API inputs.
- Authenticated, user-scoped access to financial data.
- Temporary demo accounts with fictional data and automatic cleanup.

**Try it:** Select Try Demo — No Account Needed, explore the dashboard and add a sample expense to see the totals update.

**Quality engineering:** pytest covers authentication, authorization and validation; Vitest and Playwright cover frontend and end-to-end flows. GitHub Actions also checks the Docker build.

---

## Technical skills demonstrated

| Area | Technologies & practices |
| --- | --- |
| Automotive | CAN, CAPL, ADAS testing, ECU diagnostics, Android Automotive OS, Eclipse KUKSA |
| Mobile | Kotlin, Jetpack Compose, MVVM, Hilt, Room |
| Web & backend | React, TypeScript, FastAPI, Python, PostgreSQL, REST APIs |
| Testing & QA | JUnit, pytest, Vitest, Playwright, Android instrumentation, deterministic simulation |
| Engineering | Git, GitHub Actions, Docker, CI reporting, data validation and persistence |

---

[GitHub profile — Mădălina Roxana Veliche](https://github.com/MadalinaRVeliche)
