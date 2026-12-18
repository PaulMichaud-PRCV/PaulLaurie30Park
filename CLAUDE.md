# 30 Park — Project Instructions

## Project Overview

Floor plans for the remodel of the house at 30 Park. Phase 1 (as-built ground-floor plan, reconstructed from hand-drawn measurements and room photos) is done. Current work: **renovation options**, then 3D renderings.

## Current State

**The latest, authoritative drawing is the Sweet Home 3D file `docs/current/30park-ground-floor-plan_v1.5.sh3d`** (saved 2026-12-15). This is the as-built reference; remodel changes are made in `docs/planned/` instead (see below).

It contains 32 walls, 15 named rooms and 30 dimension lines, on a single level. No doors, windows or furniture yet. `30park-ground-floor-plan.sh3d` (unversioned, 2026-07-07) is the original v1.1-era file and `_v1.2.sh3d` the previous version, both kept for reference.

Version history:
- v1.2: fixed "doubled lines" — removed 5 thin stair-outline walls stacked on top of thick walls, and 26 wall-centerline dimension lines that duplicated the room-edge dimensions.
- v1.3: Eating Area extended east to the kitchen's west edge and south to the powder room's front (now an L-shape); Closet rebuilt to outer 74" × 29" with the south-wall overhang removed.
- v1.4 (SUPERSEDED by v1.5 — it wrongly had a French door/sliding patio door on the north wall and a sliding door on the sitting-area wall) (as-built, from `docs/current/room-photos/` — see `PHOTO-INDEX.md`; positions are APPROXIMATE, verify/adjust in Sweet Home 3D): **exterior windows/doors added** — Dining Room: picture window on the north wall (150 cm wide, y≈300) and a 36" window in the west end wall; Sunroom: two arched-top windows on the west wall (x≈1340, 1505) and two on the south wall (y≈140, 330) (arched transoms = catalog "Half round window" above each); **French door** (5') and **large sliding patio door** (8') on the north wall at the Piano Room/Living Room (y≈770 and y≈1090); Sitting/Eating Area west wall: **sliding patio door** (x≈760) and a window group at the kitchen end (x≈1165) with arched transom. Window sashes swing inward. **Interior (existing) items from photos:** double French door (60") dining↔sunroom swinging into the dining room, **2 steps down into the sunroom** (cyan outlines), **open doorway** in the piano-room/dining-room wall (45.5" from the old kitchen wall face to 44.25" from the north wall inner face), den door in the NW corner (hinged at the corner side, opens in), existing powder-room door in its east wall (swings in, hinged north), existing closet with **bifold doors (2 pairs, 60" opening)**. **Hallway:** removed the part of the x=1074.4 cm wall that spanned the gap between the powder room and the den (y 961.4–1065.5) — that gap is the hallway (photo 15). Piano Room polygon extended to y=579.1 to close the doorway gap. Not placed (need the missing east/front wall or more info): living-room east-wall windows beside the fireplace, garage doors, exterior door at the corridor end, basement stairs.
- v1.5 (as-built, corrected from the photos; all window/door/fireplace positions APPROXIMATE, placed by eye): **There are NO doors in the dining room or living room outside walls — they are all windows** (modeled as catalog "Fixed window", no swing arcs; which ones open is unknown). **Added the missing living-room east (front) wall** (x 1455.4–1956.4 at y=1553.2 cm, 18.4 cm, joined to the north wall) so the fireplace and its windows have a wall. **Dining room:** a **canted bay window projecting OUT past the north wall** (opening 183 cm wide centered y=330; bay walls 10 cm thick projecting 50 cm with 3 windows: two 58 cm angled sides + 80 cm front), plus a 135 cm window (sill 53, height 156) in the west end wall at x=1778.6. **Sunroom (arched transoms = catalog "Half round window" above):** one large window on the west wall (x=1387, 215 cm), one large (y=238, 180 cm) and one small (y=70, 90 cm) on the south wall. **Living/piano room north wall:** three tall floor-length windows: A y=850 (150 cm), B y=1110 (244 cm, large 3-pane), C y=1420 (75 cm, near the NE corner). **Living-room east wall:** two narrow windows flanking the fireplace (x=1904 and x=1505, 50 cm). **Fireplace (brick, gas)** marked with brick-colored outlines: chimney breast 250 cm wide centered x=1704 on the east wall (+ hearth 294 cm wide, firebox ~96 cm). **Sitting/Eating Area:** the **entire outer (west) wall is windows** — six 97 cm windows from x≈630 to 1232 cm (continuous band); the **brick herringbone fireplace with gas insert is on its SOUTH wall** (x=609.6, brick facing y 585–806 cm, firebox centered y≈692) with an **arched window at its west end** (y≈536, 98 cm). Interior items carried from v1.4 (double door, 2 steps, piano/dining doorway, den door, existing powder-room door, old closet bifolds) and the hallway wall removal remain.

The DXF / FreeCAD files (`*.dxf`, `*.FCStd`) are **superseded** — June 2026 history from the as-built phase. Do not edit them or treat them as current.

## As-Built vs Planned

- `docs/current/` = the **as-built** house (finished; v1.3 is the final as-built plan — don't change it for remodel work).
- `docs/planned/` = the **remodel**. Modifications happen here, starting from `docs/planned/30park-ground-floor-plan_planned_v1.0.sh3d` (an exact copy of as-built v1.3). Save each change as a new version (`_planned_v1.1`, `_planned_v1.2`, …).

### Planned (remodel) change log — `docs/planned/`

- `planned_v1.0` = copy of as-built v1.3.
- `planned_v1.1`:
  - **Pantry removed.** Replaced by a **Hall** with 36" interior width (x 715.35–806.79 cm, y 998.55–1422.10 cm) running along the den's south wall from the old pantry's back wall to the front (east) exterior wall. Closed corridor — no doors/openings modeled yet.
  - **Den narrowed** from 144" to 102.7" (new wall at x=813.44 cm separates it from the hall; den's old south wall segment between hall and den removed).
  - **Back Closet added**: runs from the existing Closet's west wall to the garage wall, same 29" outer depth as the Closet (assumed; interior ~47" × 18.5"). Shares the Closet's west wall and the eating-area south wall.
  - Old-pantry overhang trimmed: wall at x=708.7 now ends at the hall's back wall (y=991.9).
- `planned_v1.2` (corrections to v1.1):
  - **Hall starts at the den's back wall** (y=1065.5 cm), not at the old pantry's back wall. The old pantry footprint (y 991.9–1065.5) is now empty/unwalled; its walls were removed and the den's back wall runs continuously again. Hall interior is now x 715.35–806.79 × y 1072.15–1422.10 cm (36" × ~137.8").
  - **Room renames:** the original Powder Room (61" × 61", x 919.5–1074.4) is now **Pantry**; the original Closet (outer 74" × 29") is now **Powder Room**.
  - **Powder Room (ex-Closet)** interior depth set to **36"** (was 29" outer): south wall moved to y=911.24 cm, so outer is now 74" × 46.5", interior ~63.5" × 36". The Back Closet keeps its 29" depth, so its south wall (y=866.86) now meets the Powder Room's west wall mid-height.
- `planned_v1.3`: **Hall's back end is open** (doorway/opening, no wall). The den's back-wall segment across the hall was removed; the den's back wall now starts at the hall's north wall (x=813.44 cm). Hall room polygon starts at y=1065.5 cm. The hall's front end is still the closed exterior wall.
- `planned_v1.4`:
  - **Pantry door** added (real Sweet Home 3D door object "Pantry door", 30" wide, catalog "Door") in the wall between the Pantry and the Sitting Area (wall y=806.5 cm, centered at x=997 cm), swinging **into the Sitting Area**. Wall is cut automatically.
  - **Eating Area renamed "Sitting Area"**; its polygon is now the original rectangle plus the 72" × ~42" strip along the north exterior wall (x 1074.4–1257.3, y 486.4–592.5).
  - **Kitchen extended** south (compass) to line up with the Pantry's north wall (x=1074.4 cm): now x 1074.4–1587.5 × y 592.5–961.4 (the former 72" strip joins the kitchen). Kitchen dimension lines updated (513.1 cm wide). Kitchen is open to the Sitting Area (no wall).
- `planned_v1.5`:
  - **Loft stairs shifted west** by 39" (99.1 cm): stairs now y 1103.6–1332.2 cm (still 90" long × 39" wide); new **Loft Landing** room (39" × 39", y 1332.2–1431.3 cm) at the east/bottom end, separated by a thin line wall. Landing size (= stair width) was assumed. Loft dimension lines updated; added a 99.1 cm landing dimension.
  - **Doors added** (all catalog "Door" unless noted): **Powder Room door** — center of its east wall (compass east = +y; wall y=911.24 cm), 30", swings outward; **Back Closet door** — center of its east wall (y=866.86 cm), 30", swings outward; **Den door** — in the den's west wall (y=1065.5 cm) at the north-west corner (x≈1017 cm, hinged toward the corner), 32", opens **into the den**; **Front door** (catalog "Front door") — middle of the Entry's east wall (y=1431.3 cm, x=1165.85), 36", opens **into the house**.
  - **Entry front wall added** (x 1074.4–1257.3 at y=1431.3, 18.4 cm exterior) so the front door has a wall; it was missing in the as-built file. The living room / bedroom-stairs front wall is still not drawn.
- `planned_v1.6`: **Wall between Kitchen and Piano Room removed** (the 13.3 cm wall at x=1587.5 cm, y 579.1–961.4). The two rooms stay separately named but are now open to each other; Piano Room polygon widened to start at x=1587.5, its dimension lines updated (368.9 cm wide). The wall above them (y=579.1, along the sunroom/dining room) and the kitchen's front wall (y=961.4) are unchanged.
- `planned_v1.7`: **Open doorway (no door) in the wall between the Piano Room and Dining Room** (wall at y=579.1 cm). Opening runs x 1709.72–1834.81 cm: starts 45.5" from the east face of the (removed) kitchen/piano-room wall and ends 44.25" from the inner face of the house's north wall; clear width 49.25". Measured face-to-face (assumed). The wall is split into two segments; three chained dimension lines (45.5" / 49.25" / 44.25") added on the piano-room side.
- `planned_v1.8`: **Kitchen east wall removed** (compass east = front-of-house side; the wall at y=961.4 cm, x 1257.3–1587.5 — not the north wall removed in v1.6), keeping two **12" × 12" posts**, drawn as hatched 243.8 cm-tall wall squares labeled "Post". NE post's NE corner at (1594.15, 968.05) cm (flush with the outer corner of the old kitchen walls); SE post's SE corner at (1228.39, 968.05) cm — 12'-0" (365.76 cm) apart corner-to-corner along the east face, leaving a **10'-0" clear gap** between the posts (dimension lines for both added). Post placement relative to the old wall corner (flush to its outer faces) is assumed. Kitchen is now fully open to the living room along its east side apart from the posts.
- `planned_v1.9`: **Kitchen island** between the posts, built from catalog pieces. Footprint 12'-0" (outer post face to outer post face, x 1228.39–1594.15 cm) × 65" deep, extending back (west) into the kitchen from the posts' east face (y 802.95–968.05 cm); the two east corners are notched 12" × 12" around the posts. **12 catalog "Kitchen cabinet" base cabinets** (24" × 24" × 36¾" high), two back-to-back rows of six (rows y 806.76–867.72 and 867.72–928.68 cm, both fronts facing west/kitchen so the seating side shows cabinet backs — swap if seating-side storage is wanted), ending 3.5" short of the post corners. **Granite countertop** = three catalog "Box" slabs (1¼" thick, dark gray) forming the notched shape; overhangs 1½" on the kitchen side and 15½" on the seating (east) side. **Top of granite = 38"** (cabinet height + slab). Label "Kitchen Island"; 65" dimension line added. Note: Sweet Home 3D shows furniture as icons in plan (user pref `furnitureViewedFromTop=false`), so the slabs show as generic cube icons; enabling "furniture viewed from top" in Preferences should draw true shapes (unverified — headless export can't render models).
- `planned_v1.10`: **Powder Room fixtures** — catalog "Washbasin" (56 × 47 cm, treated as the pedestal sink) against the **south wall** (plan x min side, x≈775 cm) and catalog "Toilet unit" (40 × 80 cm) against the **north wall** (x≈873 cm), both centered across the 36" width (y≈858.9 cm), facing into the room. Clearance between sink front and toilet front is only ~13.5" — tight (the toilet depth is the catalog's 80 cm; a shallower toilet would help).
- `planned_v1.11`: **Kitchen island is now a PLACEHOLDER** (user decision: the whole floor plan will be rendered in 3D later with **Blender**, so don't invest in Sweet Home 3D models). v1.9's catalog cabinets/slabs were removed — they drew as ugly white icon boxes in the plan because the user's pref `furnitureViewedFromTop=false`, and any furniture piece is drawn as a white rectangle that covers the posts. The plan now shows only a closed **bright orange** (#FF8C00, 5 cm) polyline outline of the island footprint (dark colors are invisible on the user's dark plan background) (notched around the posts), a "Kitchen Island (placeholder)" label and the 65" dimension. **Island specs to model later in Blender:** 12'-0" long (outer post face to outer post face, x 1228.39–1594.15 cm) × 65" deep (y 802.95–968.05 cm, east face flush with the posts' east face), 12" × 12" notches at the two east corners around the posts; top of granite at **38"** (1¼" granite over 36¾" base cabinets); two back-to-back rows of six 24" × 24" base cabinets (rows y 806.76–867.72 and 867.72–928.68 cm, fronts facing west/kitchen), granite overhang 1½" on the kitchen side and 15½" on the seating (east) side. (v1.9/v1.10 files still contain the catalog-cabinet version.)
- `planned_v1.12`: **Bedroom-stairs Landing removed** (room, its two thin edge walls and two dimension lines). Stairs: come down from the second floor, winding from the top on the **south** segment to the bottom on the **north** segment; they end at the bottom of the north segment (no landing). **Front Closet added** west of the south stair segment, backed against the stairs' west wall (thin wall at y=1309.4 cm, which runs parallel to the front-door wall; the closet projects west, perpendicular to it): **interior 48" (E-W) × 32" (N-S)** (assumed interior; with 5¼" walls the outer is 58.5" × 42.5" and its north wall lines up with the stair-segment divider at x=1356.4 cm), outer x 1248.52–1356.40, y 1160.88–1309.40 cm; walls joined in a ring. **Bifold doors facing south**: a 36" opening cut into the closet's south wall (y centered 1235.14 cm) with a cyan zigzag bifold symbol and label — drawn as a wall gap + polyline because the catalog "Door frame" piece, when rotated onto a north-south wall, blanks the whole wall in the plan drawing (SH3D quirk). Dimension lines for outer size added.
- `planned_v1.13`: **Third 12" × 12" post at the kitchen's south-west corner** (x 1059.16–1089.64, y 592.5–622.98 cm, centered on the x=1074.4 line, drawn as hatched wall square + "Post" label) with a 13.3 cm **partition wall running west from the post to the outer west wall** (x=1074.4 cm, y 486.4–592.5 cm). **No walls north or east of the post.** Rooms updated: Kitchen is now an L (it takes the 72"×42" strip north of the new partition wall, x 1074.4–1257.3, y 486.4–592.5); Sitting Area is back to the plain rectangle x 609.6–1074.4 × y 486.4–806.5 cm (464.8 cm wide dimension updated).
- `planned_v1.14`: **No wall between Living Room and Piano Room** — there was no wall object there, but a 13 cm unfilled band (rooms' outlines stopped at y=943.0 vs living room at 956.3) read as one; the Piano Room polygon now runs to y=956.3 cm so the rooms meet. Its depth dimension updated to 363.8 cm.
- `planned_v1.15`: **Gaps removed between Kitchen, Piano Room and Living Room.** Kitchen and Piano Room polygons now extend north to y=579.1 cm (the wall's centerline, same as Sunroom/Dining Room bottoms) instead of stopping at 592.5, closing the white strip under the wall and in the piano-room/dining-room doorway. Kitchen's east edge between x 1339.2–1587.5 now sits at y=956.3 (shared with Living Room top and Piano Room bottom) instead of overlapping it by 5 cm. Rule going forward: adjacent interior rooms must share edges exactly (no unfilled bands); room outlines may overlap walls (walls draw on top). Dimension lines were left unchanged.
- `planned_v1.16`: **Double door between Dining Room and Sunroom**, at the **east end** (toward y=579.1 cm) of the divider wall at x=1587.5 cm: catalog "Double French window" (the catalog's double-door piece), **60" wide** (assumed), spanning y 409.9–562.3 cm (4" from the end wall's inner face), swinging **into the Dining Room** (assumed). Works fine on this north-south wall (unlike the single "Door frame" piece, see v1.12).
- `planned_v1.17`: **2 steps down from the Dining Room into the Sunroom** (sunroom floor is lower). Drawn on the sunroom side of the double door as two cyan outlined treads, 60" wide × 11" deep each (x 1525.0–1580.8 cm, y 409.9–562.3 cm) with the label "2 steps down to sunroom"; treads/riser sizes assumed. **For the Blender render: sunroom floor ≈ 2 risers (~14" if 7" risers) below the dining room floor** — Sweet Home 3D rooms here have no elevation, so this is only annotated in the plan.
- `planned_v1.18`: **Bedroom Stairs drawn as proper stairs** (cyan tread lines + yellow direction arrow, all plan-only polylines; no SH3D stair model, since the whole plan will be rendered in Blender). Layout (assumed): U-shaped, 180° turn with **4 winder treads at the west end** (where the old landing was; winder lines radiate from the pivot at (1356.4, 1408.5) cm to the corners/center of the west edge), then **two straight flights of 5 treads × 11" (27.94 cm)** running east to the front edge; **14 treads / ~15 risers total** (≈7" each for a ~106" floor-to-floor — assumed). **Top is at the east end of the SOUTH flight** (x 1257.3–1356.4), **bottom at the east end of the NORTH flight** (x 1356.4–1455.4), descending west along the south flight, winding through the winders, and returning east to the bottom (opens toward the living room). Labels "TOP"/"BOTTOM". The thin divider wall between the flights now starts at the pivot (y=1408.5) instead of running the full length, since the turn is open.
- `planned_v1.19`: **Correction to v1.5 (entry):** the **Entry's east (front) side has NO wall** — it is open to the outside. The wall and "Front door" I had added on the entry's east side (y=1431.3 cm) are removed. The door the user meant ("a door that opens into the house in the middle of the entry") is in the entry's **west wall** (y=1309.4 cm, 18.4 cm thick, x 1074.4–1257.3): catalog "Front door", 36", centered at x=1165.85 cm, swinging **into the house** (west, toward the open central space). Named "Entry door (into house)".
- `planned_v1.20`: **Den, Powder Room and Back Closet doors now open toward the north**: all three were hinged on the south jamb; each is now mirrored so it is hinged on the **north jamb** (leaf lies along the north side when open; the den door's leaf sits against the den's north wall). Swing sides unchanged (den door into the den; powder room and back closet doors outward). Interpretation of "open toward the north" = hinge on the north side (assumed).
- `planned_v1.21`: **Open doorway at the east end of the Hall into the Loft Landing/stairs**: the hall's south wall (x=708.7 cm) is cut back so it ends at y=1340.8 cm, leaving a **32"** opening (y 1340.8–1422.1 cm) right at the hall's east end, directly into the Loft Landing (39" × 39"). Hall room polygon extended through the opening so it meets the Loft Landing with no gap; 81.3 cm dimension added.
- `planned_v1.22`: **Bedroom Stairs flipped (supersedes the v1.18 layout):** the **top and bottom are on the WEST side**, and the **180° winder turn is at the EAST (front) end**. Top = west end of the SOUTH flight (x 1257.3–1356.4), bottom = west end of the NORTH flight (x 1356.4–1455.4); descent runs east along the south flight, winds through **4 winders** pivoting at (1356.4, 1454.1) cm, and returns west along the north flight. Two straight flights of **5 treads each, 11.4" (28.94 cm)** filling y 1309.4–1454.1 exactly; winder zone y 1454.1–1553.2 (14 treads / ~15 risers total, assumed). Thin divider wall now runs y 1309.4 → 1454.1 (west edge to pivot). Plan-only cyan tread lines + yellow arrow; labels TOP/BOTTOM at the west end.
- `planned_v1.23` (SUPERSEDED by planned_v1.24): **Photo-based exterior windows/doors transferred from as-built v1.4** (same positions, same approximate-ness): dining picture window + west window, sunroom west/south arched windows, piano room French door + living room sliding patio door on the north wall, sitting-area sliding door + kitchen-end window group on the west wall. All planned changes kept (this is planned_v1.22 plus these items). **Hallway:** same removal of the x=1074.4 wall between the Pantry (ex-powder room) and the Den (y 961.4–1065.5) so the corridor between them is open. Existing-condition interior items that the remodel replaces (old closet bifolds, old powder-room door) were NOT transferred; the dining double door, steps, piano/dining doorway and den door are already in the planned drawing.
- `planned_v1.24`: **Corrected exterior windows/fireplaces/bay transferred from as-built v1.5** (planned_v1.22 + these items; all planned changes kept): same window set, dining bay, living-room east wall + narrow windows, both fireplace markings, sitting-area wall of windows + arched window, and the hallway wall removal (x=1074.4 between Pantry and Den). No doors on the dining/living exterior walls.

## Editing the .sh3d File

- A `.sh3d` is a zip holding `Home.xml` (readable plan data) and `Home` (Java-serialized copy written by Sweet Home 3D). Both must stay consistent.
- Units in `Home.xml` are **centimetres** (1" = 2.54 cm).
- Element types: `<wall xStart yStart xEnd yEnd thickness height>`, `<room name>` with `<point x y>` children, `<dimensionLine>`.
- Doors/windows: build with the built-in catalog (`new DefaultFurnitureCatalog()` → `CatalogDoorOrWindow` → `new HomeDoorOrWindow(...)`); set depth = wallThickness / piece.getWallThickness() and shift by (0.5 − wallDistance − wallThickness/2)·depth so the wall part centers on the wall. Verify visually with `new PlanComponent(home, new DefaultUserPreferences(), null).exportToSVG(OutputStream)` then `inkscape --export-type=png` (`rsvg-convert` is broken on this machine).
- Preferred scripted edit method: load/modify/save with Sweet Home 3D's own Java API (`HomeFileRecorder(0,false,null,false,true,false)` writes both `Home` and `Home.xml`; run `java -Djava.awt.headless=true -cp <all jars in ~/.local/opt/sweethome3d/lib> Script.java`). Write to a new version file instead of overwriting.
- The user must have the file **closed** in Sweet Home 3D while it is edited programmatically — saving from the app overwrites external edits.
- After an edit, render a preview PNG from `Home.xml` (PIL is available; `rsvg-convert`/`inkscape`/ImageMagick are installed) so the user can review before opening in Sweet Home 3D.

## Compass Orientation (Critical)

- **Front door faces EAST** (street side)
- **Backyard faces WEST**
- **Living Room is on the NORTH side**
- **Garage is on the SOUTH side**
- In the .sh3d plan view: **+x (right) = NORTH, +y (down) = EAST**. Garage is at the left, front door / living room at the bottom-right, sunroom and dining room at the top-right.
- Note: the `<compass>` element in the .sh3d has `northDirection='0'` (north pointing up), which does **not** match the real orientation above.

## House Structure — 3 Rectangles

Only the garage is a fully walled/contained rectangle. The other two define the footprint but share open walls internally.

- **NORTH rectangle:** Sunroom + Dining Room at the west/back. Kitchen (east of sunroom) + Piano Room in the center. Living Room + Bedroom Stairs (double-wide 180°) + Landing at the east/front. Fireplace on the living room's east wall. Piano room is open (no wall) to the living room on its east side.
- **CENTRAL rectangle:** Eating Area, Den, Powder Room, Closet, Pantry (old pantry), Entry, Loft Stairs. A 72" open space extends the kitchen southward. West wall = eating area west wall (outdoor to its west). East wall = den east wall.
- **GARAGE:** Own rectangle on the south side. West wall in line with kitchen west wall. East wall in line with living room east outer wall.

## Room Dimensions (from the .sh3d, bounding box, plan-x × plan-y)

| Room | Size | Room | Size |
|------|------|------|------|
| Living Room | 20'3" × 19'7" | Den | 12'0" × 12'0" |
| Sunroom | 10'10" × 18'6" | Eating Area | L-shape (v1.3): 21'3" E-W to the kitchen's west edge × 10'6" N-S, plus a 6'0" × 15'7" extension east of the powder room |
| Dining Room | 11'8" × 18'6" | Powder Room | 5'1" × 5'1" |
| Kitchen | 10'10" × 12'1" | Closet | **outer 74" × 29"** (wall face to wall face, v1.3); interior ~63.5" × 18.5" |
| Piano Room | 11'8" × 11'6" | Pantry | 3'10" × 2'5" |
| Garage | 20'0" × 31'6" | Entry | 6'0" × 4'0" |
| Bedroom Stairs | 6'6" × 8'0" | Landing | 6'0" × 3'2" |
| Loft Stairs | 3'3" × 7'6" | | |

## Key Measurements

- Wall thicknesses in the .sh3d: exterior 18.4 cm (~7¼"), interior 13.3 cm (5¼"), thin partitions/stair lines 5.0 cm (~2")
- Wall height in the .sh3d: 243.8 cm (8'-0" ceiling)
- 31'7" = dining room east wall to living room east wall
- Entry wall: 72" (den north to bedroom stairs south)
- Entryway wall to powder room east wall: 11'5"
- Den east wall: 4' west of living room east wall
- Bedroom stairs: each section 3'3" N-S (78" total), south aligned with kitchen south
- Landing (west of bedroom stairs): 38" E-W × 72" N-S, west side 8'4" east of kitchen east wall
- Powder room north wall in line with den north wall
- Eating area south wall = garage north wall
- Eating Area (v1.3) is open to the kitchen on its east side (no wall at the kitchen's west edge) and reaches as far forward (toward the front door) as the powder room's front wall. Polygon (cm, plan x,y): (609.6,486.4)→(1257.3,486.4)→(1257.3,961.4)→(1074.4,961.4)→(1074.4,806.5)→(609.6,806.5).
- Closet (v1.3): outer box 74" (E-W) × 29" (N-S) including its walls. North wall = eating-area south wall; east wall = powder room's west wall (shared); west and south walls are 5¼". Outer box x 738.19–926.15 cm, y 799.85–873.51 cm.

## Known Issues in the .sh3d

- A wall is drawn along the kitchen's south side, but the kitchen is described as open to a 72" space to its south — confirm with the user before changing.
- Walls around the closet / pantry area are fragmentary.
- Room polygons are interior clear sizes, but walls are centered on the room edges rather than in the gaps between rooms, so wall faces and room outlines are offset by ~6 cm in places (shows as thin extra outlines next to walls).
- The east (front) wall of the living room / bedroom stairs is not drawn. The entry's east side is intentionally open (no wall) — its only wall facing the house is the west wall with the door (v1.19).

## Key Files

| File | Purpose |
|------|---------|
| `docs/current/30park-ground-floor-plan_v1.5.sh3d` | **Current AS-BUILT floor plan** (Sweet Home 3D; v1.5 = corrected windows/doors/fireplaces from the photos). Remodel work happens in `docs/planned/`. |
| `docs/current/30park-ground-floor-plan_v1.2.sh3d`, `30park-ground-floor-plan.sh3d` | Earlier versions (v1.2 = doubled lines fixed; unversioned = original) |
| `docs/current/30Park-Current-Layout.svg` / `.graffle` | User's OmniGraffle reference diagram (room topology) |
| `docs/current/room-photos/` | Room photographs used to identify rooms |
| `docs/current/room-photos/Photo Jun 19 2026, 10 30 24 PM.jpg` | Hand-drawn measurement diagram |
| `docs/current/*.dxf`, `*.FCStd`, `*.FCBak`, `generate_floor_plan.py`, `build_clean_plan.py` | Superseded as-built phase (DXF/FreeCAD). Historical only — do not run the generators. |
| `docs/current/30park-ground-floor-plan.png` / `.svg` | Old preview of the superseded DXF — not the current plan |
| `docs/current/screen-shots/` | Mix of floor-plan issue screenshots and unrelated desktop/network screenshots |
