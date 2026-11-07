# IndexDemo

A single-file demo landing page (`index.html`) — plain HTML, CSS and JS, no build step.

Sections: hero, feature cards, animated stats, FAQ, and a demo email form (nothing is sent). Follows the system light/dark theme, with a toggle in the nav bar.

## Run it

Open `index.html` directly in a browser, or serve it on your local network:

```bash
python -m http.server 8080 --bind 0.0.0.0
```

Then open `http://<this-PC's-IP>:8080` from any device on the same Wi-Fi. Press Ctrl+C to stop.

## Customize

Colors are CSS variables at the top of `index.html` (`--accent`, `--bg`, …), with a separate set for dark mode.
