---
name: game-qa
description: Test browser games headlessly: console errors, scripted input, screenshots, phone viewport with CPU slowdown, domain-locked builds, deterministic replays and balance bots. Use when asked to playtest, verify a build, check mobile performance, or before releasing a game.
---

# Game QA for web games

A headless browser test tool is usually already available in cloud sessions. Launch it with default options.

## Smoke test (always)
1. Open the build, wait 2-3 s. Collect console errors and uncaught page errors.
2. Dismiss intro or help modals before input; check the canvas exists and is non-blank.
3. Perform one real action (drag to aim, click to shoot) and wait for the outcome.
4. Save a screenshot (device scale factor 2 for ones a person will look at, 1 for your own checks) and look at it.
Pass = no errors, canvas present, action changed game state.

## Domain-locked builds
A locked build shows only a blocked message when opened straight from disk. Test it as the real origin without deploying: in the test script, intercept requests to the real site origin and answer them with the built file, then open a page under that origin.

## Mobile
- Context: a 390 by 844 viewport with mobile and touch enabled and device scale factor 3; also test landscape (844 by 390).
- Touch: the page's touchscreen tap; hold/drag via the browser's low-level touch events.
- CPU slowdown: use the browser's CPU throttling emulation at 4x; measure frame times over 5 s; flag p95 above 33 ms.
- Check: no horizontal scroll, controls reachable by thumb, no text under 12 px, safe-area padding, rotation keeps the game state.

## Determinism and replay
Record (seed, inputs) and replay twice; final state must match exactly. Failure means physics reads wall-clock time or unseeded random.

## Generated content
Verify generated challenges or levels with the exact numbers that are stored. Rounding a stored solution for display changed the outcome in a chaotic collision game. Rank suggested shots by margin (how far the angle may be off and still score), not only by "it scores".

## Reusable QA script
Keep one script per game (domain lock from disk and from a foreign origin, allowed-origin smoke, footer pages and no internal-term text, determinism of the built file, phone 4x CPU frame times, Computer turn time under throttle). A scripted test shot must really hand over the turn, or the bot step is not measured.

## Balance bot
A script that plays many games with simple policies (random, greedy, best-of-N shots from the shot planner). Report: win rate per side, average shots/turns, stuck states, impossible levels. Fail the check if a challenge cannot be solved by the best bot.

## Report
State what passed, what failed with output, and what was not tested (for example "3D view not exercised"). Do not claim a full playtest from a smoke test.
