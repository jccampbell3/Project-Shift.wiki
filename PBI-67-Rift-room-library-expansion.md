# PBI #67: Feature: Rift room library expansion

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 5 |
| **GitHub Issue** | [#67](https://github.com/jccampbell3/Project-Shift/issues/67) |
| **Epic** | [Rift Expansion](PBI-78-Rift-Expansion) |
| **Pull Request** | [#82](https://github.com/jccampbell3/Project-Shift/pull/82) (merged 2026-12-02) |
| **Closed** | 2026-12-02 (closed by PR [#82](https://github.com/jccampbell3/Project-Shift/pull/82)) |

## User Story
As a **player**, I want many more kinds of rift rooms, including vertical rooms, hazards and treasure, so that rifts stay surprising.

## Tasks
- [x] Design about 12 new room chunks that fit the branching layout's door sides
- [x] Add vertical shafts (climbable) and drop rooms (fall down to the next room)
- [x] Add hazard rooms: spike strips and lava pits that hurt on touch (reuse the lava bounce)
- [x] Add treasure rooms (a chest that drops loot from a loot table) for dead-end branches
- [x] Add ambush rooms that spawn extra enemies when the player walks in
- [x] Add corner and T-junction rooms so the main path can turn
- [x] Tag rooms (start, middle, side, treasure, boss, vertical) so the generator picks fitting rooms
- [x] Unit tests for the new tags and room rules; a headless load check for every room scene
- [x] README changelog bullet

## Acceptance Criteria
- [x] At least 12 new room chunks are in the rift room pool
- [x] There is at least one vertical shaft, one drop room, one hazard room, one treasure room, one ambush room and one corner room
- [x] Spikes and lava pits damage the player on touch
- [x] Treasure rooms only appear at dead ends and give loot once
- [x] Ambush rooms spawn their enemies when the player enters, only once
- [x] Every room scene loads without errors, and all tests pass

## Story Points
**5**

---
[← Back to the Product Backlog](Product-Backlog)
