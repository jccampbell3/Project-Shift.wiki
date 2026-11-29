# PBI #8: Feature: Combat skill

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 2 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **Depends on** | [#5 Melee attack](PBI-5-Melee-attack), [#7 Skill and XP system](PBI-7-Skill-and-XP-system) |
| **GitHub Issue** | [#8](https://github.com/jccampbell3/Project-Shift/issues/8) |

## User Story
As a **player**, I want my Combat skill to improve as I fight so that my attacks hit harder over time.

## Tasks
- [ ] Add a `Combat` skill to the `SkillSet`
- [ ] Grant Combat XP for damaging and defeating enemies
- [ ] Scale melee damage by Combat level
- [ ] Unit test XP gain and damage scaling

## Acceptance Criteria
- [ ] Hitting and defeating enemies grants Combat XP
- [ ] A higher Combat level increases melee damage
- [ ] `dotnet test` passes

## Story Points
**2**

---
[← Back to the Product Backlog](Product-Backlog)
