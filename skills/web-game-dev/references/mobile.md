# Mobile web games

Goal: one build, playable on phone and desktop. **Do not force rotation.** Support both orientations and choose the better layout per game.

## Orientation
- Screen Orientation lock only works in fullscreen and not on iOS Safari, so a forced rotate cannot be relied on. A "please rotate" wall loses players; use it only as a hint.
- Wide-table games (pool, carom): in portrait, turn the table 90 degrees (vertical table, controls beside/below) instead of shrinking it. Landscape stays the native layout.
- Pitch/goal games: free kicks work well in portrait (goal at the top, ball at the bottom); a vertical pitch also suits flick games.
- Layout reacts to `resize` and `orientationchange`, never reloads, and keeps game state.

## Controls
- One-thumb play: aim by drag anywhere, power by hold-and-release on a big button (>= 48 px), spin by a small ball widget.
- No hover-only features; every mouse action needs a touch equivalent. Prevent page scroll/zoom on the canvas (`touch-action: none`).
- Keep controls out of the notch/rounded corners: `env(safe-area-inset-*)`.

## Rendering and performance
- Cap pixel ratio at 2; render at a lower scale if frame time exceeds budget (dynamic resolution).
- Target 60 fps on a mid phone; test with 4x CPU slowdown (see `game-qa`).
- Pause on `visibilitychange`; resume without a time jump (fixed step accumulator clamp).
- Audio starts after the first touch (autoplay policy); show a tap-to-start screen.

## Distribution
Web first. Wrap the same build with Capacitor for stores later; add a web manifest and offline cache so it can be installed from the browser.
