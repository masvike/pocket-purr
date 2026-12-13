# Pocket Purr

A virtual kitten in a cosy, modern pastel style: a little room, a dock of care buttons and need meters, in the spirit of the pocket pet games from the old days.

- A kitten hatches from an egg (tap the egg to keep it warm)
- Look after it with the pixel icons: **feed** (fish or a treat), **light** (switch off at bedtime), **play** (a left-or-right guessing game), **medicine**, **wash**, **clean the litter box**, **cuddle** and **status**
- The icon that needs attention hops up and down
- The kitten grows from baby to kid to adult in real time, sleeps at night and keeps getting hungry and messy while the game is closed
- If it is neglected for about a day it gets sick; after about three days without care it goes to live with Grandma and you can hatch a new egg
- Sounds made in the browser, with an on/off switch
- Works offline once installed

## Install on a phone

The game runs from GitHub Pages at `https://masvike.github.io/pocket-purr/`.

- **iPhone:** open the address in Safari → Share → Add to Home Screen
- **Android:** open it in Chrome → ⋮ menu → Install app

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | App name, colours and icons for "Add to Home Screen" |
| `sw.js` | Service worker that caches the game for offline play |
| `icon-*.png` | App icons |
| `tools/build.py` | Adds the web-app tags to a plain game page |

When you change `index.html`, also bump `VERSION` in `sw.js` so installed copies pick up the update.
