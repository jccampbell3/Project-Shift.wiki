# PBI #17: Feature: Mini-boss with dual exits

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 5 |
| **Epic** | [#33 Rifts](PBI-33-Rifts) |
| **Depends on** | [#6 Basic enemy](PBI-6-Basic-enemy), [#15 Rift room chunks and spawns](PBI-15-Rift-room-chunks-and-spawns), [#16 Weighted loot table](PBI-16-Weighted-loot-table) |
| **GitHub Issue** | [#17](https://github.com/jccampbell3/Project-Shift/issues/17) |
| **Pull Request** | [#50](https://github.com/jccampbell3/Project-Shift/pull/50) (merged 2026-11-29) |

## User Story
As a **player**, I want a mini-boss at the end of each rift, with a safe exit before it, so that I can choose between escaping with my loot or risking it for a bigger reward.

## Tasks
- [x] Create a `MiniBoss` scene with a placeholder sprite, more health, and a simple attack pattern (e.g., charge and jump attack)
- [x] Place the pre-boss exit so it is reachable without fighting the boss
- [x] Lock the post-boss exit until the boss is defeated
- [x] On defeat, roll the mini-boss loot table ([#16 Weighted loot table](PBI-16-Weighted-loot-table)) and grant bonus Combat XP

## Acceptance Criteria
- [x] The pre-boss exit returns the player to the hub without fighting the boss
- [x] The post-boss exit only opens after the boss is defeated
- [x] Defeating the boss grants a loot table roll and bonus XP
- [x] The boss uses at least two distinct attacks

## Story Points
**5**

---
[← Back to the Product Backlog](Product-Backlog)
