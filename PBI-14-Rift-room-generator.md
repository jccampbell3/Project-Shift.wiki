# PBI #14: Feature: Rift room generator

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 5 |
| **Epic** | [#33 Rifts](PBI-33-Rifts) |
| **GitHub Issue** | [#14](https://github.com/jccampbell3/Project-Shift/issues/14) |
| **Pull Request** | [#47](https://github.com/jccampbell3/Project-Shift/pull/47) (merged 2026-11-29) |

## User Story
As a **player**, I want each rift to have a different layout so that every run feels fresh.

## Tasks
- [x] Create a Core `RoomDefinition` describing each room chunk (id, entry/exit heights, tags such as `start`, `boss`, `exit`)
- [x] Create a Core `RiftGenerator` that builds a seeded, random left-to-right sequence: start, middle rooms, pre-boss exit, boss, post-boss exit
- [x] Only join rooms whose exit and entry heights match
- [x] Unit test that the same seed gives the same layout and that every generated layout is completable

## Acceptance Criteria
- [x] Every generated rift starts with a start room and contains an exit before the boss, the boss room, and an exit after it
- [x] The same seed always produces the same rift
- [x] Tests generate at least 1,000 seeds and every layout is valid
- [x] `dotnet test` passes

## Story Points
**5**

---
[← Back to the Product Backlog](Product-Backlog)
