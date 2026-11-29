# PBI #11: Feature: Limited inventory

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#32 Economy](PBI-32-Economy) |
| **GitHub Issue** | [#11](https://github.com/jccampbell3/Project-Shift/issues/11) |

## User Story
As a **player**, I want an inventory with limited space so that I have to choose what to carry and what to bank.

## Tasks
- [ ] Create a Core `Item` definition (id, name, max stack size)
- [ ] Create a Core `Inventory` with a fixed slot count, stacking, add, remove, and an `IsFull` check
- [ ] Return the leftover amount when an add doesn't fully fit
- [ ] Make slot count adjustable for future bag upgrades
- [ ] Unit test stacking, overflow, removal, and full-inventory behavior

## Acceptance Criteria
- [ ] Items stack up to their max stack size
- [ ] Adding to a full inventory is rejected and reports what didn't fit
- [ ] The slot count can be increased at runtime
- [ ] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
