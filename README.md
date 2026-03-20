# stitch-bg-effect

**Live demo:** [stitch-bg-effect.vercel.app](https://stitch-bg-effect.vercel.app/)

Single-file static page that mirrors Google **Stitch**’s homepage treatment: a fine dot grid on a dark shell, with a cursor-driven “flashlight” that brightens dots under the pointer and eases back when you move away. Constants (step, colors, mask radius, fade duration) match the shipped UI behavior, not a generic recreation.

## Try it

Open the [live site](https://stitch-bg-effect.vercel.app/) and move the mouse over the background. To run locally, open `index.html` in a browser—no build step.

## Copy on the page (demo text)

*The surface is all depth—*  
*no frame, only a field of faint stars.*  
*Light pools where you look, then forgets you—*  
*the grid goes on, unreadable, until you return.*

## Stack snapshot

| Piece | Value |
| --- | --- |
| Typeface | Google Sans Text |
| Canvas | `#191a1f` |
| Dots (base / lit) | `#666` → `#fff` |
| Grid step | `10px` |
| Glow radius | `120px` |
| Fade-out | `800ms` |

## Scope

This repo implements the **CSS/DOM dot layer** only. Stitch also ships separate **WebGL** layers (e.g. Unicorn Studio); those are not reproduced here.
