# PBI #18: Feature: Death penalty and keep slot

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#33 Rifts](PBI-33-Rifts) |
| **Depends on** | [#4 Health and damage system](PBI-4-Health-and-damage-system), [#7 Skill and XP system](PBI-7-Skill-and-XP-system), [#11 Limited inventory](PBI-11-Limited-inventory) |
| **GitHub Issue** | [#18](https://github.com/jccampbell3/Project-Shift/issues/18) |
| **Pull Request** | [#51](https://github.com/jccampbell3/Project-Shift/pull/51) (merged 2026-11-29) |

## User Story
As a **player**, I want dying in a rift to cost me something, with a few protected slots, so that runs feel risky but not hopeless.

## Tasks
- [x] Create a Core `KeepSlots` container with **3 slots** that can hold **any item**
- [x] Implement a Core `DeathPenalty` that clears the inventory (except keep slots) and removes **30% of XP toward the next level** for each skill
- [x] Return the player to the hub with full health after death
- [x] Add a simple way to move items into and out of keep slots
- [x] Unit test the XP loss math, keep slot protection, and that a level is never lost

## Acceptance Criteria
- [x] Dying in a rift clears all inventory items except those in the 3 keep slots
- [x] Each skill loses exactly 30% of its XP progress toward the next level (rounded down)
- [x] A skill never drops a level because of the death penalty
- [x] Banked items are unaffected
- [x] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
