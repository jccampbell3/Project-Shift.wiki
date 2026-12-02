# PBI #71: Feature: Ranged enemy (Spitter)

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#71](https://github.com/jccampbell3/Project-Shift/issues/71) |
| **Epic** | [Enemy Variety](PBI-79-Enemy-Variety) |
| **Pull Request** | [#83](https://github.com/jccampbell3/Project-Shift/pull/83) (merged 2026-12-02) |
| **Closed** | 2026-12-02 (closed by PR [#83](https://github.com/jccampbell3/Project-Shift/pull/83)) |

## User Story
As a **player**, I want an enemy that attacks from range, so that I have to move and dodge instead of only trading hits.

## Tasks
- [x] Core: SpitterStats and a brain that keeps a preferred distance, aims and fires on a cooldown
- [x] Core: an arcing enemy projectile (gravity) that damages the player once and stops at walls
- [x] Godot: Spitter scene with its own art or tint, health and loot
- [x] Godot: enemy projectile scene; dash invulnerability avoids it
- [x] Add the Spitter to rift spawn tables
- [x] Unit tests for the brain and the projectile
- [x] README changelog bullet

## Acceptance Criteria
- [x] The Spitter backs away when the player is too close and shoots when in range
- [x] Its projectiles arc, hurt the player once and stop at walls
- [x] Dashing through a projectile does no damage
- [x] Spitters spawn in rifts and give Combat XP and loot like other enemies
- [x] All tests pass

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
