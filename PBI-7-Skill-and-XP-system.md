# PBI #7: Feature: Skill and XP system

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 5 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **GitHub Issue** | [#7](https://github.com/jccampbell3/Project-Shift/issues/7) |
| **Pull Request** | [#40](https://github.com/jccampbell3/Project-Shift/pull/40) (merged 2026-11-29) |

## User Story
As a **player**, I want skills that level up as I use them so that my character grows stronger the more I play.

## Tasks
- [x] Create a Core `Skill` class (name, XP, level) and a `SkillSet` holding all skills
- [x] Define an XP curve (XP required per level) in one place
- [x] Implement `AddXp` with multi-level-up support and a `LeveledUp` event
- [x] Add a `GetBonus` hook each skill uses to scale its effect by level
- [x] Unit test the XP curve, level-ups, and multiple level-ups from one XP gain

## Acceptance Criteria
- [x] Gaining enough XP raises the skill's level and fires `LeveledUp`
- [x] A single large XP gain can raise several levels at once
- [x] XP toward the next level is calculated correctly at every level
- [x] `dotnet test` passes

## Story Points
**5**

---
[← Back to the Product Backlog](Product-Backlog)
