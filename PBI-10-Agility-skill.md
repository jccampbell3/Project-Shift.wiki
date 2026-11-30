# PBI #10: Feature: Agility skill

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 2 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **Depends on** | [#2 Player movement](PBI-2-Player-movement), [#7 Skill and XP system](PBI-7-Skill-and-XP-system) |
| **GitHub Issue** | [#10](https://github.com/jccampbell3/Project-Shift/issues/10) |
| **Pull Request** | [#44](https://github.com/jccampbell3/Project-Shift/pull/44) (merged 2026-11-29) |

## User Story
As a **player**, I want my Agility skill to improve as I move so that I become faster and more mobile.

## Tasks
- [x] Add an `Agility` skill to the `SkillSet`
- [x] Grant Agility XP for distance traveled and jumps
- [x] Scale movement speed by Agility level with a sensible cap
- [x] Unit test XP gain and the speed scaling cap

## Acceptance Criteria
- [x] Moving and jumping grants Agility XP
- [x] A higher Agility level increases movement speed, up to the cap
- [x] `dotnet test` passes

## Story Points
**2**

---
[← Back to the Product Backlog](Product-Backlog)
