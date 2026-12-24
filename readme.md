# Flock ♡ — An Interactive Love Murmuration

A minimalist, single-file canvas experience. Hundreds of birds, fish, fireflies or moths flock with Reynolds boids physics, then weave themselves into living love shapes, names, emojis, photos or your own drawings.

It works on **desktop (mouse)** and **mobile (multi-touch)**. There are no dependencies, no tracking, and the UI is a clean bottom dock that fades away when you're not using it.

**Live demo:** https://r2dapps.github.io/flocking/

[![Flock: a heart made of hundreds of glowing birds](og-image.jpg)](https://r2dapps.github.io/flocking/)

---

## Quick Start

1. Open the [live demo](https://r2dapps.github.io/flocking/), or download `index.html` and open it in any modern browser (Chrome, Safari, Firefox or Edge), on mobile or desktop.
2. There's no build step, server or library to install, and the downloaded file works offline.
3. The flock gathers into a beating heart. Tap **▶** to play the love story.

---

## Features

### Four Worlds
- **Sky · Birds:** a starry night with shooting stars and swept-wing birds.
- **Water · Fish:** light shafts, drifting motes and rising bubbles, with fish that school more tightly.
- **Ember · Fireflies:** a warm summer night over dark hills. The fireflies blink in turns, and their light flickers up from the meadow.
- **Cosmos · Moths:** deep space with drifting nebulae and a faint galactic band. The moths **are drawn to your cursor's light** and circle it.

### Living Love Shapes
- **Lub-Dub Heart:** a realistic double-pulse heartbeat with a glowing aura. With sound on you hear it, and on a phone you feel it.
- **Two Hearts:** one filled and one outlined, beating one after the other.
- **Smile:** rosy cheeks, blinking eyes and a wink every third blink.
- **Infinity:** birds keep flowing around the loop.
- **Cupid:** an arrow flies in and pierces the heart with a burst of hearts.
- **Ring:** a gold band with a sparkling diamond.
- **Kiss:** lips that pucker and blow little hearts.
- **Love Letter:** an envelope with a beating heart seal.
- **Butterfly:** spotted wings that fold and flutter.
- **Rose:** a gently breathing bloom on a leafy stem that drops petals now and then.
- **Moon & Stars:** a crescent moon with twinkling stars.
- **Galaxy:** two spiral arms turning slowly around a bright core.
- **Helix:** a turning double helix in 3D. Birds in front grow larger and birds behind shrink.
- **Your Words, Emoji & Photo:** type up to 15 characters per message. Separate several with `/` and they cycle. Or pick any photo to form it in colour.
- **Freehand Draw ✎:** draw anything, and the flock becomes your drawing.
- **Love Story ▶:** a choreographed show with open sky, the heartbeat, your words, a smile, the butterfly, infinity, the rose and two hearts, ending in a heart that bursts with hearts.

### Curated Color Themes
Each theme recolours the sky or water, the flock, the shapes, the trails and the UI accents:
- **Classic:** navy and violet night. Every shape keeps its natural colours.
- **Wine & Roses:** a deep wine sky with drifting rose petals.
- **Golden Hour:** a dusk sky with a low glowing sun.
- **Lavender Haze:** soft lilac with slow clouds.
- **Aurora:** rippling green and violet northern lights.
- **Moonlight:** silver and white under a crescent moon.
- **Neon Love:** a synthwave sun over a moving neon grid.
- **Ocean Pearl:** teal and pearl with floating light orbs.

### Looks (Visual FX)
- **Clean:** just the flock.
- **Glow:** a soft halo of light around every bird.
- **Wakes:** each bird leaves a fading flight line in its own colour.
- **Threads:** fine lines join neighbouring birds into a living web.
- **Shimmer:** a band of light sweeps across the flock.

### Mouse & Touch
- **Move:** birds swerve around you. Moths in Cosmos fly toward you instead.
- **Press & drag:** the flock gathers and orbits your finger.
- **Press & hold still:** the birds form a **beating heart around your finger**.
- **Double-tap or double-click:** a surprise shape.
- **Two fingers (mobile):** a river of birds flows between your fingers.
- **Mouse wheel:** spins a whirlpool. Scroll the other way to reverse it.
- **Right-click:** startles the flock outward.
- **Trails change with the world:** stardust and tiny hearts in Sky, bubbles and ripples in Water, loose sparks of light in Ember, hanging stardust in Cosmos. You can also pick Silk ribbon, Rose petals, Fireflies, Heart ink, Comet or Constellation.

### Transitions, Audio & Export
- **Transitions:**
  - `Swoop` and `Vortex`.
  - `Scatter`.
  - `Curtain wave`: the flock leaves left to right.
  - `Singularity`: everything collapses into one point, then bursts out with a heartbeat.
- **Synthesized audio (optional):** soft chimes tuned to each world, plus the *lub-dub* heartbeat. It's made by the browser, with no audio files.
- **PNG export:** save a clean image in `1:1 Square`, `4:5 Portrait` or `16:9 Wide`.
- **Keyboard:** `Space` gives a surprise shape, `H` hides or shows the controls, and `Esc` stops the story.

---

## Personalized Surprise Links

Open the [live demo](https://r2dapps.github.io/flocking/), set it up, then choose **··· → Copy surprise link**. It opens to just the flock and a quiet *"touch the sky ♡"*. One tap plays the story with sound.

You can also build a link by hand with URL query parameters:

| Parameter | Options / Example | Description |
| :--- | :--- | :--- |
| `to` or `text` | `?to=YourLove / I love you` | Custom words or emoji. Use `/` for several messages, up to 15 characters each. |
| `world` | `sky`, `water`, `ember`, `cosmos` | The world and creature. |
| `shape` | `heart`, `twin`, `smile`, `infinity`, `cupid`, `ring`, `kiss`, `letter`, `butterfly`, `rose`, `moon`, `galaxy`, `helix`, `story` | The starting shape, or `story` to play the show. |
| `theme` | `classic`, `wine`, `golden`, `lavender`, `aurora`, `moon`, `neon`, `pearl` | The colour theme. |
| `look` | `pure`, `glow`, `wakes`, `web`, `shimmer` | The visual FX layer. |
| `motion` | `swoop`, `vortex`, `scatter`, `wave`, `pulse` | The transition style. |
| `trail` | `auto`, `silk`, `petals`, `fireflies`, `ink`, `comet`, `stars` | The touch trail. |
| `mode` | `surprise`, `open` | `surprise` waits for a tap, then plays the story. `open` opens the normal page. |

A link with words opens as a surprise automatically. Add `mode=open` to skip that.

**Examples:**
- `https://r2dapps.github.io/flocking/?to=YourLove&theme=golden`
- `https://r2dapps.github.io/flocking/?world=ember&shape=butterfly&look=glow&mode=open`
- `https://r2dapps.github.io/flocking/?world=cosmos&shape=galaxy&theme=aurora&mode=open`
- `https://r2dapps.github.io/flocking/?to=Forever%20/%20💍&world=water&theme=pearl&motion=pulse`

> Copy the link from the live demo, not from a downloaded copy. A link to a file on your computer only works on that computer.

---

## Link Previews

When you paste the link into a chat or post, it unfolds into a rich preview card with this title, a short description and the glowing heart image above:

> **Flock ♡ — Make the Sky Say I Love You**
> Birds, fish, fireflies and moths that flock into a beating heart, a name or anything you draw. Tap to open your surprise ♡

It works in **WhatsApp, Telegram, iMessage, Instagram DMs, Facebook, Messenger, X (Twitter), LinkedIn, Discord, Slack and Signal**. It uses standard Open Graph and Twitter Card tags with a 1200×630 preview image.

Every link shows the same card, including personal surprise links with `?to=…`. The words inside stay a secret until it's opened.

### Preview not showing?

Chat apps **remember a link's preview the first time anyone shares it**. If a link was shared before the preview existed, the app keeps showing a bare link. To refresh it:

| App | How to refresh |
| :--- | :--- |
| **Telegram** | Send the link to [@WebpageBot](https://t.me/WebpageBot) in Telegram. It fetches the page again and updates the preview for everyone. Then paste the link again. |
| **WhatsApp, Facebook, Messenger, Instagram** | Open the [Sharing Debugger](https://developers.facebook.com/tools/debug/), paste the link and press **Scrape Again**. |
| **LinkedIn** | Paste the link into the [Post Inspector](https://www.linkedin.com/post-inspector/). |
| **X, Discord, Slack, iMessage** | These refresh on their own after a while. |

**Quick fix in any app:** add anything to the end of the link, such as `https://r2dapps.github.io/flocking/?v=2`. The app sees a new link and fetches a fresh preview. The page opens exactly the same.

---

## Privacy

Nothing leaves the device. The page makes no network requests, sets no cookies and uses no storage. Photos stay in the browser. The words and settings you choose are written into the link itself, so anyone you send it to can read them.

---

## Performance

The flock size adapts to the device (`ECO`, `MED` or `HIGH`), and you can change it with the slider. Flocking uses a spatial grid, and the simulation runs at a fixed 60 steps per second, so it feels the same on 60 Hz and 120 Hz screens.
