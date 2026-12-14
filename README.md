# palatable

**A colour palette generator for designers and developers, built with React and Vite.**

palatable generates harmonious colour palettes from colour-theory rules. You can lock the colours you like, regenerate the rest, apply stylistic filters, save palettes in the browser, and export them as PNG swatches. It also includes a gallery of palettes taken from famous paintings.

> **Live demo:** [palatable.netlify.app](https://palatable.netlify.app/)

![The palatable generator showing a five-colour palette, with each swatch labelled by name and hex code](.github/screenshot.png)

---

## Features

### Palette generator

- **One-key generation.** Press the space bar (or the Generate button) to create a new palette.
- **Colour-theory modes.** Random, Monochromatic, Complementary, Split Complementary, Analogous, Triadic and Tetradic. Each mode computes hue relationships from a chosen seed colour, adds a small controlled random variation, and clamps saturation and lightness to a range that stays readable.
- **Seed colour.** Choose a base colour with the native colour picker, and the selected mode builds the palette around it.
- **Filters.** Light, Dark, Vibrant, Muted, Neon, Pastel, Rich, Metallic and Vintage. Each filter is a transform in HSL space that runs after generation.
- **Lock and regenerate.** Lock individual colours so they are kept when the rest of the palette is regenerated.
- **Add and remove colours.** A palette can hold 1 to 8 colours. You can insert a new colour at any position, and the controls disable themselves at the limits.
- **Human-readable colour names.** Each swatch shows the nearest named colour from a dataset of about 31,000 names (for example "Benthic Black").
- **Accessible text contrast.** Text colour on each swatch is switched between light and dark according to the swatch's relative luminance.
- **Copy to clipboard.** Click a swatch to copy its hex code, with toast feedback.

### My Palettes

- Save the locked colours of a palette with a name and description. A random name is suggested as a placeholder.
- Saved palettes are kept in `localStorage`, so no account or backend is needed.
- **Download as PNG.** Swatches are rendered to an image with `html2canvas` at 2× scale for crisp output.
- Delete palettes you no longer need.

### Famous Palettes

- A curated gallery of 12 palettes taken from well-known artworks (Vermeer, Van Gogh, Hokusai, Dalí, Magritte and others), shown next to the paintings themselves.
- Images are lazy-loaded for performance.

### Responsive design

- Mobile-first CSS with breakpoints at 600px, 768px, 1024px and 1281px, and a collapsible navigation menu on small screens.

---

## Tech stack

| Area                    | Technology                                                                                                        |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- |
| UI framework            | [React 18](https://react.dev/) (function components and hooks)                                                    |
| Build tool / dev server | [Vite 4](https://vitejs.dev/) with `@vitejs/plugin-react`                                                         |
| Routing                 | [React Router 6](https://reactrouter.com/) (nested routes with a shared layout)                                   |
| State management        | React Context API (`ColorContext`, `OverlayContext`)                                                              |
| Colour science          | [chroma-js](https://gka.github.io/chroma.js/) (CIE ΔE colour difference) and hand-written HSL/RGB/hex conversions |
| Image export            | [html2canvas](https://html2canvas.hertzen.com/)                                                                   |
| IDs                     | [nanoid](https://github.com/ai/nanoid)                                                                            |
| Icons                   | [react-icons](https://react-icons.github.io/react-icons/)                                                         |
| Styling                 | Plain CSS (custom properties, flexbox, media queries) and Google Fonts                                            |
| Linting                 | ESLint with the React, React Hooks and React Refresh plugins                                                      |
| Data tooling            | Python 3 scripts for cleaning and preparing the colour-name dataset                                               |

---

## How it works

### Palette generation (`src/utils.js`)

All generation happens in **HSL space**, which makes colour-theory relationships simple hue arithmetic:

| Mode                | Hue rule (relative to seed)                            |
| ------------------- | ------------------------------------------------------ |
| Complementary       | +180°                                                  |
| Split Complementary | +180° ± 30°                                            |
| Analogous           | ±30°, ±60°                                             |
| Triadic             | +120°, +240°                                           |
| Tetradic            | +90°, +180°, +270°                                     |
| Monochromatic       | ±8° hue, with wider saturation and lightness variation |

Each colour receives a small random jitter (about ±10) so that repeated generations feel fresh. Saturation and lightness are then clamped to avoid muddy or washed-out results. A `generateColors(seed, mode, count, filter)` dispatcher looks up the generator and filter in maps of functions, so adding a new mode or filter only means adding one entry.

### Colour naming

`src/hexNames.json` holds about 31k `{ hex, name }` entries sorted by hex value. To find the name for a generated colour, the app runs a binary search over the sorted list. It scores the candidates visited along the way with **chroma-js ΔE** (perceptual colour difference) and keeps the closest match. This gives a fast, good-enough name lookup without scanning the full list on every generation.

### Text contrast

`getContrastingTextColor` computes relative luminance (`0.2126 R + 0.7152 G + 0.0722 B`) and picks near-black or near-white text, so hex codes and names stay legible on any swatch.

### State

- **`ColorContext`** holds the generator state: seed colour, mode, filter, count, the colour array (including lock state) and the visibility of the modals. It also provides `generatePalette()`, which keeps locked colours and regenerates only the unlocked ones.
- **`OverlayContext`** holds UI overlay state (nav menu and settings panel).
- Saved palettes are stored in `localStorage` under the `my-palettes` key.

---

## Project structure

```
palatable/
├── index.html                  # Vite entry HTML
├── vite.config.js
├── package.json
├── public/
│   └── _redirects              # Netlify rule: serve index.html for every route
└── src/
    ├── main.jsx                # React root
    ├── App.jsx                 # Router and context providers
    ├── utils.js                # Colour conversion, generation modes, filters, naming
    ├── famousPalettes.js       # Curated artwork palettes
    ├── hexNames.json           # ~31k colour names, sorted by hex
    ├── css/styles.css          # Global, mobile-first styles
    ├── assets/                 # Icons and artwork images
    ├── context/
    │   ├── ColorContext.jsx    # Palette and generator state
    │   └── OverlayContext.jsx  # Nav and settings overlay state
    ├── pages/
    │   ├── Generator.jsx       # Main palette generator (route "/")
    │   ├── MyPalettes.jsx      # Saved palettes and PNG export
    │   ├── Famous.jsx          # Artwork palette gallery
    │   └── Trending.jsx        # Placeholder ("coming soon")
    ├── components/
    │   ├── Layout.jsx, Header.jsx, Nav.jsx
    │   ├── Color.jsx           # A single swatch (lock, copy, remove, insert)
    │   ├── GeneratorControls.jsx, Settings.jsx
    │   ├── Btns/               # Generate, Save, Add and Remove buttons
    │   └── Modals/             # Copy toast, save dialog, save-disabled notice
    └── python/                 # One-off scripts used to build hexNames.json
```

---

## Getting started

### Prerequisites

- Node.js 18 or later
- Yarn (a `yarn.lock` is committed), or npm

### Install and run locally

```bash
git clone https://github.com/maxkatilius/palatable.git
cd palatable
yarn install        # or: npm install
yarn dev            # or: npm run dev
```

Then open the URL Vite prints (usually http://localhost:5173).

### Available scripts

| Command        | Description                                           |
| -------------- | ----------------------------------------------------- |
| `yarn dev`     | Start the Vite dev server with hot module replacement |
| `yarn build`   | Build an optimised production bundle into `dist/`     |
| `yarn preview` | Serve the production build locally                    |
| `yarn lint`    | Run ESLint across `.js` and `.jsx` files              |

---

## Build and deployment

palatable is a fully static single-page app with no backend. All state lives in the browser. It is hosted on **[Netlify](https://palatable.netlify.app/)**.

```bash
yarn build
```

This writes hashed, minified assets to `dist/`, which is the folder Netlify publishes.

| Netlify setting   | Value        |
| ----------------- | ------------ |
| Build command     | `yarn build` |
| Publish directory | `dist`       |

**Client-side routing:** the app uses React Router's `BrowserRouter`, so routes such as `/famous` and `/my-palettes` exist only in the browser. [`public/_redirects`](public/_redirects) tells Netlify to serve `index.html` for every path (`/*  /index.html  200`). React Router then renders the right page, so deep links and page refreshes work. Vite copies everything in `public/` into `dist/`, so the rule is deployed with each build.

---

## Colour-name data pipeline

The colour-name dataset was compiled from raw public colour-name lists and cleaned with small Python scripts in `src/python/`:

- `color_data_conversion.py`: normalises the raw data into a `{ HEX: name }` map
- `color_conversion.py`: merges multiple sources and removes duplicate hex values
- `hex_convert.py` and `sort_by_hex.py`: sort the entries by hex value, which the binary-search lookup requires
- `removeNums.py` and `fixNames.py`: remove stray digits and broken escape sequences from names
- `update.py`, `wrap.py` and `color_name_data_conversion.py`: convert between JSON and JS module formats

These scripts are one-off tools for preparing data. They are not part of the runtime build.

---

## Roadmap

- **Trending page:** community or popular palettes (currently a placeholder)
- Export to CSS variables, Tailwind config or JSON
- Contrast checks against WCAG thresholds for colour pairs
- Shareable palette URLs
- Unit tests for the colour conversion and generation utilities

---

## Author

**Max Katilius**: [GitHub @maxkatilius](https://github.com/maxkatilius)
