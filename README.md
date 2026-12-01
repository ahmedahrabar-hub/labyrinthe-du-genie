# Le Labyrinthe du Génie

A math maze game for a math club's general assembly. Players race through the same maze to the treasure (∎), solving 8 challenges on the way: mental calculation, logic sequences, and a final word problem. The fastest time wins.

**Play it:** https://labyrinthe-roan.vercel.app

## Features
- Same maze for every player (set by a maze code, default `AG2026`), randomly rotated or flipped so it can't be memorized by watching
- Challenges are generated with new numbers each time: 4 calculations, 3 logic sequences, 1 riddle
- Wrong answers add time (+5 / +8 / +12 s); skipping costs +20 s
- Leaderboard saved in the browser, one official attempt per name
- Organizer panel: change the maze code, add scores from other laptops, remove scores, animated top-3 podium
- Keyboard (arrows / ZQSD) and touch controls (drag on the maze or on-screen arrows)
- Generated music and sound effects, mute with **M**

## Run locally
It's a single file: open `index.html` in a browser.

## Deploy
```bash
vercel --prod
```
