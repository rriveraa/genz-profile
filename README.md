# GenZ Profile — LinkedIn Redesign Prototype

A single-screen mobile-first prototype reimagining the LinkedIn profile in a
GenZ-coded, editorial visual language. Built as a static HTML file, runnable
without any build step.

The persona is **Maya Solano** — a Brooklyn-based brand designer at Whisper
Studio. The prototype showcases six snap-scrolling cards: Profile, Currently,
Building, Stack, Vibes, and Open To.

## Run

```bash
# Any static server works. Easiest:
python3 -m http.server 8000

# Or via npm if you have node installed:
npm start
```

Then open `http://localhost:8000`. To preview on your phone, find your Mac's
local IP (`ipconfig getifaddr en0`) and visit `http://<ip>:8000` in mobile
Safari while on the same Wi-Fi.

For the most authentic phone preview, on iPhone Safari tap **Share → Add to
Home Screen** — this opens the prototype fullscreen with no Safari chrome.

## File structure

```
genz-profile/
├── index.html              # Entire prototype (HTML + inline CSS + inline JS)
├── README.md               # This file
├── package.json            # Provides `npm start` shortcut
├── .gitignore
└── assets/
    └── logos/              # Brand logos for the milestone timeline
        ├── RISD.png
        ├── Pentagram.png
        ├── Spotify.png
        ├── Whisper.png
        └── wise_whisper_llc_logo.jpg
```

## Design system

- **Type:** SF Pro system stack only, weights 400 and 500. No italics, no serifs.
- **Color:** one saturated swatch per card (`--c-{card}`) plus a `--soft` and
  `--tile` accent. Hero card is neutral white with pastels pulled from Maya's
  photo (peach + denim blue).
- **Shape:** all surfaces use `corner-shape: squircle` with bumped radii. Logo
  tiles are perfect circles (`corner-shape: round`).
- **Shadow:** Comeau-style hue-matched layered drop shadows; no colored glows.
- **Motion:** spring cubic-beziers (`--spring`, `--spring-soft`); milestone
  tiles cascade L→R with a 40ms stagger and snappier 0.55s transition.
- **Layout:** asymmetric 3-column grid per card. Photo spans cols 1–2 wider
  than the heading/description rhythm above it (rhythm-break, à la Material iOS
  Design's artist screens by geex-arts).
- **Icons:** Heroicons solid 24, fetched from jsDelivr with inline fallback
  SVGs that render instantly.
- **Audio waveform:** custom SVG icon (5 bars, half of Rachel McGrane's
  CodePen [VexWdX](https://codepen.io/rachelmcgrane/pen/VexWdX)) with staggered
  scaleY pulses on the "Ask about me" tile.

## External services

- **Picsum** — `picsum.photos/seed/{seed}/{w}/{w}` for project / album / vibe
  scene tiles. Always loads, deterministic by seed.
- **Unsplash** — verified portrait IDs for the hero photo and mutual avatars.
- **Heroicons** (jsDelivr) — `cdn.jsdelivr.net/npm/heroicons@2/24/solid/`
- **Brand logos** — local PNG/JPG files in `assets/logos/`. Loads lazily;
  if absent, the tile gracefully falls back to a colored monogram squircle.
