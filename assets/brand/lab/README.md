# Ferret Lab artwork

![Ferret Lab mascot, logo, clean and expressive heroes, and flask marks](previews/light-background.png)

The seven SVGs are the editable masters. The [original concept sheet](reference/concept.png)
sets the canonical poses, proportions and expressions. The [Ferret Core SVG](../ferret/logo.svg)
and [Illustrator artwork](../ferret/logo.ai) establish the facial features and shared colors.
The original 1280 × 853 PNG is preserved byte for byte.

## Choose an asset

| Master | Intended use |
| --- | --- |
| [mascot.svg](mascot.svg) | Canonical mascot for general use. The scientist holds a flask as in option 1. |
| [hero.svg](hero.svg) | Standard clean hero for documentation and product pages. The scientist stirs a beaker at the bench as in option 2. |
| [hero-funny.svg](hero-funny.svg) | Expressive alternate for marketing, landing pages and playful announcements. The beaker bubbles over. |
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

## Goggles and hero variants

The violet frame surrounds two pale lenses. A raised bridge leaves a strip
of white fur above the nose. The wider strap meets a rounded clip on each
side. Together these details separate the goggles from the Core ferret's
facial marking while keeping the eyes and brows in place.

Both heroes use the same 960 × 880 canvas, workbench and paw positions.
Only the alternate tips the goggles, adds a wink and lets a little foam
land on one lens. Use the clean hero by default.

![Canonical clean hero beside the expressive alternate](previews/heroes-variant-comparison.png)

## Palette

| Source | sRGB | Use |
| --- | --- | --- |
| Core | `#4B4199` | Outlines, straps, brows and eyes |
| Core | `#544C9F` | Lower eye accents |
| Core | `#FFFFFF` | Fur, coat, glass, highlights and icon flask |
| Core | `#EAC3DC` | Nose and the alternate hero's tongue |
| Core | `#DBCEE6`, `#B7AAD3` | Inner ears and their contours |
| Lab | `#E1D8FC` | Lenses, clips, foam, badge, pale details and glyph bubbles |
| Lab | `#B49AF4` | Goggle frame, liquid and suspended droplets |
| Lab | `#8F70E4` | Icon tile, color glyph, badge liquid and bubble outlines |

Core purple is lighter than the ink in the concept sheet. The illustrations
pair it with Core's pink nose and small eye highlights. Smooth curves replace
raster irregularities. The raised sleeve continues behind the rack, the rod
reaches the liquid, and the badge flask has a simplified rim for small sizes.

## Editing and review

Edit the named groups in each standalone SVG. Keep the open lower outline
of the logo and the opaque white fills inside the illustrations. The surrounding
canvas is transparent. Export fresh PNGs from the masters after edits.

- [Original concept, previous goggles and revised artwork](previews/comparison.png)
- [Light background](previews/light-background.png) and [dark background](previews/dark-background.png)
- [Display sizes](previews/scale-comparison.png) at 100% zoom, including the logo at 32–256 px and both heroes at 320, 640 and 960 px
- Transparent PNGs for the [mascot](previews/mascot.png), [clean hero](previews/hero.png), [expressive hero](previews/hero-funny.png), [logo](previews/logo.png) and [icon](previews/icon.png)

The SVGs were rendered in Inkscape, librsvg and Chromium. The Core
Illustrator file was inspected through its PDF artboards. Native Adobe
Illustrator import and editing of the Lab SVGs remain unverified.
