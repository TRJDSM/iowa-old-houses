# Old Iowa Houses Map: handoff for a new chat (Nov 16, 2026)

Paste or attach this file in a new chat so Claude can pick up the overlay work.

## 1. The project

- **Live map:** https://trjdsm.github.io/iowa-old-houses/
  - GitHub repo: **TRJDSM/iowa-old-houses** (GitHub Pages, public).
- **What it is:** pins for every pre-1900 building in Polk County, showing the year built. Data comes from The Better Assessor (Tyler's workbook, which stays unchanged as raw data).
- **Most important feature:** accurately lined-up **1901 Des Moines Sanborn** overlays. The 1884 Sanborn and other historic layers are also there.
- **Tyler's standing rules:**
  - Accuracy is paramount. Keep replies short.
  - Publish map changes without asking. Ask only if a change could lose data.
  - Send a phone push notification when his action or approval is needed.
  - The public copy never contains owner names (`c[10]=""`). Owner search uses salted hashes only.
  - Never bypass logins or CAPTCHAs. Never create accounts or repos.
  - Flag uncertain spots. Never say something was "checked" unless it truly was.
  - He tests on his iPhone (Google app browser). Check every UI change at phone width (390 px).

## 2. Repo files

| File | What it is |
|---|---|
| `index.html` | The live map. Contains HOUSES data (owners blank), `const SHEETS=` (1901), `const SHEETS84=` (1884), UI add-ons as `<script id="addonui">` and `<script id="addonsearch">`, and `window.OWNH` (owner-name hashes). |
| `sanborn1901_positions.json` | SHEETS2 (sheet corners), ROUGH (notes per sheet), HOLD, DIMS (image sizes), OLD_A (every earlier position, key `id+part@timestamp`), CP01 (control points), AUD01 (street-check audit per sheet). |
| `sanborn1884_positions.json` | SHEETS84, ROUGH84, PTS84, AUD84, CP84, OLD84. |
| `work/alignkit.js` | The alignment toolkit (the same code as localStorage ALK). |
| `work/sanbkit.js` | Older fitting/preview toolkit (SANBKIT). |
| `work/addon_ui.js`, `work/addon_search.js` | Add-on source. The latest version is always the copy inside index.html. |
| `work/WORKBENCH.md` | Notes on the sheet format, URLs, status and street renames. |
| `work/lotline_scan.json` | Lot-line scan results. |

## 3. How the work was done (browser workbench)

All work ran in Tyler's Chrome through the Claude in Chrome extension.

### Workbench tabs and storage

- **Tabs:** https://trjdsm.github.io/iowa-old-houses/work/blank.html?x and ?y (a blank page in the repo). Moved here Nov 16 because the old Netlify workbench (iowa-old-houses.netlify.app) became login-protected; all localStorage was copied over. Don't use GitHub's 404 pages as a workbench: their security policy blocks scripts and fetch. If a tab freezes, close it and open a new tab to the same URL.
- **localStorage keys on that origin:**
  - MASTER5: the full app HTML, with owner names.
  - SHEETS2, ROUGH, DIMS, OLD_A, CP01, CP01R, AUD01, OFF01, LOTAPPLIED, LOTPENDING, ORDER01.
  - SHEETS84, ROUGH84, PTS84, AUD84, CP84, OLD84.
  - ALK and SANBKIT (the toolkits).
  - ADDON_UI and ADDON_SEARCH.
- **Storage limit:** localStorage is near its quota. Don't store extra full copies of MASTER5.
- **If localStorage is ever lost:** rebuild from the repo.
  - MASTER5 = index.html with the owner column re-filled from The Better Assessor.
  - The position JSONs refill SHEETS2 etc.
  - work/alignkit.js refills ALK.

### Loading the app and tools

- **Load the app in a workbench tab:** navigate to work/blank.html?y first (a fresh page is needed or const redeclare errors happen). Then `document.open();document.write(localStorage.MASTER5);document.close()` and wait about 5 s.
- **Load the tools on a blank page:** `try{eval(localStorage.SANBKIT)}catch(e){};eval(localStorage.ALK)`.

### Publishing

1. `PREP(title)`. It rebuilds MASTER5's sheet list (SK.build), strips owners, adds OWNH hashes, syntax-checks every script and checks for owner-text leaks. It puts index.html and sanborn1901_positions.json in window.name.
   - For 1884 changes, run `BUILD84()` first. Then add `sanborn1884_positions.json` to the window.name file list.
2. Navigate to github.com/TRJDSM/iowa-old-houses/upload/main. **Wait about 4 s** (GitHub soft-redirects; JS run too early fails with "page navigated").
3. Run JS that puts the files into `input[type=file]` with a DataTransfer and dispatches `change`. **Wait about 10 s.**
4. Set `#commit-summary-input` and click "Commit changes". Check that the file names appear first. **Wait about 7 s.**
5. Navigate back to work/blank.html, clear window.name, and verify with `api.github.com/repos/TRJDSM/iowa-old-houses/commits?per_page=1&t=<now>`.

Never navigate inside the same JS call.

## 4. How the 1901 sheets are lined up

### Sheet format

`{id, part?, r:'full'|'pct:x,y,w,h', a:[[latTL,lngTL],[latTR,lngTR],[latBL,lngBL]], b, k?}`.

- `a` = map corners of the crop.
- `k` = clip polygon in crop fractions.
- The scale is about **0.163 ft per scan pixel** on every sheet. A fit at a different scale means something is wrong.

### Street-check method (main tool, accurate to about 2-5 ft)

1. `RUN(n, part, ZF, points)` shows the sheet and runs GO.
   - Or `NEXT(n,part)`: shows the sheet full-height (about 531x627 display px) and lists the modern street names nearby.
2. Take a zoom screenshot of region [0,0,displayW,627]. It comes back about 1008 px wide.
3. **Set `ZF = zoomWidth/displayWidth` after NEXT.**
   - NEXT resets ZF. Forgetting this on Nov 16 made fits about 8% off; they were caught and redone.
   - RUN and RUN84 set it for you.
4. Read street centerline crossings in zoom pixels: centre of the street = midpoint between the two block edges.
5. Call `GO([[x,y,'Modern St A','Modern St B'],...], false)`. It returns three things:
   - the distance in ft for each point (current fit),
   - `EVAL`: `cur` residuals, `aff` residuals of a best-fit affine, and `ratio` (scale change),
   - `VEC`: per-point shift vectors.
6. Drop outliers with `CP.splice(i,1)` and check again with `EVAL()`.
7. Apply:
   - `DONE(true,note)` = affine refit. It backs up the old corners to OLD_A and logs to AUD01 and CP01.
   - `SHIFT(note)` = translation only, for 1-4 collinear points.
   - `DONE(false,note)` = just log the check.
8. `CROSS(street,u,v)` lists the modern streets crossing a street, with their sheet u/v position. Use it to identify renamed streets.

### Accept rules

- Apply only when the affine residuals are small (about 5 ft or less) and **ratio is 0.97-1.03**.
- Ratio far from 1, or a few points pulling opposite ways, means a street is misidentified, or the modern street was rebuilt (MLK Pkwy, I-235, rail corridors). Don't apply in that case.
- Modern pavement centerlines sit about 3 ft (up to 7 ft) off the old right-of-way centre. A ROW-center correction (CP01R) was applied to 33 sheets.

### Lot-line scan (fine tuning, within about ±10 ft)

- `BLOCKOFF` runs normalized cross-correlation of sheet ink against Iowa_Parcels_2017 polygons. Use it only after streets are within about 10 ft.
- **Apply only if all of these hold:**
  - 4 or more tiles have c ≥ 0.1, z ≥ 2.6, and are not on the sheet edge
  - the tiles agree within 2.5 ft
  - the shift is at least 1.5 ft
- **The coarse ±88 ft scan is useless.** Repeating lot patterns alias it. Don't use it.

### Old street names (1901 → today)

| 1901 | Today |
|---|---|
| Bluff | 2nd Ave |
| Main | Maine St |
| Clarkson | Clark |
| May / S Washington | Mondamin |
| Cleveland | Polk |
| Garfield | Hubbell |
| S Garfield | SE 3rd |
| Jackson | SE 4th |
| S Madison | SW 1st |
| Monroe | S Union |
| S 5th | Jackson |
| S 6th | Granger |
| S 7th | Dunham |
| S 8th | Edison |
| E North | University |
| 21st (at Grand) | MLK Pkwy |
| 20th (Forest/University area) | MLK Pkwy (rebuilt, so unreliable) |
| Atkins | Drake Park Ave |
| E 4th (sheets 179-181) | rail corridor |

### Data sources

- **Street centerlines:** City of Des Moines Street_Centerlines_view FeatureServer.
- **Parcels:** Iowa_Parcels_2017.
- **Sanborn images:** LOC IIIF at tile.loc.gov/image-services/iiif/service:gmd:gmd415m:g4154m:g4154dm:{id}/{crop}/{w},/0/default.jpg
  - 1901 vol 1: `g02629190101:02629_01_1901-00NN`
  - 1901 vol 2: `g02629190102:02629_02_1901-0NNN`
  - 1884: `g026291884:02629_1884-NNNN`, 6450x7650 px, about 0.175 ft/px

## 5. The 1884 sheets

- **Tools:** `NEXT84('0002')`, `RUN84(id4,part,ZF,points)`, `DONE84`, `SHIFT84`, `BUILD84()`. They write SHEETS84, AUD84, CP84 and OLD84.
- **Corners:** the 1884 layer always uses the full image, so `a` = full-image corners. Pieces use `part` + clip `k`.
- **Orientation:** many 1884 sheets are drawn rotated (north to the left). Numbered streets run across the page.
- **1884 names:**
  - Sycamore = Grand
  - E Sycamore = E Grand
  - 5th St / 6th St (downtown) = 5th Ave / 6th Ave
  - Front (east) is probably E 1st. Sheet 0010's fit was poor, so this is unconfirmed.

## 6. Done so far

### 1901 street refits

- **Earlier:** 44 (redone Nov 16), 43, 202, 20, 159, 226, 81, 21, 201, 45, 66, 209, 214, 191, 160a, 203, 34, 178, 69, 200, 215, 46, 70a, 74, 76, 240, 77, 22, 63, 82, 187, 75, 210, 212, 153, 175, 65a, 207, 71a, 9, 64, 186, 204, 19, 54a/b, 182, 216, 67, 158, 59a, 239, 90, 211, 208a, 78, 84a, 80, 83, 72, 73, 68.
- **Nov 16:**
  - 171, 172, 169: were 70-130 ft off.
  - 152, 173, 174, 183, 184: were 7-32 ft off.
  - 162, 163: small corrections.

### 1901 lot-line shifts and checks

- **Lot-line shifts (17 kept):** 54a, 61b, 59c, 57c, 43, 58a, 58c, 192, 81, 74, 75, 193, 175, 213a, 186, 205, 221a. 207 was reverted, then hand-nudged.
- **Tyler confirmed these look right:** 74, 61, 75, 192, 54, 207, 211, 237a, 185, 194, 239, and 78 after its fix.

### 1884 refits (Nov 16)

- **Street refits:** 0002, 0003, 0004, 0005, 0007, 0013, 0015. They were 10-35 ft off and are now about 2-7 ft.
- **0016/0017:** shifted about 145 ft from one shared corner (SE 22nd & Maury). Low confidence.

## 7. Still to review

### 1901

- **63/64 (14th-15th St south of Forest):** Tyler sees houses cut off and 64 off in places. Waiting on his screenshot.
- **58b, 59b, 60e:** MLK Pkwy rebuilt old 20th St, so street checks are unreliable. Use lot lines or a visual check.
- **161:** inconsistent fit.
- **164:** one usable corner, about 47 ft off.
- **224:** 20-60 ft disagreement.
- **223/224 seam:** about 75 ft off (the river mouth moved).
- **219/220:** the two sheets disagree. Try the 1920 sheets.
- **225/228/230a:** South DM renames are irregular. 228's best guess is 22-112 ft off. Not applied.
- **Never street-checked, vol 1:** about 50 sheets, including 5-42, 49-53, 55, 56, 57a/b, 60w, 61a, 62n/o, 65b/c, 84b, 87-94.
- **Never street-checked, vol 2:** 154-157, 170b, 176, 177, 179-181, 190, 194, 205, 221b/c, 229 pieces.
- **Not placed:** 95, 96, 231-235 (outlying), 218 (fairgrounds, different scale), 222 (starch works), 230 (Sevastopol, Moriah Church).
- **Hidden insets:** 26, 84, 94, 189, 195, 198, 219.
- **Eyeball after the Nov 16 refits:** 169/171/172 around SE 5th & Elm, and the East Village.

### 1884

- **Not refit:** 0006, 0008a/b, 0009, 0010, 0011, 0012, 0014 (river and rail areas, or street identity unclear).
- **0016/0017:** need a second control point.
- **Not checked:** parts of 18, 19, 21, 23.
- **Not placed:** 18 D/E, 20, 22, and parts of 16, 19, 21, 23.

## 8. Map features built Nov 16

- **Overlay bar:** picking an overlay closes the menu. A bottom bar has the name, opacity slider and ×.
  - "+ Add another layer" stacks a 2nd layer (pane old2). Line drawings (railroads, GLO, roads, Sanborns, Andreas) are drawn on top.
  - The overlay menu says "Off" (not "Off (today only)").
- **Toolbox (right side):** background maps.
  - Summer photo is the **default** (Esri "clarity" imagery, sharpest, about 2017).
  - Other choices: leaf-off (Iowa State 2023-25), newest (Esri April 2026, blurrier and leaning), street, topo, none. The light gray option was removed. The choice is saved in localStorage OIH_base2.
- **Picture tool:** camera → small bottom bar (Select area / Whole screen / ×).
  - Drag a box, then a preview opens with a title, scale bar and north arrow.
  - Share, Save picture, Save PDF (letter) and Retake. On iPhone the save buttons open the share sheet, and Tyler confirmed they work.
  - Uses html2canvas 1.4.1 and jsPDF 2.5.1.
- **Search:**
  - Street or address searches keep all pins, highlight the matches in red and zoom to them.
  - Owner-name and year searches filter the pins. Owner search uses salted FNV hashes (`fh`, prefix 'oih1|'); no plain names are in the file.
  - Year ranges ("1880s", "before 1860", "1870-1890"), "-word" to exclude, and typo fixing.
  - Street suggestions, and "Places today" landmarks from the Esri World Geocoder (Polk extent).
- **Other UI:**
  - Credits collapse to a small © button. Tapping it opens the full credits and moves the Overlays button up.
  - Bigger pin tap areas. Clustering stops at zoom 17.
  - The ☰ menu: "Download data" (was "Download backup"). The layer and camera buttons hide while the menu is open.

## 9. Open items right now

- Done 1:45am: the double dropdown arrow was fixed (the extra ▾ close button is hidden; the Overlays button closes the menu), and a fresh backup was pushed to work/.
- **Possible future features Tyler mentioned:**
  - a 3rd stacked layer (line drawings only)
  - Street View link per house
  - 1920s Sanborn
  - Andreas 1875 atlas pins
- **Search ideas:** search by business/block names on the 1901 sheets (there is a machine-read 1901 text index, sanborn1901_text.json), and by old (1901) addresses.

## 10. Tool problem on Nov 16, about 1:35am

Claude's tool for running code in Chrome was intermittently blocked by Claude Code's automatic safety check. The check gave no verdict, which is not a judgment that anything was unsafe. Other browser actions still worked. Starting a new chat should clear it.

Everything was already published to GitHub except a separate copy of the last few add-on tweaks, and those tweaks are inside the live index.html.


## Session of Dec 10, 2026 (late): menus, links, 1901 refit started

### Done and live
- Old map menu: 1901 Sanborn, 1884 Sanborn, 1875 Atlas first; every name is two words (e.g. "1930s Aerial", "LiDAR Color", "DOT Maps"). Button grid is now 3 columns, panel 270px.
- Background menu: renamed (Winter Photo = default, Summer Photo, Summer 2025, Spring 2026, Street Map, Topo Map, No Background), no dashes, plus a "Background Map" heading.
- Outside links: script id="newtab" at the end of index.html. Capture-phase click handler opens any off-site link with window.open; old assess.co.polk.ia.us dp= links are rewritten to polk.iowaassessors.com/parcel/gid/<id> (or /parcel/<pin>) using window.OIHM from gidmap.json (all 4,462 houses map). If a browser still opens in the same tab, sessionStorage OIH_back reopens the last house popup on Back.
  - Tyler opens the map in the Google app's in-app browser, which ignores new tabs. Nothing in the page can fix that; advised Safari/Chrome or Add to Home Screen.
- New Assessor site: owner shows as Deed Holder / Mailing Address under Computer ID. Some parcels omit it entirely (e.g. 818 and 820 15th St, Sherman Hill). Treasurer tax link returned Access Denied.
- 1901 sheet 170 part a (SE 2nd & Allen) refit to lot lines and live, Tyler approved it:
  a = [[41.5822752,-93.6141738],[41.5830846,-93.6102676],[41.5803072,-93.6134262]] (old: [[41.5823307,-93.6141059],[41.5830558,-93.6102121],[41.5803685,-93.6134339]])

### 1901 refit: method and lessons (NOT finished, 224 sheets left)
- rowkit's ink test (lum<165) fails on 1901 scans: paper there is ~150-170 lum, so ~90% of pixels counted as ink and every fit failed or was ambiguous. Fix used: local background = 85th-percentile lum in 24px cells; ink = lum < bg-30 and not yellow (r-b>55 && g-b>40). Gives ~5-7% ink, clean lines.
- Fit used: correlation of ALL modern parcel edges (2017 parcels, sampled every 0.6 m) against dilated ink, searching shift, then rotation +-2 deg and scale +-3%, maximizing hit fraction. Sheet 170a: score 0.226 -> 0.307, visually verified.
- Lesson: a +-24 m shift search ALIASES on the lot grid (lots ~15 m wide). The batch of 14 sheets gave 15-33 m moves with near-equal second peaks; all rejected, none published. Next time: limit shift to about +-8 m, require the peak to be inside the search box, and check every sheet by eye (parcels over the sheet) before publishing.
- Running a long loop in the page freezes the tab; yield between sheets and save results to localStorage (key FIT1901 on trjdsm.github.io holds the rejected 14).
- Tyler wants: accuracy, double checking, publish in small verified batches so he can check before the rest.

### Next
1. Refit the remaining 1901 sheets with the method above (+-8 m), eye-check each, publish in batches.
2. Still open from before: Valley Junction plat atlas (1902 Hovey vs 1914 Kenyon), stereo photo (waiting on card back), commercial Assessor data (waiting on Tyler's records request), final missed-address list, links on the pre-1900 raw list.


## Dec 11, 2026 (after midnight): 1901 refit DONE (two batches live)
- Tool: work/fit1901.js (load after rowkit.js on work/blank.html; F.init(), await F.fit(i), F.show([...])). Results cache: localStorage FIT1901b, decisions FIT1901acc on trjdsm.github.io.
- 137 of 225 sheets refit and live (batch 1: 69 sheets, batch 2: 68), plus 0170a from earlier. Every one eye-checked with modern lot lines drawn over it.
- Rejected after eye check (left at old position; area redeveloped, too few lot lines, or fit unclear): 0036,0071b,0064n,0090,0177b,0177c,0190,0221c,0222a,0176,0224,0223,0238a,0238b,0236w,0088,0231a,0232a,0013,0170b,0217,0025,0030,0032,0001,0002,0003,0004,0005,0011,0012,0010a,0010b,0014,0026a,0026b,0038,0049,0050,0051,0052,0084b,0087,0092,0094a,0094b,0151,0180,0181,0189a,0195a,0195b,0198b,0219a,0219b,0165
- Not changed (already within about a foot, no ink found, or too few parcels): 0061a,0061b,0059b,0059c,0057a,0058a,0058b,0192,0070a,0065b,0065c,0167,0208b,0213b,0213c,0213d,0221b,0225,0228,0206,0238b2,0238d,0157,0227,0031,0094c,0179,0189b,0198a,0219c,0166
- Some part sheets (0061b, 0059b, 0059c, 0057a, 0058a, 0070a, 0208b, 0213d) gave zero ink: their crops may be blank or the region string is off. Worth a look.
- Downtown west / rail yard sheets (0001-0014) mostly rejected: modern parcels there don't follow the 1901 blocks. These need hand anchors (street corners) like the 1884 downtown work.
- Moving corners from the work page to GitHub: put JSON in window.name, add a button that copies it (navigator.clipboard needs a real click, use the computer click), then in the GitHub editor tab add a textarea, focus it and press cmd+v (Mac). Then JSON.parse the SHEETS array in the editor, set a and b, JSON.stringify and replace (round-trips exactly).

### Next: 1920s Sanborn overlay (Tyler asked for it as the overnight project)
- LOC items: 1920 Vol 1 = sanborn02629_006 (101 files: titl, ind1, ind2, cbd, sheets 0001-0096), Vol 2 = sanborn02629_007 (107: titl, ind, 0000 key map, 0151-0254), Vol 3 = sanborn02629_008 (94: titl, ind, 0000 key map, 0301-0391). IIIF ids g02629192001:02629_01_1920-NNNN, g02629192002:02629_02_1920-NNNN, g02629192003:02629_03_1920-NNNN. Full scans ~6450x7650 (same ~0.17 ft/px as 1884/1901). File list cached in localStorage IDS1920 on trjdsm.github.io.
- Key maps color each sheet's area with its number in the middle. Vol 2 key at 4000 px wide: E Court & E 5th is near (1080,2432), ~1.97 m per key px, north up.
- Tried: auto-georeferencing the key map by correlating it with parcel edges. Failed (no clear peak; key map is too busy). Don't retry.
- Tried: big loops inside the page. Chrome kills the tab after ~45-60 s of blocking. Keep every call under ~20 s.
- PLAN for placing 1920 sheets: (1) a few manual control points per key map -> key georef; (2) read each sheet number's label position off the key map -> rough center; (3) north-up, fixed scale -> first guess; (4) refine by correlating the 1920 sheet's ink against the already-placed 1901 sheets' ink (buildings make it unique, unlike lot lines alone) plus parcels; (5) eye-check thumbnails with street names; (6) add a "1920s Sanborn" layer to index.html (SHEETS20, same entry format) and publish in batches.

### 1920 progress (Dec 11, ~3 AM)
- WORKS: work/fit1920.js. Load rowkit.js, fit1901.js, fit1920.js on work/blank.html, then await G.init(). Loop: await G.batch(list, 9000, {r:50}) (about 1 sheet per call; keep lim ~9000 so one call stays under 45 s), then await G.show([4 sheet numbers]) + screenshot, then G.ok([...]) / G.bad([...]). G.ok refits the key-map georef (G.kfit).
- Rotation: east side and downtown-east sheets are about -15 deg (default search th0 -8, th 17 covers it). North side / E Grand east of 14th are about 0 deg: use {r:50, th0:0, th:8}.
- LIVE: new "1920 Sanborn" layer (top of old map menu). index.html has const SHEETS20 (31 sheets of Vol 2: 151-157, 159-173, 187-190, 209-212, 220), san20, LY.s1920, NOTE.s1920, PRI/GOOD include s1920. To add sheets: JSON.parse the SHEETS20 array in the editor, push {id,a}, stringify back.
- Results cache: localStorage FIT1920 (key '02629_02_1920-NNNN', ok:'eye' accepted / 'bad'). Vol 2 key labels are in fit1920.js (G.LBL['007']).
- Rejected so far (parcels changed too much; need anchors from the placed 1901 sheets or hand control points): 158, 174, 175, 205, 206, 207, 208, 219. 176 placed but not yet eye-checked.
- Vol 2 still to do: 177-186, 191-204, 213-218, 221-236, 239-254. Then Vol 1 (sanborn02629_006, key maps are files 'ind1','ind2','cbd') and Vol 3 (sanborn02629_008, key 'file 0000'): read label positions off each key map the same way (G.LBL[vol]) and set G.vol.

### 1920 progress (Dec 11, ~10:30 AM)
- LIVE: SHEETS20 has 58 Vol 2 sheets (added 177, 178, 181-186, 191-200, 204, 213, 221, 228, 231-234, 236).
- The overnight stall was self-inflicted: long in-page loops froze the tab, so screenshots timed out. The Mac was awake. Run ONE sheet per tool call and it stays responsive.
- Sheets 229-236 and 239 are drawn at 100 ft/in (half scale): place them with {k:2} (patch G.place so W=334*(o.k||1), H=396*(o.k||1); not yet in the committed fit1920.js). 231-234 and 236 accepted that way.
- Rejected (skip) so far in Vol 2: 158, 174-176, 179, 180, 201-203, 205-208, 214-219, 222-227, 235, 239.
- Vol 2 left to try: 229, 230 (k:2), 240-254 (south side, rotation about -15: th0 -8 th 17). Then Vol 1 and Vol 3.

## 1920 - Dec 11 afternoon: what went wrong and the new method

What went wrong: sheets were first placed by matching modern parcel lines and checked with small thumbnails. Where blocks repeat, a sheet one block off still looks right, so several were 30-230 m off (159-161, 164, 168, 170, 184-186, 209, 213). Also whole page images (titles, margins) were drawn, so a sheet border printed over its neighbor.

New method (required for every sheet):
1. Named street intersections from OpenStreetMap (Overpass), saved in localStorage XI.
2. On the raw 1920 scan, click 3-6 named intersections spread across the sheet.
3. Rigid fit (shift + rotate, fixed Sanborn scale). Corners off more than 6 m are dropped; pass only with 3+ corners all within 6 m (2 only when both agree and the other streets are gone).
4. Trim each sheet to its own area: midline toward each neighbor sheet plus 1.2% page-edge inset (voro()).
5. Look at seams on a modern street map before publishing.

Data in localStorage on trjdsm.github.io: CPV1920 (clicks, names, fits), STAT1920 (status per sheet), XI (OSM intersections), AUDCODE / BOOT20 (tools).

Hidden / to do later: 152 (E 2nd-E 4th spacing on 1920 sheet ~30 m different from today), 165, 167, 169 (two strips each), 177 (Redhead Park area), 181-183, 190 (rail yards, no streets left), 191 (streets rebuilt), 200, 231 (Garfield corner conflicts), 232, 233, 234, 236 (half-scale, 236 printed sideways), plus never-placed 229, 230, 240-254 and the held-back list. 204 and 211 used only 2 surviving corners.

## 1920 - Dec 11 ~2:30 PM

Added back with corner fits (all within 4 m): 165, 167, 169, 177 (Redhead Park lines up), 181, 182, 183, 231, 232, 233 (half-scale, fixed width 658 m works).
Sheet search now uses the 1920 sheets when the 1920 layer is on.
OSM intersections (XI) now cover 41.54-41.68 N, 93.52-93.70 W.
Still hidden: 152, 190, 191, 200 (SE 16th-18th spacing does not match today), 229 (Arthur-Milton spacing off), 234 (west half names conflict), 236 (sideways), 241 (Clay / Monroe gone). Not yet tried: 230, 240, 242-254, Vol 1, Vol 3.

## 1920 - Dec 11 ~4 PM (64 sheets live)

Added, all by named-corner fit: 158, 176, 179, 207, 214, 217, 218, 223 (corners within 4 m).
Added with 2 crisp corners + rotation check: 216 (Hubbell/Lyon corner 6.6 m), 224 (E 15th gone from OSM; rotation matches 223), 226 (rotation matches 225).
KEY FINDING: 1920 street numbers in the NE (around Ankeny/Maple/Lyon) are shifted. 1920 "E 21st St" = today E 21st Ct, 1920 "E 20th St Ct" = today E 21st. Try this on other hidden NE sheets.
1920 McKinley (sheet 225) = today E 17th Ct.
Still hidden (reasons in STAT1920): 174, 175 (skewed Walnut/Dean/Court), 180 (blank), 201, 202 (stock yards), 205 and 152 (E 2nd moved), 215, 219, 222, 225 and 235 (near-misses), 227, 229, 230, 240, 241. 206 and 208 images missing.
Next: 203, 236, 239, 242-254 (south side, need landmarks), then Vol 1 / Vol 3.


## Plan after 1920 is finished (Tyler, Dec 11 6:15 PM)

- Go back through every 1884 and 1901 sheet, page by page.
- Some questionable 1884/1901 sheets were left off and never made it onto any list, so we do not know exactly what is missing.
- For each year, flag sheets that are missing, questionable or look off, and build a tracker like work/SHEETS-1920.md (done / questionable / hidden, split by volume).
- Do this only after 1920 is done, including the backtrack of 1920 questionable and hidden sheets.


## 1920 placement methods (written Dec 12, after the accuracy pass)

Tyler asked that these be remembered. Read this before touching the 1920 sheets again.

### Running the work page
- The work tab gets thrown away by Chrome within a minute when it is in the background. Do every step as ONE batch: navigate to work/blank.html, run the boot line, wait 10 s, then the work. Everything that matters is saved in localStorage (STAT1920, POST20, SP370 etc.), so nothing is lost.
- Publish: saveAll(), put CPTXT in textarea #cpta, select, cmd+c; in the GitHub editor paste into a scratch textarea, check prefix and length, then replace through document.querySelector('.cm-content').cmTile.view. Wait until .cm-content exists (can take 10 s).
- GitHub Pages takes 1 to 2 minutes to show a commit. Check SHEETS20_.length on the live page before judging a change.

### Checks that found real errors
1. Leave-one-out re-test of every placed sheet from its saved corner points (FT, pts4, applyFit in POST20). Found 17 sheets that needed a stretch fit and 2 plain refits.
2. Eye check on the live map at zoom 18 with markers hidden (helpers saved in localStorage LMH: go, g2, pv, mark). Compare the printed 1920 street name with today's label. Catches about 4 m and up. Found 216 (rotated), 335 (9 m south), 342 (inset).
3. Seam check: streets and alleys must run straight into the next sheet. This is how 335 was proven wrong.

### Lessons
- Never pin a sheet on a junction with a rebuilt road (MLK, I-235, widened University Ave). The junction node sits 6 to 24 m off the old street line. Use the street's line a block away, or the seam with the next sheet.
- A street at the page edge is cut by the border; its centerline is at or off the edge, not in the middle of the visible strip.
- A stretch in one direction is not always real. On 320 it came from clicking University Ave in the wrong place. Measure the street's two lines first.
- Streets can jog between sheets for real (Francis, Lincoln, Allison at 333/334). Check today's map before calling it an error.
- Insets: cut the inset out as its own piece and move it (342). STAT[n].pieces = [{a, k, cs}] where k is the clip polygon in page fractions.

### Half-width streets (the big find)
On many pages the streets running one direction are drawn at about half their real width, while blocks are true scale. One image cannot fit; buildings near the street end up 3 to 5 m off.
- How to see it: getPix(n), then vlines(P,0,1,v0,v1,0.4) and hlines(P,0,1,u0,u1,0.4) list the strong straight lines in the scan. A street shows as two lines. Width in metres = gap x 331.5 (across) or x 393 (down). If a street labeled 60 ft is 9 m wide, it is half-width.
- Proof on 370: E 13th labeled 60 ft, drawn 8.8 m. Block widths times 331.5 m match today's street spacing minus the real street widths within 0.5 m.
- Fix when north-south streets are narrow: colPieces(n, spec). Cut down the middle of each street, place each block column at true scale so its block edges land on (street centerline plus or minus half the labeled width). Specs saved as SP370, SP372, SP374, SP376.
- Fix when east-west streets are narrow: rowPieces(n, H0, rows). Same idea in rows; east-west position stays from the sheet's fit. Used on 359, 360, 329, 330.
- Scale: about 331.5 m per page width for the 50-ft sheets; page height 389 to 394 m. Street widths seen: E 12th 50 ft north of Washington and 80 ft south, E 13th 60, York 50 north of Washington and 60 south, E 14th 70 to 80.
- voro() was patched so pieces of one sheet do not trim each other and neighbours are trimmed from the whole sheet's centre (flag cs:1). Without that, splitting a sheet cut 25 m off its neighbour.
- After publishing, look at the live map: lot lines on both sides of the street should be the labeled width apart with today's street centered in the blank strip.

### Still to do with this method
Pages that fitted 3 to 8 percent large or stretched: 354, 361, 34, 61, 39, 58, 59, 62, 35, 57, 73, 40, 208, 353, 362. Check each with vlines/hlines first; some may just be click errors like 320.

### Street centers measured by computer (added later on Dec 12)
Hand clicks on street centers were the main error source, worst at streets cut by the page edge. Several apparent stretches (320, 353, 354, 361) were only click error.
- refineFit(n): for every saved corner it finds the street's two lines in the scan (pairs 6 to 28 m apart that contain the click) and moves the corner to the exact middle; edge corners with only one line are dropped; then it fits again. Result in RF[n].
- runAud(): runs refineFit on every placed sheet in the background and saves to localStorage AUDR (shift in metres, scale, corners used, worst miss, new corners). Takes about 2 minutes; poll AUDR, do not wait in one long batch (the tool times out near 60 s).
- Rule used to apply without looking: all corners kept, 5 or more corners, worst miss 2.5 m or less, scale within 2 percent of normal, shift 3 to 10 m. 13 sheets passed and were applied; old placement kept in STAT[n].aPrevR. Refined corners are saved in localStorage CPVR.
- The rest of the differing sheets are listed in SHEETS-1920.md under 'to review'. Look at each on the live map (pv preview) before applying.
- It does not work when the page image itself is tilted a lot or the streets are diagonal (208, 61 gave nonsense). Check the scale it reports; if it is far from 331 (or 662 for 100-ft sheets), do not trust it.
- Row pieces: use the street widths printed on the page (for example Euclid 80 ft, Tiffin 50 ft) to set how far each block edge sits from today's centerline, and take the page scale from the block itself.
- Screenshots only work on a tab made with tabs_create in the same step sequence; tabs that Chrome has thrown away and reloaded often cannot be captured.

### Auto grid of blocks (added Dec 12, 1 AM)
gridPieces(n, 331.5) does the block splitting by itself: it refines the saved corners (refineFit), groups them into north-south and east-west streets, measures how much each gap between streets falls short of today's spacing at true scale (the deficit, printed as defU and defV), and cuts the page into one piece per block wherever a deficit is 2.5 m or more. Each block is centred between today's street lines; edge blocks borrow the deficit of the block next to them. Axes come from the stretch fit, so a small skew is allowed.
- Used on 362 (12 blocks) and 35 (6 blocks); both looked right on the live map.
- Tested against the hand-made columns on 370: full-page corners differ 3 to 4 m, inside the blocks about 1 to 2 m. The difference is the rotation, which the auto version takes from only a few street corners. Hand columns with a long-baseline rotation are better when there is time.
- It needs every street between the saved corners to have a corner. If a deficit comes out huge (17 to 27 m on 57, 58, 62) there are streets in between that were never clicked. Add those corners first (find them with hlines/vlines and the OSM intersection list xq), then run it.
- Do not use it on 100-ft sheets without changing the scale to about 663.

### Blank part of a page hiding the next page's houses (Tyler found this on 376, Dec 12)
The automatic trimming splits two overlapping pages halfway between their centres. If one page is blank where the other has houses (376 is blank south of Fillmore), the blank paper wins and hides them.
- Fix: give that page's pieces their own cut-out shape k that stops at the real edge of its content (for 376, a slanted line down the middle of Fillmore) and set nb:1 on each piece. nb means: do not trim this piece against neighbours and do not trim neighbours against it. Pieces are drawn after whole sheets, so the piece sits on top where it has content and the neighbour shows everywhere else.
- voro() and buildPub() were patched for nb. After the change 223 and 224 show their houses up to Fillmore.
- Worth looking for the same thing wherever a page has a large blank area next to a page edge (river flats, rail yards, page corners).

### What Tyler's spot checks taught (Dec 12, about 1:45 AM)
- 365 was turned 2 degrees wrong because its corners sat on a modern road that now curves (New York Ave west of 5th). Before trusting a row of corners, check that today's street is straight there (compare latitudes along the row). The page's own tilt can be read from its street lines (hlines/vlines in two places) and should agree with the fit's rotation.
- 385 had a corner (28th and Clark) 14 m off that the first fit had dropped as an outlier. A dropped corner at the page edge can mean the fit is wrong there, not the corner.
- Corner flag list: every saved corner that sits 6 to 22 m from where the published placement puts it is saved in localStorage OUTL (70 corners on about 50 sheets). I tested whether the computer-measured refit fixes each one; none passed cleanly, so most are probably bad corners (wrong intersection, rebuilt junction), but they have not been looked at one by one. Worth eyeballing: 24, 34, 47, 50, 56, 67, 87, 88, 153, 208, 216, 233, 244, 316, 356.
- The seven stretched pages 39, 58, 59, 62, 57, 73, 40: several sit in the I-235 strip where the cross streets no longer exist, so there is nothing today to pin the middle blocks to. Idea not yet built: find every street in the scan, assume each is drawn half width, and spread the measured shortfall between the two known streets in proportion (dead reckoning with a closing check).
- autoPts/autoGrid (in POST20) try to build corners from the OSM intersection list automatically; the list (localStorage XI) is too thin in these areas to help yet.


## Lot-line check (Dec 12)

Best test of a 1920 placement: today's county parcels (the map's Lot lines layer, Iowa_Parcels_2017 FeatureServer). Work-page code in POST20: parcelsFor(n), getMask2(n) (thin dark lines, page-edge borders erased), pfield (per-block profile of drawn lines across each parcel edge), pfCons/pfSolveT (consensus shift), getB + rowTest (drawn lines and coloured houses landing in today's streets), runPT (all pages, results in localStorage PT1, decisions DEC1).

Rules learned: only slide the page (no turn/stretch, those fit to noise). Reject any move of 6 m or more: today's lots are 50 ft wide, so the fit can lock onto the next lot (13-16 m jumps). Accept a 1-6 m move only if fewer drawn lines and fewer houses fall in today's streets; on tinted (brownish) scans the house test is blind, so only small moves there. Old placement kept in STAT[n].aPrevPL. The neighbour-edge check (LMAP2/seam2/seamAll) gave mostly false alarms; do not act on it without looking.

## Map controls cleanup · January 1, 2027

Tyler asked for a simpler map. Keep these when editing `index.html`:

- House pins, house numbers and My pins always start off on load. From scripts: `HOUSES_UI.set(true)`, `HNUM.set(true)`, `MYPINS.open()`. The `HOUSES` data is unchanged. The decade buttons show only while house pins show.
- A search that finds houses shows just its matches until the search is cleared.
- The old menu, Download data and zoom buttons are gone on purpose. Everything is in the bottom panel (`.obar`) and its list (`.olist`, `GROUPS`).
- `NOTE` text is still updated by the sheet work but is no longer shown to visitors. Plain descriptions live in `GROUPS`.
- 1930s, 1950s, 1960s and 1970s aerials load from the Iowa DNR (`programs.iowadnr.gov/geospatial/rest/services/reference/imagery1930x` and so on), and each tile falls back to Iowa State. Iowa State image services returned error 500 on January 1, 2027. The 1980s, 1990s, LiDAR, survey, atlas and topo layers still have only Iowa State.
- If the Winter Photo, Summer 2025 or other Iowa State background fails, the map shows Summer Photo for that visit without changing the saved choice.
- Lot lookup uses a statewide 2017 copy of parcels. `PARCEL()` retries, prefers a usable Polk number and falls back to the closest lot, and the popup offers an address search because lots may have changed.

### Controls rework · January 1, 2027 (evening)

- One tools button (`#tools`) beside the search opens `.tbx` with Map type, Screenshot and Lot record. It turns blue while lot lookup is on.
- `#loc` and the collapsed copyright button are both 48 px circles, stacked bottom right. `--ah` holds the copyright box height so the pin stays above it.
- The bottom box stays small: map name, Options drop-down, shrink arrow, slider. Street names, lot lines, houses, numbers, pins and second map are in Options. It opens by itself when a map is picked and shrinks to one button (`size()`, saved in `OIH_panel`). Tyler did not want Revised/Original buttons; both 1901 maps are in the map list.
- Slider ends read Today and the map's year. Do not bring back Faint/Solid.
- Map type names are short: season and year plus a few words. Spring 2026 first, Summer 2017 second.
- Locate asks the browser the way the original button did, then tries precise GPS, and always says what happened.

### Credits page · January 1, 2027

- The © button opens a credits page (`#credp`). The Leaflet strip is hidden, but every layer must still set `attribution`: the page lists what is showing now, and saved pictures print it.
- When a source is added, add it to `BODY` in the credits code too. The year updates itself.
- Library of Congress Sanborn scans are public domain: credit them, no ©. OldInsuranceMaps.net layers are CC0; they ask for the Library of Congress credit line and volunteer names.
- City of Des Moines street centerlines are marked all rights reserved.
