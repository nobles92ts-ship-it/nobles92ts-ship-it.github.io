# KKAEMOON-STUDIO

> A reusable game production workflow with AI agents, independent verification, and release checks.

- Rendered page: https://aitryed.com/en/built/moon-studio/
- Other language: https://aitryed.com/ko/built/moon-studio/index.md
- Site guide for agents: https://aitryed.com/en/llms.txt

---

KKAEMOON-STUDIO is a game production system where a person sets the direction and AI agents build and verify the game. The operating manual, board and card templates, command-line tools, and a first-card example are available for your own project. [Get started on GitHub](https://github.com/nobles92ts-ship-it/KKAEMOON-STUDIO)

## How a feature moves through the studio

One director per game turns requests into feature cards. The card pins a starting commit, an edit scope, and a behavior you can observe in the game. One owner designs, implements, and tests the feature. After integration, a separate verifier runs the combined build.

Claude Code Opus directs the game and handles visual verification in a fresh session. Codex handles implementation and separate headless checks. Gemini researches public references and video. A local guard tracks reservations, acknowledgments, overlapping edit scopes, and shared test resources.

## How evidence feeds the next card

Write an observable criterion before starting, such as “loading a save returns to the last checkpoint.” The verifier attaches a log or screenshot for each check. Tools match evidence to the build and flag image differences or repeated play states for review. Confirmed defects become regression checks for future cards.

## How a release moves to players

Work starts in Dev and moves to a pinned Stg milestone for feature checks. The actual build must pass every required smoke check. Verify regressions, installation, and updates, then check the candidate in an isolated Live Mirror. A person approves the release. Live is where the studio checks the build players receive and monitors reports.

## Use it on your game

Install Git and Python and run the repository's first-card example. It walks through dispatch, submission, a separate verification contract and evidence checks in a temporary project. Copy the board and card templates into your own project and start with one feature. [English setup guide](https://github.com/nobles92ts-ship-it/KKAEMOON-STUDIO/blob/main/README.en.md)

## Pixling case study

[See Pixling’s workflow and the studio system review](/en/built/moon-studio/system-review/index.md)
