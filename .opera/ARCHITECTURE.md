# Architecture

## Project Layout
```
repo/
└── index.html     # Entire application — HTML, CSS, and JS in one file
```
No build artifacts, no dependencies, no configuration files.

---

## Key Modules / Sections

### HTML Structure (`index.html` lines 1–193)
Three mutually exclusive screen `<div>`s inside a centered `.container`:

| Element | Class | Role |
|---|---|---|
| `div.setup-screen` | `.active` on load | Name entry form, "Start Game" |
| `div.game-screen` | toggled active | Player button list |
| `div.reveal-screen` | toggled active | Individual role card |

Screen switching is done by toggling the `.active` CSS class (controlled via JS).

### CSS (`index.html` lines 7–154)
- Embedded in `<style>` in `<head>`
- Brand palette: `#667eea` (purple-blue) and `#764ba2` (deep purple)
- Impostor card: `#f093fb → #f5576c` gradient (pink/red)
- Non-impostor card: `#4facfe → #00f2fe` gradient (cyan/blue)
- No media queries; layout is flex-centered and uses `max-width: 600px`

### JavaScript State (`index.html` lines 194–303)

| Variable | Type | Description |
|---|---|---|
| `clashRoyaleWords` | `string[]` | 40-item hardcoded word bank |
| `players` | `string[]` | Active player names for current game |
| `currentWord` | `string` | Randomly selected secret word |
| `impostorIndex` | `number` | Index in `players[]` of the impostor (`-1` = not set) |
| `playerInputCount` | `number` | Count of `<input>` fields in setup DOM (starts at 3) |

### JavaScript Functions

| Function | Lines | Responsibility |
|---|---|---|
| `addPlayerInput()` | 211–223 | Appends a new player `<input>` to the setup DOM (max 10) |
| `startGame()` | 225–261 | Collects player names, picks random word & impostor, builds player buttons, switches to game screen |
| `revealRole(playerIndex)` | 263–289 | Renders role card HTML for a specific player, switches to reveal screen |
| `backToGame()` | 291–294 | Returns from reveal screen to game screen |
| `resetGame()` | 296–302 | Returns to setup screen; preserves input values |

---

## Data Flow

```
Setup Screen
  │  User enters names → clicks "Start Game"
  ▼
startGame()
  ├─ Reads <input> values → players[]
  ├─ Picks currentWord (Math.random from clashRoyaleWords)
  ├─ Picks impostorIndex (Math.random from players.length)
  └─ Renders player buttons → Game Screen

Game Screen
  │  Player taps their name button → revealRole(index)
  ▼
revealRole(playerIndex)
  ├─ Checks playerIndex === impostorIndex
  ├─ Builds role card HTML string (impostor or word reveal)
  └─ Injects into #role-reveal → Reveal Screen

Reveal Screen
  ├─ "Back to Players" → backToGame() → Game Screen
  └─ "New Game" → resetGame() → Setup Screen
```

---

## External Integrations
None. The app is fully self-contained with no network requests, no APIs, no analytics, and no CDN dependencies.

---

## Known Technical Debt & Constraints

1. **Single-file architecture** — All HTML, CSS, and JS are co-located, making the file harder to maintain as features are added.

2. **No test coverage** — There are zero automated tests. Logic is simple enough to test manually, but `startGame()` and `revealRole()` would be prime candidates for unit tests.

3. **Hardcoded word list** — The word bank is a single flat array of 40 Clash Royale terms. There's no data file, no categories, and no external word source.

4. **No state persistence** — All game state exists only in JS variables; a page refresh wipes everything. `localStorage` is not used.

5. **No `playerInputCount` decrement** — If a "remove player" feature were added, `playerInputCount` would need to be reworked since it only increments.

6. **One impostor always** — The game logic hardcodes `impostorIndex` as a single value; supporting variable impostor counts would require refactoring to an `impostorIndices[]` set.

7. **`h1` inside role card** — The role card uses an `<h1>` tag for "YOU ARE THE" / "YOUR WORD IS" text (`revealRole()`, lines 271 & 280), which conflicts semantically with the page-level `<h1>` ("Impostor Game"). Should use `<h2>` or `<p>`.
