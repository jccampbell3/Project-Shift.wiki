# PBI #64: Feature: Game feel touch-ups

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Polish (before Sprint 2) |
| **Sprint** | None (done before Sprint 2 was created) |
| **Story Points** | 5 |
| **GitHub Issue** | [#64](https://github.com/jccampbell3/Project-Shift/issues/64) |
| **Pull Request** | [#65](https://github.com/jccampbell3/Project-Shift/pull/65) (merged 2026-12-01) |
| **Closed** | 2026-12-01 (closed by PR [#65](https://github.com/jccampbell3/Project-Shift/pull/65)) |

## User Story
As a **player**, I want movement and combat to feel faster and more responsive, and the screen less cluttered, so that fighting through rifts is more fun.

## Tasks
- [x] Raise movement speed by 7% across the board: player run speed (300 -> 321), climbing (170/120 -> 182/128), enemy patrol speed (60 -> 64, and every enemy variant) and boss charge speed (420 -> 449)
- [x] Make the melee sword reach much longer (48 px -> 80 px)
- [x] Fire a small sword wave from the sword tip on every swing (half damage, one target, about 120 px)
- [x] Cut the dash cooldown (0.8 s -> 0.3 s); Rift Boots still shorten it by 25%
- [x] Add a double jump
- [x] Make the player invulnerable during a dash (0.25 s)
- [x] Remove the ranged shot cooldown
- [x] Give regular enemies an aggro range: notice within 250 px, chase at 1.6x, wind up (red glow) and lunge for 15 damage, then rest
- [x] Show only health and ability timers on the HUD by default; Tab toggles skills, inventory and keep slots
- [x] Unit tests for the Core changes and a README changelog bullet
- [x] Fix the player getting stuck inside the east hub ledge when returning from a rift or the Echo Caves (found in play-testing)
- [x] Let H work in the hub as a free unstuck back to the hub spawn (requested in play-testing)

## Acceptance Criteria
- [x] Player, climbing, enemy and boss speeds are 7% higher than before
- [x] Sword reach is about 80 px
- [x] Every swing fires a short-range sword wave that deals half damage and stops at its range or a wall
- [x] The dash cooldown is 0.3 s (0.225 s with Rift Boots)
- [x] The player can jump once more in the air, and the extra jump resets on landing
- [x] The player takes no damage while dashing
- [x] Ranged shots have no cooldown
- [x] Regular enemies chase the player inside their aggro range and attack with a telegraphed lunge
- [x] Only health and ability timers show by default. Tab toggles the other HUD panels
- [x] All unit tests pass (1098)

## Notes
- New Core classes: `AirJumps`, `SwordWave`, `EnemyAggro`, `HudToggle`; new Godot `SafeSpot` keeps hub and area placements out of solid ground.
- A headless game check (31 checks) caught a stack overflow when pressing Tab, fixed before the PR. A second check (14 checks) covered the stuck fix and the unstuck.

## Story Points
**5**

---
[← Back to the Product Backlog](Product-Backlog)
