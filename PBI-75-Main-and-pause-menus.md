# PBI #75: Feature: Main and pause menus

| | |
|---|---|
| **Status** | Done |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#75](https://github.com/jccampbell3/Project-Shift/issues/75) |
| **Epic** | [Game Shell & Story](PBI-80-Game-Shell-Story) |
| **Pull Request** | [#86](https://github.com/jccampbell3/Project-Shift/pull/86) (merged 2026-12-02) |
| **Closed** | 2026-12-02 (closed by PR [#86](https://github.com/jccampbell3/Project-Shift/pull/86)) |

## User Story
As a **player**, I want a title screen and a pause menu, so that the game starts and stops like a finished game.

## Tasks
- [x] Main menu scene: title, New Game, Continue (only when a save exists), Quit
- [x] New Game asks for confirmation when a save already exists, then starts fresh
- [x] Make the main menu the first scene, loading into the hub
- [x] Pause menu on Esc (when no other panel is open): Resume, Controls, Quit to Menu; the game is paused while it is open
- [x] Controls screen lists every key
- [x] Save before quitting to the menu (not inside a rift, same as today)
- [x] README controls and changelog

## Acceptance Criteria
- [x] The game opens on a main menu
- [x] Continue loads the existing save; New Game starts fresh after confirming
- [x] Esc pauses the game and opens the pause menu; Resume continues
- [x] Quit to Menu returns to the main menu without losing hub progress
- [x] The controls screen matches the README

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
