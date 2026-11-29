# PBI #5: Feature: Melee attack

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#30 Core Gameplay](PBI-30-Core-Gameplay) |
| **GitHub Issue** | [#5](https://github.com/jccampbell3/Project-Shift/issues/5) |
| **Pull Request** | [#38](https://github.com/jccampbell3/Project-Shift/pull/38) (merged 2026-11-29) |

## User Story
As a **player**, I want to swing a melee attack so that I can fight enemies.

## Tasks
- [x] Add an `attack` input action
- [x] Add an attack hitbox (`Area2D`) that is active briefly during the swing and is aimed with the mouse
- [x] Add a placeholder sword rectangle with a short swing animation, with the hitbox sized to match the sword
- [x] Add an attack cooldown
- [x] Apply damage to anything with a `Health` component the hitbox touches
- [x] Put damage and cooldown values in a Core `MeleeStats` class with unit tests

## Acceptance Criteria
- [x] Pressing attack damages an enemy in range in the direction the player aims with the mouse
- [x] An enemy is hit at most once per swing
- [x] The player cannot attack again until the cooldown ends
- [x] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
