# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of self-contained browser games. Each game is a single HTML file with embedded CSS and JavaScript -- no build tools, no dependencies, no external assets. Open any `.html` file directly in a browser to play.

## What Has Been Built

### tictactoe.html
A two-player Tic Tac Toe game built with DOM elements and CSS Grid.
- 3x3 grid of clickable cells, alternating X and O turns
- Win detection across all 8 lines (rows, columns, diagonals) with pulse animation on winning cells
- Draw detection when all 9 cells are filled
- Score tracker (X wins, O wins, Draws) persists across rounds within the same session
- "New Game" button resets the board but keeps scores
- Dark navy theme (#1a1a2e), red (#e94560) for X, cyan (#a8dadc) for O

### shooter.html
A top-down 2D retro shooter using HTML5 Canvas (800x600) with a `requestAnimationFrame` game loop.

**Game flow:**
- Menu screen with twinkling star field, glowing "RETRO SHOOTER" title, blinking start prompt, controls hint, and high score display
- 5 levels (SECTOR 1 through SECTOR 5 -- FINAL), each with multiple enemy waves of increasing difficulty
- Level complete screen showing points earned and next sector name
- Game over screen with final score, high score comparison, and "NEW HIGH SCORE!" callout
- Victory screen after clearing all 5 sectors

**Player:**
- Moves with arrow keys or WASD (8-directional, normalized diagonal movement, clamped to canvas bounds)
- Aims with mouse cursor, gun barrel rotates independently toward mouse
- Auto-fires on left mouse hold, rate-limited by `shootRate` (0.18s cooldown)
- 5 HP with color-coded health bar (green > yellow > red)
- Invincibility frames (0.8s) after taking damage with blinking visual effect
- Sprite drawn with canvas primitives: helmet with cyan visor, armored body with chest stripe, shoulder pads with rivets, animated bobbing legs/boots, shadow ellipse

**Enemies (two types, configured in `ENEMY_TYPES` object):**
- `tank`: radius 18, speed 55, 6 HP, 150 score -- red rounded-rect body with twin glowing eyes and feet
- `scout`: radius 11, speed 115, 2 HP, 75 score -- orange diamond shape with inner highlight, center dot, and chevron motion trails
- Both rotate to face the player, have HP bars above them, and flash white on hit
- Spawn from random screen edges with a margin of 35px

**Bullets:**
- Spawn from gun tip at 520 speed, radius 4, 1 damage
- Cyan trailing ghost positions (last 6 frames) with fading opacity
- White core circle with cyan glow ring outline
- Culled when 300px outside canvas bounds

**Particles (used for visual effects):**
- Death explosions: 14-22 colored particles + 6 white sparks on enemy kill
- Hit sparks: 5 small white particles on non-lethal hit
- Muzzle flash: 5 tiny yellow particles (0.05-0.12s life) at gun tip on each shot
- Player death: 30 cyan particles
- All particles have velocity drag (0.90 per frame), fade alpha over lifetime, shrink with age

**Level configuration (`LEVELS[]` array):**
- Each level has: `name`, `bgColor`, `accentColor`, `waves[]` (array of `{type, count, interval}`), `spawnDelay` between waves
- Level 1: 10 scouts only
- Level 2: 11 scouts + 2 tanks (13 total)
- Level 3: 14 scouts + 5 tanks (19 total)
- Level 4: 18 scouts + 9 tanks (27 total)
- Level 5: 22 scouts + 15 tanks (37 total)
- Wave spawner drains a `spawnQueue[]` at per-wave interval timing, waits `spawnDelay` between waves
- Level completes when `allWavesSpawned && enemies.length === 0`

**Rendering pipeline (draw order):**
1. Background fill (per-level `bgColor`) + subtle cyan grid lines (48px spacing, 3.5% opacity)
2. Particles (on the "floor")
3. Bullets
4. Enemies (with HP bars)
5. Player (always on top)
6. HUD: health bar (top-left), score counter (top-center), level name (top-right), enemy counter (top-right below level)
7. CRT overlay: horizontal scanlines every 3px at 7% opacity + radial vignette gradient

**Other systems:**
- `InputManager` class: tracks `keys{}` map, `mouseX/Y` (scaled to canvas coords), `mouseDown` for auto-fire, one-frame `mouseClicked` pulse, prevents arrow key page scrolling
- Circle-vs-circle collision: bullet-enemy (bullet dies, enemy takes damage) and enemy-player (contact damage with i-frames)
- State machine: `MENU`, `PLAYING`, `LEVEL_COMPLETE`, `GAME_OVER` with `Game.transition()` method
- High score persisted to `localStorage` under key `retro_shooter_hs`
- Delta-time capped at 50ms to prevent collision tunneling on tab-unfocus resume
- Menu star field: 120 pre-seeded stars with individual blink phase and speed

## Conventions

- All sprites are drawn with Canvas 2D primitives (rects, arcs, paths, roundRect) -- no image assets.
- Visual style: dark backgrounds (#050510), cyan (#00ffff) and red (#e94560) accents, monospace font, CRT scanline/vignette overlay.
- Each game must remain a single self-contained HTML file with zero external dependencies.
- Game canvas is fixed 800x600, centered in viewport with crosshair cursor.
- Canvas has a CRT-style box-shadow glow: `0 0 40px rgba(0,255,255,0.15), 0 0 80px rgba(0,0,50,0.8)`.

## Testing

No test framework. Open the HTML file in a browser and manually verify gameplay. For shooter.html, check: menu renders, movement/aiming/shooting works, enemies spawn and die with particles, levels progress, game over and high score persist across refreshes.

## Git Workflow

Repository is on GitHub at https://github.com/kirianto/ClaudeCodeTest. Branch: `main`. Commit and push after each meaningful change so there is always a safe version to revert to.
