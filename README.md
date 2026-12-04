# Borrowed Time

A first-person 3D space game about **ageing and gravity**, built with three.js in a single HTML file.

You are 20 and have 80 years. Fly a spacecraft through neutron-star fields to the wormhole Ω before time (or a star) takes the rest. Age never reverses; it only runs faster the more curved space-time gets, the further you stray from the safe route, and when things hit you.

## Play

Open `index.html` in a browser (it loads three.js r149 from the jsDelivr CDN, so you need to be online). No build step.

## Controls

| Input | Action |
|---|---|
| Mouse (click the view to capture) | Look |
| W / S | Thrust / brake |
| A / D | Strafe |
| Space / Shift | Up / down |
| Arrow keys | Also steer |
| P / Esc | Pause |
| R | New life |
| M | Mute |

Touch: left side of the screen moves, right side looks.

## Rules of the void

- **Neutron stars** kill on touch. Inside the outer ring you are captured: thrust fades and controls lock while you spiral in.
- **Rocks** cost 5 years. **Orbiting debris** costs 2 years and shoves you.
- **Hunter ships** (from region 3) fire lasers: 1 year each, and 5 hits in a region doubles your ageing.
- **Chronons** (green crystals) slow ageing for 6 s.
- Every region has a **time limit** computed from an A* optimal path; run out and the region resets.
- Stay in the **flight lane** around the optimal route: leaving it ages you rapidly, and straying too far resets the region.
- Four difficulties (Easy, Normal, Hard, Insane) change object counts, slack and lives. Eight regions.

## Tuning

All gameplay knobs live in the `CFG` block near the top of the script (age rates, star radii, lane width, speeds). Level layouts are driven by the `TABLE` array and `levelSpec()`.

## Credits

Built with AI-assisted "vibe coding" for a 45-minute game jam on the theme *ageing + gravity*. Also available at [rajeshrs.in](https://rajeshrs.in).

## License

MIT
