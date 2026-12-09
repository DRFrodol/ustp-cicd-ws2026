
---
on:
  schedule:
    - cron: "0 9 * * *"
      timezone: "Europe/Vienna"
  workflow_dispatch:

engine: copilot

permissions:
  contents: read
  pull-requests: read

checkout:
  ref: brainrot-daily
  fetch-depth: 0

tools:
  edit:
  bash:
    - "npm ci"
    - "npm test"
    - "npm run build"

network:
  allowed:
    - defaults
    - copilot
    - node

concurrency:
  group: daily-brainrot
  cancel-in-progress: false

safe-outputs:
  push-to-pull-request-branch:
    target: 15
    required-title-prefix: "[Brainrot Daily]"
    fallback-as-pull-request: false
    max: 1

---

# Daily Brainrot Evolution

Every day, execute this exact task:

"Make this Tetris game even more brainrot. Go completely over the top."

## Objective

Turn the existing Tetris game into an increasingly
absurd, chaotic, hilarious and over-the-top Brainrot experience.

This is a continuous project. Every run must build
upon all previous improvements.

## Instructions

1. Inspect the current state of the brainrot-daily branch.
2. Identify which Brainrot features have already been implemented.
3. Invent and implement new features that have not
   been implemented before.
4. Make the game increasingly absurd and entertaining.
5. Introduce ridiculous animations, sounds, memes,
   visual effects, power-ups and unexpected gameplay.
6. Keep the game playable and technically functional.
7. Do not remove existing Brainrot features.
8. Do not restart or rewrite the application from scratch.
9. Never modify main.
10. Never create another branch or pull request.

## Validation

Before publishing changes:

- Run npm ci.
- Run npm test.
- Run npm run build.
- Fix all errors introduced by your changes.
- Do not publish changes if validation fails.

## Publishing

- Push successful changes exclusively to pull request #15.
- Use the configured push-to-pull-request-branch safe output.
- Never create another pull request.
- Never merge or close the pull request.
- Provide a summary of the new features and test results.

## Creative Direction

Do not hold back.

Each day should be more brainrot than the day before.

Make it ridiculous. Make it chaotic. Make it unforgettable.
