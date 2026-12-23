# ROUTE 00: DEAD SIGNAL

> *An uncharted midnight highway. No exits. A single tank of gas. Something pacing you in the rear-view mirror.*

![Single File](https://img.shields.io/badge/Architecture-Single%20HTML%20File-111827?style=flat-square)
![Engine](https://img.shields.io/badge/Renderer-Three.js%20r128%20(WebGL)-0f172a?style=flat-square)
![Audio](https://img.shields.io/badge/Audio-Procedural%20Web%20Audio%20API-7f1d1d?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-PC%20%7C%20iPad%20%7C%20Mobile%20Touch-1e3a5f?style=flat-square)

**ROUTE 00: DEAD SIGNAL** is a **first- / third-person optional, driving-survival psychological horror game** packed into a single zero-build HTML file (`route00_dead_signal.html`). It combines procedural non-overlapping highway generation, HDR-toned nocturnal visuals, real-time rear-view optics, stamina-driven pursuer AI, and an adaptive industrial synthwave soundtrack.

---

## Table of Contents

- [Core Gameplay Loop](#core-gameplay-loop)
- [Game Modes & Features](#game-modes--features)
- [Controls (PC & Touch)](#controls-pc--touch)
- [Internal Algorithms & Math](#internal-algorithms--math)
  - [1. Non-Overlapping Spline Road Generator](#1-non-overlapping-spline-road-generator)
  - [2. Fuel Pity & Roadside Facility Spawner](#2-fuel-pity--roadside-facility-spawner)
  - [3. Enemy Stamina & Pursuit AI](#3-enemy-stamina--pursuit-ai)
  - [4. Asymmetric Tension & Horror Director](#4-asymmetric-tension--horror-director)
  - [5. Rendering & Audio Architecture](#5-rendering--audio-architecture)
- [Quick Start](#quick-start)

---

## Core Gameplay Loop

1. **Scout the Route**: Inspect the procedurally generated highway on the interactive 2D tactical map before starting. Pick from **100M+ 8-digit seeds** or **24 named presets**, select difficulty (`D1`–`D4`) and length (`6 / 8 / 12 KM`), and click any roadside node to preview its loot.
2. **Survive the Night**: Use the **650m safe start zone** to accelerate. Balance speed, sharp cornering, and `NITRO` bursts while monitoring the scissor-rendered **rear-view mirror** for anomalies.
3. **Scavenge & In-Car Refuel**: Slow down near any of the **7 roadside industrial facilities** and press **`E` / `FIRE`** to collect fuel, spare cans, scrap, ammo, repairs, and battery. Your car holds **160L** and starts with **2 spare cans**—press **`R`** anytime while moving to smoothly pour `+48L` into the tank without stopping.
4. **Exhaust the Pursuers**: Stalkers actively chase and track your lane, but they burn **260 stamina**. Use `NITRO`, evasive lane changes, pulse cannon fire (`E` / `Space`), and `EMP` (`F`) to drain their stamina and force them back into the fog.
5. **Break the Boss Blockade**: Near the end of the highway, the final anomalous **Boss** intercepts you. Reaching the finish while the Boss is alive seamlessly loops the last **650m** blockade segment until its core HP reaches `0`.

---

## Game Modes & Features

| Feature | Details |
| :--- | :--- |
| **☾ Survival Mode (`SURVIVAL · HDR`)** | Midnight lighting with ACESFilmic tone mapping, wet-puddle 1024px procedural PBR asphalt, dual headlight beams, 6-light sodium streetlamp pool, lightning flashes revealing a giant distant silhouette, full pursuer AI, and Boss blockade. |
| **☀ Scout Mode (`SCOUT · ∞`)** | Clear daytime visibility, **zero enemies, infinite fuel**, and automatic **`180m` curve callouts** for memorizing tough seeds before attempting Survival. |
| **7 Lootable Facility Types** | *Auto Repair Shop*, *Petrochemical Fuel Depot*, *Substation*, *Cold-Chain Warehouse*, *Radio Relay*, *Military Salvage Yard*, and *Anomaly Containment Workshop*. |
| **360° Atmospheric Horizon** | Layered mountain silhouettes, starry aurora sky dome, rotating distant wind turbines with red beacons, overhead highway gantries, and blinking shoulder wrecks. |
| **Ergonomic Cross-Platform UI** | Physical `e.code` keyboard bindings (immune to IME/CapsLock) plus multi-touch mobile layout with a self-centering steering slider and auto-cruise toggle. |
| **Adaptive Web Audio Engine** | Real-time synthesized **128–146 BPM** dark industrial synthwave soundtrack, heartbeat, stress low-pass filtering, and low-frequency drone—automatically suspending on game over or tab blur. |

---

## Controls (PC & Touch)

| Action | PC Keyboard (`e.code`) | iPad / Touch UI |
| :--- | :--- | :--- |
| **Steer** | `A` / `D` or `←` / `→` | Left self-centering slider |
| **Accelerate / Cruise** | `W` / `↑` | `CRUISE ON` toggle (default ON) |
| **Brake** | `S` / `↓` | `Brake [S]` button |
| **Nitro Boost** | `Shift` | `NITRO` button |
| **Loot / Fire Cannon** | `E` or `Space` | `FIRE [E]` button |
| **Radial EMP** | `F` | `EMP [F]` button |
| **In-Car Refuel** | `R` | `⛽Refuel [R]` button |
| **High-Beam Lights** | `L` | `Light [L]` button |
| **1st / 3rd Person Cam** | `V` | `Cam [V]` button |
| **Toggle BGM** | `M` | `BGM [M]` button |

---

## Internal Algorithms & Math

### 1. Non-Overlapping Spline Road Generator
* **Deterministic PRNG**: Uses **Mulberry32** seeded by the 8-digit map code so the 2D preview, Scout Mode, and Survival Mode produce the exact same geometry.
* **Equal-Arc-Length Integration**: Advances in fixed $\Delta s = 5\text{ m}$ steps with smoothed curvature and difficulty-scaled minimum turn radius:
  $$R_{\min}(D) = \max\big(58,\; 165 - 35(D - 1)\big), \quad \kappa_i = \kappa_{i-1} + 0.12\big(\kappa_{\text{target}} - \kappa_{i-1}\big)$$
* **Right-Handed Basis Alignment**: Forward tangent $\vec{T} = (\sin\psi, 0, \cos\psi)$ and right normal $\vec{R} = (-\cos\psi, 0, \sin\psi)$ keep steering direction, centrifugal force, streetlamp cantilevers, and upward (`+Y`) triangle winding strictly consistent.
* **Spatial Hash Backtracking**: Every node is inserted into a `90m × 90m` 2D spatial hash grid. Each step checks its $3 \times 3$ neighborhood for minimum distance ($< 90\text{ m}$) or segment intersection (`segIntersect`). On collision, the generator **backtracks 12 nodes (60m)** and flips curvature; every 8th backtrack steers directly away from the current road centroid to guarantee **0 overlaps**.

### 2. Fuel Pity & Roadside Facility Spawner
Stations spawn on flat segments ($|\kappa| < 0.0065$) spaced `600–940m` apart and offset `21m` outside the guardrail. A dry-mileage counter guarantees that if more than **`1700m`** pass without a fuel depot, the next valid segment forcibly spawns a **Petrochemical Fuel Depot** (`+125L` fuel, `+2` spare cans).

### 3. Enemy Stamina & Pursuit AI
* **Safe Start Gate**: All enemies stay dormant (`lurk`) until `s >= 650m`.
* **Stalker State Machine (`lurk` → `chase` → `exhausted`)**: Pursuers match and exceed cruising speed, track the player's lane with dodgeable inertia, and telegraph periodic **lunges** (eyes shift crimson → orange-yellow). Player speed, `NITRO`, gunfire, and `EMP` drain their `260` stamina pool; at `0`, they disengage into the fog to recover.
* **Boss Blockade**: Oscillates between `8m` and `32m` ahead of the player, delivers knockback impacts, and loops the final `650m` stretch until `boss.hp <= 0`.

### 4. Asymmetric Tension & Horror Director
Raw threat $T_{\text{raw}}$ combines pursuer proximity, low fuel, headlights-off darkness, and hull damage. It is smoothed with an **asymmetric lag** (spikes instantly, fades slowly):
$$T_n = T_{n-1} + (T_{\text{raw}} - T_{n-1}) \cdot \begin{cases} 3.2\,\Delta t & T_{\text{raw}} > T_{n-1} \\ 0.35\,\Delta t & T_{\text{raw}} \le T_{n-1} \end{cases}$$

$T(t)$ continuously drives:
* Pulsing red chase vignette, camera shake, and speed/nitro FOV stretch
* Exponential fog density: $\rho = \rho_0(1 + 1.15T)$
* FBM-based erratic streetlight flickering
* Web Audio low-pass ear-ringing cutoff ($16000 \cdot e^{-2.3T}\text{ Hz}$), heartbeat BPM ($66 + 88T^{1.3}$), and drone volume
* Periodic silent omens & lightning flashes revealing a giant distant silhouette

### 5. Rendering & Audio Architecture
* **GPU Instancing**: Guardrails, glowing cat-eye studs, streetlight poles/arms/bulbs, and roadside pine forests are batched via `THREE.InstancedMesh` with `frustumCulled = false`.
* **Dynamic Light Pool**: Only **6 real `PointLight` instances** exist, snapping every frame to the 6 closest streetlights around the car for crisp mobile performance.
* **Anti-Clipping Road Bed**: Downward-sloping embankments descend to a `-18m` valley floor, preventing the highway from ever clipping underground or self-burying on tight bends.
* **Cached Procedural PBR & CDN Resilience**: 1024px asphalt/roughness/puddle, factory, and sky dome textures are generated once via `ImageData` and cached by mode. Three.js `r128` falls back automatically across `cdnjs` → `unpkg` → `jsDelivr`.

---

## Quick Start

1. Open `route00_dead_signal.html` directly in Chrome, Edge, Safari, or iPadOS Safari.
2. Select **Survival** or **Scout**, choose a seed/difficulty/length on the preview map, and click **发动引擎 (Start Engine)**.
3. Turn on sound for the full psychological audio and adaptive industrial synthwave soundtrack.