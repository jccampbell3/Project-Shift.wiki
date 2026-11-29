# PBI #1: Tech Debt: Initial project setup

| | |
|---|---|
| **Status** | Done |
| **Type** | Tech Debt |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 0 – Planning & Setup |
| **Story Points** | 3 |
| **GitHub Issue** | [#1](https://github.com/jccampbell3/Project-Shift/issues/1) |
| **Pull Request** | [#34](https://github.com/jccampbell3/Project-Shift/pull/34) (merged 2026-11-29) |

## User Story
As a **developer**, I want the solution, test project, and Godot project set up so that I can build, test, and run the game from a clean starting point.

## Tasks
- [x] Add `global.json` pinning the .NET 8 SDK (`rollForward: latestFeature`)
- [x] Add `.gitignore` for .NET and Godot (`.godot/`, `bin/`, `obj/`)
- [x] Create `Shift.Core` class library (`net8.0`, no Godot references)
- [x] Create `Shift.Tests` xUnit project referencing Core
- [x] Create `Shift.sln` containing both projects
- [x] Add a first real Core class with a unit test
- [x] Create the Godot project in `Game/` (`project.godot`, `Main.tscn`, `Main.cs`, `Game.csproj` on `Godot.NET.Sdk/4.7.2`)
- [x] Reference Core from Game and add Game to the solution
- [x] Update `README.md`

## Acceptance Criteria
- [x] `dotnet build` succeeds for the solution from the repo root
- [x] `dotnet test` passes
- [x] The Godot project opens in the Godot 4.7.2 .NET editor, builds, and runs `Main.tscn`

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
