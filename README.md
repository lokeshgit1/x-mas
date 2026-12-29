# The Wishing Tree (`x-mas`)

An interactive 3D WebGL2 Christmas ornament showcase built in a single self-contained HTML file ([`glass-ornaments.html`](glass-ornaments.html)) using Three.js and custom GLSL shaders.

**Live Site:** https://wishing-tree.lokeshgit1.workers.dev

## Features

- **3D Glass Christmas Tree:** Refractive, chromatic glass tree with a glowing star topper, falling snow particles, snow accumulation on branches, and pointer dust/snow-sweep interaction.
- **Scroll-Driven Ornament Showcase:** Smooth scroll choreography transitioning from the tree hero into three turning 3D ornaments:
  - **Ruby Snowflake** (`$28`)
  - **Candy Cane** (`$24`)
  - **Glass Mandarin** (`$32`)
- **Catalogue & Demo Order Form:** Interactive quantity controls persisted in `localStorage` alongside a client-side demo checkout form (no charges or backend requests are made).
- **Adaptive Quality & Fallbacks:** Automatic frame-time quality scaling across 6 tiers and a 2D picture + canvas-snow fallback when WebGL2 is unavailable.
- **Self-Contained Assets:** `Manrope Variable` and `Great Vibes` fonts are embedded inline as WOFF2 data URLs; Three.js (`0.188.0`) loads via `<script type="importmap">` from `unpkg.com`, and ornament models/media load from CDN assets.

## Project Structure

```text
.
├── glass-ornaments.html   # Standalone HTML, CSS, shaders, and Three.js scene
├── package.json           # Static build and Cloudflare deploy scripts
├── .gitignore             # Ignores node_modules/, dist/, .cf/, .cloudflare/
└── README.md
```

## Run Locally

Because [`glass-ornaments.html`](glass-ornaments.html) uses `<script type="importmap">` and `<script type="module">`, serve the directory over HTTP rather than opening it via `file://`:

```bash
python -m http.server 4173
```

Then open `http://localhost:4173/glass-ornaments.html` in your browser.

### Optional URL Parameters

| Flag | Effect |
| --- | --- |
| `?info` | Displays live FPS, WebGL renderer, quality level, and viewport metrics |
| `?flat` | Forces the 2D image and flat-snow fallback mode |
| `?quality=0..5` | Locks rendering quality (`0` highest, `5` lightest) |
| `?angle=<deg>` | Locks the tree rotation angle in degrees |

## Build & Deploy to Cloudflare (Free Tier)

This project deploys as static assets on **Cloudflare Workers Static Assets** using Cloudflare's `cf` CLI (`Node.js >= 22.18`).

1. **Build the `dist/` output** (creates both `dist/index.html` and `dist/glass-ornaments.html`):

   ```bash
   npm run build
   ```

2. **Sign in to Cloudflare** (one-time setup):

   ```bash
   npm install --global cf
   cf auth login
   ```

3. **Deploy to Cloudflare:**

   ```bash
   npm run deploy
   ```

## Credit

[@Lokeshgit1](https://github.com/lokeshgit1)
