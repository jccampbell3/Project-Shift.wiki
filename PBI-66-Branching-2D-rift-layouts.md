# PBI #66: Feature: Branching 2D rift layouts

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 8 |
| **GitHub Issue** | [#66](https://github.com/jccampbell3/Project-Shift/issues/66) |
| **Epic** | [Rift Expansion](PBI-78-Rift-Expansion) |
| **Pull Request** | [#81](https://github.com/jccampbell3/Project-Shift/pull/81) (merged 2026-12-01) |
| **Closed** | 2026-12-01 (closed by PR [#81](https://github.com/jccampbell3/Project-Shift/pull/81)) |

## User Story
As a **player**, I want rifts that branch up, down and sideways with side rooms to find, so that every run explores a different shape instead of the same straight line.

## Tasks
- [x] Research and pick a layout approach (room graph on a grid) and note the choice in the PR
- [x] Core: replace the single-line layout with a grid-based room graph: rooms have a cell position and doors on any of their four sides
- [x] Core: generate a main path from the start room to the boss room that can turn up, down, left and right
- [x] Core: add 1-3 side branches off the main path that end in dead-end rooms (treasure or resources)
- [x] Core: validate every layout (all rooms reachable, no overlapping cells, exactly one start and one boss room, seed gives the same layout)
- [x] Core: room definitions describe which sides have doors, so chunks only connect where they line up
- [x] Godot: place room chunks by grid cell (X and Y) and connect doors with open walls; seal unused door sides
- [x] Godot: make vertical connections climbable or droppable so every door can be used both ways
- [x] Keep the existing exits (before the boss and after the boss) and the special rift (no boss) working
- [x] Unit tests for the generator, validator and seeds; a headless check that a walk bot or teleport check can reach every room
- [x] README changelog bullet

## Acceptance Criteria
- [x] A rift layout can go up, down, left and right, not only left to right
- [x] Each rift has 1-3 side branches that end in dead-end rooms
- [x] Every room in a generated rift is reachable from the start, and the boss room is always reachable
- [x] No two rooms overlap, and unused door sides are sealed so the player can't fall out of the map
- [x] The same seed always gives the same layout
- [x] Exits before and after the boss, the boss lock and special rifts still work
- [x] Unit tests cover generation and validation over many seeds, and all tests pass

## Story Points
**8**

---
[← Back to the Product Backlog](Product-Backlog)
