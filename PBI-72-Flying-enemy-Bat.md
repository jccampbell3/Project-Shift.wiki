# PBI #72: Feature: Flying enemy (Bat)

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#72](https://github.com/jccampbell3/Project-Shift/issues/72) |
| **Epic** | [Enemy Variety](PBI-79-Enemy-Variety) |
| **Pull Request** | [#84](https://github.com/jccampbell3/Project-Shift/pull/84) (merged 2026-12-02) |
| **Closed** | 2026-12-02 (closed by PR [#84](https://github.com/jccampbell3/Project-Shift/pull/84)) |

## User Story
As a **player**, I want a flying enemy that swoops at me, so that threats come from above as well as the ground.

## Tasks
- [x] Core: BatStats and a brain: hover, notice the player, wind up, swoop toward where the player was, return to hover height
- [x] Godot: Bat scene that ignores gravity and ledges but not walls
- [x] Give the swoop a clear wind-up (flash) like the ground enemy's lunge
- [x] Add the Bat to rift spawn tables (needs spawn points in the air)
- [x] Unit tests for the brain
- [x] README changelog bullet

## Acceptance Criteria
- [x] Bats fly, ignore ledges and are stopped by walls
- [x] Bats wind up visibly before each swoop
- [x] A swoop hurts the player on contact, then the bat flies back up
- [x] Bats spawn in rifts and give Combat XP and loot
- [x] All tests pass

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
