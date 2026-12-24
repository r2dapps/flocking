# Murmuration — Interactive Romantic Flock & School

A minimalist, single-file interactive canvas experience where hundreds of birds or fish flock organically using Reynolds boids physics and weave themselves into living romantic shapes, custom names, emojis, or uploaded photos.

Designed to work effortlessly on both **desktop (mouse)** and **mobile (multi-touch)** with zero external dependencies and a clean, distraction-free UI.

---

## Quick Start

1. Download or save `murmuration.html`.
2. Open it directly in any modern browser (Chrome, Safari, Firefox, Edge) on mobile or desktop.
3. No build step, server, or external libraries required.

---

## Features

### Living Romantic & Joyful Shapes
- **Lub-Dub Heart:** Beats with a realistic double-pulse cardiac rhythm (*lub-dub... pause...*) and radiates soft heart-shaped shockwaves.
- **Twin Hearts:** Two intertwined hearts pulsing together.
- **Infinity Love:** A flowing lemniscate loop cradling a glowing center heart.
- **Cupid's Heart:** A classic heart pierced by a luminous arrow.
- **Rose Bloom:** A layered polar rose that gently rotates in place.
- **Warm Smile:** A smiling face with rosy cheeks and periodically blinking eyes.
- **Moon & Heart:** A crescent moon holding a small beating heart.
- **Love Story ▶:** Automatically choreographs through all romantic shapes in sequence.
- **Free Flock:** Open-sky murmuration or underwater schooling with no fixed shape.
- **Custom Text, Emoji & Photo:** Type up to 15 characters (including emojis) or upload any image to form it out of birds or fish.

### Curated Color Combinations
Switch palettes anytime from the bottom dock—each combination updates the sky/water backdrop, atmospheric aurora or underwater caustics, flock gradient, interactive trails, and UI accents:
- **Rose Dusk** — Twilight indigo, blush rose, ruby & warm champagne.
- **Golden Sunset** — Warm dusk violet, coral, apricot & liquid gold.
- **Sakura Dream** — Midnight plum, cherry blossom pink, lavender & pearl.
- **Ocean Biolume** — Abyssal teal, electric turquoise, aqua & seafoam.
- **Aurora Mist** — Arctic midnight, emerald, sky cyan & soft violet.
- **Starlight Gold** — Obsidian night sky with champagne gold & warm ivory.
- **Candy Prism** — Vibrant multi-color spectrum for joyful moments and emojis.

### Environment-Aware Interactions (Mouse & Touch)
- **Sky · Birds:**
  - Dragging leaves a silky **wind ribbon & drifting feather wisps**.
  - Birds bank organically around your slipstream.
  - **Press & hold** in one spot to gently draw birds into a calm orbit around your finger/cursor.
- **Water · Fish:**
  - Dragging leaves a **bioluminescent wake, rising wobbling bubbles, and water ripples**.
  - Fish school more tightly and dart briskly through your swirling eddies.
- **Double-Tap / Double-Click:** Triggers a glowing **heart-ripple burst** and makes nearby creatures blush.
- **Two-Finger Couple Touch (Mobile):** Drag with two fingers simultaneously; bringing both fingers close together spawns a shared heart pulse between them.

### Transitions, Audio & HD Export
- **Transitions:** Choose between `Swoop`, `Vortex`, `Bloom`, and `Scatter` when morphing between shapes.
- **Synthesized Audio (Optional):** Tap the speaker button for gentle Web Audio pentatonic chimes on touch and a soft *lub-dub* heartbeat pulse.
- **High-Res PNG Export:** Save a clean snapshot in `1:1 Square`, `4:5 Portrait`, or `16:9 Wide` with the download button.

---

## Personalized Surprise Links

When hosted (for example on GitHub Pages, Netlify, or Vercel), you can share a customized link using URL query parameters:

| Parameter | Options / Example | Description |
| :--- | :--- | :--- |
| `text` or `to` | `?text=HerName` | Opens directly into a custom name, word, or emoji (max 15 chars). |
| `shape` | `heart`, `twin`, `infinity`, `cupid`, `rose`, `smile`, `moon`, `story`, `free` | Sets the starting shape or auto-playing `story`. |
| `palette` | `rose`, `sunset`, `sakura`, `biolume`, `aurora`, `starlight`, `prism` | Sets the color combination. |
| `env` | `sky`, `water` | Starts in Sky (Birds) or Water (Fish). |

**Examples:**
- `https://yourdomain.com/murmuration.html?text=Always&palette=sunset`
- `https://yourdomain.com/murmuration.html?shape=story&palette=sakura`
- `https://yourdomain.com/murmuration.html?env=water&palette=biolume&shape=heart`