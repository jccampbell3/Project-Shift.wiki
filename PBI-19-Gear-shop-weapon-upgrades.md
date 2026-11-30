# PBI #19: Feature: Gear shop – weapon upgrades

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Required (Dec 7) |
| **Sprint** | Sprint 1 – Playable Loop |
| **Story Points** | 3 |
| **Epic** | [#32 Economy](PBI-32-Economy) |
| **Depends on** | [#5 Melee attack](PBI-5-Melee-attack), [#11 Limited inventory](PBI-11-Limited-inventory) |
| **GitHub Issue** | [#19](https://github.com/jccampbell3/Project-Shift/issues/19) |
| **Pull Request** | [#52](https://github.com/jccampbell3/Project-Shift/pull/52) (merged 2026-11-29) |

## User Story
As a **player**, I want to spend resources on better weapons so that my grinding pays off in combat.

## Tasks
- [x] Create a Core `Shop` with upgrade tiers, costs, and a `TryPurchase` that checks and spends resources
- [x] Define weapon tiers that raise melee damage
- [x] Add a shop object in the hub with a placeholder purchase UI
- [x] Design the shop so armor, tool, and bag upgrades ([#23 Gear shop – armor, tool, and bag upgrades](PBI-23-Gear-shop-armor-tool-and-bag-upgrades)) can be added without changes to `Shop`
- [x] Unit test purchasing, insufficient resources, and max tier

## Acceptance Criteria
- [x] The player can buy the next weapon tier if they have enough resources
- [x] Resources are deducted only on a successful purchase
- [x] A purchased weapon tier increases melee damage
- [x] The final tier cannot be upgraded further
- [x] `dotnet test` passes

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
