# Profile visual refresh

## December 2026 refresh

- `img/edlin-banner-2026-12.jpg`: 1600 × 480 hero banner rendered from HTML/CSS with the December 4, 2026 OpenTakeoff motion-star SVG (`img/brand/opentakeoff-star-cyan.svg`) and a dark-blended 3D HVAC takeoff from the public Mt. Orab Medical Office Building bid set.
- `img/brand/opentakeoff-lockup-cyan.svg`, `img/brand/opentakeoff-lockup-black.svg`, `img/brand/opentakeoff-star-cyan.svg`: official December 4, 2026 OpenTakeoff vector logos from the Desktop brand pack, switched automatically via `<picture>` for GitHub dark/light themes.
- `img/app/opentakeoff-demo.gif`: 900 × 506, 12.5s (2.4 MB) looping clip cut from the December 6, 2026 OpenTakeoff desktop walkthrough (`08-3d-renders-commercial-and-lighting-clean.mp4`, public Elmwood Community Center bid set) showing 2D → 3D architectural and electrical takeoff.
- `img/models/walls.webp`: Walls & Partitions model review panel inside OpenTakeoff on the public Baker County EOC bid set (`Kentucky-ai/opentakeoff` `docs/img/app/`).
- `img/models/hvac-4system.jpg`: zoomed, titleblock-free blind-eval vector output from the commercial HVAC model (curated for public sharing; zero client identifying metadata).

Review screenshots rendered through GitHub's Markdown API in desktop light, desktop dark, and mobile layouts:
- `docs/review/2026-12-lite-desktop-light.png`
- `docs/review/2026-12-lite-desktop-dark.png`
- `docs/review/2026-12-lite-mobile.png`

## Earlier images

- `img/mallorca-banner.jpg` (October 10, 2026): original artwork generated with fal `nano-banana-pro/edit`, using the western banner as a style reference so the two read as one series. The full prompt is in [mallorca-banner-prompt.txt](mallorca-banner-prompt.txt).
- `img/western-banner.png` (previous header): original artwork generated with the built-in imagegen tool. The full prompt is in [western-banner-prompt.txt](western-banner-prompt.txt).
- `img/opentakeoff-poster.png`: existing poster, unchanged.
- `img/opentakeoff-workspace.png`: fresh 1600 × 1000 browser screenshot of https://opentakeoff.kentucky-ai.com, captured September 16, 2026 UTC with a clean browser context and the bundled public sample plan. No customer workspace was loaded. Reproduce: use a fresh desktop browser, load the sample plan, and leave the Premium workspace in its default graphite appearance with dark system color scheme.
- `img/opentakeoff-sweep.png`: unmodified screenshot from [OpenTakeoff's latest merged annotation release](https://github.com/Kentucky-ai/opentakeoff/blob/f4781ae0609978c4313e30633b2d43a9e8e863f4/docs/reviews/premium-annotations/text-sweep.png). This shows the bundled public sample, with 25 of 26 CPT-1 matches selected. [Source review and reproduction steps](https://github.com/Kentucky-ai/opentakeoff/blob/f4781ae0609978c4313e30633b2d43a9e8e863f4/docs/reviews/premium-annotations/README.md).

The hotel recording remains linked as an earlier-interface video. The new screenshots do not represent frames from that recording. Older image files remain available for historical references.

## Review evidence

The README was rendered through GitHub's Markdown API and checked in desktop light, desktop dark, and narrow layouts. Screenshots are in [review](review/). This is a visual/content refresh; it does not change or retest the OpenTakeoff engine.

Validation: `git diff --check`, verify that every relative README image exists, and inspect the rendered screenshots. The original OT poster's SHA-256 must match the parent commit.
