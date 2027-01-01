# Cluj-Napoca Realism & Visual Overhaul Proposal

**Branch:** `enhancements`  
**Target file:** `gridlock.cpp`  
**Purpose:** Self-contained research + implementation blueprint to resume directly in the next session without re-auditing the codebase.

---

## 1. Root-Cause Diagnosis (Why Things Currently Look Narrow, Flat, or Faded)

### A. Someșul Mic & Promenades
- **River width & bank carving (`Cluj::load()`, lines `5369–5427`):**
  - `Z_WATER[0]` (Someșul Mic, `x=[2700, 17180]`, `z=[-3669.5, 725]`) is rasterized onto the `G = 8 m` `lake` grid (`GW=1861, GH=1023`), skipping cells where road embankments exist (`bm[k] > .5f`, line `5401`).
  - Current raw polygon width is `32–46 m` in the city center, then dilated by only 1 cell (`8 m`) tucked under a `+0.45 m` sloping bank (`5419–5425`), which makes the visible open water channel feel noticeably narrower than the real Someșul Mic + wide terraced banks.
  - **Bug in `M_RIVER` fragment shader (line `1832`):** `shore` distance for foam and shallow caustics still uses legacy Manhattan-box bounds (`abs(p.x+478)`, `abs(p.x+1270)`, `abs(p.x-1908)`) instead of actual Cluj riverbanks!
- **Promenades:** No dedicated Someș promenade geometry exists (`Rethinking Someș` terraced stone/concrete embankments, timber decks, 3 m bike lanes, benches, railings, pedestrian footbridges like Parcul Rozelor–Plaja Grigorescu).

### B. Terrain, Hills & Elevation Drops
- Source DEM (`CLUJ_PACK`, `5074–5083`, `5331–5340`) is `32 m` spacing (`0.2 m` vertical quantization) bilinearly resampled to `8 m`.
- **Why slopes look overly soft:**
  - Road terrain pulling (`5341–5367`) flattens terrain out to `full + 15 m` around roads.
  - `clujLand` / `clujRim` use `2*G = 16 m` smoothed normals (`Cluj::round()`, `4946–4948`), rounding off crisp escarpments.
  - Key areas with strong real-world elevation drama:
    - **Cetățuia** (`CLIFF{7175, -1441}` at `37.8 m`, `HOTEL BELVEDERE` at `59.2 m` vs Someș valley `~5.7–8.0 m` — a sharp `+50 m` escarpment).
    - **USAMV Agronomie** (`STR. AGRONOMILOR`, `(6360, 186)` at `~52 m`, `HELIPADS[1]` ICHAT at `{6232.5, 0, 330}`) dropping steeply toward **Calea Mănăștur** (`~16.3 m`) and Someș.
    - **Podul Calvaria & Biserica Calvaria** (`'CALEA MANASTUR'` 21 bridge segments; Calvaria church `bld[25378]` at `(5171.2, 454.2)` on a fortified medieval hilltop mound with earth rampart, currently smoothed into a mild bump with a generic box church).

### C. Why Buildings, Cathedrals & Monuments Look "Fade" (Washed Out)
Four stacked attenuation stages in `gridlock.cpp` crush contrast and saturation across landmarks and facades:
1. **`VS_SCENE` bright-color compression (line `1446`):**
   `c = pow(c, vec3(2.2)); c *= .94 - .30 * pow(dot(c, vec3(.33)), 1.5);`
   Compresses bright creams/whites/ochres by **30–35%**, erasing contrast between wall and trim.
2. **`M_PLAIN` (`id == 0`) has zero procedural detail (`1874–1913`):**
   Hand-modeled landmarks (Chios, Casino, Continental, Sebestyén, Park Fountain) use `M_PLAIN` with `rough = 0.75–0.90` and get completely flat plastic/chalky shading.
3. **`M_STONE` heavy darkening + forced high roughness (`1759`, `11664`):**
   `townLook()` multiplies stone by `0.92f`, then `P_WALL` multiplies by `~0.65–0.75x` and forces `rough = 0.85`. This dulls Sf. Mihail, Catedrala Ortodoxă, Bastionul Croitorilor, Matthias Corvinus pedestal, and all `CLUJ_TOWN` monuments.
4. **`fired(c)` roof tile desaturation (`11651`):**
   Multiplies roof tiles by `{0.60, 0.74, 0.84}`, turning vibrant Transylvanian terracotta roofs into dull brownish-grey.
5. **No district-specific architectural styling** for Centru, Calea Moților, Calea Mănăștur, or USAMV Agronomie, and **generic geometry** on 124 `H_CHURCH` footprints (no buttresses, rose windows, portals, or distinct monastery/abbey silhouettes).

---

## 2. Implementation Plan (Phased for Clean Resumption)

### Phase 1 — Widen Someșul Mic + Add Modern Promenades & Real Bank Foam/Caustics
**Files / Lines:** `Cluj::load()` (`5369–5427`), `Kit::clujWater()` (`10651–10664`), `Kit::clujDeck()` (`10711–10797`), `FS_SCENE` `M_RIVER` (`1831–1846`).
1. **Widen river channel by ~+14–18 m (+1 additional grid cell on each bank where no road/building blocks it):**
   - In `Cluj::load()` (`5410–5427`), perform a 2-step controlled bank widening along `Z_WATER[0]` (excluding cells occupied by buildings or major roadways `bm[k] > .65f`), carving the widened bed to `lake[k] - 1.9f` and shaping clean stepped embankments (`+0.55 m` lower promenade terrace, `+2.0 m` upper bank).
2. **Procedural Someș Promenades ("Rethinking Someș"):**
   - Along dry border cells of `Z_WATER[0]` (especially Central Park / Cluj Arena / Hotel Napoca / Horea Bridge / Parcul Rozelor / Grigorescu):
     - Emit stone/concrete stepped retaining walls + 3 m dark-asphalt/red-tinted bike lane strip + pale stone pedestrian walkway + timber viewing decks with benches, low warm promenade bollards, and metal riverside railings.
   - Add 1–2 modern arched pedestrian/bike footbridges (e.g., Parcul Rozelor ↔ Plaja Grigorescu).
3. **Fix `M_RIVER` shore detection (`1832`):**
   - Replace the legacy Manhattan-box `shore` formula with real bank proximity (via vertex attribute/alpha or world-space depth/height difference between water surface and `bed`) so foam, lace, and shallow-water caustics hug the actual Someșul Mic banks and bridge piers.

### Phase 2 — De-Fade All Monuments, Cathedrals & Historic Facades (Shader + Material Overhaul)
**Files / Lines:** `VS_SCENE` (`1446`), `FS_SCENE` (`P_WALL` `1730–1760`, `P_BASE` `1874–1913`), `townLook()` (`11651–11665`).
1. **Fix `VS_SCENE` bright-color crush (`1446`):**
   - Soften the rolloff from `.94 - .30 * pow(..., 1.5)` to `.97 - .14 * pow(..., 1.8)` so cream/travertine/gold/ochre monuments keep crisp value separation between wall, cornice, and trim.
2. **Add `M_PLAIN` (`id == 0`) architectural plaster/stucco detail in `P_BASE`:**
   - Subtle lime-plaster micro-grain + soft bump (`bump()`) + subtle weathering so Casino, Chios, Continental, Sebestyén, and Park Fountain gain rich stone/stucco materiality instead of flat untextured polygons.
3. **Revive `M_STONE` (`1759`) & `fired()` (`11651`):**
   - Reduce excessive darkening in `M_STONE`, respect vertex roughness (`rough` modulated rather than forced to `0.85`), add carved ashlar relief & subtle warm/cool limestone variation, and restore vibrant terracotta warmth in `fired()` (`{.88f, .78f, .72f}` instead of `{.60f, .74f, .84f}`).
4. **Add subtle monument accent uplighting at night** on major landmarks (Sf. Mihail, Catedrala Ortodoxă, Statuia Matei Corvin, Teatrul Național, Palatul Bánffy, Casino, Biserica Calvaria).

### Phase 3 — Bespoke Landmarks, Cathedrals, Monasteries & Monuments
**Files / Lines:** `marks()` (`10395–10404`), `clujSpires()` (`12142–12201`), `DRAWN[]` (`12800–14209`).
1. **Biserica Calvaria (Mănăștur, `bld[25378]` at `(5171.2, 454.2)`):**
   - Sculpt the fortified medieval hilltop mound (`+6–8 m` earth rampart ring around the church in `Cluj::load()`), add Gothic stone choir buttresses, steep terracotta roof, Károly Kós wooden-shingled bell tower, and stone access stairs up from Calea Mănăștur / Podul Calvaria.
2. **Catedrala Mitropolitană Ortodoxă (`(8138, -1198)`) & Catedrala Greco-Catolică (`(8335, -735)`):**
   - Richer neo-Byzantine tiered stone arches, verdigris green-copper patina (`0x4e8c74` `M_METAL` with `rough = .32`), sculpted entrance portico columns, arched clerestory windows on the central drum, and gilded crosses.
3. **Biserica Sf. Mihail (`(7623, -977)`) & Statuia Matei Corvin (`(7645.5, -930.8)`):**
   - Sharper limestone contrast (`0xd8ceb4`) vs deep stained-glass lancets, richer patinated bronze (`M_METAL`, specular verdigris highlights) on equestrian figures, and brighter warm travertine pedestal.
4. **Bastionul Croitorilor (`(8221, -790)`):**
   - Add crenellated battlements, stone machicolations, timber gallery overhang, and steeper terracotta hip roof.
5. **Generic Churches & Monasteries (`H_CHURCH`, `11972`, `12197–12200`):**
   - Upgrade `clujHouse()`/`clujSpires()` for `H_CHURCH` with stone corner buttresses, recessed Gothic/Baroque portal + rose window, warm stained-glass glow at night, and richer copper/terracotta spire materials.

### Phase 4 — District-Specific Facades (Centru, Calea Moților, Calea Mănăștur, USAMV Agronomie)
**Files / Lines:** `Kit::clujHouse()` (`11924–12141`).
Add a lightweight spatial district classifier `districtAt(x, z)` in `clujHouse()`:
1. **Centru & Calea Moților (`x ∈ [6850, 8450], z ∈ [-1350, -550]`):**
   - Rich Transylvanian Baroque & Secession palette (warm ochre, terracotta pink, buttercream, sage green, pale sienna), prominent pale horizontal stringcourses/cornices, ornate window pediments, ground-floor arched storefronts, and vibrant terracotta clay roofs.
2. **USAMV Agronomie Campus (`x ∈ [6050, 6850], z ∈ [-350, 550]`):**
   - Late-19th-century academic brick-and-stone pavilions (warm red/ochre brick + cream stone quoins and window trims, pitched roofs) surrounded by dense dendrological park trees.
3. **Calea Mănăștur (`x ∈ [4400, 6050], z ∈ [-200, 850]`):**
   - Characteristic 8–10 floor socialist apartment blocks (`H_BLOCK`) with cleaner panel joints, contrasting warm/cool painted balcony bands, ground-floor commercial plinths, and stepped hillside foundations.

### Phase 5 — Terrain & Elevation Drama (Hills, Escarpments & Podul Calvaria)
**Files / Lines:** `Cluj::load()` (`5331–5475`), `clujLand` / `clujDeck` (`10711–10797`).
1. **Preserve steep escarpment normals:**
   - Blend `Cluj::slope()` (exact triangle normal) with `Cluj::round()` on steep grades (`slope.y < .92f`) so Cetățuia cliffs, Agronomie hillside, and Someș river terraces show crisp relief instead of mushy smoothed shading.
2. **Tighten road terrain-pulling radius on hills (`5341–5367`):**
   - Reduce `full + 15` skirt to `full + 8` where terrain gradient is steep, preventing roads from erasing nearby hillside drops (especially around Cetățuia, Calea Mănăștur/Agronomie, and Podul Calvaria).
3. **Podul Calvaria (`'CALEA MANASTUR'` overpass):**
   - Enhance bridge pier/abutment masonry and concrete retaining walls where Calea Mănăștur crosses over the Calvaria underpass so the grade separation reads clearly from both above and below.

---

## 3. Street & Vehicle Proportions Audit

- **Vehicles are true 1:1 scale:** Ford Edge (`VK_EDGE`) is `1.93 m` wide (`half.z = 0.964 m`), City Bus (`VK_BUS`) is `2.54 m` wide (`half.z = 1.27 m`).
- **Roads are true 1:1 OSM scale (`5119–5133`, `7218`):**
  - Major arterials match reality (`Calea Mănăștur` `hw = 7.05 m` → `14.1 m` total; `Str. Horea` `hw = 10.30 m` → `20.6 m` total; lane width capped at `3.3 m` at line `7218`).
  - Secondary/residential streets (`hw ≈ 2.8–3.6 m`, `5.6–7.2 m` total for 2-way traffic) leave only `~0.4–0.5 m` clearance per side for an SUV or bus.
- **Why streets *feel* narrower than expected:**
  1. True 1:1 European street widths viewed through a ~`57°` (`1.0 rad`) 3rd-person camera FOV feel much tighter than real life (where human peripheral vision is `160°+`, and games like GTA V scale lanes to `4.0–4.5 m`).
  2. **Important constraint:** Globally widening `w.hw` would clip asphalt into 1:1 OSM building footprints in Centru.
- **Safe fix (Phase 5b):**
  1. Where `w.pw >= 2.4 m` and `w.hw < 4.2 m`, trade `0.35–0.50 m` from sidewalk `w.pw` into `w.hw` (keeping total `w.hw + w.pw` constant so buildings never clip) and raise the `7218` lane cap from `3.3 m` to `3.6 m`.
  2. Increase base driving camera FOV slightly (`~62°–66°` with speed-sensitive widening) so 1:1 Cluj streets feel natural and readable while driving.

---

## 4. Recommended Execution Order Next Session
1. **Phase 2 first** (fast, global visual win — fixes the "fade" look across the entire city & every monument in one pass).
2. **Phase 1** (widens Someșul Mic, fixes `M_RIVER` bank foam/caustics, adds promenades).
3. **Phase 3 + Phase 5** (Calvaria hill + church + Podul Calvaria, cathedrals, Bastion, steep escarpment normals).
4. **Phase 4** (Centru, Calea Moților, USAMV Agronomie, Calea Mănăștur district architecture).
5. Recompile, update `GRIDLOCK 02.app`, recapture `piata-unirii.jpg` / `bulevardul-eroilor.jpg` (+ add a Someș promenade & Calvaria screenshot), and push to `enhancements`.
