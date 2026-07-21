# Wiggly Worms

A playful interactive toy where you grow little worm creatures up from the bottom of the screen. Press and hold, and a worm traces a wiggling path upward; the shape of its wiggle gives it a personality, and each one sings.

**▶ Play it: https://thomaspavitte-beep.github.io/wiggly-worms/**

## How to play

- **Press and hold** anywhere to grow a worm. Length follows how long you hold,
  and the worm sings its song the whole time.
- **Move while holding** to steer the worm as it climbs.
- **Hover** over a resting worm and it performs its song once through.
- **✳ auto** grows worms on its own, hands free.
- **⚙ tune** opens sliders for thickness, wiggle, loopiness, shadow, sound and more. Settings are saved in your browser.
- **C** clears the scene, **N** rolls a new seed.

## Personalities

Every worm's character comes from one shared set of parameters that shapes its
wiggle, its growth, its weight, its face and its voice:

- **Nervous** — thin, quick, tight flutters, darting eyes and a worried voice.
- **Lazy** — fat, slow, fat loops, droopy eyes and a low rumble.
- **Bold** — a straight confident climb with the occasional showpiece loop, and a bright voice.

## Notes on the making

- Single self-contained `index.html`, drawn with [p5.js](https://p5js.org/).
- Seeded and reproducible: one seed drives the palette, personality assignment
  and every wiggle, so any scene can be recreated. Add `?seed=1234` to the URL.
- Bodies are single rounded strokes. Where a worm crosses itself the later part
  paints over the earlier one, and a soft occlusion gradient gives the loops depth.
- Worm-on-worm depth is a real drop shadow that only ever falls on other worms,
  never on the background.
- Every worm sings a little cartoon song, pitched slightly differently per
  worm and bending with the body: pitch wavers with the wiggle and swoops
  through loops.

Part of an ongoing "four shapes" drawing practice. This one is the line.
