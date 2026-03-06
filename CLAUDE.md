# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the project

Open `tictactoe.html` directly in a browser:

```bash
cd "c:\Users\danis\Documents\Claude Workspace" && start "tictactoe.html"
```

No build step, bundler, or local server is needed — it's a single self-contained HTML file.

## Git workflow

Always commit changes and push to GitHub after completing any feature or fix:

```bash
git add <file>
git commit -m "short description of change"
git push
```

Remote: `https://github.com/ChefDani/claude-workspace`

## Architecture

Everything lives in `tictactoe.html` — HTML structure, CSS, and JavaScript are all inline in one file. There are no external dependencies or frameworks.

**Game logic (JavaScript):**
- `board` — flat 9-element array representing the grid (`''`, `'X'`, or `'O'`)
- `current` — whose turn it is (`'X'` or `'O'`)
- `WINS` — hardcoded array of all 8 winning index combinations
- `checkWinner()` — checks `WINS` against `board`; returns `{ winner, line }` or `null`
- `play(i)` — places the current player's mark, checks for a result, then advances turn
- `handleClick(i)` — guards against invalid clicks (taken cell, game over, computer's turn)

**AI:**
- `computerMove()` / `bestMove()` / `minimax()` — standard minimax implementation; computer always plays as `'O'` and plays perfectly (unbeatable)
- Computer move is triggered via `setTimeout(..., 400)` after the human plays, to give a natural delay

**State reset:**
- `init()` resets `board`, `current`, `gameOver`, and DOM — but does **not** reset scores
- Toggling vs-Computer mode via the `#mode` button resets scores and calls `init()`
