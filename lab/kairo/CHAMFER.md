# THE CHAMFER + CURTAIN CANDY — shapes the incumbent can't do

STATUS: RULED 2026-12-28 by Barticus, in the room; built into `k/raster.gsi` (GSI std `k.raster`).
Sits under `docs/law/aa-rule.md` (the coverage rule is the aa-rule's, unchanged).

## 0. THE RULING — his words

> "we can do better than they did !!! I do believe that &&& make sure not to forget "chamfers" &
> the chamfered corners we want "even scaloped/concave corners" for them you need to be able to
> "cut the straight line corners where they meet on the correct angles so they meet like 2 pieces
> of timber cut perfectly to make the exact angle of the corner required" most of ours 90% BUT to
> get the chamfers perfect you have 2 options >>> half the angle of the cut on each side so they
> match to form the correct angle when combined "note: Its the overlap of the lines that look
> where the corners meet is what makes it look cheap >>>>> the other option because we draw by
> px -> is just make all the cuts the same way "so all verticle" OR all horizontal OR OR even
> diagonal BUT all the same cut & then butted up against each other to form the wanted shape
> "without overlaps" >>> while your in there you may as well build the perfect rasteriser for
> "our beloved chamfers" >>>> the only time now they will be seen is on a split screen OR maybe
> on the SlideDeck 'Deck' when we want to display the "black movie edging" when moving through
> the deck "we can add some chamfers for the "2-3" seconds until they stretch back out to full
> screen >>> these things & others should be thought about when building the k.raster "all the
> thing we have tried & keep trying but cant get quite right" >>>> this is the time to build
> into -> '.gsi/kraster' ALL the candy we do actually want but the others cant do ! while
> binning the excess we dont need of the sides >>>> with .gsi of course >>>>"
>
> "ahh yes "the curtains !!" we have a pic of our 'end of 3 days or more' attempt at curtains &
> their movements -> now that would be something if we have a proper curtain engine 'that looked
> real' >>>> .gsi"

## 1. THE TIMBER RULE — why the old chamfers looked cheap

Two ways to join two edges at a corner, and only two:

- **MITRE** — each piece is cut at half the corner's turn, so the two cut faces are one plane and
  meet on a single line. Our corners are 90 degrees, so each side takes 45 degrees. The mitre
  point is the intersection of the two trimmed edge lines; it is computed, never eyeballed.
- **BUTT, ONE CUT** — when rasterising by pixel, run every cut the same way (all vertical, all
  horizontal, or all diagonal) and butt the pieces. No two pieces are painted over the same
  pixel.

What reads as cheap is neither: it is **overlap** — two stroked lines each carrying their own
coverage over the shared corner pixel, so the join is double-blended (twice as bright, or
twice as translucent on glass). A house shape therefore never strokes two edges into a corner.
It is ONE closed polygon whose vertices ARE the mitre points and whose arcs are flattened, so
every pixel gets exactly ONE coverage value. A border ring is the outer polygon plus the inset
polygon filled even-odd in the same pass: the corner of the ring is the band between two mitred
paths, one coverage, no seam.

## 2. THE CORNER SET — per corner, four kinds

    .square    no cut
    .cut       convex chamfer, a straight edge: 45 degrees when dx == dy, any angle when not
    .round     convex quarter circle (same silhouette the incumbent could draw)
    .scallop   CONCAVE quarter circle — a bite cut INTO the shape, centre at the corner point
               (the incumbent has no path for this without hand-built arcs + even-odd tank torture)

Depth is per corner (`.cut` takes `dx, dy`; `.round`/`.scallop` one radius), clamped so two
corners on one edge can never cross. Geometry is f64; coverage is the aa-rule's (SUB=8
sub-scanlines per row, x-overlap accumulated in 255 units, divided once, cov then alpha).

## 3. THE CURTAIN ENGINE — "looked real" or it is not done

The 3-day attempt died because hand-fitted curves and sine bulges do not read as cloth
(ksm-curtain-rendering references, 2026-07-28: "not even close"). The reference pictures are
real curtain photographs on this box (`~/Pictures/curtain*.png`, `Black Velvet Theater
Curtains - Closed Position.png`). The engine is a CLOTH MODEL drawn by the house rasteriser:

- **Panel = a sheet of columns** (fabric gathers along the vertical): x positions, a tie-back
  constraint, gravity and a little sway, integrated with Verlet on the MONOTONIC clock — never
  accumulated dt.
- **Shading = folds** — per-column normal from the sheet's slope, velvet: near-black fabric,
  fold highlights (+0.08 max) and valleys (-0.02), a soft pooled hem, a gold rope + small
  tassel at the tie-back (the only ornament).
- **Motion = the sheet moves, the shape is the same sheet** — open/close and settle come out of
  the constraint solve, so "curtains that move" are the cloth, not a tween of a static PNG.
- Gate: (a) silent static panel's silhouette matches the reference's outline (leftmost /
  rightmost dark pixel per row, within bound); (b) 60 frames of motion are continuous (no
  frame-to-frame jump in fold energy), and the settle is dead still; (c) his eye on the glass.

## 4. CUTS

    C1  CHAMFER GEOMETRY + POLYGON FILL + RING STROKE in k/raster.gsi  — BUILT 2026-12-28
        fillPoly (even-odd/winding, SUB=8 AA per the aa-rule), chamferPoly (mitre
        vertices, arcs flattened by midpoint subdivision — no trig, no libm),
        fillChamfer, strokeChamfer (outer + inset in ONE even-odd pass).
        Witness: lab/kairo/chamfer (kig build --prefix kig-out; ./kig-out/bin/chamfer)
        vs the vendored cairo oracle, 420x320, 134,400 px:
          flat cut 24             max 6/255   (over2 48 px)   PASS
          fault control (shift .5) max 92/255 moves              PASS
          round 18                max 4/255   (over2 23 px)   PASS
          cut 32 (45 deg)         max 6/255   (over2 64 px)   PASS
          cut 32x12 (angled, slope 8/3) max 9/255 (over2 104 px) PASS
              note: the model's own error vs exact area is <= 1.2/255 (measured);
              9 is cairo's 24.8 quantiser on a non-binary slope (aa-rule §7 — not chased)
          scallop 26 (all 4)      max 5/255   (over2 46 px)   PASS
          scallop 26 single corners max 4-5/255               PASS
          mixed (cut+round+angled+scallop) max 9/255         PASS
          ring stroke w=2         max 6/255   (over2 102 px) PASS
          joint proof: ring on transparent with alpha 0x60 -> max alpha 0x60
              (a double-blended joint would read ~0xbf)        PASS
        Gate bound in the witness: flat <=7/255, any case <=12/255 (curve bound).
    C2  CURTAIN ENGINE — cloth model + velvet shading in k.raster (draws into a Surface),
        static panel first; witness: silhouette vs the reference photograph.
    C3  CURTAIN MOTION — open/close, tie-back, settle on the monotonic clock.
    C4  CONSUMERS — ksm split-screen chamfers, then the SlideDeck deck's black movie edging
        with chamfers for the 2-3 s it takes to stretch back out to full screen.

## 5. WHAT WE BIN

No stroke-and-hope, no per-app chamfer math, no alpha-blended "rounded mask" PNGs for
corners. Anything a painter needs a corner for asks `std.k.raster` for the shape.
