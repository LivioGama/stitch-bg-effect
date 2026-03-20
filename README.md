# stitch-bg-effect

A tiny static page that reproduces the **Stitch** home background: a subtle dot grid with a soft cursor “flashlight” that fades out—same constants and mask behavior as in Stitch’s shipped UI.

## Demo

*The surface is all depth—*  
*no frame, only a field of faint stars.*  
*Light pools where you look, then forgets you—*  
*the grid goes on, unreadable, until you return.*

Open `index.html` and move the pointer: that’s the effect the copy sits on.

**Stack:** Google Sans Text, `#191a1f` canvas, `#666` / `#fff` dots, `10px` pitch, `120px` glow radius, `800ms` fade.

**Not included:** Stitch’s separate WebGL layers (Unicorn Studio); this is the CSS + DOM dot layer only.
