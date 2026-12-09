# Vector Blocks

A polished, browser-playable Tetris game built with TypeScript. Stack pieces, clear lines, and see how long you can keep the board alive.

Play it online: <https://drfrodol.github.io/ustp-cicd-ws2026/>

![build](https://github.com/DRFrodol/ustp-cicd-ws2026/actions/workflows/build.yml/badge.svg?event=push)
![publish](https://github.com/DRFrodol/ustp-cicd-ws2026/actions/workflows/publish.yml/badge.svg)
![release](https://github.com/DRFrodol/ustp-cicd-ws2026/actions/workflows/release.yml/badge.svg)
![coverage](https://img.shields.io/endpoint?url=https%3A%2F%2Fdrfrodol.github.io%2Fustp-cicd-ws2026%2Fcoverage.json)

## Run locally

You need Node.js 20 or newer.

```sh
npm install
npm run dev
```

Vite prints a local URL where you can play.

## Build and test

```sh
npm run build          # type check and production build into dist/
npm run preview        # serve the built app locally
npm test               # run the unit tests
npm run test:coverage  # run the unit tests with a coverage report
```

`dist/` is a plain static site and can be served by any web server.

## How to play

| Action | Keys |
| --- | --- |
| Move | ← / → (or A / D) |
| Soft drop | ↓ (or S) |
| Rotate | ↑ / X (or W) |
| Hard drop | Space |
| Hold piece | C (or Shift) |
| Pause / resume | P (or Escape) |
| Restart after game over | Enter |

On small screens, use the touch controls below the board. The game includes a seven-piece randomizer, a ghost piece, a hold slot, a five-piece preview, level progression, and a locally saved high score.

Have fun
