# plum5522.github.io

My portfolio. Scroll down and a kid in a cardboard rocket flies sideways through a chalk sky, stopping at a planet for each project. Press "how it works" on a planet to fly inside it and see how the project is built, part by part.

Prefer reading? There's a [plain version](https://plum5522.github.io/plain.html) with the same content.

## What's here

| File | What it is |
| --- | --- |
| `index.html` | The site: HTML, CSS and vanilla JavaScript in one file, no build step |
| `plain.html` | Plain, no-animation version of the same content |
| `resume.pdf` | My resume |
| `og.png` | Image shown when the link is shared |
| `favicon.svg` | Tab icon |
| `fonts/` | Schoolbell and Atkinson Hyperlegible, bundled so nothing loads from a third party |

## How it works

- Every drawing is SVG generated in JavaScript. An SVG filter (`feTurbulence` plus `feDisplacementMap`, then a grain mask) gives lines their chalk look. The noise seed changes a few times a second to make the lines "boil" like hand-drawn animation.
- A tall scroll container with a sticky stage turns vertical scroll into a horizontal camera pan. The scroll is split into a timeline of "dwell" segments (stop at a planet, write the text in) and "fly" segments (eased flight with S-curves and a loop-de-loop).
- People who prefer reduced motion get the same page without the animations.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

(Opening `index.html` directly from disk works too, but the bundled fonts only load over http.)

## Credits

Chalk style inspired by the "Something Just Like This" lyric video by The Chainsmokers & Coldplay. All drawings are original. Fonts: [Schoolbell](https://fonts.google.com/specimen/Schoolbell) and [Atkinson Hyperlegible](https://fonts.google.com/specimen/Atkinson+Hyperlegible), both under the SIL Open Font License.
