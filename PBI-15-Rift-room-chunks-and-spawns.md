# PBI #15: Feature: Rift room chunks and spawns

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#33 Rifts](PBI-33-Rifts) |
| **Depends on** | [#13 Rift entrance and transition](PBI-13-Rift-entrance-and-transition), [#14 Rift room generator](PBI-14-Rift-room-generator) |
| **GitHub Issue** | [#15](https://github.com/jccampbell3/Project-Shift/issues/15) |

## User Story
As a **player**, I want rift rooms filled with enemies and resources so that rifts are worth the risk.

## Tasks
- [ ] Build at least 6 placeholder room chunk scenes (start, 3+ middle, pre-boss exit, boss)
- [ ] Add spawn point markers for enemies and resources in each room
- [ ] Assemble the rooms produced by `RiftGenerator` into a playable level
- [ ] Randomly fill spawn points using the rift's seed

## Acceptance Criteria
- [ ] Entering a rift builds a level from the generated room sequence with no gaps or overlaps
- [ ] Enemies and resources appear at spawn points, and vary between seeds
- [ ] The player can travel from the start room to both exits

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
