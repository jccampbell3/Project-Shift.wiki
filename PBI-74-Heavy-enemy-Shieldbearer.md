# PBI #74: Feature: Heavy enemy (Shieldbearer)

| | |
|---|---|
| **Status** | Open |
| **Type** | Feature |
| **Priority** | Sprint 2 (stretch) |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#74](https://github.com/jccampbell3/Project-Shift/issues/74) |
| **Epic** | [Enemy Variety](PBI-79-Enemy-Variety) |
| **Pull Request** | _Not opened yet_ |

## User Story
As a **player**, I want a slow armoured enemy that blocks hits from the front, so that I need to use the dash and positioning.

## Tasks
- [ ] Core: ShieldbearerStats and a rule that blocks hits coming from the front
- [ ] Godot: Shieldbearer scene that turns slowly to face the player
- [ ] Hits from behind (or after dashing past) deal full damage; blocked hits show a spark and deal none
- [ ] Add it to rift spawn tables
- [ ] Unit tests for the facing and blocking rule
- [ ] README changelog bullet

## Acceptance Criteria
- [ ] Hits from the front are blocked, hits from behind land
- [ ] It turns slowly, so dashing behind it works
- [ ] Shieldbearers spawn in rifts and give XP and loot
- [ ] All tests pass

## Story Points
**3**

_Stretch goal for Sprint 2: done only if the committed items finish first._

---
[← Back to the Product Backlog](Product-Backlog)
