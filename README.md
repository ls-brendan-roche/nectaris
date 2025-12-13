# Steel Front

A single-file, browser-based 3D turn-based tactics game inspired by the classic 1995 Nectaris/Military Madness series.

![WebGL](https://img.shields.io/badge/WebGL-Three.js-blue)
![No Build](https://img.shields.io/badge/build-none%20required-green)
![License](https://img.shields.io/badge/license-MIT-brightgreen)

## Overview

Steel Front delivers hex-based tactical combat in a fully playable 5-mission campaign. Features include:

- **Original hex-based maps** with strategic terrain
- **6 unit types** with distinct roles, abilities, and synergies
- **Tactical combat** with flanking, combined arms, and critical hits
- **Competent AI opponent** with configurable difficulty
- **3D graphics** with smooth animations and particle effects
- **Campaign progression** saved to localStorage
- **Zero dependencies to install** - runs directly from `index.html`

## Quick Start

1. Download or clone this repository
2. Open `index.html` in any modern browser
3. Click "New Game" to start the campaign

That's it. No npm, no build step, no server required.

### Alternative: Local Server

For the best experience, serve via HTTP:

```bash
python -m http.server 8000
# Navigate to http://localhost:8000
```

## Requirements

- Modern web browser with WebGL support (Chrome, Firefox, Safari, Edge)
- Internet connection (Three.js loads from CDN)

## Gameplay

### Controls

| Input | Action |
|-------|--------|
| **Left Click** | Select unit / Move / Attack |
| **Right Click** | Cancel selection |
| **Mouse Drag** | Orbit camera |
| **Scroll** | Zoom in/out |
| **E** | End turn |
| **U** | Undo last move |
| **Esc** | Cancel current action |
| **WASD** | Pan camera |

### Unit Types

| Unit | Move | Range | Role | Ability |
|------|------|-------|------|---------|
| **INF** | 3 | 1 | Infantry - can capture buildings | Dig In (+2 def) |
| **RECON** | 6 | 1 | Fast scout | Spot (mark enemies for ARTY) |
| **TANK** | 5 | 1 | Main battle unit | — |
| **HEAVY** | 4 | 1 | Armored powerhouse | Overrun (crush infantry) |
| **ARTY** | 4 | 2-3 | Indirect fire, no counterattack | Barrage (fire twice) |
| **AA** | 4 | 1 | Anti-armor specialist | — |

### Terrain

| Terrain | Defense | Notes |
|---------|---------|-------|
| Plains | 0 | Standard movement |
| Forest | +1 | Slows wheeled vehicles |
| Mountain | +2 | Infantry/treads only |
| Road | 0 | Fast movement |
| Water | - | Impassable |
| Base | +1 | Capturable, +1000 income |
| Factory | +1 | Capturable, produces units |
| HQ | +2 | Win condition target |

### Victory Conditions

- **Win:** Capture the enemy HQ or destroy all enemy units
- **Lose:** Lose your HQ or lose all your units

## Campaign Missions

1. **First Contact** - Tutorial scenario introducing core mechanics
2. **The Factory Line** - Learn production and income systems
3. **River Teeth** - Navigate water barriers and chokepoints
4. **Mountain Clamp** - Use terrain for tactical advantage
5. **The Last Line** - Final challenge against fortified defenses

Missions unlock sequentially. Progress saves automatically.

## Architecture

The entire game is contained in a single `index.html` file (~6100 lines):

```
index.html
├── CSS Styling
├── HTML UI Structure
└── JavaScript
    ├── Game Constants & Data
    ├── 5 Mission Definitions
    ├── Hex Grid Math
    ├── GameState (game logic)
    ├── ProceduralTextureFactory (textures)
    ├── Renderer3D (Three.js graphics)
    ├── ThreatMap (AI evaluation)
    ├── AITurnPlan (AI planning)
    ├── AIController (enemy AI)
    ├── UI (HUD & menus)
    └── GameController (main loop)
```

### Technologies

- **Three.js** (v0.160.0) - 3D rendering via CDN
- **ES6+ JavaScript** - No transpilation needed
- **CSS3** - Modern styling with flexbox
- **localStorage** - Save/load persistence

## Development

Edit `index.html` and refresh your browser. That's the entire workflow.

### Key Classes

| Class | Purpose |
|-------|---------|
| `GameState` | Board state, units, turn logic, victory conditions |
| `ProceduralTextureFactory` | Procedural texture/material generation |
| `Renderer3D` | Three.js scene, hex rendering, animations, VFX |
| `ThreatMap` | AI threat evaluation per hex |
| `AITurnPlan` | AI action planning and prioritization |
| `AIController` | Tactical evaluation, pathfinding, production |
| `UI` | HUD panels, modals, mission select |
| `GameController` | Main loop, input handling, game flow |

### LocalStorage Keys

```javascript
steel_front_progress_v1  // Unlocked & completed missions
steel_front_autosave_v1  // Current game state
```

### Combat System

Combat uses controlled RNG with tactical modifiers:

**Base Formula:** `floor(BaseDamage × (HP/10) × (1 - 0.07×TerrainDef) × Modifiers × Variance)`

**Tactical Modifiers:**
| Modifier | Bonus | Condition |
|----------|-------|-----------|
| Flanking | +15% to +35% | 2-4 allies adjacent to target |
| Combined Arms | +15% to +25% | Synergy between unit types |
| Elevation | +10% | Attacking from higher terrain |
| Critical Hit | +50% | 10% chance with flanking/elevation |

**Combined Arms Synergies:**
- INF + TANK vs soft targets: +20%
- TANK/HEAVY + AA vs heavy armor: +25%
- ARTY + RECON spotting: +15%

**Other Rules:**
- Damage variance: ±15% per attack
- Counterattacks from surviving direct-fire units
- Artillery (ARTY) fires indirectly - no counterattack received
- Damage preview shows range and active modifiers

### AI Parameters

Each mission configures AI behavior:

- `depth` - Lookahead depth (1-2)
- `aggression` - Attack preference (0.7-1.15)
- `prodFocus` - Production emphasis (0.4-1.0)
- `sample` - Actions evaluated per unit (18-32)

## Design Decisions

- **Single-file architecture** - Easy to share, no build complexity
- **Controlled RNG** - Variance adds tension without removing skill
- **Tactical depth** - Flanking, synergies, and abilities reward positioning
- **No fog of war** - Full information for strategic planning
- **Procedural assets** - No external files or copyrighted content

## Browser Support

| Browser | Status |
|---------|--------|
| Chrome | Fully supported |
| Firefox | Fully supported |
| Safari | Fully supported |
| Edge | Fully supported |

## License

MIT License - See source file for details.

## Acknowledgments

Inspired by Hudson Soft's *Military Madness* (1989) and the *Nectaris* series. This is an original implementation with no copyrighted assets.
