---
name: game-qa
description: Test browser games headlessly: console errors, scripted input, screenshots, phone viewport with CPU slowdown, domain-locked builds, deterministic replays and balance bots. Use when asked to playtest, verify a build, check mobile performance, or before releasing a game.
---

# Game QA for web games

Playwright is usually pre-installed in cloud sessions (`require('playwright')`). Launch with no options.

## Smoke test (always)
1. Open the build, wait 2-3 s. Collect `console` errors and `pageerror`.
2. Dismiss intro or help modals before input; check the canvas exists and is non-blank.
3. Perform one real action (drag to aim, click to shoot) and wait for the outcome.
4. Save a screenshot (use `deviceScaleFactor: 2` for ones a person will look at, 1 for your own checks) and look at it.
Pass = no errors, canvas present, action changed game state.

## Domain-locked builds
A build locked to a domain shows only a blocked message from `file://`. Test it as the real origin without deploying:
```js
// origin = the real site origin the build is locked to
await page.route(origin + '/**', r => r.fulfill({contentType:'text/html', body: fs.readFileSync('dist/game/index.html')}));
await page.goto(origin + '/games/x/');
```

## Mobile
- Context: `{viewport:{width:390,height:844}, isMobile:true, hasTouch:true, deviceScaleFactor:3}`; also test landscape (844x390).
- Touch: `page.touchscreen.tap(x,y)`; hold/drag via CDP `Input.dispatchTouchEvent`.
- CPU slowdown: `const c = await ctx.newCDPSession(page); await c.send('Emulation.setCPUThrottlingRate',{rate:4})`; measure frame times with `requestAnimationFrame` over 5 s; flag p95 above 33 ms.
- Check: no horizontal scroll, controls reachable by thumb, no text under 12 px, safe-area padding, rotation keeps the game state.

## Determinism and replay
Record (seed, inputs) and replay twice; final state must match exactly. Failure means physics reads wall-clock time or unseeded random.

## Generated content
Verify generated challenges or levels with the exact numbers that are stored. Rounding a stored solution for display changed the outcome in a chaotic collision game. Rank suggested shots by margin (how far the angle may be off and still score), not only by "it scores".

## Reusable QA script
Keep one script per game (domain lock from `file://` and a foreign origin, allowed-origin smoke, footer links and no-"AI" text, determinism of the built file, phone 4x CPU frame times, Computer turn time under throttle). A scripted test shot must really hand over the turn, or the bot step is not measured.

## Balance bot
A script that plays many games with simple policies (random, greedy, best-of-N shots from the shot planner). Report: win rate per side, average shots/turns, stuck states, impossible levels. Fail the check if a challenge cannot be solved by the best bot.

## Report
State what passed, what failed with output, and what was not tested (for example "3D view not exercised"). Do not claim a full playtest from a smoke test.
