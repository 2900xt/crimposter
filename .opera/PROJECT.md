# Project Overview

## What It Does
A browser-based social deduction party game where one randomly-assigned player is the "Impostor" who doesn't know the secret word, while all other players share the same secret word and must identify the impostor through discussion.

## Tech Stack & Dependencies
- **Vanilla HTML/CSS/JavaScript** — zero dependencies, no build step, no package manager
- Single self-contained file: `index.html` (HTML + embedded `<style>` + embedded `<script>`)
- Runs entirely client-side in any modern browser

## Architecture Overview
The entire application lives in `index.html` and is structured around three named screen `<div>`s, only one of which is visible (`.active`) at a time:

1. **Setup Screen** — Players enter names (2–10); dynamically add inputs up to 10
2. **Game Screen** — Buttons for each player; tap to privately see your role
3. **Reveal Screen** — Shows role card (Impostor or secret word) for the tapped player

Global JS state variables:
- `players[]` — array of player name strings
- `currentWord` — the randomly selected secret word string
- `impostorIndex` — index into `players[]` of the chosen impostor
- `playerInputCount` — tracks how many input fields exist in the DOM

Word list (`clashRoyaleWords[]`) — 40 hardcoded Clash Royale card/concept names.

## How to Build, Test & Run
- **Run:** Open `index.html` in any web browser — no server required
- **Build:** None needed
- **Tests:** None exist

## Conventions & Patterns
- CSS uses a purple gradient brand color (`#667eea` / `#764ba2`) throughout
- Screen toggling is done by adding/removing the `.active` CSS class
- Role reveal cards use color-coded gradients: pink/red for Impostor, blue for regular players
- All JS is in a single `<script>` block at the bottom of `<body>`
