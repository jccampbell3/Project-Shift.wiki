# PBI #8: Feature: Combat skill

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 2 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **Depends on** | [#5 Melee attack](PBI-5-Melee-attack), [#7 Skill and XP system](PBI-7-Skill-and-XP-system) |
| **GitHub Issue** | [#8](https://github.com/jccampbell3/Project-Shift/issues/8) |
| **Pull Request** | [#41](https://github.com/jccampbell3/Project-Shift/pull/41) (merged 2026-11-29) |

## User Story
As a **player**, I want my Combat skill to improve as I fight so that my attacks hit harder over time.

## Tasks
- [x] Add a `Combat` skill to the `SkillSet`
- [x] Grant Combat XP for damaging and defeating enemies
- [x] Scale melee damage by Combat level
- [x] Unit test XP gain and damage scaling

## Acceptance Criteria
- [x] Hitting and defeating enemies grants Combat XP
- [x] A higher Combat level increases melee damage
- [x] `dotnet test` passes

## Story Points
**2**

---
[← Back to the Product Backlog](Product-Backlog)
