# Ferret Lab artwork

![Ferret Lab mascot, workbench illustration, badge and flask marks](previews/light-background.png)

The six SVGs are the editable masters. The [original concept sheet](reference/concept.png)
sets the poses, proportions and expressions. The [Ferret Core SVG](../ferret/logo.svg)
and [Illustrator artwork](../ferret/logo.ai) establish the facial features and shared colors.
The original 1280 × 853 PNG is preserved byte for byte.

## Choose an asset

| Master | Intended use |
| --- | --- |
| [mascot.svg](mascot.svg) | Primary product illustration. Option 1 shows the full figure holding a flask. |
| [hero.svg](hero.svg) | Documentation and website introductions. Option 2 shows the scientist stirring a beaker at the bench. |
| [logo.svg](logo.svg) | Compact product identity. Option 3 pairs the goggled head with a circular flask badge. |
| [icon.svg](icon.svg) | Navigation and product listings. The white flask on a violet tile comes from the bottom of the sheet. |
| [glyph.svg](glyph.svg) | Standalone violet flask with pale bubbles for light surfaces. |
| [glyph-mono.svg](glyph-mono.svg) | Single-color mark with transparent bubble cutouts. Set CSS `color` on the inline SVG to tint it. As a standalone image it defaults to black. |

For small controls, use the icon or a glyph. At 32 px the logo still reads as a
goggled head, but its badge loses detail. Use 64 px or larger when the flask
needs to be clear. At 16 px the icon's smaller bubble can soften.

On dark backgrounds, the purple whiskers, rack and bench line lose contrast.
Place the illustration on a white or pale lavender surface with space around
the whiskers. For a dark toolbar, the white monochrome glyph also works.

## Palette

| Source | sRGB | Use |
| --- | --- | --- |
| Core | `#4B4199` | Outlines, straps, brows and eyes |
| Core | `#544C9F` | Lower eye accents |
| Core | `#FFFFFF` | Fur, coat, glass, highlights and icon flask |
| Core | `#EAC3DC` | Nose |
| Core | `#DBCEE6`, `#B7AAD3` | Inner ears and their contours |
| Lab | `#E1D8FC` | Lenses, badge, pale details and glyph bubbles |
| Lab | `#B49AF4` | Liquid and suspended droplets |
| Lab | `#8F70E4` | Icon tile, color glyph, badge liquid and bubble outlines |

Core purple is lighter than the ink in the concept sheet. The illustrations
pair it with Core's pink nose and small eye highlights. Smooth curves replace
raster irregularities. The raised sleeve continues behind the rack, the rod
reaches the liquid, and the badge flask has a simplified rim for small sizes.

## Editing and review

Edit the named groups in each standalone SVG. Keep the open lower outline
of the logo and the opaque white fills inside the illustrations. The surrounding
canvas is transparent. Export fresh PNGs from the masters after edits.

- [Concept and reconstruction at matched sizes](previews/comparison.png)
- [Light background](previews/light-background.png) and [dark background](previews/dark-background.png)
- [Display sizes](previews/scale-comparison.png) at 100% zoom for actual pixel sizes
- Transparent PNGs for the [mascot](previews/mascot.png), [hero](previews/hero.png), [logo](previews/logo.png) and [icon](previews/icon.png)

The SVGs were rendered in Inkscape, librsvg and Brave (Chromium). The Core
Illustrator file was inspected through its PDF artboards. Native Adobe
Illustrator import and editing of the Lab SVGs remain unverified.
