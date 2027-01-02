# Adversarial Review — `enhancements` (`uptake3..HEAD`, `25dc857`)

Scope: `/Users/Shared/code/gridlock_clujnapoca/gridlock.cpp` (`+756/-167` lines) + Someș riverbank screenshot.

## Summary Table

| Severity | Line(s) | Issue |
| --- | --- | --- |
| **Critical** | `5422–5456`, `4893–4896`, `10588–10589` | Sawtooth 8 m triangular riverbank wedges caused by 4-/8-connected dilation on `G = 8 m` grid + fixed NW-SE cell triangulation + cliff jumped `2.15 m -> 3.25 m` + slope-sharpened normals |
| **Critical** | `1363–1376`, `1832–1841`, `2124–2125` | Dark mottled river blotches: `rough = .05` sharpens fake `envAt()` street-canyon horizon/windows while `FS_SSR` (`p.y < -1.2`) treats Cluj's elevated Someș (`y ≈ 5–8 m`) as wet asphalt (`uNoise * 2.3`) |
| **High** | `1430–1440`, `1833–1836`, `10701–10703` | Gerstner water cracks (per-quad `aM.w` tears shared vertices), sub-Nyquist aliasing (`4.3–10.1 m` waves on `8 m` grid), and VS/FS amplitude/fade mismatch |
| **High** | `2230–2256`, `4430` | `ssgiBounce()` lacks normal/visibility check, treats lit HDR radiance as albedo, and runs inside the 37-tap DoF loop (`+592` fetches/px); `aoMultiBounce()` also treats lit radiance as albedo |
| **High** | `1506–1529` | `shadowPCSS()`: 8-tap blocker early-out (`blkN == 0 -> 1.`) punches holes in thin shadows (poles, branches, fences); `bias * (1. + rad * .06)` inflates `c=0` bias to `0.84 m` (peter-panning) |
| **High** | `62011–62012`, `62077–62080` | `Front::options` (`OPT_N = 10`, `~502 px`) overflows `bh = 384 px` at 720p from title screen (`Contrast`, `Color grade`, `GI bounce` spill off-screen) |
| **Medium** | `1357–1361`, `1552–1557`, `2022–2029`, `3271–3273` | Unweighted equirectangular HDRI mips bleed unshadowed sun disk (`24.0` procedural / `60000.0` external `.hdr`) into `hdriIrradiance()` diffuse ambient |
| **Medium** | `16351–16404`, `16452`, `17574` | Hero hoodie `sk.print(7, 9, ...)` is shifted down 1 ring by the 2 prepended ribbed-waistband rings (`sk.print(8, 10, ...)` aligns properly) |
| **Medium** | `2162–2216` | Dual-scale GTAO (`57` taps/half-res px) takes only 2 horizon steps per direction/scale over `srN <= 0.10`, causing close-range striping |
| **Medium** | `4870–4874`, `5229–5231`, `5354–5373` | `hillY()` peaks at `1.60x` derivative inside `y ∈ [12, 20] m` while `pull()` skirts shrank to `8 m` (`1` grid cell) |
| **Medium** | `2075–2107` | `VS_MOTE` lacks ground/roof/indoor occlusion and calls `lamps()` per corner vertex (`18,000` calls/frame) |
| **Medium** | `44785–44786` | `Player::pose` camera look-at mutates `o.shR` and `o.spine` after `moveBody()` places hands/elbows (and without gating on `grip == 0`) |
| **Low** | `53510`, `54160`, `55776` | `WANTED` collider uses `base + 0.12 m` while draw uses `gCluj.land()` |

## Priority Fix Plan

1. **Riverbanks & Water (Critical):**
   - Remove Pass 1 cellular dilation & `y + 1.15f` hard cliff clamp; carve river smoothly using a `2 m` signed-distance field from the actual `Z_WATER` polygon edges + smooth bank slope + polygon-aligned embankment/water clipping.
   - Fix `FS_SSR` (`p.y < -1.2`) so Cluj's Someș river (`y ≈ 5–8 m`) uses river ripples instead of wet asphalt noise, and soften/remove `envAt()` fake canyon windows on horizontal water.
   - Remove sub-Nyquist vertex Gerstner waves on the `8 m` grid (keep clean fragment normals/ripples, eliminating shared-vertex cracks).
2. **Rendering & UI Bugs (High):**
   - Fix `Front::options` layout at 720p (compact row pitch or 2-column grid so all 10 options fit inside `384 px`).
   - Move `ssgiBounce()` out of the 37-tap DoF loop, tighten depth sigma, and reduce self-brightening; clamp `aoMultiBounce` albedo input cleanly.
   - Fix `shadowPCSS()` thin-shadow early-out and cap penumbra bias inflation so contact shadows stay grounded without peter-panning.
3. **Polish (Medium):**
   - Clamp sun disk out of HDRI diffuse irradiance bake, fix hoodie print rows (`8..10`), add roof/ground check to `VS_MOTE`, and gate look-at torso twist cleanly.
