# 🌊 Lagoon Roller

A colorful, single-file HTML5 canvas game. Roll a ball across floating wooden bridges, dodge coral rocks, and collect every gem — across four increasingly tricky lagoons.

**[Play it live](https://thinktinkergreen.github.io/Lagoon-roller/)** *(once GitHub Pages is enabled — see below)*

## How to play

Roll in any direction to follow the bridge, scoop up gems, and avoid the rocks. Fall into the lagoon and you'll respawn at your last safe spot — but you'll lose a heart. Run out of hearts and it's game over.

### Controls

| Input | Action |
|---|---|
| `↑ ↓ ← →` or `W A S D` | Roll the ball |
| Mouse drag | Click and drag to steer, joystick-style |
| Touch drag | Press and drag anywhere on screen |

## Levels

| # | Name | Bridge width | Difficulty |
|---|------|--------------|------------|
| 1 | Calm Cove | Wide | Gentle intro, light obstacles |
| 2 | Twisting Tide | Medium | More turns |
| 3 | Coral Maze | Narrow | Denser rocks |
| 4 | Serpent Strait | Narrowest | Tight zigzags, busiest lagoon |

Score carries across all four levels. Clear every gem in a level to advance; clear all four to finish the game.

## Running locally

This is a single self-contained HTML file with no build step and no dependencies.

```bash
git clone https://github.com/thinkTinkerGreen/Lagoon-roller.git
cd Lagoon-roller
open index.html   # or just double-click the file
```

## Deploying with GitHub Pages

1. Go to the repo's **Settings → Pages**
2. Under **Source**, select the `main` branch and `/ (root)` folder
3. Save — the game will be live at `https://thinktinkergreen.github.io/Lagoon-roller/` within a minute or two

## Tech

- Vanilla HTML5 `<canvas>` + JavaScript, no frameworks or build tools
- Responsive layout with keyboard, mouse, and touch input support
- Everything (game engine, rendering, levels) lives in `index.html`

## License

Feel free to fork, remix, and add your own lagoons.
