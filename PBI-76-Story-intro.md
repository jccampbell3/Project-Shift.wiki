# PBI #76: Feature: Story intro

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 5 |
| **GitHub Issue** | [#76](https://github.com/jccampbell3/Project-Shift/issues/76) |
| **Epic** | [Game Shell & Story](PBI-80-Game-Shell-Story) |
| **Pull Request** | [#88](https://github.com/jccampbell3/Project-Shift/pull/88) (merged 2026-12-04) |
| **Closed** | 2026-12-04 (closed by PR [#88](https://github.com/jccampbell3/Project-Shift/pull/88)) |

## User Story
As a **player**, I want a short intro and a character who explains the rifts, so that I know why I am here and what to do first.

## Tasks
- [x] Write a short intro (4-6 text panels): who the player is, why the rifts opened, and what the Shift is
- [x] Show the intro once on a new game (skippable), before arriving in the hub
- [x] Core: a small dialogue system (lines with a speaker, advance with E or click, done event)
- [x] Add a Warden NPC in the hub with dialogue that gives the first goal (enter a rift and beat its guardian)
- [x] The Warden says something different after the first boss is beaten (saved as a story flag)
- [x] Save story progress (intro seen, first boss beaten) in the save file
- [x] Unit tests for the dialogue system and story flags
- [x] README changelog bullet

## Acceptance Criteria
- [x] A new game shows the intro once, and it can be skipped
- [x] The Warden in the hub talks to the player with E and gives the first goal
- [x] After beating a boss, the Warden's dialogue changes
- [x] Story progress is saved and loaded
- [x] All tests pass

## Story Points
**5**

---
[← Back to the Product Backlog](Product-Backlog)
