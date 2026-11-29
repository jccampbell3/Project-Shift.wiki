# PBI #6: Feature: Basic enemy

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 5 |
| **Epic** | [#30 Core Gameplay](PBI-30-Core-Gameplay) |
| **GitHub Issue** | [#6](https://github.com/jccampbell3/Project-Shift/issues/6) |
| **Pull Request** | [#39](https://github.com/jccampbell3/Project-Shift/pull/39) (merged 2026-11-29) |

## User Story
As a **player**, I want enemies that patrol and fight back so that exploring rifts is dangerous and rewarding.

## Tasks
- [x] Create an `Enemy` scene with a placeholder sprite, collision, and `Health`
- [x] Implement patrol behavior that turns around at walls and ledges
- [x] Damage the player on contact, with brief invulnerability after being hit
- [x] Remove the enemy and spawn a loot drop when it dies
- [x] Show a simple flash when the enemy takes damage

## Acceptance Criteria
- [x] Enemies patrol without falling off ledges
- [x] Touching an enemy damages the player
- [x] The player cannot be damaged again during the invulnerability window
- [x] An enemy dies when its health reaches 0 and leaves a drop

## Story Points
**5**

---
[← Back to the Product Backlog](Product-Backlog)
