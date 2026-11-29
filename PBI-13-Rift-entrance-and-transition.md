# PBI #13: Feature: Rift entrance and transition

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#33 Rifts](PBI-33-Rifts) |
| **Depends on** | [#3 Hub overworld](PBI-3-Hub-overworld) |
| **GitHub Issue** | [#13](https://github.com/jccampbell3/Project-Shift/issues/13) |

## User Story
As a **player**, I want to find a rift in the hub and step into it so that I can shift into a dangerous rift level.

## Tasks
- [ ] Create a `Rift` scene in the hub with a placeholder visual and interact prompt
- [ ] Create a `SceneTransition` service that swaps between hub and rift scenes with a fade
- [ ] Keep player state (skills, inventory) across the transition
- [ ] Return the player to the hub at the rift's location when a rift exit is used

## Acceptance Criteria
- [ ] Interacting with a rift loads a rift level
- [ ] Using a rift exit returns the player to the hub next to the rift
- [ ] Skills and inventory are unchanged by the transition

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
