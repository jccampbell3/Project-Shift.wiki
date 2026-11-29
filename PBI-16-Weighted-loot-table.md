# PBI #16: Feature: Weighted loot table

| | |
|---|---|
| **Status** | Not started |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#32 Economy](PBI-32-Economy) |
| **GitHub Issue** | [#16](https://github.com/jccampbell3/Project-Shift/issues/16) |

## User Story
As a **player**, I want random rewards where great items are rare so that every boss kill is exciting.

## Tasks
- [ ] Create a Core `LootTable` of entries with item, quantity range, and weight
- [ ] Implement a seeded `Roll` that picks entries by weight
- [ ] Define the mini-boss loot table, including one very rare high-value item
- [ ] Design it so enemy drops can reuse the same table type
- [ ] Unit test weighted selection and drop rates with a fixed seed

## Acceptance Criteria
- [ ] Rolling picks entries according to their weights
- [ ] Over 10,000 seeded rolls, each entry's drop rate is within ±1% of its expected rate
- [ ] The rare item has a drop chance of 2% or less
- [ ] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
