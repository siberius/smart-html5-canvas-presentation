# Smart Prompt: Interactive HTML5 Canvas Presentation

> Article and context on Vibemaker: [Interactive HTML5 Canvas Presentation](https://vibemaker.cz/clanek/html5-canvas-webgl-prezentace/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/html5-canvas-webgl-prezentace/">
    <img src="docs/nahled.gif" alt="Interactive HTML5 Canvas Presentation">
  </a>
</p>

[Česky](README.cs.md)

A creative-coding prompt that guides an AI assistant to generate a complete, zero-dependency, offline HTML presentation featuring a WebGL shader background, spring-physics glyph particles and a two-phase interactive carousel.

## Run

1. Open [en/smart-html5-canvas-presentation.md](en/smart-html5-canvas-presentation.md) (or the Czech edition [cs/smart-prompt-html5-canvas-prezentace.md](cs/smart-prompt-html5-canvas-prezentace.md)).
2. Copy the entire Markdown content and paste it as a system prompt or first message in your AI assistant (ChatGPT, Claude, Gemini or a compatible workflow).
3. Answer the Phase 1 entry diagnostic questions supplied by the assistant. Phase 6 stop-guard runs an 8-question creative interview in Phase 1 (including mandatory authorship and license selection) before writing any HTML.

## Features

- Three-layer architecture: WebGL GLSL shader or CSS mesh gradient background, spring-physics glyph particle engine and interactive chapter carousel.
- Offline-safe `Path2D` to offscreen canvas `getImageData` pipeline running over `file://` without CORS errors.
- Two-phase flow separating the unobstructed Hero view (Step 0) from chapter slides (Steps 1..N).
- Multi-input navigation: Drag & Throw, touch swipe, debounced mouse wheel, keyboard arrows and bottom dots.
- HiDPI (`devicePixelRatio` capped at 2) and mobile particle-count scaling for smooth 60 FPS rendering.

## What it is not

This repository contains the prompt specification, not pre-built presentation templates or runtime JS libraries. The quality and completeness of generated HTML depend on the host coding model.

## Languages

Both `en/smart-html5-canvas-presentation.md` and `cs/smart-prompt-html5-canvas-prezentace.md` enforce the same 3-layer architecture and SPDX/meta license placement.

## Data and privacy

Static Markdown files only. Generated HTML presentations run 100% locally offline with zero external CDNs.

## Files

| File | Purpose |
|---|---|
| [en/smart-html5-canvas-presentation.md](en/smart-html5-canvas-presentation.md) | English prompt edition |
| [cs/smart-prompt-html5-canvas-prezentace.md](cs/smart-prompt-html5-canvas-prezentace.md) | Czech prompt edition |
| [README.md](README.md) | English documentation |
| [README.cs.md](README.cs.md) | Czech documentation |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [LICENSE](LICENSE) | CC0 1.0 Universal dedication |

## License and author

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Author credit is informational.

### Author

**Luděk Sušický** — biologist, secondary-school and university teacher of computing subjects

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — more educational projects and open-source applications

[GitHub repository](https://github.com/siberius/smart-html5-canvas-presentation)
