# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No build, no dependencies, no package.json, no tests, no linter. The README and UI strings are in Spanish; keep that convention for user-facing text.

## Running

Open `index.html` directly, or serve statically (e.g. `python -m http.server 8000`) and visit `http://localhost:8000`. There is no test suite; verify changes by playing in the browser.

## Architecture

Everything lives in `game.js` (loaded by `index.html`, styled by `style.css`) as global script-scope state — no modules, no classes.

- **State**: module-level `let` variables (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`, ...) reset by `init()`. `init()` is also the restart handler.
- **Board**: `ROWS × COLS` matrix of `0` or a piece-type index 1–7. The same index selects the shape in `PIECES` and the color in `COLORS` (index 0 is `null` in both arrays, so they must stay aligned).
- **Piece lifecycle**: `spawn()` promotes `next` to `current`, rolls a new `next`, and calls `endGame()` if the spawn collides. `lockPiece()` = `merge()` → `clearLines()` → `spawn()`. Both `hardDrop`, `softDrop` and the `loop` gravity step funnel into `lockPiece()`.
- **Loop**: `requestAnimationFrame` `loop()` accumulates `dropAccum` and applies gravity once `dropInterval` is exceeded. Pause/game over work by `cancelAnimationFrame(animId)`; unpausing restarts `loop` manually and resets `lastTime`. Input is handled in a single `keydown` listener (not in the loop).
- **Rotation**: `rotateCW` + simple horizontal-only kick list `[0,-1,1,-2,2]` in `tryRotate` (not SRS).
- **Scoring/speed**: `LINE_SCORES[cleared] * level`; hard drop +2/cell, soft drop +1/cell; level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`.
- **Rendering**: `draw()` repaints the board, ghost (alpha 0.2 via `ghostY()`), and current piece each frame; `drawNext()` renders into the separate 120×120 `#next-canvas` and only runs on `spawn()`.

## Gotchas

- Changing `COLS`, `ROWS`, or `BLOCK` requires manually updating the `width`/`height` attributes of `<canvas id="board">` in `index.html` (`COLS*BLOCK` × `ROWS*BLOCK`).
- `drawNext()` assumes a 4×4 cell area with a fixed 30px block size inside the 120×120 canvas.
- The README's "Controles" table doesn't mention `X` in the in-page controls list, but `X` and `ArrowUp` both rotate (see the `keydown` handler).
