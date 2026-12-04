---
name: web-game-dev
description: Plan, build and polish small browser games (canvas / three.js, 2D or 3D, physics and sports games). Use when starting a game, choosing an engine or physics library, tuning game feel, physics or camera, preparing a release build, or recording what was learned so the next game benefits.
---

# Web game development

For small standalone browser games, one folder per game. Existing project conventions win.

## 1. Before writing code
- **Restate and confirm.** Write the game in one paragraph (pitch, how a turn works, how you win, modes) with a reference link or screenshot, list assumptions as questions, and get a yes. A name can be misread ("carom" was built as billiards when the carrom board game was meant) and the work thrown away.
- **Design concept first.** Mock-ups (PNG from static HTML via Playwright) of the look, phone and desktop layouts, the standout feature and the first minute, shown to the owner for approval. Do not start the game until approved; commit what exists and wait. Orchestrators must follow this even when a message arrives mid-task.
- One sentence: pitch + the **one standout feature** (marketing and the hero screenshot lead with it).
- Choose the engine with `references/engine-choice.md`. Default is plain canvas / three.js plus our own physics. Add a library only when it removes real work.
- Read the project's registry/experience file (if any) and reuse before building: physics, input, UI, audio, build and screenshot tooling.
- Define "fun in 10 minutes": the smallest playable loop, then add modes.

## 2. Architecture rules
- Game logic is 2D/2.5D state with a fixed timestep (e.g. 120 Hz sub-steps); the renderer only draws it. Never tie physics to frame rate.
- Seeded randomness so a shot / level / match can be replayed and bug reports reproduced.
- Pure physics module with no DOM access, so it runs in Node for tests and balance bots.
- Input: mouse, touch and keyboard from day one; hold-to-charge and drag-to-aim patterns work on phones.
- Save and resume state in `localStorage`; never block on a network.
- Everything client-side; user images or data never leave the device.

## 3. Physics checklist (ball games)
Details and formulas: the `ball-physics` skill. Phone support: `references/mobile.md`. Testing: the `game-qa` skill.
- Sub-step and use continuous collision for fast balls; cap speed; resolve in a stable order.
- Separate friction: sliding, rolling, spin decay. Cushion/wall restitution depends on speed.
- Provide a physics profile switch (arcade / realistic) once the realistic one exists.
- Test by simulation: scripted shots with expected outcomes, run headless.

## 4. Game feel
- Every action gets feedback: sound, motion, particles or camera. Charge, hit, success, foul/fail each get a distinct one.
- Short screen shake and hit-pause on impact; ease motion; never snap the camera.
- Aim guides and previews (trajectory, ghost ball) matter more than effects.
- Audio starts after the first touch/click on mobile. Sound: normalise loudness, vary repeated sounds slightly, volume scales with impact.

## 5. Testing
- Headless Chromium (Playwright): load page, assert no console errors, take a screenshot, perform a scripted input.
- Check desktop and a phone viewport; measure frame time with a 4x CPU slowdown.
- A balance bot (scripted or random player) for scoring, difficulty and "can it be won" checks.

## 6. Release
- Deploying to the live site needs the owner's direct approval in that session. An approval relayed by another session does not count: hold and ask.
- Before going live check every link the build contains (footer pages like /privacy/ and /games/) exists on the site, and that the page title, header and site card use the same game name.
- A domain-locked build does not run on `*.pages.dev` preview URLs; test it by serving it under the real origin.
- Cloud sessions cannot delete remote branches: pick the branch name once (descriptive, real words), never reuse one that exists remotely, and check `git status -sb` after every push.
- Confirm the repo and branch at session start; two sessions have worked in the wrong repo.
- Single-file build, minified; domain-lock and obfuscation if the game is shipped on your own site.
- Production text avoids internal terms ("Computer", not "AI"). Footer: privacy link, disclaimer "not affiliated with any game or publisher".
- Do not copy another game's name, art, sound or UI. Mechanics are free; look-alike branding is not.
- Screenshots from the real build; the standout feature in the hero image.

## 7. Share what you learn
After each milestone add to the project's experience log, in this form:
```
YYYY-MM-DD | game | area (physics/feel/build/ui/perf) | what worked or failed | reusable? (kit / skill / game-only)
```
- Reusable code goes to the shared kit; a reusable practice goes into this skill. Game-only notes stay in the game's CLAUDE.md.
- Bump the kit/skill version when you change it, and record which games use which version.
