# PBI #59: Tech Debt: Remove test starting coins

| | |
|---|---|
| **Status** | Done |
| **Type** | Tech Debt |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 1 |
| **GitHub Issue** | [#59](https://github.com/jccampbell3/Project-Shift/issues/59) |
| **Pull Request** | [#60](https://github.com/jccampbell3/Project-Shift/pull/60) (merged 2026-11-30) |
| **Closed** | 2026-11-30 (closed by PR [#60](https://github.com/jccampbell3/Project-Shift/pull/60)) |

## User Story
As a **player**, I want a new game to start with an empty inventory so that coins and upgrades are earned through play, not handed out by a leftover test setting.

## Tasks
- [x] Move the new-game starting coins out of `GameState` into a Core setting so it can be unit tested
- [x] Set the starting coins to 0 and remove the "Test start" message
- [x] Add a unit test that a new game starts with no coins
- [x] Add a README changelog bullet saying the test coins were removed
- [x] Fix `AreaMapTests.Parse_HandlesWindowsLineEndings`, which fails when Git checks the test file out with Windows line endings (found while running the tests)

## Acceptance Criteria
- [x] A brand-new game (no save file) starts with 0 coins in the inventory
- [x] Loading an existing save is unchanged
- [x] `dotnet test` passes

## Story Points
**1**

---
[← Back to the Product Backlog](Product-Backlog)
