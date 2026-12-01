# PBI #72: Feature: Flying enemy (Bat)

| | |
|---|---|
| **Status** | Open |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#72](https://github.com/jccampbell3/Project-Shift/issues/72) |
| **Epic** | [Enemy Variety](PBI-79-Enemy-Variety) |
| **Pull Request** | _Not opened yet_ |

## User Story
As a **player**, I want a flying enemy that swoops at me, so that threats come from above as well as the ground.

## Tasks
- [ ] Core: BatStats and a brain: hover, notice the player, wind up, swoop toward where the player was, return to hover height
- [ ] Godot: Bat scene that ignores gravity and ledges but not walls
- [ ] Give the swoop a clear wind-up (flash) like the ground enemy's lunge
- [ ] Add the Bat to rift spawn tables (needs spawn points in the air)
- [ ] Unit tests for the brain
- [ ] README changelog bullet

## Acceptance Criteria
- [ ] Bats fly, ignore ledges and are stopped by walls
- [ ] Bats wind up visibly before each swoop
- [ ] A swoop hurts the player on contact, then the bat flies back up
- [ ] Bats spawn in rifts and give Combat XP and loot
- [ ] All tests pass

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
