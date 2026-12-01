# PBI #71: Feature: Ranged enemy (Spitter)

| | |
|---|---|
| **Status** | Open |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#71](https://github.com/jccampbell3/Project-Shift/issues/71) |
| **Epic** | [Enemy Variety](PBI-79-Enemy-Variety) |
| **Pull Request** | _Not opened yet_ |

## User Story
As a **player**, I want an enemy that attacks from range, so that I have to move and dodge instead of only trading hits.

## Tasks
- [ ] Core: SpitterStats and a brain that keeps a preferred distance, aims and fires on a cooldown
- [ ] Core: an arcing enemy projectile (gravity) that damages the player once and stops at walls
- [ ] Godot: Spitter scene with its own art or tint, health and loot
- [ ] Godot: enemy projectile scene; dash invulnerability avoids it
- [ ] Add the Spitter to rift spawn tables
- [ ] Unit tests for the brain and the projectile
- [ ] README changelog bullet

## Acceptance Criteria
- [ ] The Spitter backs away when the player is too close and shoots when in range
- [ ] Its projectiles arc, hurt the player once and stop at walls
- [ ] Dashing through a projectile does no damage
- [ ] Spitters spawn in rifts and give Combat XP and loot like other enemies
- [ ] All tests pass

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
