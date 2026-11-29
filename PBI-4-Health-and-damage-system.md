# PBI #4: Feature: Health and damage system

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 2 |
| **Epic** | [#30 Core Gameplay](PBI-30-Core-Gameplay) |
| **GitHub Issue** | [#4](https://github.com/jccampbell3/Project-Shift/issues/4) |
| **Pull Request** | [#37](https://github.com/jccampbell3/Project-Shift/pull/37) (merged 2026-11-29) |

## User Story
As a **player**, I want health that goes down when I'm hurt and a clear death state so that combat has stakes.

## Tasks
- [x] Create a Core `Health` class with current/max health, `TakeDamage`, `Heal`, and `IsDead`
- [x] Clamp health between 0 and max
- [x] Raise `Damaged` and `Died` events
- [x] Unit test damage, healing, clamping, and death

## Acceptance Criteria
- [x] Health never goes below 0 or above max
- [x] `Died` fires exactly once when health reaches 0
- [x] Healing a dead entity does nothing
- [x] `dotnet test` passes with tests covering all of the above

## Story Points
**2**

---
[← Back to the Product Backlog](Product-Backlog)
