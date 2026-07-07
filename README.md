# The Modern State of Gaming — a HyperFrames example

A ~53-second motion-graphics explainer, **authored entirely in HTML/CSS/JS and rendered to
MP4** with [HyperFrames](https://github.com/heygen-com/hyperframes) — HeyGen's open-source
"write HTML, render video" framework built for AI coding agents.

No timeline app, no After Effects. The whole video is one `index.html`: a DOM that declares
its own timing with `data-*` attributes and one paused GSAP timeline that HyperFrames seeks
frame-by-frame in headless Chrome, then encodes with FFmpeg.

![Scene contact sheet](snapshots/contact-sheet.jpg)

## The video

It plays as **one continuous camera flythrough** — no cuts, no dips to black. A virtual camera
dollies, pans, and zooms through a single wide "world" of seven stations, with parallax depth
(a drifting starfield, colored glow blobs, and giant ghost words behind each beat) so nothing
ever sits still:

1. **Title** — "The Modern State of Gaming"
2. **The scale** — the camera pushes in as a count-up hits a ~$190B global market
3. **Play is everywhere** — camera pulls back to reveal the mobile / console / PC / cloud row
4. **The forever game** — the live-service era (Fortnite, Roblox, Minecraft, GTA Online)
5. **One dev, millions of players** — the indie renaissance (Balatro, Vampire Survivors, Stardew)
6. **The tools are re-writing themselves** — AI-assisted game creation
7. **Outro** — the camera pulls back for "The game is just getting started"

> Figures are round, illustrative estimates for a motion piece, not a sourced market report.

Rendered output: [`renders/modern-state-of-gaming.mp4`](renders/modern-state-of-gaming.mp4)
(3840×2160, 30 fps, 53 s).

## What this demonstrates about HyperFrames

- **A virtual camera, not a slideshow** — all seven beats live at fixed coordinates in one big
  world; a `cam = {x, y, scale}` object is tweened between them and applied as a single
  `translate()/scale()` on the foreground layer every frame. Transitions *are* camera moves.
- **Parallax depth** — background layers (`#far`, `#stars`, `#mid`) translate at fractions of the
  camera position in the same `onUpdate`, so depth reads as real without any 3D engine.
- **Never-static motion** — a continuous sine drift rides on top of the camera during every
  "dwell," so even held beats keep breathing.
- **One seekable timeline** — a single `gsap.timeline({ paused: true })` on
  `window.__timelines["main"]`; every frame is reproducible from its time value alone.
- **A data count-up** — a proxy-object tween drives the number + font-size together, fired while
  the camera pushes in on the `$190B` stat.

## Bonus: `limits.html` — a "pushing HyperFrames to its limits" reel

A second ~44-second composition ([`reels/limits.html`](reels/limits.html)) that stress-tests what a
render-HTML-to-video engine can do **beyond fading text and counting numbers** — every effect
is deterministic (a pure function of timeline time) and, crucially, **canvas-free** so it
captures with the standard local renderer ([`reels/limits.html`](reels/limits.html)):

![Limits reel contact sheet](snapshots/limits-contact-sheet.jpg)

1. **SVG filter plasma** — a gradient warped by `feTurbulence` → `feDisplacementMap` →
   `feGaussianBlur`, animated via GSAP `attr` tweens. A generative "shader" with zero bitmaps.
2. **CSS 3D** — six cards on a `preserve-3d` ring under one `perspective` camera. Real Z depth,
   no WebGL, no library.
3. **DOM particle galaxy** — 600 `<div>`s perspective-projected and spun in code; every
   particle's `(x, y)` recomputed from `t`.
4. **SVG vector** — a path that draws itself via `stroke-dashoffset` (`getTotalLength()`), then
   morphs point-for-point between ring → star → play shapes.
5. **Filter compositing** — liquid metaballs: blobs blurred then threshold-sharpened with
   `feColorMatrix` so they fuse and split like fluid.
6. **Per-glyph decode** — kinetic type where each letter locks to its own timestamp.

A live `t = …s` readout in the corner underlines the core idea: the renderer seeks the one
paused GSAP timeline frame-by-frame, so any frame is reproducible from its time alone.

> **Engineering notes captured while building this** (real constraints of the current CLI):
> - `<canvas>`/WebGL layers don't capture in the default local renderer (`ctx.drawElementImage
>   is not a function`) — they need `--docker`. SVG filters + CSS 3D + DOM give you most of the
>   same visual range with none of that friction.
> - Drive per-frame logic from a tween with a **real animated proxy property**
>   (`tl.to({k:0}, {k:1, onUpdate})`), not an empty `{}` — and pin `opacity:0` at each clip
>   boundary so out-of-order seeks stay clean.

Render it with: `npx hyperframes render -c reels/limits.html --output renders/hyperframes-limits-reel.mp4`

## Run it yourself

Prerequisites: **Node.js 22+** and **FFmpeg**.

```bash
# live preview in the browser (hot reload)
npm run dev

# lint + validate + inspect the composition
npm run check

# capture still frames for review (camera arrivals)
npx hyperframes snapshot --at 2.5,10,18,26,34,42,50

# render index.html to MP4
npm run render

# render the limits reel
npx hyperframes render -c reels/limits.html --output renders/hyperframes-limits-reel.mp4
```

## Project layout

```
index.html       # main video — one continuous camera flythrough
reels/limits.html # bonus reel — SVG filters, CSS 3D, particles, morph, metaballs, decode
hyperframes.json # framework config (paths, registry)
meta.json        # project id / name
renders/         # rendered MP4 outputs
snapshots/       # frame captures used to verify the design
CLAUDE.md        # authoring guide + rules for AI agents editing this project
```

Built with [HyperFrames](https://hyperframes.heygen.com) · [builders-of-stuff](https://github.com/builders-of-stuff)
