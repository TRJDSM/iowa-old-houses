# 1901 Sanborn - sheet tracker

Started Dec 13, 2026 (overnight scan). Same process as the 1920 tracker.

## Status

**180 of 184 pages on the map.** Vol 1: 94 of 94. Vol 2: 86 of 90 (sheets 151-240).

Not on the map: **218, 233, 234, 235** (vol 2). Next step: look at each and place it like the 1920 hidden sheets (neighbors, surviving corners, 1930s aerial for outlying ones).

## What changed tonight

Nothing. The Sherman Hill crop changes from just after midnight Dec 13 were rolled back at about 3:45 am. Cutting the black scan border moved the sheet 19/20 seam into the overlap and exposed a 2-3 m mismatch (alleys and lot lines jump at the seam, user screenshots). The 1901 sheet list is byte-for-byte what it was before (checked against commit 7ead739d).

## Confirmed problems

- **0019 / 0020** (19th-20th, Center to Pleasant): sheets disagree by about 2.1 m E and 1.8 m S (seam check), as the user saw. The black band at the bottom of 0019 is still showing (it hides the mismatch). Fix: line 0020 up with 0019, re-check every seam of 0020 and its lot-line score, THEN trim the black band. Never trim first.
- Black scan borders exist on many vol 1 sheets (Sherman Hill sample: 29 sheets). Each trim moves a seam, so each one needs a seam check first.

## Seam scan (work/seam.js, every overlapping pair)

Pairs: 524. Measurable: 489. Clear enough to trust (score 0.3+): 29. Of those, 5 line up within 2 m. Most 1901 overlaps are thin margins or blank paper, so the scan cannot judge them; they need an eye check.

### Seams off by 2-5.5 m (strongest evidence first)

| Sheets (part) | Offset | Score now → best |
|---|---|---|
| 0060(w) / 0045 | 3.1 m (E -2.5, N -1.9) | -2 → 0.629 |
| 0075 / 0082 | 3 m (E 0, N 3) | 0.088 → 0.395 |
| 0057(a) / 0058(a) | 2.4 m (E -2, N 1.2) | 0.205 → 0.39 |
| 0059(b) / 0060(e) | 2.3 m (E -1.5, N 1.8) | 0.154 → 0.378 |
| 0057(b) / 0058(b) | 2 m (E -0.8, N 1.8) | 0.244 → 0.364 |
| 0202 / 0203 | 2.5 m (E -2.4, N 0.6) | 0.143 → 0.355 |
| 0187 / 0160(b) | 3.9 m (E -3.6, N -1.5) | -0.038 → 0.355 |
| 0062(n) / 0064(s) | 4.9 m (E 4.9, N 0) | 0.015 → 0.354 |
| 0062(n) / 0064(n) | 3.6 m (E -3, N -2) | -0.059 → 0.351 |
| 0159 / 0188 | 5.1 m (E 4.8, N 1.8) | -0.021 → 0.35 |
| 0091 / 0092 | 3.7 m (E -1.8, N 3.2) | 0.132 → 0.331 |
| 0214 / 0215 | 3.8 m (E 3, N -2.4) | 0.135 → 0.32 |
| 0044 / 0058(a) | 2 m (E -0.7, N 1.8) | -2 → 0.308 |
| 0019 / 0022 | 3.7 m (E -0.6, N -3.6) | -0.042 → 0.306 |

### Flagged at the edge of the search (5.5 m or more, maybe false)

0062(n) / 0063 (5.7 m), 0060(e) / 0045 (6.5 m), 0069 / 0064(n) (8.1 m), 0186 / 0194 (8.9 m), 0048 / 0049 (6.2 m), 0015 / 0092 (5.5 m), 0173 / 0170(a) (6.6 m), 0027 / 0030 (6.5 m), 0018 / 0093 (5.7 m), 0041 / 0049 (8.2 m)

## Questionable placements (from the earlier street-corner audit)

Worst = biggest corner error the audit measured, in feet.

| Sheet | Worst (ft) | Note |
|---|---|---|
| 0001 |  | only Tuttle x SW 9th/SW 11th exist today |
| 0002 | 13 | only 2 pts (Elm x SW6/SW7), 4-13ft ok |
| 0003 | 153 | skip: rail area, Market/SW4th vacated or realigned; inconsistent |
| 0004 | 81 | skip: modern Market/SW 2nd realigned, inconsistent |
| 0192 | 20 | ok: 4-10ft on E 11th/12th grid (Filmore 20); E 9th diagonal unreliable |
| 0070b | 17 | ok 4-17ft; 8th jog at Forest ambiguous |
| 0168 | 25 | 2 pts inconsistent (13-25ft); area redeveloped |
| 0071b | 44 | SKIPPED: panels offset; Indiana pts 40ft off - needs manual look |
| 0160b | 44 | skip: only collinear E18th pts; middle 4-13ft ok |
| 0225 | 189 | visual OK vs parcels; street renames irregular |
| 0240 | 9 | Valley Jct 3rd-5th x Elm/Maple (Railroad Ave realigned, skipped) |
| 0047 | 471 | visual OK; modern 11th-13th dont reach Laurel/Day |
| 0193 | 38 | ok at E13th/York (2-11ft); modern E12th centerline sits ~20-35ft W of 1901 street - not used |
| 0086 | 264 | 19th x College/Clark 4-6ft ok; west streets renamed |
| 0196 | 27 | Penn Ave realigned; pts inconsistent 12-27ft, not refit |
| 0033 | 25 | pts inconsistent (Kingman realigned); 3-25ft |
| 0048 | 332 | few modern pts; 10th x Enos 6ft, 9th x Day 13ft |
| 0188 | 342 | E17th pts 2-3ft already good |
| 0058c |  | strip; cross street unlabeled |
| 0213a |  | skipped (diagonal, 1 intersection in view) |
| 0079 | 3 | 13th pts 1-3ft already |
| 0230b | 22 | modern streets irregular; 5-22ft |
| 0167 | 323 | capitol area redeveloped; 11-15ft at E15th |
| 0035 |  | streets gone (I-235/MLK) |
| 0085 |  | diagonal 20th now MLK; skipped |
| 0224 | 62 | FLAG: 20-60ft disagreement, area rebuilt; needs manual look |
| 0177a | 29 | 3 pts inconsistent 9-29ft |
| 0197a | 22 | 1 pt only |
| 0015 | 88 | only 19th line usable, inconsistent |
| 0091 | 31 | 2 pts inconsistent |
| 0058b | 18 | 23rd pts 6-9ft, 24th edge pts 16-18ft opposite; inconsistent, not applied |
| 0059b | 18 | 20th=MLK 3-9ft ok; 21st at crop edge 13-18ft; not applied |
| 0036 |  | area now I-235; 19th/Atkins [[63],{"cur":[63],"aff":null,"ratio":null},[[-41,-47]]] |
| 0228 | 112 | South DM renames irregular; 22-112ft vs SE1st/2nd/3rd guesses, aff 3-9; not applied |
| 0060e | 55 | MLK Pkwy/Keosauqua replaced old 20th/19th; modern centerlines unreliable; scale verified 0.164 ft/px; not applied |
| 0170a |  | streets gone (MLK/river); SE 4th line u matches within ~3ft |
| 0164 |  | only E 9th/Walnut usable (47 ft); grid redeveloped; left |
| 0053 | 233 | Drake campus: modern 28th/29th/30th centerlines rerouted; visual check vs parcels looks aligned; left as is |
| 0055 | 8 | 27th/Clark & 27th/Forest check only (26th St gone) |
| 0057b | 11 | 23rd centerline says +10 ft, but lot lines (OFF01, and 58b at ~0 ft) say aligned; modern 23rd centerline offset; left as is |
| 0092 |  | only Grand/Ingersoll, no cross streets; not checked |
| 0018 | 15 | 8-15 ft but points disagree (one-way pairs Locust/Walnut); left |
| 0042 | 75 | 6th Ave pts 4-9 ft; 5th Ave modern rerouted |
| 0030 |  | 4th St pts only (5th Ave modern realigned) |
| 0023 | 216 | Center/12th-15th inconsistent 41-216 ft; area rebuilt (Methodist/I-235) |

## To do (same order as the 1920 map)

1. Fix the confirmed seams worst-first: 0019/0020, then the table above. Each move: seam check on every pair that sheet is in + lot-line score + look at it at zoom 19-21. Publish only if nothing got worse.
2. Then trim black borders, one sheet at a time, with a seam check before and after.
3. Lot-line slide pass (refuse 6 m or more; 1-6 m only if fewer lines AND fewer houses fall in the streets of today).
4. Place 218, 233, 234, 235.
5. Final count with a confidence rating per sheet, like SHEETS-1920.md.


## Dec 13 (late) progress

- **235 placed** (Polk County Poor Farm & Hospital for the Insane, NE 14th / NE 60th). Aligned to the 1920 sheet 389 buildings (hospital main block and the small pink building agree within ~4 m). The 1901 Poor Farm Road is drawn ~11 m east of the 1920 road, so the road edge is the weak spot. Crop drops the coal-mine insets on the left. Confidence: medium.
- **218 placed** (State Fairgrounds east half, *100 ft to the inch*, fit at 663 m wide). Exposition Building cross and Agricultural Hall match the 1920 Exposition Building and Poultry Building within ~5 m. Confidence: medium-high.
- **217 re-fit**: it is also a 100 ft-to-the-inch page but had been placed at the 50 ft size (everything half size). Re-fit at 663 m on E 30th, E Grand, Capitol, Des Moines St and E Walnut; the main gate wedge lands on E Grand and the cattle ring now joins 218 cleanly. Only neighbour touched is 216 (same overlap strip as before). Before = half-size, so this is strictly better.
- **New audit item**: check every placed 1901 page header for "Scale 100 feet to an inch". Any such page fit at 331 m is half-size. (Same trick as the 1920 map: WOV 663.)
- Still missing: 233 (brick and coal insets, no streets) and 234 (Youngstown, Carbondale, Rising Sun villages and coal mines). Each is a page of separate miles-out insets; needs per-inset pieces.
- 0019/0020 seam: still unresolved, left as is (no move passed every check).


## Dec 13 (later)

- **0194 black band trimmed** (right edge, k u<=0.955). Only basemap and blank margin were under it; checked at z17 and z19 before/after, nothing else moved. Published.
- **Safe-trim rule learned:** a black border can be trimmed without a seam check only when nothing but basemap lies under it (an outer edge of the coverage). Test: sample the band midline, map to lat/lon, and check no other sheet (with its crop) covers any sample.
- **Edge-band scan (all 227 entries, 300 px images, band = columns/rows darker than 75% of paper):** 45 sheets have at least one dark edge on the outside of the coverage. Most are 1-1.7% (thin scan border); bigger ones: 0229p3 B 4.5%, 0213c B 3.9%, 0213d B 2.9%, 0238d R 2.7%, 0170b B 2.4%, 0221a T 2.2%. Spot check of 0213c/d: the bottom strip is page margin with the scale bar, not black scan. Not trimmed yet: each one wants a quick eye check first. Plan is saved in the work page storage (BANDPLAN).
- **0159 lot-line refit tested and rejected:** whole-sheet score 0.33 -> 0.39, seams mixed, and at z21 the Capitol Ave frontage looked ~1 m worse after. Left as is.
- **0160b:** lot lines say +2 m N, seams with 0187 and 0188 say south. Conflicting, left as is.
- **0060w/0045 (University Ave x 22nd):** both sheets sit on the modern lot lines on their own sides; the 3.1 m seam reading comes from margin junk (LOC stamp in 0060 margin). No move.
- **233 and 234:** separate miles-out insets (brick yards, coal mines, Youngstown/Carbondale/Rising Sun villages) with only "located X miles" notes and no surviving streets. Same call as the 1920 map: left off rather than guessed. Status: 182 of 184 images placed (missing 233, 234).


## FINAL STATUS 1901 (Dec 13, afternoon)

**Placed: 182 of 184 page images (227 map pieces).** Not placed: 233 and 234 (miles-out brick/coal insets and the Youngstown, Carbondale, Rising Sun villages; only "located X miles" notes, no surviving streets; the 1920 map left the same insets off on its page 389).

### Confidence

| Rating | Sheets | Meaning |
|---|---|---|
| Good | every placed sheet not listed below (~150) | sits on today's lot lines and its neighbours; no flags |
| Medium (1-5 m possible) | 0002, 0019, 0020, 0022, 0033, 0042, 0044, 0045, 0047, 0048, 0053, 0055, 0057a/b, 0058a/b, 0059b, 0060w/e, 0062n, 0064n/s, 0070b, 0071b, 0075, 0082, 0086, 0091, 0092, 0159, 0160b, 0186, 0187, 0188, 0192, 0193, 0194, 0196, 0197a, 0202, 0203, 0214, 0215, 0217, 0218, 0224, 0225, 0230b, 0240 | seam scan or corner audit shows a few metres somewhere, or the fit rests on a building/one street; eye checks look right |
| Approximate (area rebuilt, few or no streets left) | 0001, 0003, 0004, 0015, 0018, 0023, 0030, 0035, 0036, 0058c, 0085, 0164, 0167, 0168, 0170a, 0177a, 0213a, 0228, 0235 | placed by the streets/buildings that remain; can be off more where the old street grid is gone |

### Checks done today
- 0071b ("needs manual look" in the audit): eye check at z19 with lot lines on 6th/5th/4th between Forest and Indiana; lot lines agree within ~1 m and the 71a/71b seam is continuous. No change.
- 0224 ("20-60 ft" audit flag, South DM): compared to the 1920 map; streets line up (S 6th = Granger, S Madison = SW 1st), one building ~5 m off, likely rebuilt. No change.
- Outer-edge band trim for 42 more sheets was tested on the live map: no visible difference (the map already hides those thin edges), so not published. Only 0194 needed it.

### Left as is on purpose (never-worse rule)
- 0019/0020 seam (about 2 m): no move improves it without breaking 0020/0022.
- 0159, 0160b: lot-line fit and neighbours disagree on direction.


## Sheets 233 and 234 placed (Dec 13, afternoon) - 1901 now 184 of 184

Each page is a set of small separate maps miles outside the city. Each small map is its own piece (part a-i on 233, a-h on 234), cropped to its own box, at the normal 50 ft scale.

Mine locations come from the Iowa DNR "Abandoned Underground Coal Mines of Des Moines" (Tech. Paper 8, 1989) table (section/township/range), turned into lat/lon with the BLM PLSS service, then lined up on the old rail lines where the page shows one.

| Piece | What | How it was placed | Confidence |
|---|---|---|---|
| 233a | Elko Coal Mining Co. mine (2.5 mi SE) | DNR: NE NW NE NE 14-78-24; tracks laid on the old C.R.I.&P. line by Hartford Ave | good (~20 m) |
| 233b | Christy Coal Co. (5 mi E) | DNR: SW NW SE NE 5-78-23; west track on the old Rock Island main (now Iowa Interstate) at Pleasant Hill | good (~30 m); 2nd line spacing doesn't match today's |
| 233c | Minear Bros. brick yard (2.5 mi SE) | curve of the old C.R.I.&P. line where it bends to join the UP by SE 22nd | medium (could slide along the curve) |
| 233d | Glenwood No. 2, Jones Coal Co. (4 mi E) | DNR: NE SW SE SW 32-79-23 | medium (~50 m, no roads on page) |
| 233e | Star brick yard, Tom Houghton (2.5 mi SW) | distance and direction only | rough |
| 233f | Fred Regill brick yard (3.5 mi SE) | distance and direction only | rough |
| 233g | Gutman rendering works (2.5 mi SE) | distance and direction only | rough |
| 233h | Dale Brick Co. (4.5 mi SE) | distance and direction only (IGS 1903 only says "southeast Des Moines") | rough |
| 233i | W. H. Brereton brick yard, on 30th St / Eastern Ave (3.5 mi SE) | west side of SE 30th, north of E Watrous | rough |
| 234a | Village of Youngstown, Rising Sun Road (6 mi E) | old Rising Sun Road = E Oakwood Dr; crossroad at NE 56th | medium |
| 234b | Village of Carbondale, Carbondale Road (7 mi E) | Carbondale (SE 6th Ave); Carbondale Road on SE 55th | medium |
| 234c | Youngstown District School, Rising Sun Road | road band laid on the diagonal part of E Oakwood Dr | medium |
| 234d | Maple Grove Coal Mining Co. (4.5 mi NE, C.G.W. siding) | DNR: Maple Grove shaft 1, NW SW 30-79-23 | medium (~100 m) |
| 234e | Carbondale Coal Mining Co. mine No. 3 (7 mi E) | DNR: NE NW 9-78-23; siding on the old N-S spur line | good-medium |
| 234f | Carbondale Coal Co. mine No. 2 (8 mi E) | on the old Rock Island (now Norfolk Southern) line along Vandalia, by the spur | medium |
| 234g | Hyde Park Sanitarium (4 mi NE) | distance and direction only | rough |
| 234h | Great Western Coal Mine, N. M. Smith (4.5 mi NE) | DNR: Union (Great Western) mine, SE SW 30-79-23 | medium |

These are additions only: no other 1901 sheet overlaps any of them (checked bounding boxes).


## LEFT-OFF AUDIT (Dec 13 evening) - both maps

"All pages placed" counted pages, not everything on each page. New check: sample a 30x36 grid on every page image; a spot is LEFT OFF if it has ink (buildings/lines), is outside that page's own crop, and no other page of the same year covers that ground. Results saved in work-page storage AUDLOST.

**Pages with real left-off content (biggest first):**
- 1901: **232** (only top-left quarter placed; 5+ insets missing), **236** (only top-right part placed; most insets missing), **235** (left coal-mine insets cut off), **237** (top-right quarter not placed), 195, 213, 177, 219, 170, 198 (smaller slivers - to eye-check). 233/234 hits are mostly the box borders/headers between insets (fine).
- 1920: **253**, **388**, **386**, **389** (inset pages; most insets left off), **240**, **254**, **250**, 088, 191, 096, 003, 004, 020, 073, 238, 002, 074, 036, 390, 357, 219, 053, 208, 342, 209, 387 (smaller - to eye-check; many may be crop slivers at page edges).

**Plan:** place every missing inset the same way as 233/234 (DNR mine table + BLM PLSS, rail lines, roads; distance-from-P.O. only as last resort), then eye-check the small-sliver pages and widen crops where real content was clipped (only where nothing else covers that ground).


## Left-off insets placed (Dec 13, night)

All additions only; nothing existing changed. Scale assumed 50 ft/in (W 331.3 m). Mine spots from Iowa DNR Tech Paper 8 legal descriptions, converted with BLM PLSS section bounds.

| Sheet/part | What | Anchor | Confidence |
|---|---|---|---|
| 232b | Proctor Coal & Mining | DNR #146 SW SE 16-78-24 | medium-low |
| 232c | Des Moines Co-operative Brick | 1¾ mi S of P.O., beside slough; no exact source | low |
| 232d | Merrill Brick Co | ~½ mi SW of Capitol City Brick, CGW line | low |
| 232e | Clifton Heights Coal | DNR #90 SW NW NW 16-78-24 | medium-low |
| 232f | Midway Coal Mining | DNR #150 NE NE 19-78-24 | medium-low |
| 232g | Park Ave public school | SW 9th St & Park Ave corner | medium-high |
| 236a | Saylor Coal Co + village of Saylorville (north arrow points left, deg -90) | DNR #10 NW SW 11-79-24 | low |
| 236b | Flint Brick Co / Flint Valley mine | DNR #25 SW NE SE SE 21-79-24; river on west edge lines up | medium-low |
| 236c | Oak Park Coal Mining Co | DNR #26 SE SE NE SE 21-79-24 (¼ mi N of Flint Brick per sheet) | medium-low |
| 236d | Miners' Co-operative / Lake Park mine | DNR #38 NW SW 27-79-24 | low |

Still to do: 235 left coal insets, 237 top-right, then 1920 pages 253, 386, 388, 389, 240, 254, 250 and the small slivers.


### More placed (235, 237)

| Sheet/part | What | Anchor | Confidence |
|---|---|---|---|
| 235b | Des Moines Coal Mining Co (Marquisville mine), along Poor Farm Rd | DNR #11 NW SE NW NW 13-79-24 | medium-low |
| 235c | O.K. Coal Mining Co | DNR #27 NE NE 21-79-24 (DNR years 1903-06) | low |
| 235d | Gee Whizz Washing Machine Co, 1415-1417 E 18th St | Address matched to today's 1410/1413/1419 E 18th numbering; street lines up | high |
| 235e | Gibson Coal Mine ("3 mi E of P.O.") | DNR #69 Gibson No. 2, SW NE NE 5-78-23; distance on sheet doesn't match well | low |
| 235f | Klondyke Coal Co (north arrow tilted ~35 deg) | DNR #17 Klondike / Norwood-White No. 1, NW NE SE 18-79-23 | low |
| 237c | Strip of map around the Valley Junction key map (the key map itself is an index, left off on purpose) | Continues part b's fit | high |

Left off on purpose: 235's small Des Moines Coal air-shaft triangle (no location source), 237's key map.


### Dec 14 early morning

- 234g Hyde Park Sanitarium MOVED about 2.6 km south to E 33rd St & Garfield. The 1920 sheet (240) shows the same building and names both streets. Old spot was a guess from "4 miles NE of P.O.".
- Rechecked other 234 pieces against DNR mine records: Maple Grove, Great Western/Union, Carbondale No. 3 all match. Carbondale No. 2 kept on the Rock Island tracks as drawn (DNR spot is ~700 m north, from a 1938 map).
- 195: two ice-house insets (Lake View Ice Houses / Wise Ice Co, and Diamond Ice Co) have no location on the sheet and nothing found online. Left off.
- 213: middle/lower section (Montgomery, Wilbur, Easton Blvd, a public school and M.E. church) is left off. It is east of the Searle section, likely today's E 23rd/E 24th area, but street spacing doesn't match cleanly yet.


## Dec 14 midday: East Village refit (user said the area was a mess - he was right)

New method: control points = street intersections, modern coords from Iowa DOT MyStreet urban centerlines (geo.dot.gov/server/rest/services/MyStreet/Iowa_Urban/MapServer/1, CORS ok from github.io). Pick each intersection on the sheet image, pick the matching DOT intersection nearest the current placement, least-squares affine. A good fit has errors under ~5 m and a page width near 331 m.

| Sheet | Points used | Fit error | Moved by |
|---|---|---|---|
| 151 | Des Moines/Grand/Locust x E1st/E2nd (+ lower section) | <1 m | already right after the 6 deg turn (within 3 m) |
| 179 | Des Moines x E1st, E2nd + roundhouse turntable shared with 180 | 2-6 m | ~26 m (whole sheet was shifted) |
| 180 | Lyon, Des Moines x E5th, E6th | <1 m | 11-20 m |
| 181 | Lyon, Des Moines x E6th, E7th, Pennsylvania | 1-4 m | 6-11 m |
| 152 | Des Moines/Grand/Locust x E2nd, E5th | <1 m | 2-8 m |
| 153 | Des Moines/Grand/Locust/Walnut x E6th (+E5th, E7th) | 1-6 m | up to 13 m |

Notes: E 2nd St north of Des Moines St jogs east today; 1901 E 2nd ran straight, so the west (south-side) E 2nd point is used for 179. Maple, Shepard, Center north of Des Moines are not in DOT data (vacated/changed).

Still to do with this method: every other East Village sheet (154-157, 161-166, 171-172, 182-185, 189-196). Library of Congress image server went down (503) midday, so it stopped here.
