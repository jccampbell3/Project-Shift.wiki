# PBI #68: Feature: Rift modifiers

| | |
|---|---|
| **Status** | Open |
| **Type** | Feature |
| **Priority** | Sprint 2 (stretch) |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#68](https://github.com/jccampbell3/Project-Shift/issues/68) |
| **Epic** | [Rift Expansion](PBI-78-Rift-Expansion) |
| **Pull Request** | _Not opened yet_ |

## User Story
As a **player**, I want each rift to sometimes roll special rules, so that runs feel different and I can choose risk for reward.

## Tasks
- [ ] Core: RiftModifier list with rules: Swarming (more enemies), Rich Veins (more resource nodes), Fragile (player takes 25% more damage, better loot), Darkness (smaller light radius)
- [ ] Core: roll 0-2 modifiers per rift from the rift seed, with no duplicates
- [ ] Godot: apply each modifier's effect in the rift
- [ ] Show the rolled modifiers on the rift banner when entering
- [ ] Unit tests for rolling and effects
- [ ] README changelog bullet

## Acceptance Criteria
- [ ] Each rift rolls 0-2 different modifiers from its seed
- [ ] Each modifier's effect works in the rift
- [ ] The modifiers are shown when entering the rift
- [ ] All tests pass

## Story Points
**3**

_Stretch goal for Sprint 2: done only if the committed items finish first._

---
[← Back to the Product Backlog](Product-Backlog)
