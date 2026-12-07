---
name: ascii-scene-animation
description: Build procedural 3D ASCII short films and lightweight browser demos with a timed camera, depth-aware glyph shading, and offline replay. Use when the deliverable is moving text art, not merely a terminal-themed page.
---

[@mkagenius on X](https://x.com/mkagenius)

# Animate a 3D scene in ASCII

1. **Storyboard an action, not a dashboard.** Establish one object; give it a visible event and aftermath. Draw the action before adding labels. Color is a secondary cue, not the only way to tell states apart. Build a camera reveal that makes the ending physically clear.
2. **Render against a fixed text-cell grid.** Cast a camera ray through each cell. Use slab intersections for boxes and analytic hits for spheres/ellipsoids; use bounded SDF raymarching for smooth blended or articulated shapes. Keep camera, materials, object IDs, depth and normal in the renderer, not in the DOM. Factor the measured glyph width and line height into projection; a square-pixel assumption distorts objects.
3. **Use two independent cues for form.** Map light/texture to a density ramp, and add a sparse depth-edge pass for contour glyphs. Choose slashes and bars from silhouette direction, not brightness. Depth-test fine geometry and trails. Render a still without labels; if the object disappears into texture, simplify the ramp, strengthen its lighting, or change camera before adding detail.
4. **Share a deterministic clock.** Expose `frame(seconds, cameraOffset)`; drive movement, cuts, and optional synthesized sound cues from the same timeline. Use wall time in the browser and fixed steps for film export. Keep texture samples stable to avoid accidental shimmer, and use one common glyph baseline so dots and underscores land in the right places.
5. **Deliver at the right fidelity.** For portable browser art use one HTML file and one visible `pre`, grouped color spans, no fetched assets, and a clear Play/Replay control. Add keyboard equivalents for orbit and accessible state captions. Do not autoplay unless requested; preserve pause, and check the phone composition separately. For sharing as video, export the same frames rather than screen recording an uneven browser run.
6. **Verify.** Inspect the first read, main visual event, and last frame at desktop and phone sizes. Assert printable ASCII for all rendered cells, fixed dimensions and finite timing; check local playback, pause/replay, orbit, zero network dependencies, decoded video duration and audio sync. Report whether it is a narrative illustration or actual product execution.

Technique reference: [ChetasLua's pelican.ride](https://github.com/ChetasLua/pelican-ride) ([live demo](https://chetaslua.github.io/pelican-ride/)). Its renderer uses SDFs, per-glyph rays, depth-tested wireframe details, and material palettes in a text-only view. This skill describes the technique and does not include original code or assets.
