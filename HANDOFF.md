# BLACK HOUSE — ALMOND VALLEY PRE-PRODUCTION HANDOFF
**Date:** December 19, 2026  
**Project:** Almond Valley — *Beyond the Ridge* / *Valley Life*  
**Prepared by:** Gemini (Pre-Production, Visual Direction & Systems Audit)  
**Implementation Lead:** Codex Astra  
**Target Priority:** iPhone Safari (WebGL2, 390×844 / 430×932 portrait & 844×390 landscape), followed by desktop  
**Playable Build:** https://kalikeefbiz.github.io/Almond-Valley/  
**Authoritative Repo:** https://github.com/kalikeefbiz/Almond-Valley/tree/main

> [!IMPORTANT]
> **Repository Commit Status & Audit Baseline**  
> The handoff brief references commit `4141057`. On inspection of `main`, three subsequent gameplay commits are now present on `main`:
> - `4141057` — *Make GitHub Pages on main the sole release target and check the public game bundle*
> - `2df4920` — *Route wild game through a physical lodge cooking shift before meal delivery*
> - `2c9002c` — *Stack logs at groves, dispatch Clicker freight and process raw loads before storage*
> - `9714ede` — *Teach the supply chain, connect steam valves and protect industrial shifts with mist* (current `HEAD` on `main`, landed after initial audit)
>
> **What `9714ede` added (v5 Steam Valves & Cooling Rules):** New module [`crossing/supply.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/supply.js) introduces per-building branch shutoff valves (`b.isolated` via `valve()`), the **Supply guide** (`Heartwell → Supply` / `Menu → Supply guide`), automatic lumber mill cutter release, and the `43°C` mist-cooling gate for upgraded workshops (`lv > 1`) and Clicker foundries (`stopReason()`). Per `PRODUCTION.md` (*Continuation* on `9714ede`), separate staffed industrial buildings (`foundry`, `salvage`, staffed `lumber`/`mine`/`kitchen`), the capacity-limited tandem power grid (Heartwell Steam Torque + satellite Mini Coal Generator + Tow Rails electrical bus), the 6-structure architectural art pass, and physical iPhone profiling remain the open work handed to Codex Astra.
>
> Section 3 explicitly audits `4141057` and what `2df4920`/`2c9002c` closed, plus every remaining production shortcut still live on `main`. **No game repository files were modified, no gameplay code was changed, and nothing was deployed.**

> [!NOTE]
> **Locked Studio Decisions (December 19, 2026)**
> 1. **New Standalone Plots:** **Iron Foundry (`foundry`)** and **Reclamation Workshop (`salvage`)** are locked as **new standalone buildable structures** on standard `7.4 m` plots (not annexes inside `workshop`).
> 2. **Day 1 Parts Balance (Informed Decision):** Keep universal repair cost **`patchCost = {parts: 5}`** intact (preserving mid/late-game maintenance tension and the 7-part Keeper threshold in *Valley Life*), **raise starting `res.parts` from `10` → `14`**, set `foundry` build cost to `{wood: 36, metal: 14, parts: 2}`, and set `salvage` build cost to `{wood: 28, metal: 8, parts: 0}` so an iron/parts-starved settlement can always reclaim Broken Siding's `74` scrap without deadlock.
> 3. **Tandem Satellite Power Architecture:** Separate **mechanical/thermal steam** from **electrical/traction** in satellite basins so the two systems work **in tandem**:
>    - **Local Mini Coal Generator (`generator`):** Reuses the existing modular Heartwell coal boiler (`boilers` in [`crossing/heartwell/asset/vessels.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/heartwell/asset/vessels.js), installed via `install("steam", boilers, ...)` in [`crossing/heartwell/machine.js:65`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/heartwell/machine.js#L65)) scaled down to **`~0.65×`** on a standalone basin plot. Burns local basin coal (timber backup) to generate **`+50` local Steam Torque** for heavy mechanical/thermal loads (Pitheads, Borers, Lumber Mills, Iron Foundry blowers) and stays operational offline during bridge washouts.
>    - **Tow Rails (`haulways`):** Dedicated **electrical distribution & heavy traction** infrastructure along upgraded passes (`r.paved`). Powers electrical loads (electrified tow-rail traction for `56`-unit wagons & `3.35×` speed, dock/basin lighting, precision electric drives, pump/reclaimer motors) from the Heartwell electrical bus. Working **in tandem**, the Mini Coal Generator offloads heavy thermal/mechanical torque from the Heartwell and provides islanded resilience during washouts, while Tow Rails deliver clean electrical capacity and heavy-rail freight.

---

## 1. Architectural Pre-Production — Six 1:1 Concept Art Sheets

All six sheets are rendered at 1:1 square aspect ratio in a unified dark-slate, riveted-brass presentation frame matching the studio’s Heartwell and Master Clicker concept canon. Each sheet includes a 3/4 gameplay perspective (~35–38° elevation), front/side/overhead orthographic views, 1.7 m human scale references, animated machinery breakdown, operational vs. inactive state comparison, nighttime illumination, IN/OUT cargo flow arrows, and material swatches.

| Lumber Camp | Hunter Lodge | Iron Foundry |
| :---: | :---: | :---: |
| ![Lumber Camp](concept-art/lumber_camp_sheet.jpg) | ![Hunter Lodge](concept-art/hunter_lodge_sheet.jpg) | ![Iron Foundry](concept-art/iron_foundry_sheet.jpg) |
| Warehouse | Mist Arbor | Clicker Hauler |
| ![Warehouse](concept-art/warehouse_sheet.jpg) | ![Mist Arbor](concept-art/mist_arbor_sheet.jpg) | ![Clicker Hauler](concept-art/clicker_hauler_sheet.jpg) |

> [!NOTE]
> **Plot Coordinate Convention:** All building footprints are calibrated to the existing plot scaler in [`crossing/view.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/view.js#L134-L137) (`7.44 m` max horizontal X/Z span, local `+Z` faces the ring road toward the Heartwell/street per [`crossing/land.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/land.js#L1-L18) and [`crossing/heartwell/asset/forge.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/heartwell/asset/forge.js#L1)). Where raster concept labels contain minor AI typos or stylized heights, the specification cards below are authoritative for Codex Astra.

### 1.1 Lumber Camp (`lumber`)
![Lumber Camp 1:1 Concept Art Sheet](concept-art/lumber_camp_sheet.jpg)

| Attribute | Canonical Specification |
|---|---|
| **Footprint / Height** | `7.4 m × 7.4 m` plot envelope; dressed sandstone plinth `0.45 m`, main bay eaves `3.2 m`, clerestory ridge `4.9 m`, oxidized-copper exhaust stack `6.1 m`. |
| **HUD-Hidden Readability** | Open timber-framed saw bay facing `+Z`, heavy cantilevered log-receiving cradle on `-X`, conspicuous twin circular saws + brass flywheel, golden sawdust cyclone hopper, stacked sawn planks under lean-to on `+X`. |
| **Cargo Flow Anchors** | **IN (Logs — Clicker Hauler ONLY):** `(-3.4, 0.0, +2.0)` angled roller deck facing the road apron.<br>**OUT (Timber — Hauler/Wagon/Settler):** `(+3.2, 0.0, +1.8)` racked plank dispatch deck. |
| **Animated Sub-Parts** | 1. `saw_blade_a` & `saw_blade_b` (continuous X-axis spin when active)<br>2. `drive_flywheel` + belt cylinder (coupled to turbine steam torque)<br>3. `log_carriage` (slow reciprocating Z-slide during sawing)<br>4. `sawdust_mound` (tiered scale visibility based on active processing) |
| **Operational vs. Inactive** | **Active:** White-grey steam plume from `-X/-Z` stack, spinning saws, fine golden sawdust burst via `crossing/air.js`, warm cage lanterns + lit clerestory, live logs on cradle.<br>**Inactive / No Steam:** Cold stack, stationary blades, unlit interior lamps, empty rollers (hand-saw emergency fallback animates a single sawyer station at front edge). |
| **Nighttime Illumination** | Clerestory amber strip (`#ffc266`), 2 hanging deck cage lanterns pooling warm light across sawdust and wet timber planks, cool blue moonlight rim on corrugated roof ribs. |
| **Target Triangle Budget** | `2,400–3,000 tris` LOD0 · `1,100–1,400 tris` LOD1 (lite). |

### 1.2 Hunter Lodge (`hunter`)
![Hunter Lodge 1:1 Concept Art Sheet](concept-art/hunter_lodge_sheet.jpg)

| Attribute | Canonical Specification |
|---|---|
| **Footprint / Height** | `7.4 m × 7.4 m` plot envelope; dressed sandstone foundation `0.55 m`, awning ridge `3.6 m`, gabled clerestory `4.8 m`, dual smoke-oven chimney peak `6.3 m`. |
| **HUD-Hidden Readability** | Warm oxblood-and-cream striped suncloth awning sweeping over `+Z/+X`, hanging cured meats and sausage racks visible from the street, elevated game hoist with carcass on `-X`, twin brick-and-iron smoking stacks billowing warm wood smoke. |
| **Cargo Flow Anchors** | **IN (Raw Game — Settler Hunters):** `(-3.2, 0.0, +1.5)` timber game-receiving deck with swinging meat-hoist pulley (adjacent to existing split-rail game fence).<br>**OUT (Meals — Settler Carriers):** `(+1.6, 0.0, +3.6)` front dispatch steps with sealed ration crates. |
| **Animated Sub-Parts** | 1. `hoist_pulley` (gentle pendulum swing during game drop-off)<br>2. `smoke_damper_a/b` (hinged brass vent flaps cycling open when ovens burn)<br>3. `smoke_cowl` / `spit_wheel` (slow rotation when a cooking shift runs)<br>4. `meat_rack_fill` (tier visibility tied to `b.cooked` + active cooking batches) |
| **Operational vs. Inactive** | **Active:** Steady warm smoke curls from both chimneys, orange firebox glow behind iron grates, hanging meats visible under awning, active prep lantern.<br>**Inactive / Cold:** Shuttered vent flaps, bare racks, dark firebox, cold stacks (preserving existing `b.breach` broken-fence visual state on `+Z`). |
| **Nighttime Illumination** | Glowing amber hearth spilling across the front timber deck, warm backlit clerestory windows, paired porch cage lanterns illuminating stacked ration crates. |
| **Canonical Sheet Label Notes** | On the generated sheet, read *"Bisoatah"* as **Dispatch Bay (OUT: Meals)**, *"Meet-ktoist"* as **Meat-Hoist Pulley**, and *"Weethored Brass"* as **Weathered Brass (`#b58a3e`)**. |
| **Target Triangle Budget** | `2,200–2,800 tris` LOD0 · `1,000–1,300 tris` LOD1 (lite). |

### 1.3 Iron Foundry (`foundry`, proposed new building type)
![Iron Foundry 1:1 Concept Art Sheet](concept-art/iron_foundry_sheet.jpg)

| Attribute | Canonical Specification |
|---|---|
| **Footprint / Height** | `7.4 m × 7.4 m` plot envelope; scorched brick & sandstone apron `0.35 m`, central blast furnace crown `6.4 m`, ore hopper tower `4.1 m`, coolant quench tank `4.8 m`. |
| **HUD-Hidden Readability** | Tallest industrial silhouette after the Heartwell: riveted cylindrical blast furnace encircled by a brass air-blast tuyere ring, inclined ore conveyor hopper on `-X`, glowing molten pour spout & sand-cast molds at front-center, hazard-yellow jib crane over stacked ingot cooling racks on `+X`, electric-cyan quench sight-glass tank on `+X/-Z`. |
| **Cargo Flow Anchors** | **IN (Iron Ore + Coal Fuel — Clicker Hauler / Heavy Freight):** `(-3.4, 0.0, +0.4)` elevated ore/coal tipple hopper feeding inclined bucket conveyor.<br>**OUT (Iron Ingots — Hauler/Wagon/Settler):** `(+3.2, 0.0, +1.8)` jib-serviced ingot pallet apron.<br>**WATER IN (Coolant Pipe):** `(+2.8, 0.4, -2.8)` quench manifold collar. |
| **Animated Sub-Parts** | 1. `crucible_arm` (slow hydraulic tilt pouring molten metal during smelt cycle)<br>2. `blower_piston` (reciprocating vertical stroke driven by turbine torque)<br>3. `jib_boom` + `hook_block` (slow slewing arc between cooling rack & dispatch pallet)<br>4. `molten_launder` (vertex/emissive pulse `#ff6a1a` → `#ffbb44` when hot) |
| **Operational vs. Inactive** | **Active:** Blazing furnace hearth & pouring stream, dark heat-haze smoke plume + drifting ember sparks (via `crossing/air.js`), glowing stacked orange ingots cooling to dark iron, active cyan quench sight-glass.<br>**Inactive / Blackout:** Dark cold firebox, vertical upright crucible, grey cold ingots/empty racks, dimmed quench column, static piston. |
| **Nighttime Illumination** | Strongest dramatic contrast on the map: intense molten orange spill across the casting pit, cool cyan vertical glow from the rear quench column, amber safety cage lamps at hopper & jib base. |
| **Canonical Sheet Label Notes** | Read *"STONFIRERICK FOOTINGS"* as **Stone & Firebrick Footings**. Canonical palette swatches: **Dark Alloy `#2e2e33`**, **Scorched Brick `#736a5e`**, **Hazard Ochre `#d69a22`**, **Weathered Brass `#b58a3e`**, **Molten Orange `#ff6a1a`**, **Coolant Cyan `#62e8ff`**. |
| **Target Triangle Budget** | `2,600–3,200 tris` LOD0 · `1,200–1,500 tris` LOD1 (lite). |

### 1.4 Warehouse (`warehouse`)
![Warehouse 1:1 Concept Art Sheet](concept-art/warehouse_sheet.jpg)

| Attribute | Canonical Specification |
|---|---|
| **Footprint / Height** | `7.4 m × 7.4 m` plot envelope; dressed sandstone foundation `0.75 m` (raised dock height), eaves `3.8 m`, clerestory peak `5.6 m`, side steam drum stack `6.2 m`. |
| **HUD-Hidden Readability** | Broad barn-like gable with Almond Valley gear emblem, **dual loading docks** (ramped freight dock on `-X/+Z` + stepped porter dock on `+X/+Z`), prominent hazard-striped sliding barn doors opening onto organized interior material racks, exterior yellow slewing jib crane, compact side steam sorting drum. |
| **Cargo Flow Anchors** | **IN (Heavy Freight — Clicker Hauler / Wagon):** `(-2.8, 0.0, +3.6)` wide timber freight ramp aligned with jib boom swing.<br>**OUT (Finished Goods — Settlers / Wagons):** `(+2.6, 0.0, +3.5)` stepped porter dispatch apron.<br>*(Note: Level 2 "Freight Loft" upgrade swaps in a taller double-height clerestory & secondary rear crane rail.)* |
| **Animated Sub-Parts** | 1. `jib_crane` + `hoist_crate` (slewing Y-rotation & vertical hook cycle when loading/unloading)<br>2. `sliding_door_l/r` (open when active & stocked; slide partially closed when `b.draining` or idle)<br>3. `gantry_trolley` (optional LOD0 interior rail shuttle)<br>4. `steam_flywheel` (rotates only if equipped with optional saw/sorting annex and powered) |
| **Operational vs. Inactive** | **Active:** Doors open displaying color-coded bin racks (`timber`, `ingots`, `crates`, `coal`) whose visible tier meshes track `b.bins[k] / capacity(S, b, k)`; lit clerestory; gentle steam from side drum.<br>**Inactive / Draining:** Shuttered yellow barn doors, stowed crane hook, dark deck lanterns, tarp-covered pallets. |
| **Nighttime Illumination** | Full amber clerestory strip glowing like a harbor lighthouse along the ring street, paired with warm hanging cage lamps over both the freight ramp and porter steps. |
| **Canonical Sheet Label Notes** | On the top-down plan, read *"TIMEER"* as **Timber** and *"CGAL"* as **Coal**. Ignore the decorative corner emblem label *"SUMDOS STUDIO"*. |
| **Target Triangle Budget** | `2,200–2,800 tris` LOD0 · `1,000–1,300 tris` LOD1 (lite). |

### 1.5 Mist Arbor (`shade`)
![Mist Arbor 1:1 Concept Art Sheet](concept-art/mist_arbor_sheet.jpg)

| Attribute | Canonical Specification |
|---|---|
| **Footprint / Height** | `7.4 m × 7.4 m` octagonal pavilion (`17 m` cooling radius projected via Atlas overlay); stepped wet stone plinth `0.40 m`, outer post caps `3.1 m`, louver drum `4.4 m`, cupola spire `5.4 m` *(sheet side label reads 7.4 m; keep runtime height ≤ 5.4 m so nearby bunkhouses stay visible on phone portrait camera)*. |
| **HUD-Hidden Readability** | Immediately unmistakable **only non-rectangular civic canopy** in town: octagonal oxblood-and-cream striped suncloth sails, 8 radial oxidized-copper overhead mist pipes, glowing central electric-cyan water column, cool visible vapor curtain, wet dark flagstones, wooden rest benches underneath. |
| **Cargo Flow Anchors** | **WATER IN (Curb Pipe Main from Water Tower ≤ 26 m):** `(0.0, 0.25, +3.6)` brass intake riser connecting cleanly into `crossing/landmarks.js:mistLines()`.<br>**No Freight Dock:** Passive occupant cooling pavilion. |
| **Animated Sub-Parts** | 1. `atomizer_fan` (spinning brass turbine-fan inside upper louver drum)<br>2. `sight_glass_core` (vertical cyan scale/pulse reflecting linked Water Tower pressure)<br>3. `mist_plumes` (8 downward billowing cyan-white sprite cones via `crossing/air.js` when `heat > 0.12 && towerWet`)<br>4. Subtle UV/vertex breeze ripple on canopy valances |
| **Operational vs. Inactive** | **Active (Connected + Water > Threshold + Hot):** Glowing electric-cyan core, soft downward mist veil, darkened glossy wet flagstones.<br>**Inactive / Dry / Disconnected:** Unlit glass cylinder, dry matte flagstones, zero mist sprites, amber-red dry indicator light at pedestal intake valve. |
| **Nighttime Illumination** | Signature **cool-vs-warm contrast**: soft electric-cyan mist column illuminating the underside of the oxblood canvas, framed by warm amber post lanterns at the eight sandstone piers. |
| **Canonical Sheet Label Notes** | Oxidized Copper swatch hex is `#a36036` (warm copper pipe) / `#7a4a36` (rusted tin/patina). |
| **Target Triangle Budget** | `1,800–2,400 tris` LOD0 · `900–1,200 tris` LOD1 (lite). |

### 1.6 Clicker Hauler (Dedicated Freight Class — `rig: 'hauling'`)
![Clicker Hauler 1:1 Concept Art Sheet](concept-art/clicker_hauler_sheet.jpg)

| Attribute | Canonical Specification |
|---|---|
| **Physical Envelope** | `~6.5 m` long × `~4.4 m` wide leg stance × `~4.6 m` tall with stacked logs (scaled to match `src/clickerModel.js` `SCALE = 2.1` × `view.js` `1.49` runtime rig factor; sheet front height tick reads *"1.7m"* as a stray reference — **true height is ~2.7× a 1.7 m human handler**). |
| **HUD-Hidden Readability** | Low-slung armored cab forward, **flat dorsal cargo spine instead of a swinging crane boom**, wide four-leg industrial stance, twin rear exhaust stacks, unmistakably carrying **full-scale cargo visible from default zoom** (logs / ore mound / crates / cyan cistern). |
| **Cargo Envelope & Quick-Lock Beds** | Standardized dorsal rail (`x ∈ [-0.85, 0.85], z ∈ [-1.6, +1.0], y = 1.32` in pre-scale Clicker space, aligned with `crossing/fleet.js:84-91`):<br>1. **Log Bunk Rack (`bed: 'logs'`):** Chained timber bunks with stake pockets — **exclusive carrier for raw logs from groves**<br>2. **Ore / Coal Tipping Hopper (`bed: 'hopper'`):** Angled yellow/alloy dump tub with rear hydraulic tipping rams<br>3. **Bulk Crate Flatbed (`bed: 'crates'`):** Strapped timber pallets for processed timber/parts/meals<br>4. **Water Cistern Module (`bed: 'cistern'`):** Pressurized riveted tank with glowing cyan sight glass for unpiped Water Tower / Foundry refills |
| **Animated Sub-Parts** | 1. 4× articulated thigh/shin hydraulic legs (reuse `poseMasterClicker()` gait phase)<br>2. `hopper_bed` rear tipping ram pivot (tilts ~38° during unload at IN dock)<br>3. `dorsal_locks` (mechanical clamp pins seated when `pack` loaded)<br>4. Rear twin exhaust steam puffs (`crossing/air.js`) scaled by cargo load |
| **Operational vs. Inactive** | **Active / Loaded:** Standing tall on braced pistons, warm amber cab headlight bar glowing, steam venting from twin stacks, cargo bed visually filled proportional to `pack.n / maxLoad`.<br>**Inactive / Broken / Crouched:** Body dropped `-0.22 m` (`poseMasterClicker`), forward pitch `+0.07 rad`, cab lights dark, red fault beacon/sparking exhaust if `c.broken`. |
| **Nighttime Illumination** | Bright warm amber headlight bar projecting a subtle additive ground beam cone forward, red/amber rear clearance markers, subtle cyan aether-core side sight-glass on the armored chassis. |
| **Canonical Sheet Label Notes** | Canonical palette swatches: **Dark Alloy `#2e2e33`**, **Hazard Ochre `#d69a22`**, **Weathered Brass `#b58a3e`**, **Oxidized Steel `#7a4a36`**, **Aether Cyan `#62e8ff`**, **Seasoned Timber `#8f5d38`**. |
| **Target Triangle Budget** | Chassis: `2,400–3,600 tris` LOD0 · Swappable Cargo Beds: `350–700 tris` each. |

---

## 2. Consistent Visual Design Guidelines (*Ashes × Aether* Bible)

### 2.1 Master Color & Material Calibration

Calibrated directly against [`docs/ART_DIRECTION.md`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/docs/ART_DIRECTION.md#L7-L24) and [`crossing/heartwell/asset/finishes.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/heartwell/asset/finishes.js#L4-L21) so new models sit seamlessly beside the Heartwell hero asset.

| Material Role | Hex (`sRGB`) | Metalness | Roughness | Edge Wear | Strict Semantic Rule |
|---|---|---|---|---|---|
| **Dressed Sandstone / Plinth** | `#9a8f80` / `#736a5e` | `0.07` | `0.84` | `0.60` | Grounding footings, aprons, viaduct piers. Anchors every building to red valley dust (`#8a694f`). |
| **Seasoned Desert Timber** | `#8f5d38` / `#5c3a24` | `0.05` | `0.78` | `0.35` | Framing, decks, loading ramps, crates, log racks. Plank highlights `#a87748`. |
| **Dark Riveted Alloy** | `#2e2e33` / `#4a4b52` | `0.65` | `0.48` | `0.24` | Heavy industrial shells, blast furnace, Clicker joints, machinery housings. |
| **Oxidized Copper / Rust Tin** | `#a36036` / `#7a4a36` | `0.62–0.78` | `0.35–0.56` | `0.38–0.70` | Corrugated roofs, steam stacks, water-distribution pipes (Mist Arbor & towers). |
| **Weathered Brass** | `#b58a3e` / `#d19344` | `0.82` | `0.32` | `0.40` | Valves, pressure gauges, damper flaps, gear collars, turnbuckles, mist emitters. |
| **Hazard Ochre-Yellow** | `#d69a22` / `#ffbd4e` | `0.47` | `0.44` | `0.92` | **Reserved for:** moving machinery, cranes, sliding dock doors, Clicker armor, safety striping, Heartwell crest. |
| **Aether / Water Cyan** | `#2596b8` / `#62e8ff` | `0.10` | `0.15` | `0.00` | **STRICTLY reserved for:** water, aqueduct mains, sight glasses, mist vapor, Heartwell coolant. Never paint solid masonry cyan. |
| **Warm Lamp / Hearth Amber** | `#ffc266` | Emissive | — | — | **Reserved for:** clerestory windows, cage lanterns, Clicker headlights, street lamps, domestic warmth. |
| **Molten Heat Orange** | `#ff6a1a` → `#ffbb44` | Emissive | — | — | **STRICTLY reserved for:** Iron Foundry furnace throat, molten pour, cooling ingots, active firebox grates. |
| **Oxblood Canvas** | `#6b1a12` | `0.05` | `0.85` | `0.30` | **Reserved for:** civic banners, Hunter Lodge awnings, Mist Arbor shade sails. |

### 2.2 Heartwell-Tier Architectural Grammar

Every structure must honor three unmistakable vertical strata and functional storytelling rules:

1. **Stratum 1 — Grounded Plinth (`0.0–0.6 m`):** Dressed sandstone base with darkened trodden apron (`ground.js` settlement mask), corner anchor bolts, and explicit stepped/ramped entry facing `+Z` (street). No floating walls or ungrounded props.
2. **Stratum 2 — Exposed Working Bay (`0.6–3.8 m`):** Open or half-open front/side timber-and-alloy bays so **machinery, workers, and live stock piles remain legible from the default 3/4 camera**. Solid blind walls are banned on primary facades.
3. **Stratum 3 — Functional Crown (`3.8–6.8 m`):** Corrugated oxidized-copper/rust roof ribs, backlit clerestory monitor strip (primary nighttime identity!), riveted stacks, jib cranes, or louver domes creating a **unique skyline silhouette** from every orbit angle.
4. **Functional Pipe Rule:** Every pipe must visibly start and terminate at real hardware (boiler → drive drum, intake → filter tank, tower riser → curb main → arbor pedestal). No decorative dead-end pipes.
5. **Truthful Inventory Storytelling:** Input cradles (`b.yard`) and output racks (`b.bay` / `b.bins`) must visibly fill and empty in discrete quantized tiers (4–5 levels, matching [`crossing/fieldModels.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/fieldModels.js#L175-L187) and [`crossing/siteMachines.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/siteMachines.js#L118-L128)) so players read bottlenecks visually without opening a sheet.

### 2.3 Lighting, Atmosphere & Time-of-Day Behavior

All new assets must obey [`crossing/view.js:illuminate()`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/view.js#L330-L356) (no post-processing bloom passes on iPhone):

- **Day:** Warm key light (`#ffc384`→`#ffe6bc`), pale blue-violet sky ambient, light valley haze; subtle dust contrast on corrugated roofs.
- **Golden Hour (17:00–19:00, signature look):** Low raking orange key casting long shadows across the ring streets; clerestory windows and cage lanterns ramp up early via `U.uGlow`.
- **Night:** Deep slate-blue moonlight (`#39354d` fog, `#b0ceff` key); `U.uGlow` rises to `2.56` driving emissive window/lantern/furnace/sight-glass readability **with zero extra dynamic lights**. Warm pools stay painted on the ground mask + additive sprite halos via `crossing/air.js`.
- **Double Noon:** Overhead bleached zenith key, elevated dust/heat haze; cyan Mist Arbor plumes and dark oxblood shade canopies become the highest-contrast oasis anchors in town.
- **Dust Storm (`S.dust > 0.08`):** Key intensity drops by up to `78%`; amber cage lanterns and molten/cyan cores cut through fog as spatial navigation beacons.

### 2.4 iPhone-First Silhouette & Readability Rules (`390×844` / `430×932`)

- **Minimum Structural Member Thickness:** `≥ 0.12 m` for structural beams, crane booms, pipes, and railings; thinner rods alias and shimmer when DPR scales down (`0.64×–1.1×` on mobile hysteresis in [`crossing/view.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/view.js#L87-L101)).
- **Top-Down Distinction:** In Map/Overhead mode, roofs must read apart immediately:
  - *Lumber Camp:* Asymmetrical gable + exposed `-X` log cradle + `+X` plank lean-to
  - *Hunter Lodge:* Warm striped awning projection + twin chimney caps
  - *Iron Foundry:* Circular dark furnace crown + glowing orange tap pit + cyan rear tank
  - *Warehouse:* Broad double-pitched barn + wide front ramp + yellow jib line
  - *Mist Arbor:* Octagonal oxblood-and-cream pinwheel
  - *Clicker Hauler:* Wide X-leg footprint + solid rectangular cargo bed

---

## 3. Economic Systems Audit (`main`: `4141057` Baseline vs. Current `2c9002c`)

### 3.1 Evolution Since `4141057`

| Feature | State at `4141057` | Current State on `main` (`2c9002c`) | Remaining Gap |
|---|---|---|---|
| **Wild Game → Meals** | Instant food deposit on hunter return | **Fixed (`2df4920`):** Hunters carry `pack.game`, return to linked lodge (`fields.js:299-310`), cook as `Lodge cook` (`n / 6` hrs), then haul meals to storage. | No oven slot cap, no fuel burn, hunter leaves field for entire cook time, no spoilage/cooling interaction. |
| **Logs from Groves** | Settlers carried timber straight out of groves | **Fixed (`2c9002c`):** Settlers never carry logs (`fields.js:218-241`). Cutters stack up to `36` logs at grove (`f.bay`). Starter `hauling` Clicker added once via `S.freightVersion = 1` (`game.js:46-51`). | Raw logs still share key `'wood'`. Hauler bypasses Lumber Camp and dumps logs into ANY storage `yard`. Heavy ore/coal still carried on foot by settlers. |
| **Raw → Finished Processing** | Raw loads deposited directly into `S.res[key]` | **Partial (`2c9002c`):** `stores.js`/`fields.js:311-322` place raw deliveries into `drop.yard[kind]`, processed by `industry.js:210-227` `processYards()`. | `processYards()` runs **magically inside ANY storehouse, Heartwell, or water tower** with zero staffing, zero fuel, zero water, and 1:1 yield! |

### 3.2 Remaining Production Shortcuts & Code Citations

1. **Unstaffed Universal Storage Processing ([`crossing/industry.js:210-227`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/industry.js#L210-L227))**
   - `processYards()` iterates over `[...sim.stores, ...sim.relays]` (including Heartwell, Storehouses, Water Towers, and unpowered Satellite Relays!) and converts raw `wood`, `metal`, `scrap`, `coal`, `spring`, and `crops` into finished bins at **`9 × b.lv`/hr** (`14 × b.lv`/hr for crops) with **zero staff, zero fuel, zero water/coolant, and 1:1 conversion**.
   - Even during a total blackout (`!powered(S)`), `wood` and `coal` still convert at `1/hr` at *every* storage bin rather than at a staffed camp/pithead.
   - Because `watertower` is included in `sim.stores` (`stores.js:18`), spring water can even be routed into a tower yard, though it has no physical filtration equipment.

2. **Passive Aura Extraction Buildings ([`crossing/fields.js:89-95`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/fields.js#L89-L95), [`crossing/book.js:15-18`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/book.js#L15-L18))**
   - `lumber` (Timber Camp) and `mine` (Pithead) do **not** receive or transform raw materials—they act solely as a `+25%` (`lv 1`) / `+75%` (`lv 2`) extraction multiplier aura (`faceBonus()`) for deposits within `reach = 34 m`.
   - Cutters/Clickers never actually deliver raw logs to the Lumber Camp saw floor or raw ore to a smelter/washery.

3. **Missing Dedicated Processing Facilities**
   - **No Iron Foundry:** Iron ore becomes finished `metal` (`Iron`) inside generic warehouse yards with no coal fuel burn, no blast furnace heat, and no cooling water. The existing `fabrication` building (*Clicker foundry*, `book.js:24`) only assembles Clicker frames (`industry.js:241-249`).
   - **No Reclamation Workshop:** `scrap` converts 1:1 to `metal` in storage yards. The existing `reclaim` building (*Reclaimer*, `book.js:25`, `industry.js:292`) is a greywater consumption discount aura (`-25%` per crew up to `-42%`), not a scrap metal facility.
   - **No Dedicated Kitchen for Crops:** Crops harvested from `farm` go to generic storage yards (`pickUp()`, `fields.js:286-293`) and turn into `food` with zero cooks or fuel. `market` (*Commons*) cooks do not process farm crops.
   - **No Coal Processing / Breaker Facility:** Raw coal turns into boiler-ready `coal` inside generic storage yards with zero screening/washing machinery or dust/water coupling.

4. **Binary, Distance-Free Turbine Power ([`crossing/industry.js:207-209`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/industry.js#L207-L209), [`crossing/fields.js:207`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/fields.js#L207))**
   - `powered(S)` is a global boolean: `S.machine.fuel !== 0 && (!S.hw.broken.turA || !S.hw.broken.turB)`.
   - There is **zero torque/wattage load budget** (running 10 mills, 5 automated mines, 6 storehouse yards, and 4 pumps consumes the exact same power as running 1 saw).
   - **Zero distance or grid constraint:** A turbine at plot `0` instantaneously powers automated borers, mills, and `b.yard` processors at satellite basins **188 m away** across broken/unbridged passes!
   - `workshop`, `medical`, `fabrication`, `reclaim`, and `watertower` require zero turbine power.

5. **Global Teleporting Water & Instant Stock Deductions ([`crossing/stores.js:49-71`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/stores.js#L49-L71), [`crossing/industry.js:189,201,265,300`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/industry.js#L189))**
   - **Water Towers (`180` cap):** Fill via global `adjustBins()` (`stores.js:49-62`) without any physical pipe from the Heartwell or tanker haul.
   - **Mist Arbors (`industry.js:300`):** Deduct `3 water / hot day` from global `S.res.water` rather than draining their linked `b.tower` tank—meaning a tower can read `180/180` while Mist Arbors drain the Heartwell basin.
   - **Manual Spring Water (`fields.js:14,311-322`):** Water hauled from a spring enters `drop.yard.spring` and converts to clean drinking water at storage **bypassing Heartwell filtration capacity and `hw.clog` screen fouling** (`industry.js:157`).
   - **Instant Global Consumes/Credits:** Boiler fuel (`industry.js:128-132`), workshop crafting (`industry.js:201`), construction payments (`projects.js:33-35`), and railway trade deliveries (`seasons.js:19-20`) read/write global `S.res` without courier haul.

6. **Heavy Freight & Settler Log-Hauling Edge Cases ([`crossing/fields.js:218-241`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/fields.js#L218-L241), [`crossing/frontier.js:62-78`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/frontier.js#L62-L78))**
   - Settlers are correctly blocked from lifting logs at groves (`driver = a.rig === 'master' || a.rig === 'hauling'`).
   - **However:**
     - If a player switches the starter Hauler to another rig or it breaks (`c.broken`), the entire settlement’s timber economy halts with no automatic repair priority unless the player notices the adviser hint (`adviser.js:17-19`).
     - Heavy `iron ore` (`metal`) and `coal` are **still carried manually by settlers** on foot (`fields.js:254-273`).
     - Finished `wood` shares the `'wood'` resource key with raw `logs` in `inTransit` accounting (`fields.js:126-130`), making capacity checks (`hasRoom()`) couple raw backlog against finished timber space.
     - Legacy `frontier.js:62-78` `collect()`/`unload()` functions still reference raw `logs`/`ore` loads straight into `S.stocks[key]` (bypassing yards if ever triggered).

7. **Starting Resources & Progression Bottlenecks ([`crossing/game.js:29-40`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/game.js#L29-L40), [`crossing/land.js:101-104`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/land.js#L101-L104))**
   - **Day 1 Snapshot (Paused at 06:15):** `24` residents, `20` beds (`4` unhoused sleeping rough!), `18` water (less than 0.75 days at baseline `25.9/day` consumption!), `78` meals (~3.25 days), `106` timber, `40` metal, `10` parts, `32` coal, `turA` broken (`0%`), `turB` at `69%`, `1` Master Clicker + `1` automatic Hauler Clicker (added by `freightVersion = 1`).
   - **Critical Bottleneck #1 (Day 1–2 Water & Parts Trap):** West turbine (`turA`) eats `5` of `10` starting parts to repair. Until repaired, single-turbine pressure runs at `0.34×` (`industry.js:150`). Spending parts early on a farm (`2`) + watertower (`3`) + repair (`5`) leaves `0` spare parts for `turB` wear or Clicker breakdowns.
   - **Critical Bottleneck #2 (Day 16–20 Double Noon Cliff):** Heat stress spikes `water` consumption up to `2×` (`1.08 + heat * 1.03` per resident in `industry.js:294`) and triggers `sick` spikes if the player hasn't built a Bunkhouse + Water Tower + Mist Arbor.
   - **Critical Bottleneck #3 (Day 48+ Year 2 Aquifer Collapse):** Recharge decays by `5.2%` per day past Day 48 up to `-96%` (`industry.js:151-154`) plus `3.3%/day` passive drain, forcing frontier spring mains before Year 2 mid-summer.

8. **Automation & Satellite Settlement Gaps ([`crossing/transport.js:65-117`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/transport.js#L65-L117), [`crossing/fields.js:160-214`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/fields.js#L160-L214))**
   - Satellite wagons (`28` cap unpaved / `56` cap with Tow Rails) haul **finished bins** from `b.bins` to town—because unpowered remote basins magically process raw ore/coal/logs inside `b.yard` using the Heartwell's global `powered(S)` boolean!
   - A broken basin crossing (`r.integrity <= 0`) strands workers, Clickers, and wagons cleanly (`land.js:206-209`), but does not currently display a clear supply-interruption dependency chain linking the broken bridge to stalled downstream processors.

---

## 4. Recommended Physically Consistent Production Chains & Diagrams

### 4.1 Five Physical Conservation Laws (Target State)

1. **Strict Inventory Separation:** Raw materials (`logs`, `game`, `iron_ore`, `scrap`, `crops`, `raw_coal`, `groundwater`) live exclusively in **deposit bays, carrier packs, or processor IN aprons (`b.inBay`)**. They are **never** spendable directly and never share storage slots with finished goods (`timber`, `meals`, `iron`, `metal`/`parts`, `coal_fuel`, `water`).
2. **Settler Log Prohibition (Hard Rule):** Settlers **cannot lift, carry, drain, or transfer raw logs under any code path.** Only **Clicker Haulers** (with `bed: 'logs'`), a **Master Clicker** posted to a grove, or a **Tow-Rail Freight Wagon** may move logs. Heavy bulk `iron_ore` and `raw_coal` also strongly prefer / require Clicker Haulers or freight carts once ≥2 Haulers are active.
3. **Processor Ownership:** Every conversion happens **only inside a matching physical processor** (or explicitly upgraded Warehouse annex) — never inside generic storage bins or water towers.
4. **Input → Work → Utility → Output Loop:** A processor advances its batch **only** when `(a)` physical input exists in `b.inBay`, `(b)` required crew or automation module is present, `(c)` required steam torque / fuel / coolant water is available, and `(d)` `b.outBay < bayCap`.
5. **Local Tank & Torque Accounting:** Water Towers buffer real pumped/piped/tankered water, Mist Arbors draw from their linked tower, and powered machinery draws from a real Heartwell **Steam Torque** budget.

### 4.2 Diagram A — Complete Settlement Production & Logistics Network

```mermaid
flowchart LR
  subgraph Extract["Extraction Sites (Physical Bays)"]
    G["Juniper Grove / Forest\n(logs bay: 36)"]
    H["Pronghorn Flats\n(wild game)"]
    IM["Iron Seam / Quarry\n(iron_ore bay)"]
    SC["Broken Siding / Rail Salvage\n(scrap bay)"]
    TF["Terrace Farm\n(crops bay · water req.)"]
    CM["Coal Seam\n(raw_coal bay)"]
    AQ["Aquifer / Frontier Springs\n(groundwater)"]
  end

  subgraph Heavy["Heavy & Light Freight"]
    CH_L["Clicker Hauler\n(Log Bunk Rack — EXCLUSIVE)"]
    CH_O["Clicker Hauler / Wagon\n(Ore / Coal Hopper)"]
    SET["Settler Carrier\n(Light packs only · NO LOGS)"]
    PIPE["Pressure Mains / Tanker"]
  end

  subgraph Process["Dedicated Processing Facilities"]
    LC["Lumber Camp\n(or Equipped Warehouse Saw Annex)\nTorque · Sawyers · Hand-saw fallback"]
    HL["Hunter Lodge\nPrep · Smokehouse · Hearth\nFuel · Rotating/Dedicated Cook"]
    IF["Iron Foundry\nBlast Furnace · Tuyeres\nTorque · Coal · Coolant Water"]
    RW["Reclamation Workshop\n(Standalone plot · Scrap Torch & Sorting)\nTorque · Fuel · Tinker Crew"]
    KI["Commons / Mess Kitchen\n(or Warehouse Kitchen Annex)\nFuel · Clean Water · Cooks"]
    CP["Coal Processing / Pithead Washery\n(Breaker & Screens)\nTorque · Hand-screen fallback"]
    PU["Heartwell Purification Silos\n/ Reclaimer / Spring Filter\nTorque · Screens · Backwash"]
  end

  subgraph Store["Finished Storage & Distribution"]
    WH["Warehouse / Heartwell Shed\n(timber · iron · metal · meals · coal · parts)"]
    WT["Water Towers\n(180 clean water tank)"]
    MA["Mist Arbor\n(17 m cooling · 3 water/hot day)"]
    WS["Workshop & Clicker Foundry\n(Parts & New Clicker Frames)"]
    BL["Heartwell Boiler & Turbines\n(Steam Torque + Electrical Bus)"]
    GEN["Satellite Mini Coal Generator\n(~0.65× Heartwell Boiler · +50 Steam Torque)"]
    TR["Tow Rails (haulways)\n(Electrical Bus & 56-cap Rail Traction)"]
  end

  G -->|"logs ONLY"| CH_L --> LC -->|"timber"| WH
  H -->|"raw game"| SET --> HL -->|"meals"| WH
  IM -->|"iron_ore"| CH_O --> IF -->|"iron"| WH
  SC -->|"scrap"| SET --> RW -->|"metal"| WH
  TF -->|"crops"| SET --> KI -->|"meals"| WH
  CM -->|"raw_coal"| CH_O --> CP -->|"coal_fuel"| WH
  AQ -->|"groundwater"| PIPE --> PU -->|"clean water"| WT

  WH -->|"coal_fuel (backup: timber)"| BL
  WH -->|"iron + timber"| WS -->|"parts / Clickers"| WH
  WT -->|"curb pipe ≤26m"| MA
  WT -.->|"coolant"| IF
  WT -.->|"irrigation"| TF
  BL -.->|"Steam Torque"| LC & IF & RW & CP & PU & WS
  BL -.->|"Electrical Bus"| TR
  GEN -.->|"Local Steam Torque\n(washout resilient)"| CP & LC & IF
```

### 4.3 Diagram B — Heavy Freight Separation (Clicker-Exclusive vs. Settler Haul)

```mermaid
flowchart LR
  subgraph Grove["Grove (Raw Logs)"]
    CUT["Cutters / Harvester Clicker\n(Fell & stack logs · NEVER carry)"] --> BAY["Log Stack Bay\n(max 36 logs)"]
  end
  subgraph ClickerOnly["Clicker-Exclusive Heavy Lane"]
    HAUL["Clicker Hauler / Master\n(Log Bunk Rack · 40–56 cap)"]
    ORE_HAUL["Clicker Hauler / Wagon\n(Hopper Bed · Ore & Bulk Coal)"]
  end
  subgraph SettlerLane["Settler Light-Pack Lane"]
    PACK["Settler Porters & Hunters\n(Game · Crops · Meals · Parts · Scrap)"]
  end
  subgraph Yards["Processing IN Docks"]
    SAW["Lumber Camp IN\n(-X Roller Deck)"]
    FND["Iron Foundry IN\n(-X Ore/Coal Hopper)"]
    KIT["Hunter Lodge / Kitchen IN"]
    REC["Reclamation Shop IN"]
  end

  BAY -->|"Enforced Lock:\nsettlerBlocked=true"| HAUL --> SAW
  ORE_HAUL --> FND
  PACK --> KIT & REC
```

### 4.4 Detailed Production Chain Specifications

| Raw Material | Processing Destination | Inputs & Utilities | Conversion Ratio & Throughput | Finished Resource | Blackout / Emergency Recovery |
|---|---|---|---|---|---|
| **Wild game** | **Hunter Lodge** (`hunter`) | Raw game + `0.15` timber/coal fuel per meal batch + cook shift (max `2` concurrent oven slots) | `1.0` game → `1.15` cured/smoked meals (`6 meals/hr` per cook, `9/hr` lv 2) | **Meals** (`food`) | Hearth ovens run on wood/coal without turbine torque (unblocked during blackout). |
| **Logs** *(Clicker-only haul)* | **Lumber Camp** (`lumber`) *or* **Warehouse w/ Saw Annex** | Raw logs + `12` Steam Torque + sawyer crew (or auto-mill upgrade) | `1.0` log → `1.2` timber planks (`10/hr` powered; `1.5/hr` hand-saw) | **Timber** (`wood`) | **Guaranteed cold-start:** Hand-saw bench at Lumber Camp produces `1.5 timber/hr` with zero steam so a dead boiler can always be refueled. |
| **Iron ore** | **Iron Foundry** (`foundry`, standalone) | `1.0` iron ore + `0.35` coal fuel + `0.25` coolant water + `20` Steam Torque + `2` smelters | `1.25` ore → `1.0` iron ingot (`6/hr` lv 1, `9/hr` lv 2) | **Iron** (`iron`) | Halts cleanly during blackout or coolant dry-out; retains in-progress crucible heat for `4 hrs` so brief outages don't waste ore. |
| **Scrap** | **Reclamation Workshop** (`salvage`, standalone; `{wood: 28, metal: 8, parts: 0}`) | `1.0` scrap + `0.15` coal/timber + `10` Steam Torque + `2` tinkers | `1.25` scrap → `1.0` metal + `5%` bonus spare part recovery (`5/hr`) | **Metal** (`metal`) | Cold-hammer sorting works at `1/hr` unpowered for emergency repairs. Build cost requires `0` parts to prevent iron/parts deadlocks. |
| **Crops** | **Kitchen** (`market` Commons kitchen *or* Warehouse Kitchen Annex) | `1.0` crops + `0.2` clean water + `0.1` fuel + `1` cook (`8` Steam Torque optional for pressure kettles) | `1.0` crop → `1.25` cooked meals (`14/hr` powered kettle, `6/hr` wood fire) | **Meals** (`food`) | Wood-fire cooking works at `6/hr` during blackout. |
| **Coal** | **Coal Processing / Pithead Washery** (`mine` annex) | Raw coal + `10` Steam Torque + `0.1` wash water (reduces screen dust) + `1` crew | `1.0` raw coal → `1.0` processed fuel (`10/hr` powered, `1.5/hr` hand screen) | **Fuel** (`coal`) | **Guaranteed cold-start:** Hand breaker screen produces `1.5 fuel/hr` with zero torque. |
| **Groundwater** | **Heartwell Purification Silos** / **Reclaimer** / **Spring Filter** | Raw aquifer/spring water + `18` Steam Torque + screen maintenance (`hw.clog`) | `1.0` raw → `0.95` clean water (backwash consumes `12` water to clear `hw.clog`) | **Clean Water** (`water`) | Single turbine carries purifier at reduced lift (`0.34×` pressure); frontier springs feed via gravity mains when piped. |
| *(Downstream)* **Iron + Metal + Timber** | **Workshop** (`workshop`) | `1.0` iron/metal + `0.5` timber + `10` Steam Torque + engineers | `6` parts / full shift (`12 hr`), or research priority | **Parts** (`parts`) | Critical bottleneck: preserve starter parts buffer (see below). |

### 4.5 Starting Resources & Progression Rebalance Recommendations

To keep Day 1 solvable and enjoyable once physical chains replace magical yard processing:

- **Pre-processed Day 1 Buffer:** Keep starting stocks explicitly labeled as *finished* (`106` timber, `32` coal fuel, `78` meals, `40` iron/metal, **`14` parts**, `18` clean water) — giving a **~2.5-day timber/fuel runway** and **~3.25-day meal runway** while the starter Clicker Hauler visibly completes its first `Juniper Hollow → Lumber Camp → Warehouse` loop.
- **Starting Equipment Placement:** Start with Plot `13` (`lumber`) containing `12` stacked pre-cut logs in its receiving bay (`inBay`) so players can watch the Lumber Camp saw blade spin and sawdust blow immediately on unpausing!
- **Locked Day 1–4 Parts Balance (Informed Decision):** Keep universal repair cost **`patchCost = {parts: 5}`** intact (preserving mid/late-game maintenance tension and the 7-part Keeper threshold in *Valley Life*), raise starting `res.parts` from `10` → **`14`**, set `foundry` build cost to **`{wood: 36, metal: 14, parts: 2}`**, and set `salvage` build cost to **`{wood: 28, metal: 8, parts: 0}`**. Exact Day 1–4 parts math:
  `14` starting − `5` (`turA` repair) − `2` (`farm`) − `2` (`medical`) − `2` (`irrigation` research) − `2` (`foundry`) = **`1` spare part buffer** remaining before `workshop` finishes its first research and starts forging `6` parts/shift. If iron/parts ever hit `0`, `salvage` (`0` parts) keeps Broken Siding's `74` scrap permanently reachable as an anti-deadlock escape valve.
- **Tandem Satellite Basin Power:** Separate heavy mechanical/thermal steam from electrical/traction power so the two systems work **in tandem**:
  - **Local Mini Coal Generator (`generator`):** Reuses the modular Heartwell boiler (`boilers` in `crossing/heartwell/asset/vessels.js`) at **`~0.65×` scale** on a standalone basin plot. Burns local basin coal (timber backup) to deliver **`+50` local Steam Torque** for Pitheads, Borers, Lumber Mills, and Iron Foundry blowers — staying operational offline even during bridge washouts.
  - **Tow Rails (`haulways`):** Dedicated **electrical distribution & heavy traction** infrastructure along upgraded passes (`r.paved`). Delivers Heartwell electrical power for electrified tow-rail traction (`56`-unit wagons & `3.35×` speed), basin/dock lighting, precision electric drives, and pump/reclaimer motors. Hand-worked seams + Freight Wagons carrying *raw* loads back to town remain available before either system is built.

---

## 5. Infrastructure Dependency Matrix

> **Locked Two-Layer Tandem Power Model (iPhone-Friendly):**  
> Healthy Heartwell turbine = **`100` Steam Torque each** (`200` total; `+18%` per turbine upgrade; `×1.52` on Overdrive). At Day 1 (`turA` stalled, `turB` at `69%`), only **`69–100` torque** is live—forcing immediate intuitive choices before repairing the west wheel. In satellite basins, **mechanical/thermal Steam Torque** comes from the standalone **Mini Coal Generator (`generator`, ~0.65× Heartwell boiler, `+50` local torque)** while **electrical & heavy traction** loads travel along **Tow Rails (`haulways`)** from the Heartwell electrical bus. Never bury power in spreadsheets; show one clean brass gauge (`Steam`) paired with a compact amber bolt indicator (`Grid`).

| Structure | Steam Torque (Mech/Thermal) | Electrical Load (Tow Rails / Grid) | Water / Cooling | Fuel | Staffing | Freight Class | Storage / Bay Cap | Maint. (Parts) | Outage / Fault Behavior | HUD-Hidden Visual Cue |
|---|---|---|---|---|---|---|---|---|---|---|
| **Heartwell** (`heartwell`) | **Generates 2×100** | **Feeds Tow-Rail Grid** | Aquifer + Purification (`72+25/lv`) | Coal first, timber backup (`5.6/d`, `3.75` gov.) | `4` Well Keepers | Accepts all finished + raw fuel | `170+160/lv` water + central shed | High (`turA`/`turB` wear) | Single wheel = purifier OK, `0.34×` lift. Both stalled = blackout. | Twin spinning wheels, cyan shaft, steam stacks, red smoke/sparks if seized |
| **Mini Coal Generator** (`generator`, ~0.65× Heartwell boiler) | **Generates `+50` local** | `0` *(islanded steam)* | Minimal (`0.2/hr` boiler) | Local basin coal (timber backup) | `1` Tender | **IN: Coal/Timber** | `24` fuel bunker | Low (`1/12d`) | **Washout resilient:** stays online offline when bridge/rail cuts out. | Compact twin-vessel Heartwell boiler, amber firebox grate, local steam plume |
| **Tow Rails** (`haulways` · `r.paved` pass) | `0` | **Delivers Grid + `56`-cap traction** | None | None *(Heartwell bus)* | `0` | **Heavy Wagon (`56` cap, `3.35×` speed)** | — | Bridge/road wear | Washout (`integrity <= 0`) cuts electrical bus + halts rail wagons. | Raised railbed with brass overhead/side contact insulators & dock lights |
| **Lumber Camp** (`lumber`) | `12` (auto-mill `+6`) | `2` *(lights/controls)* | None | None *(steam fed)* | `2–4` Sawyers *(or Mill)* | **IN: Clicker ONLY** · OUT: Both | `24` inBay / `24` outBay | Low (`1/10d`) | **Hand-saw fallback** (`1.5/hr`) keeps boiler restartable. | Twin circular saws, sawdust plume, log rack fill, plank stack fill |
| **Hunter Lodge** (`hunter`) | `0` *(hearth)* | `0` *(lanterns)* | Minimal (`0.2/batch`) | `0.15` wood/coal per batch | `2–4` Hunters (rot. cook) | **IN/OUT: Settler** | `16` raw game / `20` cooked | Very Low | Halts only if fuel `0` or ovens full (`2` slots). | Chimney smoke, glowing firebox, hanging cured meats, intact/broken fence |
| **Iron Foundry** (`foundry`, standalone) | `20` *(blower)* | `4` *(jib hoist/lights)* | `0.25`/ingot quench | `0.35` coal/ingot | `2–3` Smelters | **IN: Clicker/Hopper** · OUT: Both | `24` ore / `20` ingots | Moderate | Stops on steam blackout or dry quench; keeps heat `4 hrs`. | Blazing furnace, pouring crucible, glowing→dark ingots, cyan quench glass |
| **Reclamation Workshop** (`salvage`, standalone) | `10` | `4` *(electric torch/sort)* | None | `0.15` coal/wood | `2` Tinkers | **IN/OUT: Settler or Hauler** | `20` scrap / `16` metal | Low | Cold-hammer fallback (`1/hr`) on blackout. `0` parts to build. | Sparks, sorting crane, scrap heap shrinking |
| **Warehouse** (`warehouse`) | `0` *(+`8` per annex)* | `2` *(gantry/dock lamps)* | None | None | `0` *(+`1`/annex)* | **IN: Hauler/Wagon** · OUT: Both | `200` food, `160` wood, `120` iron, `100` coal, `50` parts (`×lv`) | Minimal | Annex saws/kitchens pause in blackout; **bins always accessible**. | Open/closed sliding doors, visible rack tiers, slewing jib crane |
| **Kitchen / Commons** (`market`) | `8` *(optional kettle)* | `2` *(hall lighting)* | `0.2`/meal | `0.1` wood/coal | `2` Cooks | **IN/OUT: Settler** | `24` crops / `24` meals | Minimal | Wood-fire fallback (`6/hr`) in blackout. | Warm porch glow, soup kettle steam, evening table lanterns |
| **Coal Processor / Pithead** (`mine`) | `10` | `2` *(breaker lamp/drive)* | `0.1`/coal wash | None | `1–3` Tenders *(or Borer)* | **IN/OUT: Clicker/Hopper** | `28` raw / `24` fuel | Low | **Hand-screen fallback** (`1.5/hr`) prevents deadlocks. | Crusher wheel, dark dust haze, conveyor coal load |
| **Water Tower** (`watertower`) | `4` *(optional boost)* | `2` *(pressure gauge/pump)* | Stores **`180` clean** (piped or tankered) | None | `0` | Tanker Cistern if unpiped | `180` clean water | Minimal | Gravity feeds arbors within `26 m` until local tank hits `0`. | Glass water-level column visibly rising/falling |
| **Mist Arbor** (`shade`) | `0` | `1` *(atomizer fan)* | `3`/hot day **(from linked Tower)** | None | `0` | None *(pipe ≤`26 m`)* | Local manifold buffer (`2`) | Very Low | Cuts off smoothly when linked tower empty or `S.res.water <= pop`. | Cyan vapor veil + wet flagstones vs. dry dark column |
| **Terrace Farm** (`farm`) | `0` | `0` | `16`/shift (`8` w/ Drip) | None | `4` Growers | **OUT: Settler** | `52` crops bay | Minimal | Throttles yield when water hits rationing floor. | Lush irrigated green tiers vs. wilted tan rows |
| **Workshop** (`workshop`) | `10` | `2` *(drafting lamps/lathe)* | None | None | `3` Engineers | **IN/OUT: Settler** | `16` parts bay | Low | Research pauses; crafting falls back to `0.3×` handbench. | Forge glow, moving pulley, blueprint table |
| **Clicker Foundry** (`fabrication`) | `16` | `6` *(gantry/welding)* | `0.5`/hr coolant | `0.2` coal/hr | `3` Machinists | **IN: Hauler/Settler** | `1` frame bay | Moderate | Pauses frame progress cleanly; no material lost. | Overhead gantry crane, welding arc flashes |
| **Service Yard** (`utility`) | `6` | `2` *(diagnostic bench)* | None | None | `2` Fitters | **IN: Settler** | Uses global/local `parts` | Self-service | Manual field repair jobs still proceed at slower rate. | Tool benches, oil drums, active welding sparks |
| **Clicker Hauler** (`hauling`) | — | — | — | Aether-steam trickle | `0` *(autonomous)* | **Heavy Freight (`40` / `56` cap)** | Bed-specific single load | Standard wear | Crouches (`-0.22 m`) at `0%` cond; awaits repair crew. | Leg gait, loaded bed mesh, lit cab headlight bar |
| **Satellite Relay Store** | Local `generator` (`+50`) | **Tow Rails (`haulways`)** | Local Spring/Tanker | Local Coal | `0` *(local wagon)* | **Wagon (`28` unpaved / `56` rail)** | `warehouse` bin caps | Road/Bridge wear | Washout cuts Tow-Rail grid; local `generator` keeps mechanical bays alive. | Parked/rolling wagon, contact mast lamp, local lantern beacon |

---

## 6. Contextual Onboarding & Player Comprehension Sequence

**Design Principle (iPhone-First):** Zero modal walls of text. Teach every system inside the **3D canyon world** using pulsing physical cues, lightweight Atlas ink lines, and a single concise **Dispatch/Adviser strip** ([`crossing/hud.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/hud.js#L100-L104), [`crossing/adviser.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/adviser.js)).

### 6.1 Visual Comprehension Systems

| System | In-World 3D Cue | Interactive Overlay / Touch Cue (`atlas.js`) | Micro-Copy Standard (≤ 10 words) |
|---|---|---|---|
| **Mist Arbor Coverage** | Active vapor veil + darkened wet flagstones + glowing cyan column. | Placement mode shows **`26 m` cyan feed ring** (from tower) + **`17 m` mint cooling ring** + halo dots on *every* cooled bunkhouse/worksite roof + live badge (`"Cools 4 homes · 1 site"`). | *"Link within 26 m of a tower. Cools 17 m."* |
| **Water Distribution & Use** | Extend [`landmarks.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/landmarks.js#L9-L29) animated cyan flow beads onto **Water Tower trunks AND Mist Arbor curb pipes**; Water Tower sight glass visibly empties/fills. | Tapping the top-bar Water pill opens a 1-tap vertical balance bar: **In** (Heartwell / Springs) vs. **Out** (Drinking · Farms · Mist · Foundry). | *"Tower 142/180 · Mist pauses below reserve."* |
| **Building Power Requirements** | Healthy = steady spinning flywheels, lit clerestories, rising steam. Unpowered = dimmed warm lights, stopped wheels, cold stack. | One compact brass-amber **Torque meter** on the Heartwell chip (`72 / 100`). Tapping a stalled building highlights the exact broken turbine or empty coal bin. | *"No steam torque (84/69). Repair West wheel."* |
| **Freight Routes & Dependencies** | Active Clicker Haulers visibly carry the exact raw load (`logs` vs. `ore` vs. `cistern`); log stacks visibly shrink at grove & fill at Lumber Camp. | Tapping **any** deposit, processor, or warehouse draws animated **amber dashed `IN` lines** and **mint dashed `OUT` lines** in `atlas.js` (`sites` / inspect mode) and highlights its active carrier. | *"Hauler 2 → Lumber Camp → Store 7"* |
| **Production Interruptions** | **Five distinct silhouettes** (never one generic red dot!):<br>• `Bay Full` = overflowing pile + amber crate pin<br>• `No Power` = cold stack + amber steam-cut pin<br>• `No Input` = empty cradle + input resource pin<br>• `No Crew` = unlit bench + worker pin<br>• `Bridge Out` = broken span + red bridge pin | Tapping any interruption pin smoothly focuses the camera on the **root cause** (not just the symptom) with one primary fix CTA. | *"Bay full · Dispatch Hauler or add store."* |

### 6.2 Eight-Beat Early Settlement Onboarding Sequence

Triggered dynamically by actual simulation state (never forced timers or blocking popups), fitting naturally inside `crossing/adviser.js`:

1. **Beat 1 · Dawn — Restart the West Wheel (Day 1, Paused):** Red wrench pulses over `turA`. Tapping opens Heartwell showing Torque `69 / 200` and repair action (`4–5 parts`). First order unpauses time.
2. **Beat 2 · First Hour — Watch the Log Loop (Day 1–2):** Brief non-blocking gold pin tracks the starter Clicker Hauler picking up logs at *Juniper Hollow* → delivering to *Lumber Camp* → sawing timber → stocking *Store 7*. Teaches **Clicker-only log rule** visually on first play.
3. **Beat 3 · First Night — Shelter the Unhoused (Day 1–4):** Adviser highlights `4` settlers sleeping in canvas tents beside the south road. Tapping Build → Bunkhouse shows snapped valid plot outlines + night lantern warmth preview.
4. **Beat 4 · Pantry Transition — Farm & Kitchen Loop (Day 3–7):** When hunting drops or food < 4 days, prompt first *Terrace Farm* (note water draw!) paired with the *Hunter Lodge* / *Kitchen* cooking shift.
5. **Beat 5 · Heavy Industry — Coal & Iron Foundry (Day 6–12):** Prompt coal seam crew once boiler nears `15` coal, followed by *Iron Foundry* placement showing `IN: Ore + Coal` hopper and cyan coolant line.
6. **Beat 6 · Double Noon Prep — Water Tower & Mist Arbor (Day 12–18):** Triggered before Day 20 Double Noon: highlight building a *Water Tower* near housing cluster, then snapping a *Mist Arbor* inside its `26 m` ring while counting cooled roofs.
7. **Beat 7 · Year 1 Midpoint — Frontier Springs (Day 24–36):** When aquifer drops `< 65%`, unlock *Sounding Rod* prompt and highlight the nearest un-surveyed spring arch along the canyon rim.
8. **Beat 8 · Beyond the Ridge — Satellite & Tow Rails (Day 36+):** After securing a crossing, point to cutting the pass, founding a satellite store + bunkhouse, and paving tow rails for `56`-unit heavy wagons.

---

## 7. Technical Implementation Handoff for Codex Astra

### 7.1 Target Platform & Performance Guardrails

- **Primary Device:** iPhone Safari (WebGL2, `390×844` / `430×932` portrait, `844×390` landscape, dynamic DPR hysteresis `0.64×–1.1×`–`2.0×` in [`crossing/view.js:87-101`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/view.js#L87-L101)).
- **Simulation Budget:** Hold headless step `< 0.5 ms` median / `< 2.0 ms` p95 at 88 residents (verify with `node tools/profile_crossing.mjs`).
- **Rendering Rules:** Keep `gpu.shadowMap.autoUpdate = false` cadence (`view.js:406-409`); zero post-processing passes; reuse [`crossing/air.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/air.js#L8-L64) 2-draw-call `Points` billboard batch for **all** smoke, sawdust bursts, mist cones, furnace sparks, welding arcs, and night lantern halos.

### 7.2 Recommended Three.js Hero Asset Pipeline (Hybrid Modular GLB)

Follow the proven [`docs/HEARTWELL_MODEL.md`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/docs/HEARTWELL_MODEL.md#L1-L19) multi-part pipeline rather than monolithic static Meshy meshes:

- **Structure:** Each of the 6 hero assets exports as **1 static welded body mesh** + **1–4 lightweight animated child pivot nodes** + **1 tiered stock-pile group** (`stock_in_0..3`, `stock_out_0..3`) toggled directly from sim state.
- **Materials & Shaders:** Bake `1024×1024` WebP **BaseColor+AO**, **Tangent Normal**, and **Emissive** maps (or use shared [`crossing/heartwell/asset/finishes.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/heartwell/asset/finishes.js#L4-L21) procedural PBR with `weatherMap()` to cut downloads to near zero). Always route materials through `joinAtmosphere()` ([`src/surface.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/src/surface.js)) so `U.uGlow`, haze, and moonlight night tint match the Heartwell seamlessly.
- **Compression:** `@gltf-transform/cli` (`webp --quality 86` + `meshopt`), keeping total download for all 5 new buildings + 4 Hauler cargo beds **≤ `2.8 MB`**.
- **Per-Asset Budgets:**

| Asset | Draw Calls | Tris (LOD0) | Tris (LOD1 / lite) | Animated Pivot Names |
|---|---|---|---|---|
| **Lumber Camp** | `2–3` | `2,400–3,000` | `1,100–1,400` | `saw_blade_a`, `saw_blade_b`, `drive_flywheel`, `log_carriage` |
| **Hunter Lodge** | `2–3` | `2,200–2,800` | `1,000–1,300` | `hoist_pulley`, `smoke_damper_a`, `smoke_damper_b`, `spit_wheel` |
| **Iron Foundry** | `3–4` | `2,600–3,200` | `1,200–1,500` | `crucible_arm`, `blower_piston`, `jib_boom`, `molten_launder` |
| **Warehouse** | `2–3` | `2,200–2,800` | `1,000–1,300` | `jib_crane`, `sliding_door_l`, `sliding_door_r`, `steam_flywheel` |
| **Mist Arbor** | `2–3` | `1,800–2,400` | `900–1,200` | `atomizer_fan`, `sight_glass_core` (+ `air.js` mist cones) |
| **Clicker Hauler** | `2–3` | `2,400–3,600` (chassis) + `350–700` / bed | Reuse LOD0 (max 6 instances) | `thigh/shin_*`, `bed_slot`, `hopper_tip`, `dorsal_locks` |
| **Mini Coal Generator** (`generator`) | `1–2` | `~1,600` *(procedural reuse of Heartwell `boilers`)* | `~900` (`lod: 0`) | Reuse `boilers` from [`crossing/heartwell/asset/vessels.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/heartwell/asset/vessels.js) at `~0.65×` scale on a compact plinth; zero extra texture download |

*(Disable `castShadow` on thin mist nozzles, canvas trim, molten strips, and small stock tiers on iPhone.)*

### 7.3 Save-Compatibility Contract (`almond-valley.crossing.1`)

- **Preserve ALL existing IDs:** Never renumber `plots[0..61]` (`crossing/land.js:29-53`), existing building IDs, resident IDs (`s0..sN`), `b.bins`, active walking paths (`p.path`), `a.pack`, or `b.wagon`.
- **Safe Migration (`freightVersion: 1` → `freightVersion: 2`):**
  1. Legacy `b.yard` raw entries migrate cleanly into the nearest matching processor’s `b.inBay` (or fall back to `b.outBay` / finished `b.bins` if no processor exists yet on an old save so **no player stock is destroyed**).
  2. Existing `S.clickers` preserve their IDs and gain optional `r.bed` (`'logs' | 'hopper' | 'crates' | 'cistern'`), defaulting `'hauling'` rigs to `'logs'`.
  3. Existing `S.hw` gains optional telemetry object `S.power = { cap: 0, used: 0, ratio: 1, gridOk: true }` recomputed every tick (zero break on old saves).
  4. Older `shade` arbors keep `b.legacyFeed` until linked to a real `watertower` (`game.js:43`).

### 7.4 Exact File Touchpoint Map for Codex Astra

| Module | Recommended Changes |
|---|---|
| [`crossing/game.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/game.js) | Raise new-campaign starting `res.parts` from `10` → **`14`** (preserving `patchCost = {parts: 5}` globally). Seed `freightVersion: 2` migration preserving `almond-valley.crossing.1` saves. |
| [`crossing/book.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/book.js) | Add **three standalone plot types**: `foundry` (*Iron Foundry*, `{wood: 36, metal: 14, parts: 2}`), `salvage` (*Reclamation Workshop*, `{wood: 28, metal: 8, parts: 0}`), and `generator` (*Mini Coal Generator*, `+50` local Steam Torque, islanded). Clarify `lumber`, `hunter`, `market`, `mine`, and `reclaim` descriptions to reflect physical chains and tandem **Tow Rails (`haulways`)** electrical bus. |
| [`crossing/fields.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/fields.js) | Split raw keys in `inTransit` from finished keys. Route `hauling` Clickers strictly to `lumber` (or Warehouse with `sawAnnex`) and `hopper` beds to `foundry`/`mine`. Add hard assertion guaranteeing settlers never lift/transfer `logs`. Update `deliver()` for `b.inBay` vs. `b.outBay` and add oven slot limit + fuel check at Hunter Lodge. |
| [`crossing/industry.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/industry.js) | Replace unstaffed global `processYards()` with per-facility processor loop (`processFacilities()`) honoring staffing, fuel, coolant water, and the **two-layer tandem power model**: Steam Torque (`S.power` from Heartwell turbines + basin `generator` units) vs. Electrical Load (Heartwell bus + `r.paved` `haulways` Tow Rails). Preserve hand-saw & hand-screen emergency blackouts. |
| [`crossing/supply.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/supply.js) | *Added in `9714ede`.* Evolve `running(S, b)` / `stopReason(c, b)` to integrate the locked two-layer tandem power model (Steam Torque + Tow Rails electrical bus) while preserving existing `b.isolated` branch valves (`valve()`) and the `43°C` mist-cooling gate (extending cleanly to `foundry` quench/heat checks). |
| [`crossing/stores.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/stores.js) | Route Mist Arbor consumption to linked `b.tower` tank first (`siting.js`). Gate `watertower` refill behind Heartwell pipe/pump flow or `cistern` Clicker delivery. Prevent `watertower` from hosting dry-goods `yard` processing. |
| [`crossing/siting.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/siting.js) | Expose `servedCount` & cooled building list for live placement preview (`"Cools 4 homes · 1 site"`). Validate `lumber` / `foundry` / `generator` pipe/road links cleanly. |
| [`crossing/transport.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/transport.js) | Keep satellite wagon routing; evaluate tandem satellite power cleanly (local `generator` supplies mechanical/thermal torque offline during washouts; `haulways` Tow Rails deliver electrical bus & `56`-cap rail traction only while `r.integrity > 0`). |
| [`crossing/adviser.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/adviser.js) | Wire the 8-beat contextual onboarding sequence and distinct root-cause alerts (`Bay full`, `No torque`, `No grid`, `No input`, `No crew`, `Bridge out`). |
| [`crossing/atlas.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/atlas.js) | Add dual IN (amber) / OUT (mint) dashed arrows on inspect mode, steam/electrical status indicators, and roof-halo highlighting when placing Mist Arbors. |
| [`crossing/landmarks.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/landmarks.js) | Extend animated cyan flow beads from frontier mains onto **Water Tower trunks and Mist Arbor curb lines**. |
| [`crossing/air.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/air.js) | Add lightweight pooled sprite calls for Lumber Camp sawdust burst, Iron Foundry ember sparks, and Mist Arbor wet-curtain cones. |
| [`crossing/view.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/view.js), [`src/buildingModels.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/src/buildingModels.js), [`crossing/fleet.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/crossing/fleet.js), [`src/clickerModel.js`](https://github.com/kalikeefbiz/Almond-Valley/blob/main/src/clickerModel.js) | Add multi-part GLB loader support (preserving `loadBuildingModel()` single-mesh fallback), animated pivot hooks driven by live sim state, `stock_in`/`stock_out` tier visibility, **scaled `~0.65×` Heartwell `boilers` instantiation for `generator`**, and the 4 interchangeable Clicker Hauler beds (`logs`, `hopper`, `crates`, `cistern`). |

### 7.5 Required Verification Suite (Codex Astra)

Before opening a release PR on `main`:
1. `npm test` — confirm all original, society, and production conservation tests pass (add tests verifying: zero settler log transfers under any code path, Torque budget throttling, Mist Arbor draining its linked tower, and `freightVersion: 1 → 2` save migration).
2. `npm run balance` — confirm regular campaign & Ironstep ridge campaign stay solvable and reach independence cleanly.
3. `npm run build` — verify clean `crossing/dist` production bundle (keep asset delta within mobile budget).
4. `node tools/profile_crossing.mjs` — verify `< 0.5 ms` median sim tick at `88` residents.
5. `python3 tools/check_crossing_touch.py` — verify touch HUD, placement previews, and readability across `320×568`, `390×844`, `430×932`, `844×390`, and `1366×768` viewports.
6. Publish strictly via GitHub Pages workflow on `main`.
