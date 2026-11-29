# PBI #2: Feature: Player movement

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#30 Core Gameplay](PBI-30-Core-Gameplay) |
| **GitHub Issue** | [#2](https://github.com/jccampbell3/Project-Shift/issues/2) |
| **Pull Request** | [#35](https://github.com/jccampbell3/Project-Shift/pull/35) (merged 2026-11-29) |

## User Story
As a **player**, I want to run and jump smoothly so that I can explore the world and dodge danger.

## Tasks
- [x] Create a `Player` scene (`CharacterBody2D`) with a placeholder rectangle sprite and collision shape
- [x] Implement left/right movement, gravity, and jumping in `Player.cs`
- [x] Put tunable movement stats (speed, jump force, gravity) in a Core `MovementStats` class
- [x] Add input actions (`move_left`, `move_right`, `jump`) to `project.godot`
- [x] Add a `Camera2D` that follows the player
- [x] Unit test `MovementStats` defaults and modifiers

## Acceptance Criteria
- [x] The player moves left and right with keyboard input
- [x] The player can jump only while on the floor and falls with gravity
- [x] The camera follows the player
- [x] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
