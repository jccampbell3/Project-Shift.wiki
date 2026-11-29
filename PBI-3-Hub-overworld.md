# PBI #3: Feature: Hub overworld

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#30 Core Gameplay](PBI-30-Core-Gameplay) |
| **GitHub Issue** | [#3](https://github.com/jccampbell3/Project-Shift/issues/3) |
| **Pull Request** | [#36](https://github.com/jccampbell3/Project-Shift/pull/36) (merged 2026-11-29) |

## User Story
As a **player**, I want a small explorable hub area so that I have a home base to gather resources, bank items, and find rifts.

## Tasks
- [x] Create a `Hub` scene with placeholder ground, platforms, and boundaries
- [x] Place the player spawn point
- [x] Add marker locations for future rift, bank, and shop placement
- [x] Create an `AreaLoader` so additional overworld areas can be added later without rewriting the hub
- [x] Set `Hub.tscn` as the scene the game starts in

## Acceptance Criteria
- [x] The game starts in the hub with the player spawned
- [x] The player can walk and jump across the whole hub without falling out of the world
- [x] A new area can be added by creating a scene and registering it with `AreaLoader` (documented in the PR)

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
