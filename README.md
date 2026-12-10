# banana3-apple-hero

Turn **ONE flat image** (or a single prompt) into a **60fps Apple-style scroll-parallax landing page Hero** using **Nano Banana 3** native RGBA layer decomposition — real 3D depth, sandwiched typography rising from behind mid-ground peaks, 3D exploded layer inspection, and zero AI morphing.

> An Agent Skill for **Google Antigravity**, Claude Code, Cursor, and any `SKILL.md`-compatible coding agent.

## Scroll Parallax Demo

![Scroll-parallax demo showing the headline rising behind the mountain layers](media/banana3_parallax_demo.gif)

[Watch the original 60 fps MP4](media/banana3_parallax_demo.mp4)

## Why This Exists

- **Zero AI video flickering**: Every frame is GPU-composited from lossless native RGBA PNG layers at 60fps.
- **True Apple-style depth**: Your `H1` headline sits *between* Layer 1 (auto-inpainted background) and Layer 2 (mid-ground), rising smoothly as visitors scroll.
- **Ship-ready web code**: Outputs a zero-dependency standalone `index.html` + `layers/` folder ready for Vercel, Cloudflare Pages, or wrapping into React/Next.js.
- **Built-in 3D showcase controls**: Press `E` to inspect the 4 separated 3D layers, `Space` to auto-scroll, or `R` to play a clean 10-second demo reel for social media.

## Quick Install

Clone into your global skills directory:

```bash
git clone https://github.com/liwuqiong/banana3-apple-hero.git ~/.agents/skills/banana3-apple-hero
```

Then ask your agent:

> "Use `banana3-apple-hero` to turn `concept.jpg` into an Apple-style scroll-parallax landing page for my product."

or start from scratch:

> "Use `banana3-apple-hero` to build a scroll-parallax hero page for an indie astronomy app set under an aurora night sky."

## Keyboard Shortcuts (in Generated Hero Page)

| Key | Action |
| :--- | :--- |
| `Space` | Smooth auto-scroll reveal |
| `E` | Toggle 3D exploded layer view |
| `R` | Run 10-second clean demo reel (auto-hides HUD) |
| `H` | Toggle floating HUD visibility |

## Structure

```text
banana3-apple-hero/
├── SKILL.md            # Agent workflow & Nano Banana 3 layer-decomposition instructions
├── templates/
│   └── hero.html       # Zero-dependency 60fps scroll-parallax + 3D explode template
├── README.md
└── LICENSE
```

## License

MIT
