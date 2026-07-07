# The Modern State of Gaming — a HyperFrames example

A 60-second motion-graphics explainer, **authored entirely in HTML/CSS/JS and rendered to
MP4** with [HyperFrames](https://github.com/heygen-com/hyperframes) — HeyGen's open-source
"write HTML, render video" framework built for AI coding agents.

No timeline app, no After Effects. The whole video is one `index.html`: a DOM that declares
its own timing with `data-*` attributes and one paused GSAP timeline that HyperFrames seeks
frame-by-frame in headless Chrome, then encodes with FFmpeg.

![Scene contact sheet](snapshots/contact-sheet.jpg)

## The video

A seven-scene field report on where gaming is in 2026:

1. **Title** — "The Modern State of Gaming"
2. **The scale** — an animated count-up to a ~$190B global market
3. **Play is everywhere** — mobile / console / PC / cloud platform cards
4. **The forever game** — the live-service era (Fortnite, Roblox, Minecraft, GTA Online)
5. **One dev, millions of players** — the indie renaissance (Balatro, Vampire Survivors, Stardew)
6. **The tools are re-writing themselves** — AI-assisted game creation
7. **Outro** — "The game is just getting started"

> Figures are round, illustrative estimates for a motion piece, not a sourced market report.

Rendered output: [`renders/modern-state-of-gaming.mp4`](renders/modern-state-of-gaming.mp4)
(1920×1080, 30 fps, 60 s).

## What this demonstrates about HyperFrames

- **Video as a web page** — scenes are `class="clip"` elements with `data-start` /
  `data-duration` / `data-track-index`; the framework owns visibility per time window.
- **One seekable timeline** — a single `gsap.timeline({ paused: true })` registered on
  `window.__timelines["main"]`, built synchronously so every frame is reproducible from its
  time value alone (deterministic render).
- **A data count-up** — a proxy-object tween drives text + font-size together for the
  escalating `$190B` stat.
- **Deterministic ambient motion** — drifting neon glows use finite `repeat` + `yoyo`
  (no `repeat: -1`, no clocks, no randomness).
- **Hard-kill scene exits** — each scene fades out and pins `opacity: 0` at its clip boundary
  so non-linear seeking never leaves stale state.

## Run it yourself

Prerequisites: **Node.js 22+** and **FFmpeg**.

```bash
# live preview in the browser (hot reload)
npm run dev

# lint + validate + inspect the composition
npm run check

# capture still frames for review
npx hyperframes snapshot --at 2.5,11.8,22,31,40,49,57

# render to MP4
npm run render
```

## Project layout

```
index.html      # the entire composition — DOM timing + GSAP timeline
hyperframes.json # framework config (paths, registry)
meta.json        # project id / name
renders/         # rendered MP4 output
snapshots/       # frame captures used to verify the design
CLAUDE.md        # authoring guide + rules for AI agents editing this project
```

Built with [HyperFrames](https://hyperframes.heygen.com) · [builders-of-stuff](https://github.com/builders-of-stuff)
