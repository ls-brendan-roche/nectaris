# Nectaris (1995)–Style 3D Hex Tactics Game — Single‑File HTML Requirements

Copy this file into your repo (e.g., `REQUIREMENTS.md`). It defines the build target for a **Nectaris/Military Madness–style** game that is **original-asset** and **fully playable vs AI**, delivered as **one self-contained HTML file**, using a **hex-based map**.

---

## 0) Deliverable

- **Exactly one** runnable **single-page app** in **one HTML file**:
  - `index.html` contains all HTML/CSS/JS in-file.
  - No build step. Must run via **double-click / file://** open.
- Allowed: **CDN libraries** (e.g., Three.js) loaded via `<script src="..."></script>`.
- Not allowed: external asset files (textures/models/audio) unless generated procedurally in code.
- Must include an in-game **Rules/Help** modal written in your own words.

---

## 1) IP / Content Rules

- Do **not** copy copyrighted content from Nectaris/Military Madness:
  - No original maps, story text, UI art, sprites, unit names that are uniquely identifying, music, or sound.
- You **may** create a **faithful ruleset** and **original** content inspired by the genre.
- All visuals must be **primitive/procedural** (e.g., meshes, colors, noise textures) or your own original art embedded as data URIs you created.

---

## 2) Core Gameplay

### 2.1 Game Type
- Turn-based tactics on a **hex grid** with terrain, units, movement, and combat.
- Alternating turns: **Player → AI**.

### 2.2 Win/Lose Conditions
Each mission defines one or more:
- **Capture/Destroy HQ** (recommended primary objective)
- **Eliminate all enemy units**
- **Control objectives for N turns** (optional)
- Lose conditions must be explicit (HQ lost, units eliminated, etc.).

### 2.3 Unit Actions per Turn
- A unit can generally:
  - **Move** (up to its movement points, terrain-cost dependent), then
  - **Attack** (if eligible), and then becomes **Spent**.
- Some actions may prevent others (spec must define):
  - e.g., indirect fire cannot move and fire in same turn (optional; define clearly).
- Provide a clear **End Turn** button.

### 2.4 Combat
- Supports:
  - **Direct-fire** units (adjacent or short range)
  - **Indirect-fire** units (minimum/maximum range, no counterattack if attacked indirectly)
- Must include:
  - **Damage preview** before confirming attack (expected damage + counter damage if applicable)
  - Either deterministic or seeded RNG; if RNG is used, it must be **seedable** and consistent.

### 2.5 Capture & Production (if enabled)
Define in the Rules Spec:
- **Capturable tiles** (bases/factories/HQ).
- Which unit types can capture (e.g., infantry/mech).
- Capture progress over turns (e.g., “capture points” vs HP).
- **Production** at controlled factories:
  - Unit purchase cost
  - Build menu
  - Units spawn on the factory hex if free (or queue rules).

> If you choose not to implement production/capture, you must still provide a complete campaign where every mission is start-to-finish playable with fixed forces.

---

## 3) Hex Map Requirements (MANDATORY)

### 3.1 Hex Coordinate System
- Use one consistent system in code:
  - **Axial** coordinates `(q, r)` (recommended), or
  - **Cube** coordinates `(x, y, z)` with `x + y + z = 0`.
- Provide conversion functions for rendering:
  - `hexToWorld(q,r)` and `worldToHex(x,z)` (or equivalent).

### 3.2 Neighbor Directions
For axial `(q, r)`, neighbors are the 6 directions:
- `(q+1, r)`, `(q+1, r-1)`, `(q, r-1)`, `(q-1, r)`, `(q-1, r+1)`, `(q, r+1)`
(If using different axial orientation, document the direction set you choose.)

### 3.3 Map Shape
- Choose one:
  - **Rectangular axial** map (easier for UI), or
  - **Hexagonal** shaped map.
- Must support map bounds checking and collision/occupancy.

### 3.4 Movement on Hexes
- Movement cost is terrain-dependent and may depend on movement type.
- Movement uses **shortest-path** over hexes with costs:
  - Use **Dijkstra** for range highlighting.
  - Use **A\*** for path selection and AI routing.
- Movement cannot pass through enemy-occupied hexes (unless a special rule is defined).
- Stacking: **1 unit per hex** (recommended). If you allow stacking, define it precisely.

### 3.5 Line of Fire / Range on Hexes
- For ranged attacks, use **hex distance**:
  - `hexDistance(a,b)` using axial/cube distance formula.
- For **line-of-fire** (optional but recommended for indirect fire):
  - Define whether terrain blocks shots (mountains, forests, etc.).
  - Implement a hex “ray” or interpolation method (documented in spec).

### 3.6 Terrain on Hexes
Minimum terrain set (can expand):
- Plains, Forest, Mountain, Road, Water (optional), City/Base/Factory, HQ
Each terrain defines:
- Move cost per movement type
- Defense modifier (or damage reduction/evasion)
- Whether it blocks movement/line-of-sight (if used)

---

## 4) 3D Presentation (Realistic, Readable, Lightweight)

Use **Three.js** (preferred) to render:
- A **3D hex board**:
  - Each hex has a mesh (instancing encouraged).
  - Height variation for hills/mountains (subtle; don’t break readability).
- **Procedural materials**:
  - Colors + noise; no external textures required.
- Units as readable 3D primitives:
  - e.g., tank = box + cylinder; infantry = capsule; artillery = base + barrel.
  - Team colors (Player vs AI) as accents.
- Effects:
  - Movement path animation
  - Attack VFX (muzzle flash, projectile trace, explosion particles)
- Camera controls:
  - Orbit/rotate, pan, zoom
  - Snap to selected unit/HQ

Performance target:
- Smooth on typical laptop; avoid heavy post-processing.

---

## 5) UI/UX Requirements

Overlay UI (HTML/CSS):
- **Selected Unit Panel**:
  - Name/type, HP, move points, attack ranges, terrain modifiers, spent state
- **Hover tooltip** for hex terrain + unit
- **Buttons**:
  - End Turn
  - Undo (at least for movement before attack confirmation)
  - Restart Mission
  - Mission Select
  - Rules/Help
- **Highlights**:
  - Show valid movement hexes
  - Show attackable hexes (different style)
  - Show intended path
- **Turn log** (recent actions)
- Optional shortcuts:
  - `E` end turn, `Esc` cancel, number keys for unit cycling

---

## 6) AI Requirements (Competent, Not Random)

AI must be able to win/lose gracefully and finish missions.

### 6.1 Move Generation
- Enumerate legal actions:
  - Move+attack, move-only, attack-only (if allowed), capture/produce actions
- Respect “spent” units and turn order.

### 6.2 Evaluation Function (must include)
Score actions using factors like:
- Unit value & HP
- Expected damage dealt vs taken (trade evaluation)
- Objective pressure (distance to HQ, capture progress)
- Terrain defense advantage
- Avoiding pointless sacrifices unless they yield objective benefit

### 6.3 Decision Policy
Choose one:
- Greedy best-first with tactical lookahead (recommended), OR
- Limited-depth minimax/expectimax (depth 1–2) with pruning

### 6.4 Pathfinding
- Use **A\*** on the hex grid for routing and goal seeking.
- Use hex distance heuristic.

### 6.5 Anti-stall
- AI must not loop forever:
  - Include tie-breakers / progressive objective scoring.

---

## 7) Campaign Requirements (Start-to-End)

- Provide **at least 8 missions** (recommended) or **at least 5** with a clear final mission.
- Missions must be **original** and varied:
  - chokepoints, open fields, mixed terrain, islands/bridges if water exists
- Provide:
  - Mission select UI
  - Progression unlocks (store in `localStorage`)
- Each mission defines:
  - Map layout (hex terrain)
  - Initial units & positions
  - Starting ownership (bases/factories)
  - Objective rules
  - AI difficulty params (aggression, lookahead depth, production bias)

---

## 8) Data & Architecture (Still One File)

Inside `index.html`, define:
- `TerrainTypes` object
- `UnitTypes` object
- `Missions[]` array
- Modules (all in-file) with clear separation:
  - `Renderer3D` (Three.js)
  - `GameState` (rules, turn system)
  - `HexGrid` utilities (coords, distance, neighbors, pathfinding)
  - `InputController` (mouse/keyboard)
  - `AIController`
  - `UIOverlay`

Determinism:
- Implement optional seedable RNG: `setSeed(seed)` and `rand()`.

Saving:
- Store campaign progress and current mission state in `localStorage`.
- Provide “Reset Progress” option.

---

## 9) Rules Spec (Required In-Game)

The app must include a **Rules/Help** modal that matches the implementation. It must state:
- Turn structure
- Movement rules on hexes
- Combat rules (range, counterattacks, indirect fire)
- Terrain modifiers
- Capture/production rules (if enabled)
- Victory/defeat conditions
- AI difficulty scaling and any assumptions

---

## 10) Acceptance Tests (Must Pass)

- Opening `index.html` locally runs without console errors.
- Player can:
  - Select a mission
  - Select units
  - See valid hex moves/attacks
  - Move + attack with damage preview
  - End turn; AI plays its turn
  - Win/lose a mission and proceed
  - Restart mission and return to mission select
- AI plays legally and completes turns in reasonable time.
- Rules modal exists and is consistent with behavior.
- No proprietary/copyrighted assets from the original game.

---

## 11) Nice-to-Haves (Optional)

- Fog of war (hex-based visibility radius per unit)
- Replays (store turns + seed)
- Difficulty modes (AI depth / aggression)
- Sound effects synthesized with WebAudio

---

## Appendix A: Hex Math Reference (Implementation Notes)

- **Axial distance**:
  - Convert axial → cube: `(x=q, z=r, y= -x - z)`
  - Distance: `max(|dx|, |dy|, |dz|)`
- **World placement** (pointy-top example):
  - `x = size * (sqrt(3) * q + sqrt(3)/2 * r)`
  - `z = size * (3/2 * r)`
(If you choose flat-top, document the formulas you use.)

---

## Appendix B: Mission Data Suggested Format

```js
const Missions = [{
  id: "m1",
  name: "Crossing",
  map: {
    shape: "rectAxial",
    width: 12,
    height: 10,
    tiles: { "0,0": "plains", "1,0": "road", /* ... */ }
  },
  units: [
    { team: "player", type: "infantry", q: 2, r: 3, hp: 10 },
    { team: "ai", type: "tank", q: 9, r: 6, hp: 10 }
  ],
  ownership: { "factory:4,4": "player", "hq:1,1": "player", "hq:10,8": "ai" },
  objectives: { win: [{ type:"captureHQ" }], lose: [{ type:"loseHQ" }] },
  ai: { depth: 2, aggression: 0.7, productionBias: 0.5 }
}];
```

---

**End of requirements.**
