# PBI #77: Feature: Mini tutorial

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#77](https://github.com/jccampbell3/Project-Shift/issues/77) |
| **Epic** | [Game Shell & Story](PBI-80-Game-Shell-Story) |
| **Pull Request** | [#87](https://github.com/jccampbell3/Project-Shift/pull/87) (merged 2026-12-02) |
| **Closed** | 2026-12-02 (closed by PR [#87](https://github.com/jccampbell3/Project-Shift/pull/87)) |

## User Story
As a **new player**, I want a few short prompts that teach the controls, so that I can start playing without reading the README.

## Tasks
- [x] Core: tutorial steps (move, jump, attack, dash, interact, open details with Tab) that complete when the action is done
- [x] Show one prompt at a time on the HUD, ticking off each step
- [x] Starts on a new game after the intro; can be skipped
- [x] Save that the tutorial is finished so it never shows again
- [x] Unit tests for step completion and skipping
- [x] README changelog bullet

## Acceptance Criteria
- [x] A new game shows the tutorial prompts one at a time
- [x] Each prompt completes when the player does that action
- [x] The tutorial can be skipped
- [x] Once finished or skipped it never shows again, even after reloading
- [x] All tests pass

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
