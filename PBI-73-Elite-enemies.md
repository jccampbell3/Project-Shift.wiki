# PBI #73: Feature: Elite enemies

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#73](https://github.com/jccampbell3/Project-Shift/issues/73) |
| **Epic** | [Enemy Variety](PBI-79-Enemy-Variety) |
| **Pull Request** | [#85](https://github.com/jccampbell3/Project-Shift/pull/85) (merged 2026-12-02) |
| **Closed** | 2026-12-02 (closed by PR [#85](https://github.com/jccampbell3/Project-Shift/pull/85)) |

## User Story
As a **player**, I want rare elite versions of enemies with special traits, so that fights stay surprising and worth the risk.

## Tasks
- [x] Core: elite affixes: Swift (faster), Tough (double health), Explosive (bursts on death, hurting nearby), Vampiric (heals when it hits)
- [x] Core: a small elite chance per spawn (about 10%), one affix each, from the spawn seed
- [x] Elites glow, show their affix name, and give bonus XP and an extra loot roll
- [x] Works for every regular enemy type (walker, Spitter, Bat)
- [x] Unit tests for rolling and each affix
- [x] README changelog bullet

## Acceptance Criteria
- [x] About 1 in 10 spawned enemies is an elite with one affix
- [x] Each affix changes the enemy as described
- [x] Elites are easy to spot and show their affix
- [x] Elites give more XP and loot than normal enemies
- [x] All tests pass

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
