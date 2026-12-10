# banana3-apple-hero

[简体中文](README.md) · **English**

Turn a flat image or a short scene prompt into an interactive, Apple-style scroll-parallax hero for a landing page. This Agent Skill uses Nano Banana 3 to split the scene into four depth layers and combines them in HTML, CSS, and JavaScript. As you scroll, the headline rises from behind the midground while nearby branches and distant mountains move at different speeds.

## Scroll Parallax Demo

![The headline rises behind the mountain ridge as foreground branches move aside](media/banana3_parallax_demo.gif)

[Watch the original 60 fps MP4](media/banana3_parallax_demo.mp4)

## What It Does

- **Separate the scene into depth layers.** Reconstruct the masked parts of the far background and export the midground, foreground, and nearest framing elements as transparent PNGs. All four layers share the original framing so they align when stacked.
- **Generate a deployable web hero.** The headline sits between the far background and the midground. Scrolling moves and scales the layers by different amounts. Mouse movement adds subtle parallax on desktop.
- **Preview changes in the browser.** Expand the four layers to inspect their placement. Swap images, the headline, and the subtitle in the preview to try different assets.
- **Record a demo.** Press `R` to play an approximately 10-second sequence that shows the exploded layers and the scroll reveal. It hides the floating controls for screen recording.

## Install

Google Antigravity with access to Nano Banana 3 image generation and editing is the recommended setup. Other agents that support `SKILL.md` can read the workflow and will need access to a suitable image tool to create the layers. The generated page has no external runtime dependencies.

**Antigravity global install (macOS / Linux)**

```bash
git clone https://github.com/liwuqiong/banana3-apple-hero.git ~/.gemini/config/skills/banana3-apple-hero
```

**Antigravity global install (Windows PowerShell)**

```powershell
git clone https://github.com/liwuqiong/banana3-apple-hero.git "$env:USERPROFILE\.gemini\config\skills\banana3-apple-hero"
```

**Project-only install**

Run this command from the project root. For other agents, use the skill directory documented by your client. [Official Antigravity setup guide](https://antigravity.google/docs/skills/)

```bash
git clone https://github.com/liwuqiong/banana3-apple-hero.git .agents/skills/banana3-apple-hero
```

## Usage

Attach an existing image or give the agent its local path.

> Use `banana3-apple-hero` to turn `concept.jpg` into a scroll-parallax hero. Set the headline to “Beyond the Ridge” and put the page in `./landing/`.

You can also start from a scene prompt.

> Use `banana3-apple-hero` to build a landing-page hero for a stargazing app. Set it in snowy mountains under an aurora, with nearby pine branches framing the scene.

For a text prompt, the agent first generates a source image. It then separates the scene by depth, checks the foreground PNG alpha channels, fills in the headline, colors, and layer names, and previews the page. The default output directory is `./apple-parallax-hero/`. [Read the full skill workflow](SKILL.md)

## Generated Files

```text
apple-parallax-hero/
├── index.html             # Interactive hero with CSS and JavaScript
└── layers/
    ├── layer1_bg.jpg       # Far background with occluded areas reconstructed
    ├── layer2_mid.png      # Midground ridge, building, or main structure
    ├── layer3_fg.png       # Foreground subject or props
    └── layer4_front.png    # Near-edge framing such as branches and foliage
```

If Python 3 is available, run `python3 -m http.server 8765` in the output directory and open the [local preview](http://localhost:8765). To deploy, upload `index.html` and `layers/` together to a static host. The agent fills the repository's [HTML template](templates/hero.html) with your copy and layer assets to produce the page.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Start or pause auto-scroll |
| `E` | Toggle the exploded layer view |
| `R` | Play the approximately 10-second recording sequence |
| `H` | Hide or show the floating controls |

## Author

Li Wuqiong · [GitHub @liwuqiong](https://github.com/liwuqiong) · [Personal blog](https://liwuqiong.com/)

Released under the [MIT License](LICENSE).
