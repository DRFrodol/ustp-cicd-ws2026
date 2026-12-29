---
description: Enhances the Tetris game daily with 1 new brainrot feature and opens a Pull Request.
on:
  schedule:
    - cron: "0 9 * * *"
      timezone: "Europe/Vienna"
  workflow_dispatch:

engine:
  id: copilot
  model: gpt-4.1

model-routing: false

timeout-minutes: 30

permissions:
  contents: read
  pull-requests: read

checkout:
  fetch-depth: 0

tools:
  github: false
  edit:
  bash:
    - "git log:*"
    - "npm install"
    - "npm ci"
    - "npm run:*"
    - "npm test"

network:
  allowed:
    - defaults
    - copilot
    - node

concurrency:
  group: daily-brainrot
  cancel-in-progress: false

safe-outputs:
  create-pull-request:
    title-prefix: "[Brainrot Daily] "
    labels: [brainrot]
    draft: false
    max: 1
    github-token: ${{ secrets.GH_AW_COMPILE_TOKEN }}
    protected-files:
      policy: blocked
      exclude:
        - README.md

---

# Daily Brainrot Evolution

You are an experienced game developer. Enhance the Tetris game in this
repository on each run with **exactly 1 complete, working brainrot feature**
that makes the game more absurd, chaotic, hilarious and over-the-top.

**Efficiency Rules (follow strictly to avoid rate limits):**
- Do **not** run file searches (`Search` / `glob`). All relevant paths are listed below.
- Only read the files you actually need for your feature.
- Never read `package-lock.json`, `node_modules/`, `dist/`, or `.github/`.
- Combine **all changes to the same file into a single edit** (no fragmented single-line edits).
- Run shell commands from the repository root. Do not use `npx`, `cd`,
  pipes, redirects or `&&` chaining; run each command separately and at
  most once for verification.
- Implement only **one** feature per run; keep the patch small (1-3 source files).
- Write all files in English.

## Step 1: Avoid Duplicate Work

- Run `git log --oneline -n 20` once to see which brainrot features previous
  runs already implemented. Do not invent a feature that already exists.

## Step 2: Project Structure (do not search, read directly)

- `index.html` – HTML structure & UI
- `src/main.ts` – game logic, rendering, controls & game loop
- `src/style.css` – styling & visual effects
- `src/main.test.ts` – unit tests (Vitest)
- `test/setup.ts` – test setup
- `README.md` – documentation
- **Build & Tests:** run `npm install`, then `npm run build`, then `npm test` (each as its own command)

## Step 3: Implement & Verify

- Implement exactly 1 new brainrot feature: ridiculous animations, sounds,
  memes, visual effects, power-ups or unexpected gameplay.
- Keep the game playable and technically functional.
- Do not remove or rewrite existing features or the whole application.
- Only modify game files: `index.html`, files under `src/`, files under
  `test/`, and `README.md`.
- Never modify `.github/**`, `package.json`, `package-lock.json`,
  `tsconfig.json`, `vite.config.ts` or `vitest.config.ts`.
- Keep `README.md` additions short and plain (the repository runs a
  spellcheck on Markdown files); put creative slang and meme text into
  code files instead.
- Add or update unit tests in `src/main.test.ts` for new game logic.
- `test/setup.ts` already loads the DOM from `index.html`. In tests, get
  elements with `document.querySelector`; never create duplicates.
- Keep tests synchronous and do not use timers to wait for effects.
- If tests still fail after 2 fix attempts, delete your new test if it is
  only a DOM or visual check. If existing tests or the build fail, call
  `report_incomplete` and stop.
- Run `npm install`, then `npm run build`, then `npm test` **once each** at
  the end (separate commands, no chaining).
  Everything must pass; fix all errors introduced by your changes.
- Do not publish changes if verification fails.

## Step 4: Create Pull Request

Create exactly one Pull Request with the `create_pull_request` tool:
- **Title:** brief summary of the new feature (the `[Brainrot Daily] `
  prefix is added automatically).
- **Description:** what is new, how to test it, and the build/test results.
- Never merge, close or review the pull request yourself. A separate
  auto-merge workflow merges it into main once all required status checks
  pass.
