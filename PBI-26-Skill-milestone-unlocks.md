# PBI #26: Feature: Skill milestone unlocks

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Future |
| **Sprint** | Backlog (unscheduled) |
| **Story Points** | 3 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **GitHub Issue** | [#26](https://github.com/jccampbell3/Project-Shift/issues/26) |
| **Pull Request** | [#63](https://github.com/jccampbell3/Project-Shift/pull/63) (merged 2026-12-01) |
| **Closed** | 2026-12-01 (closed by PR [#63](https://github.com/jccampbell3/Project-Shift/pull/63)) |

## User Story
As a **player**, I want to unlock new things at skill milestones so that leveling feels meaningful beyond stat boosts.

## Tasks
- [x] Add a milestone definition (skill, level, unlock) in Core
- [x] Fire an unlock event when a milestone level is reached
- [x] Add at least one milestone per skill (e.g., Mining 5 unlocks a new ore)
- [x] Unit test milestone triggers

## Acceptance Criteria
- [x] Reaching a milestone level unlocks its reward exactly once
- [x] Unlocks persist after saving and reloading
- [x] `dotnet test` passes

## What was built
- One milestone per skill at level 5 (Foraging, Mining, Combat, Agility), each unlocking a workbench recipe exactly once with a HUD message
- Unlocks are saved (save version 4) and never lost, not even on death
- Built together with the [Crafting system](PBI-29-Crafting-system) epic in PR [#63](https://github.com/jccampbell3/Project-Shift/pull/63)

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
