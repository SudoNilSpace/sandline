# Sandline

A blocky first-person shooter against bots, with three maps and five modes. It runs in the browser and works offline once saved.

## Put it on an iPhone

1. Open the game's web address in Safari and wait for "Saved. You can play offline."
2. Tap Share, then Add to Home Screen.
3. Open it once from the new icon while online, and wait for the same message.

After that it opens without a connection. Updates are picked up when you open it online, and show the next time it opens.

## Change the game

Edit `tools/game.html`, then run `python3 tools/build.py`. That rewrites `index.html`, `manifest.webmanifest` and `sw.js`, so don't edit those by hand.

Three.js (MIT) and the Saira fonts (OFL) are included. See `licenses/`.
