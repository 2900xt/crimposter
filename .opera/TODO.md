# TODO

## Critical
_None identified — the game is functionally complete for its core use case._

## High

- **Add more word categories** (`index.html` line 195–204)
  Currently only 40 Clash Royale words exist. Adding categories (e.g. Food, Animals, Movies) with a category selector on the setup screen would make the game more broadly playable. The word list is hardcoded in a single flat array with no category support.

- **Support multiple impostors** (`index.html` line 242)
  `impostorIndex` is a single integer; the game always assigns exactly one impostor regardless of player count. Larger groups (6–10) conventionally use 2 impostors. Add an option to set impostor count.

- **Track which players have viewed their role** (`index.html` line 249–257)
  There is no mechanism to grey out / disable player buttons after they've seen their card, making it impossible to know whether everyone has taken their turn. Add a `seen` flag per player and disable the button or visually mark it after viewing.

## Medium

- **Prevent accidental role leaking via nearby screens** (`index.html` line 268–286)
  The color difference between Impostor (pink/red) and non-impostor (blue) cards is visible at a glance before reading text. Consider adding a "hold to reveal" mechanic or requiring a tap-to-show interaction to prevent shoulder surfing.

- **Add ability to remove a player input** (`index.html` line 211–223)
  Once a player field is added via `addPlayerInput()`, there is no way to remove it. A "×" button on each row would fix this.

- **Persist player names across new rounds** (`index.html` line 296–302)
  The comment says "Keep player names loaded," but starting a new game fully re-renders the game screen buttons from the same `players[]` array while leaving setup inputs unchanged. This is partially intentional, but the setup screen inputs retain stale typed values after `resetGame()`, which is confusing if the user wants to adjust the roster.

- **Fix `playerInputCount` gap bug** (`index.html` line 228–233)
  If a player adds inputs but leaves middle ones blank, the loop still iterates over all slots and simply skips empty ones. However, `playerInputCount` is only ever incremented, never adjusted when inputs are left blank, so the placeholder text (e.g. "Player 4") can become misleading after removals.

- **Expand the word list** (`index.html` line 195–204)
  40 words means repeat words become frequent with regular play. Target ≥ 100–200 words per category.

## Low

- **Add ARIA/accessibility attributes** (`index.html` throughout)
  Buttons lack `aria-label` attributes. The dynamic role cards lack `role="alert"` or similar. Screen reader support is absent.

- **Add a "next round" flow without returning to setup** (`index.html` line 296–302)
  `resetGame()` returns to the setup screen. A "Play Again (same players)" button would re-run `startGame()` directly, skipping name re-entry — useful for back-to-back rounds.

- **Extract CSS and JS into separate files**
  The single-file approach works for simplicity but makes the file long (~305 lines). Splitting into `style.css` and `game.js` would improve maintainability.

- **Add localStorage persistence**
  Game state (player names) is lost on browser refresh. Saving names to `localStorage` would improve UX.

- **Validate player name uniqueness** (`index.html` line 226–237)
  Duplicate player names are allowed; this makes role buttons ambiguous when two players share the same name.

- **Add a timer/discussion phase**
  There is no in-app timer for discussion rounds. A configurable countdown would add structure to gameplay.
