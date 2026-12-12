# Ferret Lab artwork

![Ferret Lab mascot, logo, clean and expressive heroes, and flask marks](previews/light-background.png)

The seven SVGs are standalone Lab assets. Start any revision with the
[shared design guide](../shared/README.md) and [neutral mascot](../shared/mascot-base.svg).
The [original Lab sheet](reference/concept.png) supplies the product poses and
story. Its 1280 × 853 PNG is preserved byte for byte. The four character
refinements are proposed for maintainer review.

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

## Character fit and palette

The [shared palette](../shared/README.md#choose-colors) defines the character
colors and Lab accents. Keep the pale lenses, brighter violet rims and white
reflections. The frame covers the mask area. A second mask outline would
crowd the eyes.

The logo, mascot and clean hero use the neutral eye spacing. Their eyes sit
slightly lower within the head to clear the lens reflections. The logo keeps
its open chin and has two whiskers on each side. The heroes shorten the lower
left whisker to clear the rack. The expressive alternate also shifts the open
eye with the tilted goggles.

The scientist's coat extends the standing figure beyond the neutral proportions.
A shorter hem and rounder feet keep the stance compact. Keep the raised sleeve
behind the rack and the stirring rod in the solution. Preserve the playful
variant's raised tuft, open mouth and foam.

## Editing and review

Edit the named groups in each standalone SVG. Keep the open lower outline
of the logo and the opaque white fills inside the illustrations. The surrounding
canvas is transparent. Export fresh PNGs from the masters after edits.

- [Original concept, approved Lab and proposed refinements](previews/comparison.png)
- [Core, shared master and Lab before and after](../shared/previews/harmonization-comparison.png)
- [Light background](previews/light-background.png) and [dark background](previews/dark-background.png)
- [Display sizes](previews/scale-comparison.png) at 100% zoom, including the logo at 32–256 px and both heroes at 320, 640 and 960 px
- Transparent PNGs for the [mascot](previews/mascot.png), [clean hero](previews/hero.png), [expressive hero](previews/hero-funny.png), [logo](previews/logo.png) and [icon](previews/icon.png)

The SVGs were rendered in Inkscape, librsvg and Chromium. Export the four
character PNGs at twice their SVG canvas dimensions. Native Adobe Illustrator
import and editing remain unverified.
