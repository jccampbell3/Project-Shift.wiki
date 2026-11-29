# PBI #26: Feature: Skill milestone unlocks

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Future |
| **Sprint** | Backlog (unscheduled) |
| **Story Points** | 3 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **GitHub Issue** | [#26](https://github.com/jccampbell3/Project-Shift/issues/26) |

## User Story
As a **player**, I want to unlock new things at skill milestones so that leveling feels meaningful beyond stat boosts.

## Tasks
- [ ] Add a milestone definition (skill, level, unlock) in Core
- [ ] Fire an unlock event when a milestone level is reached
- [ ] Add at least one milestone per skill (e.g., Mining 5 unlocks a new ore)
- [ ] Unit test milestone triggers

## Acceptance Criteria
- [ ] Reaching a milestone level unlocks its reward exactly once
- [ ] Unlocks persist after saving and reloading
- [ ] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
