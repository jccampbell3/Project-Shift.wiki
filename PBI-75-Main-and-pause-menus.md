# PBI #75: Feature: Main and pause menus

| | |
|---|---|
| **Status** | Open |
| **Type** | Feature |
| **Priority** | Sprint 2 |
| **Sprint** | Sprint 2 – Rifts, Enemies & Story |
| **Story Points** | 3 |
| **GitHub Issue** | [#75](https://github.com/jccampbell3/Project-Shift/issues/75) |
| **Epic** | [Game Shell & Story](PBI-80-Game-Shell-Story) |
| **Pull Request** | _Not opened yet_ |

## User Story
As a **player**, I want a title screen and a pause menu, so that the game starts and stops like a finished game.

## Tasks
- [ ] Main menu scene: title, New Game, Continue (only when a save exists), Quit
- [ ] New Game asks for confirmation when a save already exists, then starts fresh
- [ ] Make the main menu the first scene, loading into the hub
- [ ] Pause menu on Esc (when no other panel is open): Resume, Controls, Quit to Menu; the game is paused while it is open
- [ ] Controls screen lists every key
- [ ] Save before quitting to the menu (not inside a rift, same as today)
- [ ] README controls and changelog

## Acceptance Criteria
- [ ] The game opens on a main menu
- [ ] Continue loads the existing save; New Game starts fresh after confirming
- [ ] Esc pauses the game and opens the pause menu; Resume continues
- [ ] Quit to Menu returns to the main menu without losing hub progress
- [ ] The controls screen matches the README

## Story Points
**3**

---
[← Back to the Product Backlog](Product-Backlog)
