# PBI #15: Feature: Rift room chunks and spawns

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#33 Rifts](PBI-33-Rifts) |
| **Depends on** | [#13 Rift entrance and transition](PBI-13-Rift-entrance-and-transition), [#14 Rift room generator](PBI-14-Rift-room-generator) |
| **GitHub Issue** | [#15](https://github.com/jccampbell3/Project-Shift/issues/15) |
| **Pull Request** | [#48](https://github.com/jccampbell3/Project-Shift/pull/48) (merged 2026-11-29) |

## User Story
As a **player**, I want rift rooms filled with enemies and resources so that rifts are worth the risk.

## Tasks
- [x] Build at least 6 placeholder room chunk scenes (start, 3+ middle, pre-boss exit, boss)
- [x] Add spawn point markers for enemies and resources in each room
- [x] Assemble the rooms produced by `RiftGenerator` into a playable level
- [x] Randomly fill spawn points using the rift's seed

## Acceptance Criteria
- [x] Entering a rift builds a level from the generated room sequence with no gaps or overlaps
- [x] Enemies and resources appear at spawn points, and vary between seeds
- [x] The player can travel from the start room to both exits

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
