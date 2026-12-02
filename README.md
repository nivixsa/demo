# IndexDemo — Haunted Night

A single-file Halloween landing page (`index.html`) — plain HTML, CSS and JS, no build step.

Sections: night-sky hero (moon, stars, flying bats), countdown to Halloween night, clickable pumpkin patch, event cards, a random costume generator, and an FAQ. On desktop, ghosts and bats trail the mouse. Animations switch off when the system's "reduce motion" setting is on.

Fonts (Creepster, Inter) load from Google Fonts, so headings fall back to a plain font when offline.

## Run it

Open `index.html` directly in a browser, or serve it on your local network:

```bash
python -m http.server 8080 --bind 0.0.0.0
```

Then open `http://<this-PC's-IP>:8080` from any device on the same Wi-Fi. Press Ctrl+C to stop.

## Customize

Colors are CSS variables at the top of `index.html` (`--pumpkin`, `--slime`, `--night`, …). The countdown targets 7 PM on 31 October; change it in the `target()` function.
