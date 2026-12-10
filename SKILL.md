---
name: banana3-apple-hero
description: Turn a single flat image or scene prompt into an interactive, 60fps Apple-style scroll-parallax landing page Hero with sandwiched typography and 3D exploded layer preview using Nano Banana 3 native RGBA layer decomposition. Use when the user asks to build a 2.5D/3D parallax hero section, Apple-style product landing page, scroll-driven layered homepage, or turn a concept image into an interactive web hero.
---

# banana3-apple-hero

Turn **one flat image** (or a one-sentence scene prompt) into a production-ready, **60fps zero-morphing Apple-style scroll-parallax landing page Hero** powered by **Nano Banana 3** native RGBA layer decomposition.

## What This Skill Produces

- `layers/` — 4 pixel-registered depth layers:
  - `layer1_bg.jpg` — Far background plate (with foreground elements cleanly auto-inpainted)
  - `layer2_mid.png` — Mid-ground hero subject / terrain (native transparent RGBA PNG)
  - `layer3_fg.png` — Foreground focal subject / props (native transparent RGBA PNG)
  - `layer4_front.png` — Extreme foreground framing elements (native transparent RGBA PNG)
- `index.html` — Standalone, zero-dependency 60fps interactive Hero page featuring:
  - **Sandwiched Hero Typography** tucked *behind* `Layer 2` that rises cleanly as the user scrolls
  - **Scroll + Mouse Parallax** via GPU-accelerated `translate3d` and `scale`
  - **3D Exploded Layer View (`E`)** to inspect the 4 separated RGBA depth planes
  - **Live Layer/Copy Swapper Drawer** to hot-swap PNGs and headlines in-browser
  - **One-Click 10s Demo Reel (`R`)** for clean screen recording

---

## Workflow

### Step 1: Collect Inputs (Keep It Light)

Ask only for what is missing (at most 1 short turn):
1. **Visual source**: Either a local flat image path OR a 1-sentence scene/product concept.
2. **Hero copy**: Kicker, main headline (`H1`), and 1-line subtitle (if omitted, propose crisp defaults matching the scene).
3. **Output directory**: Defaults to `./apple-parallax-hero/`.

### Step 2: Generate or Decompose the 4 Depth Layers with Nano Banana 3

Use Nano Banana 3 (via your built-in image generation/editing tool or the `gemini-nano-banana-3` API with `background: "transparent"` for foreground layers).

**If starting from a text prompt:**
1. First generate a wide `16:9` master hero composition with clear 4-plane depth (distant sky/backdrop, dramatic mid-ground ridge/architecture/product, foreground focal subject, extreme foreground edge framing).
2. Decompose the master image into 4 pixel-registered layers (same aspect ratio and framing):
   - **Layer 1 (`layers/layer1_bg.jpg`)**: Remove all mid/foreground elements and cleanly inpaint the full background sky/environment.
   - **Layer 2 (`layers/layer2_mid.png`)**: Extract *only* the mid-ground terrain/architecture/main structure on a **native transparent RGBA background**. Leave open headroom in the upper third so the sandwiched `H1` headline rises cleanly behind it.
   - **Layer 3 (`layers/layer3_fg.png`)**: Extract *only* the foreground subject/props on a **native transparent RGBA background**.
   - **Layer 4 (`layers/layer4_front.png`)**: Extract *only* extreme foreground edge framing (e.g., branches, foliage, bokeh particles, frame edges) on a **native transparent RGBA background**—keep the center clear so the scene parts open as the user scrolls.

**If starting from an existing flat image:**
- Skip master generation and run the 4-layer decomposition directly from the input image.

**Layer quality check:**
- Verify all 4 files exist in `<output_dir>/layers/`.
- Verify `layer2_mid.png`, `layer3_fg.png`, and `layer4_front.png` have real alpha transparency (not a checkerboard or solid matte).

### Step 3: Instantiate the Interactive Hero Page

1. Copy `templates/hero.html` from this skill directory to `<output_dir>/index.html`.
2. Replace the `{{...}}` placeholders with values tailored to the user's product/scene:
   - `{{PAGE_TITLE}}` — Browser tab title
   - `{{ACCENT_COLOR}}` — Brand/scene accent hex (e.g., `#7dd3fc`, `#f59e0b`, `#a78bfa`)
   - `{{HERO_KICKER}}` — Short uppercase kicker
   - `{{HERO_TITLE}}` — Punchy 2–5 word `H1` headline
   - `{{HERO_SUBTITLE}}` — 1-sentence value proposition
   - `{{LAYER1_LABEL}}` .. `{{LAYER4_LABEL}}` — Descriptive labels for the 3D exploded view tags and drawer
   - `{{BELOW_TITLE}}`, `{{BELOW_DESC}}`, and the 3 feature cards (`{{CARD1_TITLE}}`, etc.)
3. Adjust the title vertical rise (`titleVh` in `<script>`) if the mid-ground horizon sits higher or lower than 55% of the viewport height.

### Step 4: Serve & Verify

1. Start a lightweight local HTTP server in `<output_dir>` (e.g., `python3 -m http.server 8765`).
2. Open `http://localhost:8765` in the browser and verify:
   - Initial frame looks seamless (no visible seams or haloing around PNG edges).
   - Scrolling lifts the `H1` cleanly from behind `Layer 2` while `Layer 3` and `Layer 4` part toward the camera.
   - Pressing `E` opens the 3D exploded stack cleanly with all 4 tags visible.
   - Pressing `R` runs the full 10-second demo choreography with the HUD hidden.

### Step 5: Optional — Export a Shareable H.264 MP4 Demo Reel

If the user wants a video clip for X / Product Hunt / GitHub README:
- Record the `R` choreography (`window.runDemoReel()`, ~10.7s).
- If the recording uses AV1/WebM, transcode to universally compatible H.264 MP4 (`libx264`, `yuv420p`, `-movflags +faststart`) so QuickTime, Safari, and X play it natively.

## Rules & Guardrails

- **Zero external runtime dependencies**: Keep `index.html` self-contained (pure HTML/CSS/JS) so it works offline and drops cleanly into any static host (Vercel, Cloudflare Pages, GitHub Pages) or wraps easily into a React/Next.js component.
- **No fake transparency**: Never ship a solid-background or checkerboard PNG as a foreground layer. Re-extract with native RGBA transparency if alpha is missing.
- **Preserve original pixels**: Do not use AI video interpolation; all motion must come from GPU-composited CSS transforms on the decomposed layers for guaranteed 60fps zero-morphing crispness.
