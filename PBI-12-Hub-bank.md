# PBI #12: Feature: Hub bank

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#32 Economy](PBI-32-Economy) |
| **Depends on** | [#11 Limited inventory](PBI-11-Limited-inventory) |
| **GitHub Issue** | [#12](https://github.com/jccampbell3/Project-Shift/issues/12) |

## User Story
As a **player**, I want a bank in the hub so that I can store items safely before entering a rift.

## Tasks
- [ ] Create a Core `Bank` (large or unlimited storage) with deposit and withdraw
- [ ] Add a bank object in the hub the player can interact with
- [ ] Build a simple placeholder UI to move items between inventory and bank
- [ ] Unit test deposit and withdraw, including withdrawing into a full inventory

## Acceptance Criteria
- [ ] The player can deposit inventory items into the bank and withdraw them
- [ ] Withdrawing into a full inventory leaves the leftover items in the bank
- [ ] Banked items are not affected by death
- [ ] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
