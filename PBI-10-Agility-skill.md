# PBI #10: Feature: Agility skill

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 2 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **Depends on** | [#2 Player movement](PBI-2-Player-movement), [#7 Skill and XP system](PBI-7-Skill-and-XP-system) |
| **GitHub Issue** | [#10](https://github.com/jccampbell3/Project-Shift/issues/10) |

## User Story
As a **player**, I want my Agility skill to improve as I move so that I become faster and more mobile.

## Tasks
- [ ] Add an `Agility` skill to the `SkillSet`
- [ ] Grant Agility XP for distance traveled and jumps
- [ ] Scale movement speed by Agility level with a sensible cap
- [ ] Unit test XP gain and the speed scaling cap

## Acceptance Criteria
- [ ] Moving and jumping grants Agility XP
- [ ] A higher Agility level increases movement speed, up to the cap
- [ ] `dotnet test` passes

## Story Points
**2**

---
[← Back to the Product Backlog](Product-Backlog)
