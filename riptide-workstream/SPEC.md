# Spec — Players and scores

## Roadmap item covered

> 1. **Players and scores** — add named players, increment and decrement
> each player's score with big tap targets, and show the current leader.
> Scores live in a small importable module so tests can exercise the logic
> directly.

This is the foundational slice: it turns the placeholder `index.html` into a
working scoreboard and establishes the module + test conventions the rest of
the roadmap will build on.

## What I will build

Concretely, in this repository:

- **`scoreboard.js`** — a dependency-free ES module holding all game logic
  as pure functions operating on a plain state object. No DOM, no globals, so
  `node --test` can exercise it directly. Planned API:
  - `createGame()` → `{ players: [] }`
  - `addPlayer(state, name)` → new state with a player
    `{ id, name, score: 0 }` appended; trims the name and rejects
    empty/whitespace-only names.
  - `removePlayer(state, id)` → new state without that player.
  - `changeScore(state, id, delta)` → new state with that player's score
    adjusted by `delta` (e.g. `+1` / `-1`).
  - `leader(state)` → the player object with the highest score, or `null`
    when there are no players or the top score is tied (no single leader).
  All functions treat state as immutable (return new objects/arrays) so later
  slices (history, persistence) can diff or snapshot cleanly.

- **`scoreboard.test.js`** — `node --test` coverage for each function:
  adding/removing players, incrementing and decrementing, the name-trimming
  and empty-name rejection, and leader resolution including the tie and
  empty-list cases.

- **`app.js`** — a small ES module that wires the logic to the DOM in
  `index.html`: renders the player list, handles the add-player form, the
  +/- buttons, remove buttons, and the leader banner. Holds the single
  in-memory state object and re-renders on each change. No persistence yet.

- **`index.html`** — replace the placeholder body with the scoreboard UI
  (add-player form, player cards with big +/- tap targets, leader banner) and
  load `app.js` as `<script type="module">`. Inline `<style>` only — no
  external assets, no build step.

## User-visible behavior

- On load: an empty scoreboard with a "Add player" text field and button, and
  a leader banner reading something like "No players yet".
- Typing a name and submitting adds a player card showing the name, current
  score (starting at 0), a large **−** button, a large **+** button, and a
  small remove control.
- Tapping **+** / **−** changes that player's score immediately and updates
  the leader banner.
- The leader banner shows the leading player's name and score; when the top
  score is tied between two or more players it shows a "Tied" state.
- Empty or whitespace-only names are rejected (no player added; field stays
  focused).

## Acceptance criteria

- `node --test` passes with the new `scoreboard.test.js`.
- `scoreboard.js` exports the functions above and contains no DOM references.
- `index.html` opens directly in a browser (file://) with no console errors
  and no network requests — the scoreboard is fully usable.
- Adding players, incrementing/decrementing, removing, and the leader/tie
  display all work as described.
- Tap targets for +/− are large (min ~44px) and work on touch and mouse.

## Non-goals (explicitly not touched by this slice)

- **Persistence** (localStorage / restore on reload) — roadmap item 2.
- **Round history / timestamps** — roadmap item 3.
- **Shareable URL-hash state / copy link** — roadmap item 4.
- **Full keyboard/accessibility/contrast pass** — roadmap item 5. (Basic
  semantic HTML and labels are used, but the dedicated a11y audit is separate.)
- No renaming players in place, no reordering, no score presets/undo.
- No styling framework, bundler, or third-party dependency.
