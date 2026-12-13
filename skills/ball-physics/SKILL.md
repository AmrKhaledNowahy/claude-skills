---
name: ball-physics
description: Write or tune ball and disc physics for games: pool, carom, air hockey or soccer-stars style flick games, and 3D ball flight with air resistance and spin curve (free kicks). Use when implementing collisions, friction, spin, cushions, pockets, ball flight or tuning presets.
---

# Ball physics for games

Own the physics when it is the product (see the engine choice section of the game development skill). Keep it pure code with no rendering access, so automated tests and simulated players can run it.

## Loop
- Fixed step (120 Hz is a good default) with an accumulator; render interpolates. Never use frame delta for physics.
- Sub-step so a ball moves less than a quarter of its radius per step; otherwise use swept (time-of-impact) collision.
- Resolve events in time order within a step: earliest collision first, then re-check.
- Rest threshold: below a small speed set velocity to 0 so balls settle and shots end.
- Seeded random only; same input must give the same result.

## Table balls (pool, carom)
- State per ball: position, velocity, angular velocity (3 axes: backspin or topspin, sidespin, roll).
- Contact-point velocity is the linear velocity plus the spin velocity at the contact radius. If it is non-zero the ball slides (kinetic friction, coefficient about 0.2 on cloth) until it matches rolling, then it rolls (tiny rolling resistance). This one rule gives draw, follow and stun shots.
- Ball-ball: impulse along the line of centres, restitution about 0.93-0.97; add small throw friction on the tangent so spin transfers.
- Cushion: reflect the normal component with restitution about 0.7-0.85 (lower at high speed); sidespin changes the exit angle through tangential friction.
- Pockets: capture when the centre is inside the mouth circle and speed allows; jaws are line or arc colliders.
- Real sizes help tuning: pool ball 57 mm, carom ball 61.5 mm, table twice as long as wide.
- Provide two presets (arcade and realistic) that can be switched while playing; arcade has simpler friction, no throw.

## Discs (soccer-stars style flicks)
- Circles with mass; elastic collision with restitution about 0.9; per-step exponential velocity damping so motion stops cleanly.
- Goal posts are static circles; walls reflect with restitution about 0.8. A flick is an impulse capped at a max power.
- Turn ends when all speeds are under the rest threshold.

## 3D ball flight (free kicks)
Integrate with a fourth-order Runge-Kutta method or small steps:
acceleration = gravity + air resistance + magnus.
- air resistance: opposes velocity, scaled by half the air density times the air resistance coefficient times the cross-section area, divided by mass, times speed (football: air density 1.2, air resistance coefficient about 0.25 at speed and 0.45 when slow, area 0.038 square metres, mass 0.43 kg).
- magnus: a constant times the cross product of spin and velocity; tune the constant so a good strike bends 2-4 m over 20 m. Spin axis comes from where the player aims on the ball (side = curl, low = dip, high = float).
- Ground bounce: restitution about 0.6, rolling friction after; posts, crossbar and netting as simple analytic shapes.
- Keeper and wall are kinematic: reach test against the predicted trajectory, with reaction delay and a difficulty skill value.

## Tuning and tests
- Calibrate against measured references (a video of a real break gives friction, table size and break speed); note what stays uncalibrated, such as cushion bounce and spin.
- Tune against known references (a break shot, a bank, a 25 m free kick), not by feel alone.
- Unit tests: energy never increases on collision, no tunnelling at max speed, deterministic replay, no NaN.
- Disc games without spin: plan with ghost-striker geometry for each (piece, target) pair, direct and one-cushion banks by mirroring the target across the cushion, then verify every candidate with the real physics code. Split the work into short slices (about 14 ms) so the interface never freezes.
- A shot planner tries many combinations of angle, power and spin using this same physics code without drawing anything; keep that code fast.
