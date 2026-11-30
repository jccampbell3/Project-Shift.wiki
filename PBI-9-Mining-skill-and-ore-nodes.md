# PBI #9: Feature: Mining skill and ore nodes

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **Depends on** | [#7 Skill and XP system](PBI-7-Skill-and-XP-system), [#11 Limited inventory](PBI-11-Limited-inventory) |
| **GitHub Issue** | [#9](https://github.com/jccampbell3/Project-Shift/issues/9) |
| **Pull Request** | [#43](https://github.com/jccampbell3/Project-Shift/pull/43) (merged 2026-11-29) |

## User Story
As a **player**, I want to mine ore in the overworld so that I can gather resources and train my Mining skill.

## Tasks
- [x] Create a reusable `ResourceNode` scene (placeholder sprite, interact prompt, respawn timer)
- [x] Create an ore node variant
- [x] Add an `interact` input action that gathers from a node over time
- [x] Grant Mining XP and add ore to the inventory when gathering completes
- [x] Scale gather speed by Mining level
- [x] Unit test gather time scaling in Core

## Acceptance Criteria
- [x] Interacting with an ore node gathers ore after a delay
- [x] Gathering grants Mining XP
- [x] A higher Mining level makes gathering faster
- [x] Depleted nodes respawn after a set time
- [x] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
