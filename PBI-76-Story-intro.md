# PBI #76: Feature: Story intro

| | |
|---|---|
| **Status** | Open |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 5 |
| **GitHub Issue** | [#76](https://github.com/jccampbell3/Project-Shift/issues/76) |
| **Epic** | [Game Shell & Story](PBI-80-Game-Shell-Story) |
| **Pull Request** | _Not opened yet_ |

## User Story
As a **player**, I want a short intro and a character who explains the rifts, so that I know why I am here and what to do first.

## Tasks
- [ ] Write a short intro (4-6 text panels): who the player is, why the rifts opened, and what the Shift is
- [ ] Show the intro once on a new game (skippable), before arriving in the hub
- [ ] Core: a small dialogue system (lines with a speaker, advance with E or click, done event)
- [ ] Add a Warden NPC in the hub with dialogue that gives the first goal (enter a rift and beat its guardian)
- [ ] The Warden says something different after the first boss is beaten (saved as a story flag)
- [ ] Save story progress (intro seen, first boss beaten) in the save file
- [ ] Unit tests for the dialogue system and story flags
- [ ] README changelog bullet

## Acceptance Criteria
- [ ] A new game shows the intro once, and it can be skipped
- [ ] The Warden in the hub talks to the player with E and gives the first goal
- [ ] After beating a boss, the Warden's dialogue changes
- [ ] Story progress is saved and loaded
- [ ] All tests pass

## Story Points
**5**

---
[← Back to the Product Backlog](Product-Backlog)
