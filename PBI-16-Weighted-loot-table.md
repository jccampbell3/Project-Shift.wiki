# PBI #16: Feature: Weighted loot table

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#32 Economy](PBI-32-Economy) |
| **GitHub Issue** | [#16](https://github.com/jccampbell3/Project-Shift/issues/16) |
| **Pull Request** | [#49](https://github.com/jccampbell3/Project-Shift/pull/49) (merged 2026-11-29) |

## User Story
As a **player**, I want random rewards where great items are rare so that every boss kill is exciting.

## Tasks
- [x] Create a Core `LootTable` of entries with item, quantity range, and weight
- [x] Implement a seeded `Roll` that picks entries by weight
- [x] Define the mini-boss loot table, including one very rare high-value item
- [x] Design it so enemy drops can reuse the same table type
- [x] Unit test weighted selection and drop rates with a fixed seed

## Acceptance Criteria
- [x] Rolling picks entries according to their weights
- [x] Over 10,000 seeded rolls, each entry's drop rate is within ±1% of its expected rate
- [x] The rare item has a drop chance of 2% or less
- [x] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
