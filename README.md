# Drift — Desktop Media Queue Demo

A standalone, offline portfolio demonstration based on the scope of Ibrahim Adel's private project. The demo is newly implemented and uses fictional data; it is not a copy of the production repository.

## Try the demo

Open `index.html` in a modern browser. No dependencies, keys or accounts are needed.

## Demonstrated workflow

Simulate fictional media queue jobs, progress, pause/resume, cancellation, completed history and settings including theme and parallel jobs.

## Original project stack

Electron, React, TypeScript, Drizzle ORM and SQLite.

## Demo architecture

```mermaid
flowchart LR
  UI[Browser interface] --> State[In-memory state]
  State --> Rules[Demo workflow rules]
  Rules --> UI
```

## Scope and privacy

No network access, actual media extraction, filesystem writes, native IPC or encryption. The original desktop app remains private. No confidential configuration, Git history, customer data or production credentials are included. Refreshing the page resets the demo.
