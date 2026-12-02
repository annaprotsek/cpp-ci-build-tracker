# CI/CD Build Tracker (C++20, SQLite ORM, design patterns)

A console application that models a CI/CD pipeline: projects, builds and their status history, stored in **SQLite** via **sqlite_orm**. The project focuses on clean architecture and classic design patterns, covered by **GoogleTest** unit tests.

> Study project (university course in software engineering).

## Design patterns

| Pattern | Where | Purpose |
|---|---|---|
| State | `BuildState.h/.cpp` | build lifecycle Created → Running → Completed, plus Failed; validates transitions |
| Strategy | `DurationStrategy.h/.cpp` | interchangeable ways to measure build-time deviation (absolute / relative / normalized) |
| Observer | `BuildEvents.h`, `Subscribers.h` | `BuildStarted` / `BuildFinished` events; subscribers: project log, execution statistics |
| Facade | `BuildPipelineFacade.h/.cpp` | single entry point; status + history saved in one transaction |
| Repository / DAO | `ProjectRepository`, `BuildDao` | data access separated from business logic |

## Tech stack

C++20 · CMake (presets) · vcpkg manifest (`sqlite3`, `sqlite-orm`, `gtest`) · GoogleTest · MSVC

## Build and run (Windows, x64 Developer PowerShell)

```powershell
cmake --preset default
cmake --build --preset default
.\build\BuildORM.exe
ctest --test-dir build --output-on-failure
```

The first configure installs dependencies through vcpkg.

## Structure

```
include/   models, interfaces, patterns
src/       implementations
tests/     GoogleTest unit tests
```
