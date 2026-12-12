# Ferret standing proportions

**BRAND.STYLE.1a · For maintainer selection**

Start with the unlabelled lineup. Look at where the chin meets the shoulders
and how much weight the feet appear to carry. Then compare the same bodies
in the [application studies](../../previews/proportions-application-studies.png)
and [measured lineup](../../previews/proportions-comparison.png).

[![Four neutral figures, in order from A through D, on the same ground line](../../previews/proportions-clean-comparison.png)](../../previews/proportions-clean-comparison.png)

The [current master](../../mascot-base.svg) and [character standard](../../README.md)
remain authoritative. These are frozen studies for PR #15. After selection,
a separate pass will update the master, grid, measurements, model sheet and
affected Lab art together.

## Reading the four silhouettes

| Study | What works | Trade-off |
| --- | --- | --- |
| [A · Baseline](baseline.svg) | The short, round stance keeps the face prominent. The paws wrap around the box with little movement. | The narrow shoulders disappear under the cheeks. The box starts close to the chin and the jacket leaves little space above the toes. |
| [B · Moderate](moderate.svg) | A wider shoulder arc leads into longer, relaxed arms. There is more room between cuffs and hem while the figure stays compact. | The nearly vertical forearms follow the sides of the coat. At small sizes they read as one block. |
| [C · Taller](taller.svg) | The shoulders open out, then the torso narrows under the arms before swelling low over the feet. The gaps under the sleeves make the raised gesture particularly clear. | The hanging arms reach past the head width. The longer drop to the belly gives a lankier impression, especially when the chest is covered. |
| [D · Balanced](balanced.svg) | Broader shoulders carry the chin into a soft elbow curve. The paws turn in above the widest part of the belly, leaving a clear arc down to the wider feet. | The angled cuffs occupy more of the jacket front. Low side pockets would need to move or sit behind the paws. |

**Recommendation — D.** I drew the shoulder and elbow as a continuous arc,
set the paws where they could turn around the parcel, then brought the belly
out below them and placed the feet under that volume. The resulting figure
is only 0.028 W taller than B. The extra 0.050 W of torso width gives the
head more support and the feet a wider stance. D still leaves a strip of
belly visible below the box and raises a paw clear of the whiskers. C offers
the most reach if that matters more than a compact resting silhouette.

## What stays the same

All candidates use the master's head, expression, colors and line hierarchy.
A is a byte-for-byte copy of the master at `e18f796`. B–D have newly drawn
body curves. Each row shares a ground line and a single head scale. The two
labelled sheets use 350 px per W throughout. The clean lineup uses 465 px per W.

The supplied standing and carrying concepts informed how much of the belly
and feet should remain visible around a prop. The jester concept and approved
Lab coat informed how a costume sits under the head. The
[Ember mascot gallery](https://emberjs.com/mascots/) suggested a useful test
of versatility. Can the outfit, object or gesture explain the activity while
the face stays fixed? All the geometry here comes from Ferret or was drawn
for these studies.

Each editable pose SVG contains four named figures in A–D order. They reuse
one local head and retain each neutral figure's torso and feet.

- [Jacket](jacket-studies.svg) keeps the lapels, button spacing and cuff detail.
  The sleeves follow the arm bend. The hem follows the belly and clears the feet.
- [Parcel](holding-studies.svg) uses a single box design and the same grip.
  Its painted size is 0.577 × 0.385 W. The top edge sits progressively lower
  as the reach increases. The arms pass behind the box and the paws overlap it.
- [Raised paw](raised-arm-studies.svg) keeps the opposite arm at rest. The
  lifted mitten has the same shape throughout. Elbow bend and hand height
  vary with reach, without moving the whiskers.

## Measurements

Use the [master's measurement boundaries](../../README.md#measure-in-head-widths).
One W spans 1,000 units from ear edge to ear edge, excluding whiskers and
margins. Head height is 0.884 W. Dimensions below include ink unless they
refer to construction anchors. Paw and foot sizes are width × height.

| Neutral measure | A | B | C | D |
| --- | ---: | ---: | ---: | ---: |
| Tuft to soles, W | 1.540 | 1.650 | 1.720 | 1.678 |
| Head height / standing height | 57.4% | 53.6% | 51.4% | 52.7% |
| Chin to soles, W | 0.656 | 0.766 | 0.836 | 0.794 |
| Chin to soles / head height | 74.2% | 86.7% | 94.6% | 89.8% |
| Torso width, W | 0.772 | 0.812 | 0.794 | 0.862 |
| Widest belly at y, W | 1.239 | 1.313 | 1.412 | 1.366 |
| Shoulder span, W | 0.654 | 0.696 | 0.704 | 0.742 |
| Shoulder-to-wrist arc, W | 0.274 | 0.319 | 0.377 | 0.354 |
| Paw, W | 0.194 × 0.162 | 0.208 × 0.187 | 0.212 × 0.189 | 0.216 × 0.187 |
| Foot, W | 0.259 × 0.129 | 0.265 × 0.142 | 0.269 × 0.159 | 0.292 × 0.151 |
| Head area / figure area | 57.3% | 52.6% | 48.9% | 50.1% |
| Silhouette center from top / height | 48.9% | 49.3% | 49.8% | 49.9% |

To reconstruct the arm measurements, trace these quadratic guides on the
viewer's left, then mirror across x = 500. The shoulder anchors share the
master's y = 845 line behind the chin. The wrist is the construction point
where the arm turns into the mitten. The arc measures reach along the arm.

| Study | Shoulder | Control | Wrist |
| --- | --- | --- | --- |
| A | (173, 845) | (112, 934) | (128, 1110) |
| B | (152, 845) | (106, 962) | (117, 1160) |
| C | (148, 845) | (58, 981) | (53, 1205) |
| D | (129, 845) | (65, 1054) | (113, 1193) |

As a check on visual balance, sum pixel opacity in the isolated head and
in each neutral render at W = 1,000 px, including the same whiskers in both.
The silhouette center is the opacity-weighted mean y measured from the tuft.
These figures describe the distribution of painted area. The contrast of
the eyes, mask and outline still draws attention to the face.

## Rendering checks

Reviewed all 16 figures on light and dark surfaces, including head widths
of 64, 128 and 256 px. At 64 px the poses remain distinct but cuff seams,
buttons and toe marks soften. The purple whiskers lose contrast against dark
surfaces. Use the [guide's pale backing](../../README.md#choose-colors) for
presentation. At 128 px the grips and sleeve angles are easier to judge.

Inkscape, librsvg and Chromium rendered all seven self-contained SVGs.
Checked the head paths and inherited paint, SVG references, clear canvas
edges and aligned soles. Native Illustrator editing remains untested.
