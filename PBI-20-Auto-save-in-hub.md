# PBI #20: Feature: Auto-save in hub

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **Depends on** | [#7 Skill and XP system](PBI-7-Skill-and-XP-system), [#12 Hub bank](PBI-12-Hub-bank), [#19 Gear shop – weapon upgrades](PBI-19-Gear-shop-weapon-upgrades) |
| **GitHub Issue** | [#20](https://github.com/jccampbell3/Project-Shift/issues/20) |
| **Pull Request** | [#53](https://github.com/jccampbell3/Project-Shift/pull/53) (merged 2026-11-29) |

## User Story
As a **player**, I want my progress saved automatically in the hub so that I never lose my levels, bank, or gear.

## Tasks
- [x] Create a Core `SaveData` model (skills, bank, gear tiers, keep slots)
- [x] Serialize and deserialize `SaveData` to JSON in Core
- [x] Write and read the save file from Godot's `user://` folder
- [x] Auto-save when returning to the hub and after bank or shop actions
- [x] Load the save on startup, or start fresh if no save exists
- [x] Unit test a save/load round trip and handling of a missing or corrupted file

## Acceptance Criteria
- [x] Closing and reopening the game restores skills, bank, gear, and keep slots
- [x] A missing save starts a new game without errors
- [x] A corrupted save does not crash the game
- [x] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
