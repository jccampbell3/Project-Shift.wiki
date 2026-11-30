# PBI #21: Feature: Foraging skill and plant nodes

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Optional |
| **Sprint** | Backlog (unscheduled) |
| **Story Points** | 2 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **Depends on** | [#9 Mining skill and ore nodes](PBI-9-Mining-skill-and-ore-nodes) |
| **GitHub Issue** | [#21](https://github.com/jccampbell3/Project-Shift/issues/21) |
| **Pull Request** | [#54](https://github.com/jccampbell3/Project-Shift/pull/54) (merged 2026-11-29) |

## User Story
As a **player**, I want to forage plants and wood so that I have a second way to gather resources and train a skill.

## Tasks
- [x] Add a `Foraging` skill to the `SkillSet`
- [x] Create plant and tree variants of `ResourceNode` ([#9 Mining skill and ore nodes](PBI-9-Mining-skill-and-ore-nodes))
- [x] Grant Foraging XP and resources when gathering
- [x] Scale gather speed by Foraging level

## Acceptance Criteria
- [x] Interacting with a plant or tree node gathers resources and grants Foraging XP
- [x] A higher Foraging level makes gathering faster
- [x] `dotnet test` passes

## Story Points
**2**

---
[← Back to the Product Backlog](Product-Backlog)
