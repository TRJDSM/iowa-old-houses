# Whole-map checks (run on 1920 first, then repeat on 1901 and 1884)

These are the checks run across every page of the 1920 Sanborn set, and what fixed what. Each one has: what it catches, how to run it, the settings that worked, what went wrong, and what it found on 1920. The work-page code is saved in `work/sanborn-tools-1920.js` (BOOT20 + POST20 + live-map helpers), and the per-sheet lists are in `work/SHEETS-1920.md`.

## Before starting on another year

- Make copies of the 1920 keys for the new year: the code reads `STAT1920`, `CPV1920`, `S20PENDING`, `S20NEXT` and the published list is `const SHEETS20=[` in index.html. For 1901 / 1884, either rename these (STAT1901, S01PENDING, `SHEETS01`) or load that year's data into the same names in a separate browser profile. Do not mix years in one set of keys.
- Page scale: 50-ft sheets are about 331.5 m per page width; 100-ft sheets about 663 m. Check this on a few known pages of the new year before trusting it (1884 and 1901 sheets may differ).
- The parcel layer (today's lot lines) is the same for every year: Iowa_Parcels_2017 FeatureServer, the map's "Lot lines" switch.
- Chrome drops the work tab often. Always do navigate, then the boot line, then wait 10 s, then the work, in one batch. Save results to localStorage after every few pages. localStorage is about 5 MB: delete old result keys when done (it ran out once).

## Order to run them

1. Placement from street corners (hand clicks on surviving intersections, similarity fit at true scale).
2. Leave-one-out corner audit.
3. Street centres measured by computer.
4. Half-width streets: split pages into block columns or rows.
5. Lot-line check (the most accurate test).
6. Eye check of every questionable page with Lot lines on.
7. Blank paper covering houses on the next page (content-aware trim).
8. Hidden pages: best-agreeing corners, then lot lines, then eye check.
9. Freeway and stretched pages: eye check only.
10. Neighbour-edge check (low value, see below).

## 1. Leave-one-out corner audit

- Catches: one bad hand click pulling a whole page off (worst at corners cut by the page edge).
- How: refit each page leaving out one saved corner at a time; a corner that sits 6 m or more from the fit made by the others is suspect (list kept as OUTL, 70 corners on about 50 pages for 1920).
- Lesson: a corner dropped at a page edge can mean the fit is wrong there, not the corner (385: 28th & Clark was 14 m off).

## 2. Street centres measured by computer

- Code: `getPix`, `vlines`/`hlines`, `refineFit(n)`, `runAud()` (results AUDR).
- How: for each saved corner, find the two printed street edge lines near the click (pairs 6-28 m apart), move the corner to the middle, refit.
- Applied only when the refit moved the page more than 3 m and the evidence was strong. 1920: 17 pages refit, 44 confirmed within 3 m, 26 left on a review list.

## 3. Half-width streets (block columns / rows / grids)

- Catches: pages where streets are drawn about half their real width while blocks are true scale, so a single fit stretches or squeezes.
- Test: block widths times 331.5 m per page width match today's spacing minus real street widths; if so the page needs splitting.
- Code: `colPieces(n,spec)`, `rowPieces(n,H0,rows)`, `gridPieces(n,W0)` using affine axes (not the similarity rotation). Use street widths printed on the page ("60 ft") instead of widths worked out from spacing.
- 1920: 370, 372, 374, 376 (columns), 359, 360, 329, 330 (rows), 362, 35 (grids).

## 4. Lot-line check (best test, run on every page)

- Code: `parcelsFor(n)`, `getMask2(n)` (thin dark lines, page border lines erased), `pfield`, `pfCons`, `pfSolveT(n)` (slide only), `getB` + `rowTest` (drawn lines and coloured houses that land in today's streets), `runPT(list)` -> localStorage PT1, decisions DEC1.
- Rules that worked:
  - Only slide the page. Letting it turn or stretch fit noise and moved good pages 10 m at the corners.
  - Refuse any move of 6 m or more. Today's lots are 50 ft wide, so the fit can lock onto the lot next door (13-16 m jumps).
  - Accept a 1-6 m move only if fewer drawn lines AND fewer houses land in today's streets.
  - Tinted (brownish) scans: the house test is blind there, so only small moves (under 3 m) with a clear line improvement.
  - Pages with several pieces are skipped.
- Confidence: A = lot lines agree within about 1 m both ways; B = one way or weaker; "not settled" = too few surviving lots.
- 1920: 39 pages moved 1-5 m, 22 already matched.

## 5. Eye check at zoom 18 with Lot lines on

- Catches what the computer misses; it spots about 4 m and up.
- Use a fresh tab (tabs_create), zoom 18 (17 for 100-ft pages). Zoom 19 freezes the tab.
- Tyler's own spot checks still caught 365 (2 degree turn) and 385 (14 m) after this pass, so it is not proof.

## 6. Blank paper covering houses on the next page

- Catches: where two pages overlap the map splits the overlap halfway between them; if one page is blank paper there it hides the other page's houses (376 at Fillmore, 39 over 58 at 28th & Center, Grand Ave 5th-4th, Locust-Walnut 4th-3rd, Crocker & 6th).
- Code: `inkGrid(n)` (40-column grid of how much drawing each part of the scan has: dark ink or strongly coloured houses; tan paper does not count), `runInk(ids)` -> INK2, `inkFix()`, `gridK(g,N)`.
- How: at every point of every page, compare which page currently shows there with which pages have drawing there. A page gains a spot when it has drawing and the page currently on top is blank paper; it loses a spot when it is blank and a neighbour has drawing. Gaps where nothing is shown are NOT filled (those are insets and title blocks cut out on purpose). Pages that changed get an explicit outline (pieces with nb:1) so they draw on top.
- Settings: ink = max(R,G,B) < 160 or (max - min) >= 95; content = cell value >= 150 with neighbourhood mean >= 60; blank = < 12; ignore the outer 2% of the page.
- 1920: 55 pages re-trimmed. Edges where pages meet can be 3-5 m jagged.

## 7. Hidden pages

- `cpvSim(n)`: similarity fit at true scale from saved corners; try every subset of 2 or more corners and keep the largest subset whose worst corner is within 8 m. Two-corner fits need a sanity check on the turn (most Des Moines pages are near 0 or 90 degrees).
- Then `hidTry(n)` runs the lot-line slide from that start; only keep it if the house test agrees.
- Then look at it on the live map with Lot lines on (`ph(n,...)` / `pf(n,...)` in the LMH4/LMH5 helpers add an unpublished page to the map for preview).
- Confidence B if lot lines line up within 2-3 m, C if only roughly (about 5 m or more).
- 1920: 17 pages brought back (175, 301, 303, 304, 305, 322, 331, 309, 215, 174 as B; 33, 49, 53, 75, 86, 152, 200 as C).

## 8. Freeway and stretched pages

- Where cross streets are gone (I-235), the computer cannot fit the middle; check by eye that every block that still has houses sits on today's lots. On 1920 all seven (39, 40, 57, 58, 59, 62, 73) were fine.

## 9. Neighbour-edge check (do not act on it alone)

- Code: `lmap2One`/`runLmap2` (lines per edge band, LMAP2), `seam2`, `seamAll`.
- Compares printed lines along the shared edge of two neighbouring pages. On 1920 the worst flags all looked fine on the map: it gives false alarms. Use only to pick places to look.


## Hidden-page tricks added Dec 12 (evening)

- **100 ft to the inch pages** (outlying sheets): check the scale note in the header. Fit them at double width (663 m instead of 331.5 m). In the work page: WOV[n]=663 before cpvSim(n) (patch is in POST20).
- **Sideways pages**: no special handling, the similarity fit finds the ~90 deg turn by itself. Read street centres from a zoomed IIIF crop (pct:x,y,w,h) - misreading a street by 7 px on the 700 px view gave 6 m errors.
- **Only one street left today**: fit1(n, uv, ll, rot, scale) fits with a fixed turn (copied from the neighbour sheets) and fixed or free scale, so one or two corners are enough.
- **1920 spacing differs from today along one street**: split the page into pieces (STAT[n].pieces, each {a, k crop polygon in page units, nb:1}) and fit each piece to its own streets.
- **Boxed insets on a page**: cut them off with a crop polygon on a single piece so they don't sit on the wrong ground.
- **Blank lower half** (e.g. sheet 1): crop it off so the next sheet shows.
- Pages whose streets were renamed and rebuilt (riverfront 205/206) stay hidden.


## Added Dec 13 (overnight)

- **Black scan edge check.** Load each page small (500 px) with rowkit F.img and read R.ink[key].pb (paper bounds). Compare with the crop. Only trust overruns of 0.6-3% of the page; bigger 'bounds' are the detector getting fooled by blank or tinted paper (checked by eye on 8 and 93 - full paper). Store bounds in localStorage PB20; clampPB() runs after voro() on every publish. Run it in batches of 40-80 or the tab freezes.
- **Street numbering changed.** When today's streets don't line up with the page, check the 1901 layer at the same spot. Sherman Hill east: 1920 W 12th / W 11th = 1901 11th / Oak. Match by position, not by name.
- **Neighbor labels pin the page.** The small sheet numbers printed around the edges ('75', '369', '371') must land inside those sheets once placed. Quick sanity test for scale and position.
- **Split pages.** Place each part as its own piece with its own fit; cut the overlap where one part repeats ground the other already shows.
- **Pages with a park/lake part.** Check whether the 'inset' is really the same frame (lake or river continues across the heavy border). If so, one fit covers it.
- **Today's road jogs.** If one control point throws a 20 m residual and the others agree, check whether today's street was realigned (Pennsylvania jogs west south of Roosevelt) and use only its other coordinate.


## Rules learned Dec 13 (read these first)

1. **Never publish a change that makes any part of the map look worse.** Before publishing, compare before and after at every seam the changed sheet touches, at zoom 19-21, with and without lot lines. If anything got worse, don't publish. If something slips through, roll back to the last good commit right away (index.html history on GitHub), then fix it properly.
2. **Cropping can expose misalignment.** Where two sheets overlap, whichever one sits on top hides any mismatch between them. Moving a seam (crop, border trim) puts the mismatch in plain sight. This is what went wrong on 1901 Sherman Hill: cutting the black scan border moved the 19/20 seam into the overlap and the alleys jumped 2-3 m. Measure the seam (seam check below) BEFORE moving where it falls.
3. **Only additions are safe to publish without a seam check.** Before every publish, diff the new list against the live index.html: the only entries that should differ are the sheets you meant to change.

## Seam check (work/seam.js)

- For every pair of overlapping sheets, it resamples both scans onto the same ground grid (0.6 m) where they overlap and slides one against the other (+/-6 m). It reports the current match (s0), the best match (s) and the offset (dE, dN, d in metres).
- Only trust results with s >= 0.3 that are clearly better than s0. Low scores mean the overlap is blank paper or margin. Shifts of 6-7 m are at the edge of the search window, so the real offset may be bigger.
- Validated on 1901 sheets 19/20: it found 2.1 m E, 1.8 m S, which is the jump visible on the map.
- Run it in batches with a pause between pairs; each scan is loaded at 800 px and cached. On 1901 pass the r region (parts of a page) to the image loader.
- Running two heavy jobs in tabs on the same site freezes both. Run the second job in a tab on a different site (e.g. a tile.loc.gov page) - it gets its own process.
- Fixing a flagged seam: move the weaker sheet (lower confidence) by the measured offset, re-run the seam check on ALL its pairs, and run the lot-line score. Publish only if this seam improved and none of the others got worse.

## Placing outlying insets (no streets)

- Read the inset's 'Located X miles DIR of P.O.' and its names, then look them up: old city directories (ldsgenealogy.com hosts 1907-1920 Des Moines directories), USGS place names (topoquest.com), county history pages.
- Then find the plant in the 1930s Aerial layer: roundhouses, kiln rows, long sheds, an E-shaped hospital are easy to spot. Match one feature for position, a second (or the direction of the tracks) for rotation, and use the page scale bar for size (150 ft = 512 px on a 3714 px page = 331 m page width).
- Insets can be rotated (253's roundhouse inset is turned 19 deg so the tracks run across the page).
- Previewing before publishing: push a temporary tile {u,c,k,bb,fr:'1',want:0,img:null} into the 1920 layer's _S list, then _up() and _draw().


## Checks added Dec 13 (late, from the 1901 work)

- **Scale check on every page header.** 1901 sheet 217 said "Scale 100 feet to an inch" but had been fit at the 50 ft size, so the whole page was half size. Contact-sheet check (all pages as thumbnails side by side) shows 100 ft pages at a glance: blocks look half as big. On 1901 only 217 and 218 are 100 ft pages.
- **Use the same building on two years.** For pages with no surviving streets (fairgrounds, county farm), line the page up on a building that stands on both years (1901 Exposition Building = 1920 Exposition Building; 1901 Agricultural Hall = 1920 Poultry Building; county hospital on 1901 235 = 1920 389).
- **Safe black-border trim:** only when nothing but basemap lies under the band (sample the band midline and check no other sheet covers it). Anywhere else, a trim needs the full seam check first (Sherman Hill lesson).
- **Seam tool limits:** with a very thin overlap (under ~40 px) or margin text/stamps in the overlap, seam.js gives confident but wrong offsets (217/218 read 8.9 m but lines up within ~2 m at z19). Trust the eye check there.
