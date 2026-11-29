# Waybite

**Sights and bites along the way.**

Waybite is a road trip companion that shows you the hidden gems and local food along your route, not just the places everyone already knows about. Enter where you're starting and where you're headed, and Waybite finds what's worth pulling over for in between.

**Live site:** [waybite.netlify.app](https://waybite.netlify.app)

---

## Why I'm building this

Every time my friends and I go on a road trip, we spend hours researching what to see and where to eat along the way. Search results always show the same crowded, top 10 places. Waybite is my answer to that: one map, your route, and the underrated stops that make a trip memorable.

## What's built so far

- **Landing experience:** a full-screen road video with a seamless loop. One scroll dims the video and drops in a folded vintage map that unfolds in real 3D (accordion folds, then the bottom half), then tilts up to face you.
- **Hand-drawn map, drawn in code:** coastlines with ripple lines, islands, lakes, forests, mountains, villages, ships, compass roses and an ornate border, all drawn with the Canvas API. The paper is aged with stains, foxing, wrinkles, worn folds and torn edges.
- **Animated route:** a dashed ink route draws itself across the map, and photo prints of hidden gems and local food are taped down at each stop, with a hover detail showing where each place is from.
- **Phone friendly:** a separate phone layout, swipe-to-start, tap labels on photos, and graceful handling when a phone blocks video autoplay (like iPhone Low Power Mode).

## Coming next

- Real routes and places from the Google Maps Platform (Routes API and Places API)
- Results page with the map, a list of stops, filters for sights and food, and a detour slider
- A secure backend with Netlify Functions so API keys never reach the browser
- Saved trips with Neon Postgres

## Tech stack

- HTML, CSS and vanilla JavaScript
- CSS 3D transforms for the map unfold
- Canvas API for the map artwork, paper aging and torn edges
- Netlify for hosting, with automatic deploys from GitHub
- Planned: Google Maps Platform, Netlify Functions (Node.js), Neon Postgres

## Running it locally

1. Clone the repo.
2. Open the folder in VS Code.
3. Start a local server (for example, the Live Server extension's **Go Live** button) and open `index.html`.

The page needs a local server rather than opening the file directly, because the browser loads the video and photos from the `assets` folder.

## Costs

Waybite is designed to run for free on the Google Maps Platform free tiers, with daily quotas as a safety net. See [COSTS.md](COSTS.md) for the full breakdown.

## Credits

- Road video from [Pexels](https://www.pexels.com)
- Place and food photos from [Unsplash](https://unsplash.com)
- Typefaces: [Overpass](https://fonts.google.com/specimen/Overpass) and [IM Fell English](https://fonts.google.com/specimen/IM+Fell+English) from Google Fonts

---

Built by [Rohan Dhall](https://linkedin.com/in/rohandhall)
