# Payroll Management System

Employee records and monthly payroll with automatic calculations and department analytics, built on plain Java with no framework.

## Features

- Employees: add, edit, delete, search by name or ID, filter by department
- Payroll: generate with automatic calculations, edit, delete, filter by date range
- Charts: department split, payroll trends, top earners, pay components (Chart.js)
- SQLite database, created and seeded with sample data on first run

## Architecture

```
webapp/ (HTML, CSS, vanilla JS)
   │  fetch
   ▼
SimpleServer  (JDK HttpServer, port 8080)
   ├─ /api/employees   GET POST PUT DELETE
   └─ /api/payroll     GET POST PUT
   ▼
DAO layer ─► SQLite (payroll.db)
```

## Stack

`Java 11` `JDK HttpServer` `JDBC` `SQLite` `Gson` · `HTML` `CSS` `JavaScript` `Chart.js`

## Run

Requires Java 11+.

```bash
# Windows
START.bat          # first run: fetches dependencies, compiles, starts
RUN.bat            # later runs
```

Open http://localhost:8080.
