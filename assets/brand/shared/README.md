# Ferret character standard

**BRAND.STYLE.1 · Proposed for maintainer review**

Open [mascot-base.svg](mascot-base.svg) before starting a product. It owns the
character geometry. This guide owns the construction rules and color assignments.
Convey each product through its costume, props, accent palette, expression and story.

[![Neutral Ferret, construction measurements, paw and foot details, expressions and Lab examples](previews/character-model-sheet.png)](previews/character-model-sheet.png)

## Draw the neutral figure

1. Place the head first. Keep both ears visible, the tuft off center and the chin
   broad. Block in the two lobes of the mask before placing the eyes and muzzle.
2. Tuck the shoulders behind the head. Draw a short, plump torso with a low,
   curved belly that flows into the feet. Leave the neck and knees implicit.
3. Bring the arms down in soft arcs. Turn the paws slightly inward. A short fold
   suggests a thumb, and two small curves suggest toes. Avoid fingers, long
   limbs, a projecting snout and a prominent tail.
4. Check the silhouette before adding a costume. A bent arm should still end
   in a mitten at the same scale. Draw the object between the far arm and the
   near paw so the grip has visible contact.

The [Core mark](../ferret/logo.svg) supplied the facial landmarks and line hierarchy.
The standing CLI and Barn concepts establish the compact stance, even with a large
object covering the chest. Barn's crate pose helps isolate the paws. Mockery's
jester shows the rounded belly and low feet under a costume. The longer coat in the
[Lab concept](../lab/reference/concept.png) is a product-specific fit. Of three
silhouette studies, the narrower, taller one stretched the arms and the squat
one crowded the paws against the feet. The chosen figure leaves a short arc
of belly visible below each paw.

### Measure in head widths

In the [construction grid](construction-grid.svg), **W = 1,000 units**. One square
is 100 units. The origin is the upper-left corner of the tight head box, with
x increasing right and y down. Measure the painted envelope including the outer
ear strokes, tuft and chin. Exclude whiskers, hats, goggles, other props, clothing,
shadows and canvas margins. The head is wider than its cheeks. Never use the
full SVG width as W.

Unless marked as a center, axis or arc, dimensions include the painted outline.
For another drawing, multiply the values below by its neutral W divided by 1,000.
All coordinates are in the same space, so (308, 473) means (0.308 W, 0.473 W).

| Measure | Boundary in the master | Proportion |
| --- | --- | --- |
| Head width | Ear edge to ear edge, x = 0–1,000 | 1 W |
| Head height H | Tuft to chin, y = 0–884 | 0.884 W, width to height 1.131 to 1 |
| Visible body B | Chin to soles, y = 884–1,540 | 0.656 W or 0.742 H |
| Standing height | Tuft to soles, including both head and visible body | 1.540 W |
| Torso width T | Belly at y = 1,239, x = 114–886, excluding arms | 0.772 W |
| Shoulder span | Construction anchors (173, 845) to (827, 845) | 0.654 W or 0.847 T |
| Arm length | Shoulder to wrist (128, 1,110) along the dashed arc through control (112, 934), mirrored on the right | 0.274 W or 0.418 B |
| Paw | Each outer mitten from thumb rise to bottom, excluding arm | 0.194 × 0.162 W |
| Foot | Each toe pad from upper curl to sole, excluding belly | 0.259 × 0.129 W |
| Eye spacing | Center to center along the eye axis | 0.403 W |

The shoulder is partly behind the chin. The arm arc starts above the visible
body boundary. Use the coral guide marks to locate these anchors underneath a
costume. The vertical guide at x = 500 is a construction axis. Preserve the small
natural offsets of the face.

### Face map

Coordinates below describe the neutral front. Use Bézier centerlines for curve
landmarks and round caps for open lines. Keep the paired features related without
forcing perfect reflection.

| Feature | Construction in units |
| --- | --- |
| Head | Broad dome, fullest near y = 480. Cheek strokes span x = 16–992. Ease into a continuous chin centered near x = 505. |
| Ears | Rounded triangles behind the dome, about 280 wide × 304 high each. Left attachment chord (51, 346) to (271, 112), right (953, 344) to (733, 112). Each slopes up toward the center at about 47° from horizontal. Set the inner arcs from (95, 253) to (189, 152) and (909, 253) to (818, 151). |
| Tuft | Rise from (471, 56) to the high curl at (555, 11), fold back to (543, 56), then make a smaller sweep returning through (606, 62) to (658, 75). Keep the two sweeps distinct. |
| Mask | Painted extent about 761 × 314. Upper crests (302, 284) and (710, 284) dip to (506, 332). Lower lobes (284, 585) and (726, 585) rise into the nose at (505, 528). |
| Eyes | Vertical ovals 84 × 112 at (308, 473) and (711, 473). Add a 52 × 32 lower accent 40 units below each center. White glints have diameter 32 at (316, 451) and (717, 451). |
| Brows | Shallow arcs from x = 270–329 and 691–750 at y = 374. Lift the control points to y = 367. Leave space above the eyes. |
| Nose | Soft pink shield centered near (505, 569), about 127 × 95 including ink. Rounded top touches the mask. Bottom at (505, 610) on the centerline. White glint 36 × 18 at (515, 557). |
| Muzzle | White cheek area. A short stem reaches (505, 627), then splits into two soft curves ending at (396, 646) and (614, 646). The smile reaches y ≈ 688 including ink. |

Draw **two whiskers per cheek**. Start inside the cheek and sweep outward,
crossing its contour. Keep the upper one flatter and the lower one steeper.
These are cubic curves, with lengths measured along their centerlines.

| Side and level | Start | Control 1 | Control 2 | Tip | Length |
| --- | --- | --- | --- | --- | --- |
| Left upper | 196, 608 | 115, 610 | 13, 644 | −45, 701 | 264 |
| Left lower | 209, 662 | 139, 674 | 55, 728 | 14, 790 | 239 |
| Right upper | 814, 608 | 895, 610 | 997, 644 | 1,055, 701 | 264 |
| Right lower | 801, 662 | 871, 674 | 955, 728 | 996, 790 | 239 |

### What can move

- **Neutral front.** Aim within ±2% of head height and eye spacing at matched W,
  ±10 units for facial anchors and ±5% of body and limb dimensions. These are
  optical review tolerances for new drawings. Derived copies must match exactly.
- **Pose.** Turn the ears, mask, eye line, muzzle and whisker roots together with
  the skull. Foreshorten the far side, shorten the projected arm or hide a paw
  as the action requires. Judge scale in the underlying neutral construction.
- **Expression.** Move brows, glints and gaze together. A wink can replace one
  oval, a laugh can open the smile, and surprise can lift the tuft. Keep the
  familiar cheek volume and nose-to-mouth connection. Return to the neutral
  geometry when the expression ends.
- **Costume.** Sleeves, hems and hats may extend outside the envelope. Show
  where straps attach and where cloth overlaps the body. Keep a visible gap
  between unrelated edges. Record exceptions caused by framing or occlusion.

## Build a line hierarchy

![Core, neutral head and Lab logo at matching head widths with three stroke samples](previews/stroke-hierarchy.png)

Core's ink consists of filled paths. At a painted head width of about 622 source
units, broad cheek and ear edges measure roughly 13–14 units, and finer lines
about 8–9. Compare perpendicular sections away from joins at the same rendered W.
A diagonal sampled horizontally will look thicker. Use the following starting
weights and check the result at placement size.

| Role | Weight | Where to use it |
| --- | --- | --- |
| Primary | 0.022 W | Head, outer ears, body and uninterrupted outside edges, including the outside of a resting arm or foot |
| Secondary | 0.017 W | Arm overlaps, gripping paws, clothing, goggle frames and major props |
| Tertiary | 0.013 W | Mask edge, whiskers, brows, muzzle, seams, toes and small details |

Use smooth Béziers and rounded caps and joins. An inner ear or nested lens can
go down to 0.011 W to keep the gap open. A coat edge against the background
can approach primary weight. Keep secondary lines visibly lighter than the
outline. Scale strokes with the drawing.

## Choose colors

![The original Core mark in three color studies using identical geometry](previews/palette-comparison.png)

**Recommendation — subtle refresh.** The original muted lavender is familiar.
The middle treatment cools the mask and brings the paired ears together while
keeping the pink nose distinct. The brighter option makes the ears compete
with eyewear and gives Lab less room for its own accents. All studies use the
original Core paths. Production Core stays on the original palette pending
maintainer approval.

| sRGB role | Production Core | Proposed character | Bright study |
| --- | --- | --- | --- |
| Shared outline, eyes and brows | `#4B4199` | `#4B4199` | `#4B4199` |
| Lower eye | `#544C9F` | `#544C9F` | `#544C9F` |
| Fur and highlights | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` |
| Mask | `#DBD1E8` | `#DCD3F2` | `#E1D8FC` |
| Inner ear | `#DBCEE6` | `#DDD2EF` | `#E1D8FC` |
| Ear contour | `#B6A9D3` left, `#B7AAD3` right | `#B7A9DF` | `#B49AF4` |
| Nose and tongue | `#EAC3DC` | `#EDC6E0` | `#F2C9E7` |

**Product accents.** Approved Lab used Core ink, lower eye, white, pink, inner
ear and the right ear contour on both sides. The proposed scientist adopts the
character column above. Its three established accents remain unchanged.

| Lab color | Assignment |
| --- | --- |
| `#E1D8FC` | Pale lenses, clips, foam, undershirt, badge and bubbles |
| `#B49AF4` | Goggle frame, solution and droplets |
| `#8F70E4` | Flask tile, color glyph, badge liquid and bubble outlines |

**Monochrome and inverse.** Use the existing [violet](../ferret/logo_2.svg),
[black and white](../ferret/logo_3.svg) or [black](../ferret/logo_4.svg) Core
treatment when appropriate. For a single-ink product symbol, preserve negative
space and use dark ink on light or white on dark. The [Lab mono glyph](../lab/glyph-mono.svg)
accepts inline `currentColor`. Keep white fur opaque in full color. On a dark
surface, give the character a white or pale lavender backing with space beyond
the whisker tips. Inverting the whole illustration loses the eye highlights.

## Apply and qualify

| Format | Design and review |
| --- | --- |
| Compact product logo | Keep the face dominant. Add one legible cue. A badge can interrupt the lower outline. Check at 32, 64, 128 and 256 px. |
| Full-body mascot | Start with the neutral pose. Dress it, articulate the arms and place props in contact with paws. Inspect the silhouette at 128, 256 and 512 px. |
| Hero | Compose the action around the character. Preserve a clear eye line, plausible grips and readable foreground overlaps. Inspect at 320, 640 and 960 px. |
| Expressive variant | Preserve the baseline composition and change the acting or outcome. Check that it still reads without captions. |
| Icon or glyph | Reduce to a product symbol. Check at 16, 24, 32 and 64 px. If details close up, simplify the symbol or move to a larger size. |

Widths in this table are full asset display widths. Compare identity separately
at equal **head** widths on both light and dark backgrounds. Inspect the outer
curve, eye centers, whisker clearance, paw scale and contrast. Check small
renders at actual size. Use the product icon or glyph when the logo's cue
disappears. Compare new work directly with this master and record any deviations.

[![Matched Core and character references followed by the approved and proposed Lab sets](previews/harmonization-comparison.png)](previews/harmonization-comparison.png)

[Lab](../lab/README.md) illustrates a permitted substitution. Two framed lenses
cover the mask region. The eyes stay inside the lenses, so the neutral eye line
sits about 14 units lower than the master. The coat and grounded feet give the
scientist a total height of 1.646 W. The alternate's tipped goggles, raised tuft
and wink use the action of the scene.

### Maintain the master

Edit the named groups in [mascot-base.svg](mascot-base.svg). The other SVGs
are self-contained snapshots. Refresh them in the same change as any master edit.

1. For [head-base.svg](head-base.svg), copy the styled `ferret` group, remove
   only `body` and retain the entire `head` subtree. Preserve the head origin,
   whisker clearance and the dedicated head viewBox.
2. For [construction-grid.svg](construction-grid.svg), copy the full master
   group unchanged. Keep the separate `construction` overlay last. Update
   guides and measurements if landmarks moved.
3. Compare the copied groups with the source including inherited paints and
   transforms. Re-export affected previews from the vectors. Check XML, unique
   IDs, local references, transparency, clipping and rendering in a browser
   and vector editor. Keep production SVGs independent of fonts, external
   images, stylesheets and linked files.

Submit the model sheet, equal-size comparisons, exceptions and open artistic
decisions for maintainer review whenever the character standard changes.
