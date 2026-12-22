---
layout: project
slug: chap-sticky
title: Splat! Sticky (찹! 찐득이)
subtitle: A physics minigame built in vanilla JS — no engine
status: Live
order: 3
image: /assets/portfolio/chap-sticky/en/itch_cover.png
image_alt: Splat! Sticky cover
tech: [JavaScript, HTML5 Canvas, WebAudio, Capacitor, GitHub Actions]
mermaid: true
links:
  - label: itch.io (play)
    url: https://studiomangru.itch.io/splat-sticky
  - label: GitHub
    url: https://github.com/rumaniel/chap-sticky
permalink: /portfolio/chap-sticky/
lang: en
page_id: project-chap-sticky
---

A physics minigame where you **flick a sticky toy at a wall**, it splats and clings, then tumbles down as its grip wears off. Score = time hung × bullseye-ring multiplier. Add spin on release and the throw curves via the **Magnus effect**. **No engine, no library, no asset files** — vanilla JavaScript + HTML5 Canvas, graphics drawn in code, audio synthesized with WebAudio. A 2026 Minigame Makers Challenge entry, live on itch.io and in internal testing on Google Play.

![Play loop — aim, throw, stick, crawl](/assets/portfolio/chap-sticky/en/itch_play.gif)

<div class="shot-grid shot-grid--five">
  <a href="/assets/portfolio/chap-sticky/en/itch_s1_aim.png"><img src="/assets/portfolio/chap-sticky/en/itch_s1_aim.png" alt="Aiming the throw" width="960" height="1600" loading="lazy"></a>
  <a href="/assets/portfolio/chap-sticky/en/itch_s3_curve.png"><img src="/assets/portfolio/chap-sticky/en/itch_s3_curve.png" alt="Loading spin for a Magnus curve" width="960" height="1600" loading="lazy"></a>
  <a href="/assets/portfolio/chap-sticky/en/itch_s2_crawl.png"><img src="/assets/portfolio/chap-sticky/en/itch_s2_crawl.png" alt="Hanging on to the chalkboard" width="960" height="1600" loading="lazy"></a>
  <a href="/assets/portfolio/chap-sticky/en/itch_s4_party.png"><img src="/assets/portfolio/chap-sticky/en/itch_s4_party.png" alt="Party mode (simultaneous crawl)" width="960" height="1600" loading="lazy"></a>
  <a href="/assets/portfolio/chap-sticky/en/itch_s5_glass.png"><img src="/assets/portfolio/chap-sticky/en/itch_s5_glass.png" alt="Window" width="960" height="1600" loading="lazy"></a>
</div>

## At a glance

| Property | Value |
| --- | --- |
| Engine | None — vanilla JavaScript + HTML5 Canvas |
| Web build runtime dependencies | 0 (and 0 image or audio files → runs from `file://` by double-click) |
| Modules | 16 JS files, loaded in `<script>` order with no build step |
| Modes | Practice (5-throw rounds + localStorage leaderboard), Party (2–8 player hot-seat + simultaneous crawl) |
| Content | 3 toys (man/octo/star) · 4 walls (chalkboard/living room/window/fridge) · 12 achievements |
| Checks | 6 simulation scripts that run the real game files in Node |
| Mobile packaging | Capacitor 8.5 → Android AAB |
| Deployment | Tag-driven GitHub Actions → itch.io (butler) + Google Play (internal testing) · v1.2.0 |

## Architecture

16 JS modules register onto a `window.ST` namespace through plain `<script>` tags, with no build step. Drawing rules and data come first, then physics, then screens and the game loop. Modules look each other up through `ST.*` at call time, so load order only has to be right for definitions.

<div class="mermaid" markdown="0">
flowchart LR
  L1["i18n · art · view · room"] --> L2["shapes · materials"]
  L2 --> L3["audio · score · achievements"]
  L3 --> L4["physics · input · sticky"]
  L4 --> L5["ui · modes · main · platform"]
</div>

Gameplay runs on **two state machines**: one for the whole life of a throw, and one for what happens after the toy sticks.

<div class="mermaid" markdown="0">
flowchart TD
  subgraph GSM["Game state machine (main.js)"]
    direction LR
    idle --> aim --> fly
    fly --> stuck --> fall --> done
    fly --> bounceoff --> done
    fly --> floorflop --> done
    fly --> fall
    fly -. "party: landing only" .-> done
    done -. "after all throws: crawl together" .-> simul
    simul --> done
  end
</div>

<div class="mermaid" markdown="0">
flowchart TD
  subgraph SSM["Sticky phase machine (sticky.js)"]
    direction LR
    settle --> hold
    hold <--> roll["roll (cartwheel)"]
    hold <--> swing["swing (hanging)"]
    hold <--> tumble["tumble (down the wall)"]
    roll --> swing
    roll --> tumble
    swing --> tumble
    hold --> peel
    peel --> drop["falls off"]
    hold --> drop
    swing --> drop
    tumble --> drop
  end
</div>

Four coordinate systems are kept distinct — world (meters), wall-normalized, a 480×800 virtual screen, and shape-local. Physics runs only in world coordinates; rendering projects to the virtual screen. 480×800 is a safe area and the canvas covers the whole device screen, so a different aspect ratio shows more of the room instead of letterbox bars.

## Deterministic flight: same landing at 60/90/120/144 Hz

The core requirement of a physics minigame is that **the same throw always lands in the same place**. If the landing point drifts with frame rate or a hitch, a skill game becomes a luck game. `stepFlight` accumulates frame time and **integrates in exact 1/120 s steps**, then **linearly interpolates** to the wall plane so the collision state is decoupled from frame length.

```js
// game/js/physics.js — fixed-timestep accumulator
f.acc = (f.acc || 0) + dt;
while (f.acc >= H_STEP - 1e-9) {
  f.acc -= H_STEP;
  const h = H_STEP;                            // exactly 1/120 s
  // … keep pre-substep state (px, py, pz, pvx, …) …
  f.vy -= TUNE.GRAVITY * h;
  f.vx += TUNE.MAGNUS * f.spin * f.vz * h;      // Magnus curve
  f.spin *= 1 - TUNE.SPIN_DECAY * h;
  // … integrate x / y / z / angle …

  if (f.z >= TUNE.WALL_Z) {
    // interpolate to the wall → landing pos/vel independent of frame length
    const u = f.z > pz ? (TUNE.WALL_Z - pz) / (f.z - pz) : 1;
    f.x = px + (f.x - px) * u;
    // … y / vx / vy / angle / spin interpolated by u too …
  }
}
```

An early version always split a frame in two, so the step size followed the frame length. That produced a "100 ms hitch shifts the landing 2 cm and the toy bounces off the window frame" bug. An adversarial review reproduced it. After switching to a fixed step plus interpolation, landing coordinates showed **Δ=0 across 5,280 cases, using 22 frame schedules that mix refresh rates, hitches and jitter**.

## Crawl v3: getting rid of the script

Everything up to the landing is deterministic, but **what happens after it sticks is random on purpose**. When I measured the previous version, it was replaying nearly the same script. On the chalkboard, Sticky Man rolled 2–3 times in 96% of throws and came off the same way in 97%. So instead of playing back a set motion, movement now comes from **which pads are still stuck**.

- **Held up from below, and one side lets go:** the toy cartwheels around the remaining point. Its center of mass decides the direction.
- **Hanging from a single pad above:** it swings like a pendulum, and if a free arm reaches the wall at the end of a swing, it catches on.
- **Landing is a probability**, set by the remaining grip and the wall. After a miss, it keeps hanging if the pivot still holds; otherwise it tumbles down the wall and gets more chances to stick.

The cartwheel and the hang are one equation. With the center of mass above the pivot the toy topples; below it, the toy swings.

```js
// game/js/sticky.js — pendStep: one step of a rigid pendulum tied to P.pivot
const rx = st.x - P.pivot.x, ry = st.y - P.pivot.y;
const L = Math.max(0.05, Math.hypot(rx, ry));
let th = Math.atan2(rx, ry);                          // 0 = straight above the pivot
P.w += ((V3.PIV_G / Math.max(V3.PIV_LMIN, L)) * Math.sin(th) - damp * P.w) * dt;
const d = Math.max(-0.3, Math.min(0.3, P.w * dt));    // per-frame rotation cap (stability)
th += d;
st.x = P.pivot.x + Math.sin(th) * L;
st.y = P.pivot.y + Math.cos(th) * L;
st.angle += d;
P.turned += Math.abs(d);
```

I compared the two versions on the same 1,500 seeded throws (chalkboard × Sticky Man, simulated average player).

| | v2 | v3 |
| --- | --- | --- |
| Moves per throw | 2–3 in 96% of throws | Spread from 0 to 7+ (most common: 4, at 33%) |
| How it comes off | Missed landing 97% | After several tumbles 47% · while hanging 32% · missed landing 22% |
| Sideways travel (median) | 0.11 m | 0.38 m |
| Hang time (median) | 10.8 s | 13.9 s |

The motion changed a lot, but I kept the average score over all 3 toys × 4 walls within a few percent of the old version, so score-based unlocks still come at the same pace.

## Art redraw: the drawing rules live in one file

In v1.0.2 I redrew everything: characters, walls, the room, the HUD and the menus. The old art mixed flat shapes with no outline, dark gradients, and emoji icons that look different on every platform. The new art follows rules set in a single file, `art.js`.

- **Only the foreground gets an outline.** The toys, bonus spots and UI share one plum ink line (`#33204d`). Background props are drawn thin and without ink, so the toy stands out from the wall.
- **Two tones plus one highlight.** The toys are just a base color, a shade underneath, and a white highlight.
- **What you see is what sticks.** Window bars, the fridge handle and the chalkboard frame are drawn straight from the no-grip data (`noGrip`/`zone`). If a spot looks like it won't hold, it won't.
- **Every icon is a vector.** One function, `achIcon`, draws all 12 achievement icons: cropped to a circle in the game, exported square for the Play Console.

![The 12 achievement icons — square for the Play Console, round in the game](/assets/portfolio/chap-sticky/ach_sheet.png)

The redraw left the physics data (sticky points and grip zones) untouched, which I confirmed against the simulation baseline. The cover, screenshots and play GIF are also shot by capture scripts using **the game's own renderer**, in Korean and English, so the store art matches the game.

## No engine, no assets

The web build has zero runtime dependencies, on purpose.

- **All graphics are code-drawn** — Canvas paths and inline SVG. Zero image files.
- **All sound is WebAudio synth** — zero audio files. Copyright-clean, near-zero footprint.
- **No build step** — double-click `game/index.html` and it runs, even from `file://`.

That keeps file size and copyright risk down, while mobile is just a Capacitor wrapper that emits an AAB — a simple pipeline.

## Deployment

`package.json` is the only source of the version number, and a tag just points at it. Pushing a tag triggers GitHub Actions to (1) upload the web build to itch.io via butler, and (2) ship the Capacitor-wrapped Android AAB to the Google Play internal testing track. If the tag and `package.json` disagree, the deploy stops. Web and mobile share the **same vanilla-JS core**, so one codebase serves both platforms.

## Decisions worth calling out

- **No engine.** A single minigame doesn't need a Unity/Godot runtime. I traded that for instant load, copyright-clean assets, and a tiny footprint — at the cost of hand-writing the physics, rendering, and audio.
- **Skill is deterministic, the aftermath is random.** A throw has to be reproducible at any frame rate for this to be a skill game. But if everything after the landing were identical too, it would get old fast. The landing is where I drew the line.
- **Playtests catch what simulation can't.** Playtest feedback was that the toy barely stuck, and only when thrown gently. The simulation had missed it because it assumed players aim for the right zone on the gauge. I left the physics alone and scaled finger speed by 0.5, so a normal flick now sticks.
- **Adversarial review.** Subtle problems like the frame-dependent landing came out of reviews that set out to break the game. I reproduced them, fixed them, and kept check scripts to stop them from coming back.

## Try it

The **itch.io** button plays it right in the browser, and the full source is public on **GitHub**.
