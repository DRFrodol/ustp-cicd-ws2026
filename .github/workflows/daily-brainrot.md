---
on:
  schedule:
    - cron: "0 9 * * *"
      timezone: "Europe/Vienna"
  workflow_dispatch:

engine:
  id: copilot
  model: gpt-4.1

model-routing: false

permissions:
  contents: read
  pull-requests: read

checkout:
  fetch-depth: 0

tools:
  edit:
  bash:
    - "npm ci"
    - "npm test"
    - "npm run build"
    - "git log:*"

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

Every day, execute this exact task:

"Make this Tetris game even more brainrot. Go completely over the top."

## Objective

Turn the existing Tetris game into an increasingly
absurd, chaotic, hilarious and over-the-top brainrot experience.

This is a continuous project. Every run must build
upon all previous improvements that are already merged on main.

## Instructions

1. Inspect the current state of the game on main.
   Use `git log --oneline -n 30` to see which brainrot features
   previous runs already implemented.
2. Read the game files: `index.html`, files under `src/`,
   files under `test/`.
3. Invent and implement new brainrot features that have not
   been implemented before: ridiculous animations, sounds, memes,
   visual effects, power-ups and unexpected gameplay.
4. Keep the game playable and technically functional.
5. Do not remove existing brainrot features.
6. Do not restart or rewrite the application from scratch.
7. Only modify game files: `index.html`, files under `src/`,
   files under `test/`, and `README.md`.
8. Never modify `.github/**`, `package.json`, `package-lock.json`,
   `tsconfig.json`, `vite.config.ts` or `vitest.config.ts`.
9. Keep `README.md` additions short and plain: the repository runs a
   spellcheck on Markdown files, so do not invent new slang words
   there. Put creative slang and meme text into code files instead.
10. Add or update unit tests for new game logic so the test suite
    stays green.

## Validation

Before publishing changes:

- Run `npm ci`.
- Run `npm test`.
- Run `npm run build`.
- Fix all errors introduced by your changes.
- Do not publish changes if validation fails.

## Publishing

- Create exactly one pull request with the `create_pull_request` tool.
  The `[Brainrot Daily] ` title prefix is added automatically.
- Describe the new features and the test and build results
  in the pull request body.
- Never merge, close or review the pull request yourself.
  A separate auto-merge workflow merges it into main once all
  required status checks pass.
- Never create another branch or open more than one pull request.
