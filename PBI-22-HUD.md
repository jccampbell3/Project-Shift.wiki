# PBI #22: Feature: HUD

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Optional |
| **Sprint** | Backlog (unscheduled) |
| **Story Points** | 3 |
| **Epic** | [#30 Core Gameplay](PBI-30-Core-Gameplay) |
| **GitHub Issue** | [#22](https://github.com/jccampbell3/Project-Shift/issues/22) |
| **Pull Request** | [#55](https://github.com/jccampbell3/Project-Shift/pull/55) (merged 2026-11-29) |

## User Story
As a **player**, I want to see my health, skill levels, and inventory on screen so that I know how I'm doing.

## Tasks
- [x] Create a `HUD` scene (`CanvasLayer`) with a health bar
- [x] Show each skill's level and XP progress
- [x] Show inventory slots and keep slots
- [x] Update the HUD from Core events instead of polling every frame

## Acceptance Criteria
- [x] The health bar updates immediately when the player takes damage or heals
- [x] Skill levels and XP bars update when XP is gained
- [x] The inventory display matches the Core inventory

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
