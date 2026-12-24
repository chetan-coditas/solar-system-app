# Solar System Explorer

An interactive, single-page solar system visualization — built as plain HTML/CSS/JS with no build step or dependencies.

**Live demo:** https://chetan-coditas.github.io/solar-system-app/ (GitHub Pages) · https://solar-system-app.coditas.net (Coditas Lab)

## Features

- Click the Sun or any planet (or use the legend at the bottom) to open an info panel with distance, diameter, orbital period, day length, moon count, and a fun fact
- Drag anywhere on the stage to rotate your view of the system
- Play/Pause, adjustable speed, and toggles for orbit paths and labels
- Each planet has its own surface texture (bands, continents, craters) that stays lit from the Sun's actual direction as it orbits
- Saturn's layered rings, Earth's moon, a dashed asteroid belt between Mars and Jupiter, drifting nebula clouds, and the occasional shooting star

## Running locally

No build step — just open `index.html` in a browser, or serve the folder with any static file server:

```bash
npx serve .
```

## Tech

Plain HTML, CSS, and vanilla JavaScript. No frameworks, no dependencies.
