# PBI #9: Feature: Mining skill and ore nodes

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#31 Progression](PBI-31-Progression) |
| **Depends on** | [#7 Skill and XP system](PBI-7-Skill-and-XP-system), [#11 Limited inventory](PBI-11-Limited-inventory) |
| **GitHub Issue** | [#9](https://github.com/jccampbell3/Project-Shift/issues/9) |

## User Story
As a **player**, I want to mine ore in the overworld so that I can gather resources and train my Mining skill.

## Tasks
- [ ] Create a reusable `ResourceNode` scene (placeholder sprite, interact prompt, respawn timer)
- [ ] Create an ore node variant
- [ ] Add an `interact` input action that gathers from a node over time
- [ ] Grant Mining XP and add ore to the inventory when gathering completes
- [ ] Scale gather speed by Mining level
- [ ] Unit test gather time scaling in Core

## Acceptance Criteria
- [ ] Interacting with an ore node gathers ore after a delay
- [ ] Gathering grants Mining XP
- [ ] A higher Mining level makes gathering faster
- [ ] Depleted nodes respawn after a set time
- [ ] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
