---
title: model-demos
description: Three 3D web demos that test what AI models can build, in one repository with a shared home page.
repo: workingyuanyuan/model-demos
appliesTo: Commit bed719f on branch main. The repository has no tagged release.
caveat: The repository has no LICENSE file. In the iPhone 18 Pro teardown, the depth and thickness of inner parts are estimates, and part specifications come from one teardown video.
effectiveDate: 2026-12-29
lastVerified: 2026-12-29
sources:
  - title: README.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/README.md
  - title: demos/the-ninth-shop/README.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/demos/the-ninth-shop/README.md
  - title: demos/iphone-18-pro-teardown/README.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/demos/iphone-18-pro-teardown/README.md
  - title: demos/beyblade-physics-lab/README.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/demos/beyblade-physics-lab/README.md
  - title: demos/beyblade-physics-lab/RESEARCH.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/demos/beyblade-physics-lab/RESEARCH.md
  - title: build.mjs at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/build.mjs
  - title: .github/workflows/pages.yml at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/.github/workflows/pages.yml
---

## Demos

| Demo | Model | First commit | What it is |
| --- | --- | --- | --- |
| [The Ninth Shop](https://yuanaruru.com/model-demos/the-ninth-shop/) | GPT-6.3 Astra, leading other AI agents | 2026-12-17 | First-person mystery game in a Tokyo shopping street after rain |
| [iPhone 18 Pro teardown](https://yuanaruru.com/model-demos/iphone-18-pro-teardown/) | Claude Opus 5.5 | 2026-11-12 | Interactive teardown of the phone with 18 numbered removable parts |
| [Beyblade physics lab](https://yuanaruru.com/model-demos/beyblade-physics-lab/) | GPT-5.6 Sol | 2026-11-21 | Spinning-top workbench with exchangeable parts and battles |

## Facts

| Field | Value |
| --- | --- |
| Kind | Static web pages built with three.js, one folder per demo |
| Live site | <https://yuanaruru.com/model-demos/> |
| License | No LICENSE file. GitHub detects no license. three.js, which all three demos use, is under the MIT license |
| Deployment | A push to `main` builds all demos and deploys them through GitHub Actions |
| Interface language | Traditional Chinese |
| Merged from | `the-ninth-shop`, `iphone-18-pro-teardown` and `beyblade-physics-lab`, each with its commit history |
| Releases | None |

## Build

```bash
git clone https://github.com/workingyuanyuan/model-demos.git
cd model-demos
node build.mjs
```

The result is a static site in `_site/`. The deployment uses Node.js 24.

| Folder | Command | Result |
| --- | --- | --- |
| `demos/the-ninth-shop` | `npm ci`, then `npm run dev` | Development server |
| `demos/the-ninth-shop` | `npm run build` | Static site, and the single offline file `dist/Ameagari.html` |
| `demos/iphone-18-pro-teardown` | `npm install`, then `npm run dev` | Dev server at `http://localhost:5173` |
| `demos/iphone-18-pro-teardown` | `npm test` | Unit tests for assembly logic and part data |
| `demos/beyblade-physics-lab` | None | `index.html` opens directly and works offline |
| `demos/beyblade-physics-lab` | `npm ci`, then `npm test` | Physics regression tests |

## The Ninth Shop

- The player starts at a record shop and walks to the riverbank. Eight shops on the old street can be entered, and the question is where the ninth is.
- A later chapter adds three shops on the bus street. The two original endings remain.
- Desktop Chrome with hardware acceleration and headphones are recommended.
- Controls: mouse to look, WASD to walk, Shift to run, Space to jump, E to interact, H for the picture card. On touch devices, dragging moves and looks, and there are on-screen buttons.

## iPhone 18 Pro teardown

- Only exposed parts can be removed. A blocked part shows what blocks it.
- A guided mode follows the order of the teardown video by WekiHome, <https://youtu.be/BLKegH19KGI>, dated 2026-09-20.
- The outside of the model follows Apple's dimension drawing. Inner parts are measured from teardown images.
- Views: free orbit, four preset angles, part close-up, X-ray and an exploded-view slider.

## Beyblade physics lab

- Three blade profiles and three tips can be combined, and an exploded view shows the three layers of the top.
- In a battle, launch spin rate, tilt and spin direction are set for each side, at normal speed or in slow motion.
- The simulation uses SI units and fixed time steps, with contact impulses and stop detection.
- Masses and coefficients are design values of the demo, not measurements of a commercial product.

## Layout

```text
demos/
  the-ninth-shop/          Source, demo.json and cover.jpg
  iphone-18-pro-teardown/  Source, demo.json and cover.jpg
  beyblade-physics-lab/    Source, demo.json and cover.jpg
site/template.html         Template of the shared home page
build.mjs                  Builds the demos and the home page into _site/
```
