# PBI #20: Feature: Auto-save in hub

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **Depends on** | [#7 Skill and XP system](PBI-7-Skill-and-XP-system), [#12 Hub bank](PBI-12-Hub-bank), [#19 Gear shop – weapon upgrades](PBI-19-Gear-shop-weapon-upgrades) |
| **GitHub Issue** | [#20](https://github.com/jccampbell3/Project-Shift/issues/20) |

## User Story
As a **player**, I want my progress saved automatically in the hub so that I never lose my levels, bank, or gear.

## Tasks
- [ ] Create a Core `SaveData` model (skills, bank, gear tiers, keep slots)
- [ ] Serialize and deserialize `SaveData` to JSON in Core
- [ ] Write and read the save file from Godot's `user://` folder
- [ ] Auto-save when returning to the hub and after bank or shop actions
- [ ] Load the save on startup, or start fresh if no save exists
- [ ] Unit test a save/load round trip and handling of a missing or corrupted file

## Acceptance Criteria
- [ ] Closing and reopening the game restores skills, bank, gear, and keep slots
- [ ] A missing save starts a new game without errors
- [ ] A corrupted save does not crash the game
- [ ] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
