# Florești -> Apahida Corridor Visual & Geometry Audit (`enhancements2`)

Automated 12-station headless Metal render (`1280×720`, `Graphics: ULTRA`) + geometry/grounding audit across the full Cluj-Napoca east–west corridor (`x ∈ [3435 .. 16305]`, 98 `gTown.model` landmarks, 27 city marks, 57 bridge segments).

## Stations Verified

| # | Station | Location (`x, z`) | Status & Fixes Applied |
| --- | --- | --- | --- |
| 01 | Intrarea Florești / Calea Florești | `(3460, 668)` | Clean 4-lane asphalt & curbs; added `Z_YARD` (`< 260 m`) to `lot` SDF clamped by `walk` to smooth commercial yard edges |
| 02 | Podul Calvaria & Calea Mănăștur | `(5260, 145)` | Clean concrete piers, elevated deck (`34–37 m`) over roundabout (`27–29 m`), Colina Calvaria & Mănăștur blocks at real elevations |
| 03 | Colina & Biserica Calvaria (ext.) | `(5155, -28)` | Raised hilltop to `31.5 m` (+18–20 m over Plopilor) with elliptical medieval rampart, open Gothic west portal, copper spire, 28-step walkable staircase, and 1922 Károly Kós wooden belfry |
| 04 | Biserica Calvaria (interior) | `(5202, -13.8)` | Fixed stained-glass z-fighting (`W - .16` -> `W - .20`), verified vaulted ribs, chandeliers, pews, altar, and walkable stairs to organ loft (`y = 4.45 m`) |
| 05 | Primăria Cluj-Napoca (Calea Moților) | `(7276, -834)` | Fixed `+2.09 m` floating 3-flag portico (`model[77]`) and aligned clock tower (`model[76]`) to Calea Moților wing (`18.74 m`) with stone plinth down to `14.5 m`; added 2nd-floor civic gallery staircase (`y = 3.25 m`) |
| 06 | Str. Mihai Eminescu 2 (Hero HQ) | `(6986, -656)` | Matched Street View UiPath building (1-story cantilevered blue-glass drum, east blue curtain-wall bay + 1 column of square windows, rooftop railing) and fixed podium side-window z-fighting (`6.42` vs `6.46`) |
| 07 | Piața Unirii / Palatul Bánffy | `(7648, -1028)` | Made Muzeul de Artă / Palatul Bánffy enterable (`edge 11`) with marble floor and ceremonial staircase to upper art gallery (`y = 3.25 m`) |
| 08 | Piața Avram Iancu / Catedrala Ortodoxă | `(8175, -1135)` | Made Catedrala Ortodoxă enterable (`edge 3`), recessed room behind portico (`t = 5.8 m`, `d = 24 m`) so striped neo-Byzantine facade is 100% clean, added choir gallery stairs |
| 09 | Bd. 21 Decembrie / The Office | `(8760, -1625)` | Verified enterable office entrance, crosswalk, plaza pavers, and curtain-wall reflections |
| 10 | Str. Aurel Vlaicu / Podul IRA | `(9800, -1965)` | Verified overpass continuity, sidewalks, crosswalks, and Mărăști apartment blocks |
| 11 | Str. Traian Vuia / Aeroport Cluj | `(15120, -2310)` | Verified terminal buildings, road aprons, and corridor continuity toward Apahida |
| 12 | Someșul Mic & Cluj Arena | `(6280, -610)` | Verified 2 m `bank` SDF riverbanks, water SSR, and surrounding parklands |

## Enterable Landmarks with Upper-Floor / Basement Access (11 Total)
- **Str. Mihai Eminescu 2** (`RM_LOBBY` + `RM_DEN` basement via stairs)
- **Biserica Calvaria** (`RM_CHURCH` + stairs to organ loft)
- **Biserica Sf. Mihail** (`RM_CHURCH`)
- **Catedrala Ortodoxă** (`RM_CHURCH` + stairs to choir gallery)
- **Teatrul Național** (`RM_THEATRE` + foyer stairs to 1st-tier balcony boxes)
- **Primăria Cluj-Napoca** (`RM_HALL` + marble stairs to 2nd-floor civic gallery)
- **Muzeul de Artă / Palatul Bánffy** (`RM_HALL` + marble stairs to 2nd-floor art gallery)
- **Gara Cluj-Napoca** (`RM_STATION`), **The Office / Lott Parking** (`RM_OFFICE`), **Biblioteca Județeană** (`RM_LIBRARY`)

## Pass 2 Additions & Visual Verification (Stations 13–20)
- **Station 13 — Catedrala Greco-Catolică (Piața Cipariu, `edge 0`):** Now enterable (`RM_CHURCH`) with flush street-level portal, interior pews, stained glass, altar, and choir gallery stairs.
- **Station 14 — Palatul de Justiție (Piața Avram Iancu, `edge 12`):** Now enterable (`RM_HALL`) with flush grand entrance and ceremonial marble staircase to 2nd-floor gallery.
- **Station 15 — Teatrul Maghiar (Str. Emil Isac, `edge 5`):** Now enterable (`RM_THEATRE`) with foyer stairs to 1st-tier balcony boxes.
- **Station 16 — Biserica Sf. Mihail (interior):** Added walkable Gothic west organ gallery & staircase (`y = 5.0 m`) with 19-pipe organ.
- **Station 17 — Palatul Bánffy (interior):** Visually confirmed marble checkerboard floor, ceremonial staircase, and 2nd-floor art gallery mezzanine with framed paintings.
- **Station 18 — Someșul Mic closeup (`6210, -900`):** Visually confirmed smooth 2 m `bank` SDF riverbanks, crystal-clear sky-reflecting water SSR (zero blotches, zero 8 m sawteeth), Cluj Arena, and Cetățuia hill.
- **Station 19 — Calea Florești / VIVO! commercial yard:** Replaced bounded `Z_YARD` loop with `O(edges)` 2 m SDF for yards of all sizes -> visually confirmed razor-straight yard edge along Calea Florești.
- **Station 20 — Bastionul Croitorilor:** Visually confirmed clean stone bastion grounding and sightline to Catedrala Greco-Catolică.
- **Total enterable Cluj-Napoca landmarks:** **14** (with walkable stairs to upper galleries/balconies or basements).

## Pass 3 Additions & Visual Verification (Stations 21–24)
- **Station 21 — Prefectura Cluj (Piața Avram Iancu, `edge 5`):** Now enterable (`RM_HALL`) with flush street-level entrance and marble staircase to 2nd-floor civic gallery.
- **Station 22 — Bastionul Croitorilor (Piața Baba Novac, `edge 6`):** Now enterable (`RM_HALL`) right from the hex-paver plaza with stone staircase to upper exhibition gallery.
- **Station 23 & 24 — Aeroportul Cluj Plecări (Str. Traian Vuia / Apahida exit, `edge 8`):** Now enterable (`RM_STATION`) with wide terminal entrance flush on the apron, departures board, clock, and ticket counters.
- **Clean 0-warning build:** Handled `RM_LOBBY` / `RM_DEN` in `furnish()` switch.
- **Total verified stations:** **24** (Florești -> Apahida). **Total enterable Cluj landmarks:** **17**.

## Pass 4 — Full 17-Portal Eye-Level Exterior Grounding Audit
Rendered every single one of the **17 enterable rooms** at exact player eye level (`1.7 m` height, `14.5 m` in front of each entrance) + direct street-level view of Primăria's Calea Moților wing (`model[76]`), and visually inspected all frames:
- **Biserica Sf. Mihail (`bld=19641`):** Fixed floating-wall regression by anchoring single-model landmarks (`sameBld <= 1`) unconditionally to `r.p.y - .06f` -> visually confirmed 100% flush on Piața Unirii hex pavers.
- **Primăria Cluj-Napoca Calea Moților wing (`model[76]` at `(7254.0, -811.8)`):** Fixed swapped wing/clock-tower IDs (`model[76]` is the 3-flag Calea Moților portico at `16.32 m`, `model[77]` is the 46.4 m clock tower at `18.74 m`) -> removed the erroneous `18.74 m` override so the 3-flag portico steps sit 100% flush on the Calea Moților sidewalk.
- **Primăria Petru Maior sign (`b.mark == 113`):** Offset `tMarkName` forward (`sz = .72f` on covered facades) so protruding white pilasters no longer clip `P` and `A` of `PRIMARIA`.
- **Palatul Bánffy (`model[8]`, `bld=18127`):** Grounded Baroque portico (`localY - .22f`) so both downhill left columns sit flush on Piața Unirii sidewalk, and raised `PALATUL BANFFY` sign (`+1.55 m`) cleanly above the white balustrade.
- **All 17 portals verified visually clean:** `THE BASEMENT`, `STR. MIHAI EMINESCU 2`, `BISERICA CALVARIA`, `SF. MIHAIL`, `CATEDRALA ORTODOXA`, `CATEDRALA GRECO-CATOLICA`, `TEATRUL NATIONAL`, `TEATRUL MAGHIAR`, `PRIMARIA`, `PALATUL DE JUSTITIE`, `PALATUL BANFFY`, `PREFECTURA`, `BASTIONUL CROITORILOR`, `GARA CLUJ-NAPOCA`, `AEROPORT PLECARI`, `LOTT PARKING CORP.`, `BIBLIOTECA JUDETEANA`.
