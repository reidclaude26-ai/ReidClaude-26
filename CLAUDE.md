# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a learning/personal project repository for Reid, used to explore web development and AI-assisted coding with Claude Code.

## Current Project: Tic Tac Toe (`tictactoe.html`)

A single-file browser game built with vanilla HTML, CSS, and JavaScript. No build tools, frameworks, or dependencies — open directly in a browser to run.

### Architecture
- All logic, styles, and markup live in one file (`tictactoe.html`)
- Game state is held in three variables: `board` (9-element array), `current` (active player), `over` (game ended flag)
- `scores` object persists across rounds within the same session
- Win detection uses a hardcoded `WINS` array of 8 winning index combinations
- DOM is manipulated directly — no virtual DOM or framework

### How to Run
Open `tictactoe.html` in any browser. No server needed.

## Repository Structure

- `tictactoe.html` — Tic Tac Toe game
- `Notes/notes.md` — running log of setup steps and key commands
- `CLAUDE.md` — this file

## GitHub
Remote repo: https://github.com/reidclaude26-ai/ReidClaude-26
