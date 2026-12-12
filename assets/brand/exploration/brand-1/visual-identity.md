# Ferret visual identity study

[Back to the BRAND.1 gallery](README.md)

## Approved references

The [Illustrator document](../../ferret/logo.ai) has four PDF-compatible
pages, each about 992.126 pt square. The SVGs use a 992.13 × 992.13 viewBox.
Their painted bounds shift slightly from export to export. Align the eyes
and nose when comparing the faces.

| Page | Vector | Raster dimensions | Treatment |
| --- | --- | --- | --- |
| 1 | [logo.svg](../../ferret/logo.svg) | [4134 × 4134](../../ferret/logo.png) | White fur, indigo contours, lavender mask and shaded ears, pink nose |
| 2 | [logo_2.svg](../../ferret/logo_2.svg) | [4135 × 4134](../../ferret/logo_2.png) | Single purple ink, open face and negative-space highlights |
| 3 | [logo_3.svg](../../ferret/logo_3.svg) | [4134 × 4135](../../ferret/logo_3.png) | Black contours and features on an opaque white face |
| 4 | [logo_4.svg](../../ferret/logo_4.svg) | [4135 × 4135](../../ferret/logo_4.png) | Single black ink with the background showing through |

The PDF representation of page 3 rendered in Poppler without the mask outline
or smile. Both are present in the matching SVG and PNG. This observation
applies to the PDF preview. Native Illustrator layers were unavailable for
inspection. The exploration uses the full-color SVG as the geometric and
color reference. All nine approved files remain unchanged.

## Color

The first column gives the exact SVG fills. The PNG column records flat,
opaque interior pixels in the existing exports. Use the SVG values when
drawing. Antialiased edges in the PNGs introduce intermediate colors.

| SVG | PNG | Role |
| --- | --- | --- |
| `#4B4199` | `#4B4099` | Silhouette, whiskers, mask edge, brows, eyes, smile |
| `#544C9F` | `#534BA0` | Lower eye reflections and the purple one-color mark |
| `#FFFFFF` | `#FFFFFF` | Fur, ear rims, catchlights and nose highlight |
| `#DBD1E8` | `#DCD1E7` | Face mask |
| `#DBCEE6` | `#DCCFE5` | Inner ears |
| `#B6A9D3` | `#B5AAD3` | Left inner-ear rim as seen by the viewer |
| `#B7AAD3` | `#B7ABD4` | Right inner-ear rim as seen by the viewer |
| `#EAC3DC` | `#ECC3DC` | Nose |
| `#000000` | `#040707` | Default black fill in the two black variants |

The two ear rims are close in color. Keeping both preserves the source's
slight asymmetry. The mascots use only the eight fills in the full-color SVG.

## Geometry and expression

The full-color face consists of 18 filled paths and two circular highlights.
The dark silhouette shows through around smaller filled shapes to form the
outline. Its width varies. A single uniform stroke cannot reproduce the
face's thick cheeks and delicate whiskers.

| Feature | Approximate measurement in source units |
| --- | --- |
| Painted bounds including whiskers | x 122.5–814.7, y 165–715, about 692 × 550 |
| Cheek-to-cheek width at eye height | 606, with an outer contour about 13–14 on each side |
| Mask fill | 456 × 180, about 75% of the cheek width, with an 8–10 unit rim near the eyes |
| Eyes | About 53 × 70 each, centers near (346, 459) and (596, 459), spacing about 250 |
| White catchlights | Radius 9.82, above and slightly right of each eye center |
| Brows | Two short, gently bowed marks about 46 × 11 each |
| Pink nose | About 63 × 44, centered near (468, 518) above a two-lobed smile |

The white crown rises into two unequal tufts. The ears sit behind it, with
rounded tips and a crescent of shadow inside each rim. The mask dips between
the eyes and narrows over the nose. Two curved whiskers leave each cheek.
The short brows, reflections in the lower eyes and tiny off-center highlight
on the nose keep the expression soft.

## Extending the drawing

- **Face.** Each `head` group carries the original vector geometry. Rotate and
  scale the head as a unit. Small transforms on the brows change the expression.
  The mask, nose, eyes, ears and contour have separate named groups.
- **Body.** Follow a continuous curve from shoulders to hips. Keep the legs
  short, the paws small and the tail tapering from a broad root. The Scout
  stretches that curve horizontally, the Explorer bends it into a spring and
  the Analyst turns it upright. The pale belly and unbanded tail keep the
  markings distinct from a raccoon's rings or a fox's brush.
- **Line weight.** Multiplying the cheek contour by the head scale gives
  about 8 units for A and B and 9–10 for C on a 1200-unit artboard.
  The new body outlines use 8 or 9 units with round joins. Toe lines use
  5 or 6. Scale the strokes with the drawing.
- **Props.** Use the paw positions as contact points. Keep the brows,
  whiskers and forelock visible. Draw foreground paws above the prop when
  they hold it, as in the technical hero. Edit the surrounding scene before
  changing the animal's identifying features.

## Scene colors and files

The star borrows the pink nose color. Lighter and darker scene fills separate
paper, sky and machinery from the white coat. These are exploratory colors.

| Scene | Additional fills and strokes |
| --- | --- |
| Minimalist | `#8274BC`, `#F7E6F0` |
| Narrative | `#362D78`, `#7060AE`, `#8274BC`, `#C8BCE5`, `#EFACC8`, `#F3EFF9`, `#F9F6FF`, `#FFDBE7` |
| Technical | `#7264B6`, `#8274BC`, `#C7BDE3`, `#EDE8F6`, `#F3EFF9` |

The review backgrounds are white (`#FFFFFF`) and deep indigo (`#17183F`).
The source artboards are transparent. The heroes contain local copies of
the character paths so each file opens independently. Keep matching features
in sync when editing a pair. Each file uses native SVG shapes, local groups,
presentation attributes and simple transforms. The only text in the SVGs
is the accessible title and description.

All six sources were rendered in librsvg, Inkscape and Chromium. A native
Adobe Illustrator import and save round trip remains unverified.
