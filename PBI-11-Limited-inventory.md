# PBI #11: Feature: Limited inventory

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#32 Economy](PBI-32-Economy) |
| **GitHub Issue** | [#11](https://github.com/jccampbell3/Project-Shift/issues/11) |
| **Pull Request** | [#42](https://github.com/jccampbell3/Project-Shift/pull/42) (merged 2026-11-29) |

## User Story
As a **player**, I want an inventory with limited space so that I have to choose what to carry and what to bank.

## Tasks
- [x] Create a Core `Item` definition (id, name, max stack size)
- [x] Create a Core `Inventory` with a fixed slot count, stacking, add, remove, and an `IsFull` check
- [x] Return the leftover amount when an add doesn't fully fit
- [x] Make slot count adjustable for future bag upgrades
- [x] Unit test stacking, overflow, removal, and full-inventory behavior

## Acceptance Criteria
- [x] Items stack up to their max stack size
- [x] Adding to a full inventory is rejected and reports what didn't fit
- [x] The slot count can be increased at runtime
- [x] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
