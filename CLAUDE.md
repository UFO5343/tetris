# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A single-file Tetris game (`tetris.html`) — pure HTML/CSS/JavaScript with no dependencies. Open in any browser to play.

## How to Run

Just open `tetris.html` in a web browser. No build step, no server, no dependencies.

## Architecture

The entire game lives in one file with these sections:

- **CSS** (~lines 8-155): Dark theme UI with game board, side panel (next piece, score/lines/level), on-screen control buttons, game-over modal, and mobile responsive layout
- **JavaScript** (~lines 210-630): Game engine with:
  - **Board state**: 10×20 grid stored as a 2D array (`board[][]`)
  - **Pieces**: 7 standard Tetrominos (I/O/T/S/Z/J/L) defined as 2D shape matrices with colors
  - **Game loop**: `requestAnimationFrame`-based with frame-count drop timing that accelerates per level
  - **Collision**: Checks piece shape cells against board boundaries and locked blocks
  - **Rotation**: 90° matrix rotation with wall-kick offsets (5 attempts: 0, ±1, ±2)
  - **Ghost piece**: Previews landing position at reduced opacity
  - **Scoring**: Standard Tetris scoring (100/300/500/800 per 1/2/3/4 lines), level increases every 10 lines
  - **Controls**: Keyboard (arrows/space/P) and on-screen buttons (mobile touch support)

## Key Files

- `tetris.html` — the entire application

## Game Data Flow

`startGame()` → `spawnPiece()` → game loop drops piece → `lockPiece()` → `clearLines()` → `spawnPiece()` → repeats until `collision()` returns true on spawn → `gameOver = true`
