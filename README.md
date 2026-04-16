# ⟁ Flow Field Generator

> An interactive generative art tool driven by Simplex noise — runs entirely in the browser, zero dependencies, no build step.

**[▶ Live Demo on GitHub Pages](https://karaman7090.github.io/flow-field-generator/)**

---

## What is a Flow Field?

A flow field is a grid where each cell holds a vector (direction/angle). Those angles are computed from Perlin/Simplex noise — a smooth, organic pseudo-random function. Thousands of particles are dropped into this field; each particle reads the angle at its current position and follows it. Because the particles don't fully clear the canvas each frame, they leave fading trails that accumulate into sweeping, organic patterns reminiscent of ink in water, wind, smoke, or ocean currents.

The Z-axis of 3D noise is animated over time, which makes the field slowly morph — the patterns breathe and evolve.

---

## Screenshots

| Calm Waters | Solar Storm | Ink Bloom | Nebula |
|-------------|-------------|-----------|--------|
| 🌊 Ocean palette, slow | ☀️ Fiery, fast | 🖋️ Black on cream | ✨ Cyberpunk palette |

| Aurora | Electric Dreams | Forest Mist | Sandstorm |
|--------|-----------------|-------------|-----------|
| 🌌 Green → purple gradient | ⚡ Neon chaos | 🌿 Slow greens | 🌪️ High-speed dust |

---

## Controls

### Sliders

| Parameter | Range | Effect |
|-----------|-------|--------|
| **Particles** | 100 – 15 000 | Number of active particles |
| **Speed** | 0.5 – 5 | Pixels moved per frame |
| **Noise Scale** | 0.001 – 0.02 | Zoom level of the noise field. Low = broad sweeps, high = tight curls |
| **Noise Speed** | 0 – 0.01 | Rate at which the field evolves over time. 0 = static field |
| **Trail Fade** | 0.005 – 0.1 | Alpha of the background overlay each frame. Low = long persistent trails |
| **Line Width** | 0.5 – 3 | Stroke width of each particle trail |
| **Angle Multiplier** | 1 – 8 | Scales the noise angle. Higher = more chaotic, swirling patterns |

### Color Modes

| Mode | Description |
|------|-------------|
| **Palette** | Choose from 6 curated palettes (Ocean, Sunset, Forest, Neon, Ink, Cyberpunk) |
| **Monochrome** | Single color picker — all particles share one hue |
| **Gradient** | Two color pickers; color interpolates by Y position |
| **Rainbow** | HSL cycling driven by particle position |
| **Velocity** | Particle color reflects the local field angle |

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Pause / Resume animation |
| `R` | Randomize all parameters (always aesthetic) |
| `C` | Clear canvas and respawn particles |
| `S` | Save PNG screenshot |
| `H` | Hide / Show the control panel |
| `F` | Toggle fullscreen |

---

## Mouse & Touch Interactions

- **Left-click drag** — repel particles away from cursor
- **Right-click drag** — attract particles toward cursor
- **Touch drag** — repel (mobile)

The cursor radius is 100 px and creates smooth, physics-like distortion in the field.

---

## Built-in Presets

| Preset | Description |
|--------|-------------|
| 🌊 **Calm Waters** | Slow ocean-blue drift, long trails |
| ☀️ **Solar Storm** | Fiery 5000-particle chaos |
| 🌿 **Forest Mist** | Gentle green flows, low noise |
| ⚡ **Electric Dreams** | Neon palette, medium-fast |
| 🖋️ **Ink Bloom** | 5000 particles on cream background |
| 🌌 **Aurora** | Green-to-purple gradient, slow |
| 🌪️ **Sandstorm** | 8000 fast-moving dust particles |
| ✨ **Nebula** | Slow cyberpunk, deep trails |

---

## Export Options

| Export | Description |
|--------|-------------|
| 📷 **Screenshot** (`S`) | Saves the current canvas as PNG |
| 🖼️ **High-Res** | Renders a fresh simulation at 1080p, 4K, or 8K offscreen, then downloads PNG |
| 🎥 **Record WebM** | Captures 5 seconds of live animation via MediaRecorder, downloads `.webm` |

High-res export runs a fresh simulation at the target resolution — it takes 10–30 seconds for 4K/8K and runs without blocking the UI.

---

## Shareable URLs

Hit **🔗 Share** (or use `R` then Share) to encode all current parameters as URL query string. Share the link — recipients get your exact settings when they open it.

---

## Presets System

- **Built-in presets** — 8 hand-tuned looks
- **Save preset** — name and store the current settings in `localStorage`
- **User presets** persist across sessions and can be deleted individually

---

## Tech Stack

- **Vanilla HTML / CSS / JS** — no framework, no build step
- **HTML5 Canvas 2D** — single canvas with trail-fade rendering
- **[simplex-noise](https://www.npmjs.com/package/simplex-noise) v4** — loaded from jsDelivr CDN as an ES module
- **Float32Array** typed arrays for all particle data
- **MediaRecorder API** for WebM capture
- **GitHub Actions** → **GitHub Pages** for zero-config CI/CD

---

## How the Trail Effect Works

Each frame, instead of clearing the canvas, a semi-transparent rectangle in the background color is drawn over everything. Existing pixel colors slowly fade toward the background. Particles drawn on top appear as fresh bright streaks. The `fade` slider controls the rectangle's alpha — lower = trails last longer.

---

## Performance Notes

- **Batch rendering**: particles are grouped by color each frame and drawn with a single `ctx.stroke()` call per color bucket, rather than one call per particle. This gives ~100× fewer Canvas API calls for palette-mode rendering.
- **Float32Array** keeps particle data cache-friendly
- Particle count is automatically capped to 1 500 on mobile
- 10 000 particles sustain ~55–60 FPS on a mid-range laptop

---

## Local Development

No build step needed:

```bash
# Any static file server works:
npx serve .
# or
python -m http.server 8080
```

Then open `http://localhost:8080`.

---

*Made with ❤️ and math*
