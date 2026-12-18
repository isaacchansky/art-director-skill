# Craft: from a good idea to a finished picture

An idea is not a finished picture yet. This file holds the moves that finish a visual, each with a number to check. The numbers are Defaults (see SKILL.md, "How to read this skill"): start from them and adapt them to the product, the look and the frame. Your idea stays yours; these moves are how to carry it out. In a Design canvas everything here is built with inline-styled HTML, CSS and inline SVG inside `<x-dc>`. Pictures you don't draw are real images uploaded to the canvas (SKILL.md step 3b), never empty picture slots.

Product views, devices, data pictures, type-led compositions and sections are the bar for every design. Drawn objects, characters and scenes belong only to designs whose picture language is drawn (a game, a mascot app, an illustrated brand). Never put them on a photographic design or in a photograph's place.

## Drawn objects (drawn designs only)

- **Silhouette first.** Fill the object black. If you can't tell what it is, fix the outline. Build it from what it's made of, and let one part break the outline (a plug, a key, a handle).
- **One light, three tones.** Pick one light direction (upper left unless the scene says otherwise). Every part gets a light, a base and a dark tone, 8 to 14 lightness points apart. One fill per shape makes a diagram.
- **Highlight, core, contact.** A 1 to 1.5 px rim on the lit edge (white at 40 to 55%) and on the far edge (black at 40 to 50%). Add a tight contact shadow (blur 4 to 6 px, 40 to 50%) and a wide ambient one (blur 16 to 24 px, 20 to 30%), offset away from the light.
- **Gradient along the form**, never along the bounding box. For a tube, stroke one path several times: a wide dark edge, the base, a narrow light crown shifted toward the light, and a thin broken gloss.
- **Material cues.** Matte: a soft ramp and grain at 5 to 8%. Gloss: a hard-edged highlight at 40 to 70%. Metal: hard light and dark bands. Glass: a dark centre, a coloured rim and one window reflection. Paper: a near-white gradient, a hairline edge and a small tight shadow.
- **Detail at three scales:** large forms you see at 200 px, medium parts at 600 px, and small marks only in close-up. Cluster the small marks and leave areas empty.
- **Line weight by role.** At most three weights. For an icon set, use one weight (1.5 to 2 px at 24), round caps and one corner radius.
- **Isometric views.** The top face is lightest, the side facing the light is the base tone, and the side away from it is dark. One shadow falls away from the light.
- **Leaders.** Each callout is a 1 px line with one bend, a 4 px ring at the part, and the names aligned on two straight edges. Lines never cross.

Clip art is the sum of these misses: one fill per shape, an even outline, no shadow, centred and small. Fix three of the four and it stops looking like clip art.

## Characters and mascots (drawn designs only)

- One base shape, with every part a smaller version of it. Make it slightly lopsided, because perfect symmetry reads as a logo.
- The face must read at 48 px: two eyes, a glint in each, and one mouth. Each eye is at least 6% of the body's width.
- A pose moves the whole body: lean 5 to 10°, squash or stretch 5 to 15%. The ground shadow follows the pose.

## Illustrated scenes (drawn designs only)

- Use four to six overlapping layers, with something in front crossing the subject.
- Far layers are lighter, greyer and plainer, stepping 8 to 12 lightness points per layer. Add a haze band at 20 to 40% above the horizon.
- Use a palette of five (dark, mid, light, accent, one counter colour), with the counter colour under 10% of the area.
- Let the frame crop the subject: it is larger than the frame on at least one side. Add one small figure for scale.

## Product views (app windows, screens)

- **Whole screen.** Navigation with the destinations the product really has, a toolbar that says where you are, and the main content (plus a detail pane where the product has one). A single pane on its own is a component, not a screen.
- **Typical data.** Enough rows to read as real use (often five to eight) of data the product would really show (names, paths, times, amounts, states). Rows are 32 to 44 px tall, with 12 to 14 px text in three tones.
- **One selected state.** One row is selected and the detail pane explains it.
- **One focal colour** for what matters (the error, the selection, the next action), from the token sheet. Everything else is ink at three or four strengths.
- **Micro-detail** under 20 px: counts, avatars, a keyboard hint, a status dot, a mono id, a time.
- **Nested radii:** inner = outer − gap.
- **Few lines.** Separate rows by space or a quiet fill. For a floating window, use a 1 px ring at 12 to 15% plus a tight and a wide black shadow (y 30 to 40, blur 60 to 80, 20 to 35%).
- **Fill the frame.** Show the view large enough to read: a window usually takes most of its container (often 85 to 100%) and may be cut by the section's lower edge. A phone in a page is at least 300×600 at 1440 and 75% of its panel's height.
- **Word counts.** A phone screen holds about 45 words and a product window about 110. Stay under 70 and 150.

## Devices

- A phone is about 1:2.1, with a corner radius of 15 to 17% of its width. A laptop screen is 16:10 with a base 2 to 3% thick.
- The screen sits inside a frame of 2.5% at most, with a lighter 1 px inner rim. No sheen and no cards floating around it.
- A standing device gets a tight ground shadow plus a wide soft one.

## Data pictures

- Label each series directly at its end, in its own colour, with its value. Delete the legend.
- Draw the series the headline is about at 2.5 to 3 px in the accent, with a fill that fades to nothing. Draw the others under 2 px in grey.
- Annotate the one or two points that carry the finding, and set the finding as a headline figure above the chart.
- Use 12 labels at most, none under 12 px.

## Type-led compositions

- The largest text is at least 6 times the smallest, with three sizes at most.
- Above 80 px: line-height 0.88 to 0.96, letter-spacing −0.03 to −0.045em. Make the lines a gesture with the line breaks and indents themselves (a second line that steps in, a break that lands on the key word). Never set one word apart in another color, italic, weight, gradient, highlight or underline.
- Make one dramatic move only.
- **Optical alignment.** Pull a T or an opening quote mark out by its overhang (4 to 10 px at display sizes) so the stem sits on the margin.

## The section as a picture

- Decide the focal point: the one thing that is largest and brightest.
- Break the grid once: one element crosses a boundary, or one picture turns 3 to 6°.
- Depth comes from three layers: a ground, the main object, and something in front crossing its edge.
- Negative space should be bounded on three sides by content.

## Sections built from parts

- **Dark ground.** Keep it within 5 lightness points of black, with at most one step of neutral light and grain at about 6%. Never put a coloured glow behind the product.
- **Plans as objects.** Each plan has a name, one price at 64 px or more and one action. Draw the differences to one scale (bars or dots, value at the end). The recommended plan is larger, darker or raised.
- **Quote with context.** Set the sentence at 36 to 52 px with a hanging quote mark. Beside it, show what it is about (the person's work or result) with a date. Use only real quotes from the brief.
- **Logo walls.** Every logo in the page's ink at 70 to 85%, fitted to one box. Use only real customers the user supplied, or leave the wall out.
- **Feature cards.** Each shows its own moment of the product on more than half the card. Make one card 2 to 4 times the size of the others. An icon in a tinted square is not a picture.

## Photographs (the user's, stock or AI-generated)

- **One picture carries the section.** The lead photo fills its section or at least 60% of it, cropped by the frame on two sides or more. A strip under 300 px tall is a thumbnail.
- **Crop for the subject.** Name the subject in three words, then set `object-position` so it sits on a third, never the default centre.
- **The quiet area.** Set type where the picture has least detail. Use no flat veil over the photo; where small text crosses a bright area, add one gradient from 50 to 60% to nothing, 120 to 160 px deep, under that text only.
- **Rhythm of sizes.** Give three to six photos three sizes (about 4, 2 and 1 in area) on one grid with a 12 to 16 px gutter. Equal boxes are for goods the reader compares.
- **One light.** Every photo in a set shares one warmth and grade. The one that still differs gets the smallest frame, or goes.
- **Detail beside the whole.** Next to the room or dish, set a close-up 3 to 4 times nearer, overlapping the large picture's edge by 60 to 120 px.

## How to look at your own work

1. Judge each visual cropped to itself at full size, then the whole artboard at quarter size.
2. Write down what looks cheaper in measurable terms (tones, shadows, size in frame, rows, weights), fix only those, and look again.
3. After three rounds, draw less.
