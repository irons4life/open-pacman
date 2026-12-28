# AGENTS.md

Vanilla Pac-Man MVP. No package manager, tests, bundler, or modules.

## Run

Open `src/index.html` in a browser (file:// is enough). Do not invent npm scripts.

## Wiring

Scripts in `index.html` must stay this order: `maze.js` → `game.js` → `render.js` → `main.js`.

They communicate via `window` (`MAZE`, `createGame`, `update`, `draw`, `DIRS`, …). Do not convert to ES modules unless you also change the HTML.

## Maze / state

- `MAZE` in `maze.js` is pristine. Each game copies it to `game.grid`. Mutate `grid` only.
- Tiles: `0` empty, `1` wall, `2` pellet, `3` ghost-house door.
- ASCII source: `#` `.` space `-`. Geometry is 28×31; keep vertical symmetry if you edit the map.
- `TUNNEL_ROW` (14): wrap when leaving the map. Pac-Man cannot pass `3`; ghosts can.

## Movement (easy to break)

Positions are float cell coords. Turns, eating, and ghost AI run only when `x`/`y` are aligned (near-integers).

- Pac-Man speed `0.125`, ghost `0.1` — changing these without alignment in mind desyncs grid snaps.
- Arrow keys set `pacman.nextDir`; apply only when aligned and `canMove`.
- Hunter ghost: no reverse except dead-end; pick legal dir with min Manhattan to Pac-Man. Other ghost: random among legal dirs.

Win: `dotsRemaining === 0`. Hit: lose a life; reset positions, keep eaten pellets. Lives 0 → `lost`.

## UI

- Canvas 560×620, `TILE = 20` in `render.js`. Changing maze size without both will clip or stretch.
- Overlay: `showOverlay` replaces `innerHTML` and rebinds `#action-btn`. Keep that if you change screens.
- Player-facing overlay copy is Spanish (`GANASTE` / `PERDISTE`).

## Scope

No power pellets, fruit, or four-ghost targeting unless the user asks. Keep rules in `game.js`, data in `maze.js`, draw in `render.js`, loop/input in `main.js`.
