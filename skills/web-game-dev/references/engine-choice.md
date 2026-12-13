# Choosing an engine or library (browser games)

Decide per game; write the decision and reason in the game's notes file. Re-check versions before adopting, as this space moves fast.

| Need | Pick | Why / limits |
|---|---|---|
| 2D top-down balls, discs, flicks | Own physics on canvas | Circle collisions, spin and friction are a few hundred lines and give full control of feel. |
| Same, with a 3D look | Canvas + camera warp, or three.js render of 2D state | Logic stays 2D, renderer only draws. |
| Real 3D ball flight (free kicks) | three.js + own ODE (gravity, drag, Magnus force) | A rigid-body engine adds nothing for a single ball; curve comes from the force model. |
| Console-style 3D free kicks (stadium, animated players, wall, keeper) | three.js + glTF models with `AnimationMixer` + own ball-flight simulation (see `ball-physics`) | Largest ecosystem and a small core; physics is one ball so no engine needed. Realism comes from assets, camera and animation, not the engine. PlayCanvas/Babylon only if you want an editor or built-in scene tools. |
| Many rigid bodies, stacking, ragdolls | Rapier (2D/3D, WASM) | Fast and stable; costs WASM startup and a larger build. |
| Box2D-style 2D joints and sensors | Planck.js | Pure JS Box2D port; physics only, bring your renderer. |
| Quick 2D prototype with built-in renderer | Matter.js | Easy, slower at scale. |
| Full 2D engine (scenes, tweens, input, audio, sprites) | Phaser 3 (check Phaser 4 stability first) | Worth it for sprite-heavy games; overkill for a physics-first game. |
| Full 3D engine with editor | PlayCanvas / Babylon.js | Only if the team wants an editor or heavy scenes. |
| Native stores, console | Godot / Unity | Only when the web is not the target. |

## Decision questions
1. Is the physics the product? Then own it (tunable, testable, deterministic).
2. Does a library remove more code than it adds to the build and learning cost?
3. Does the single-file, obfuscated, domain-locked build still work with it?
4. Can it run deterministically (fixed step, seeded random) for replays and online play?
5. Mobile: frame time with 4x CPU slowdown stays under budget.

## Online play
Prefer deterministic simulation + sending inputs (turn-based flicks are ideal), over streaming state. Needs a small relay (WebSocket) or WebRTC; decide before the physics is finalised so it stays deterministic.
