ROUTE 00: DEAD SIGNAL
A first- / third-person optional, driving-survival psychological and supernatural horror game built in a single self-contained HTML file using Three.js (WebGL) and the native Web Audio API. Zero build tools required—ready to run directly in modern desktop browsers as well as iPad / mobile touchscreens.
Gameplay Overview
You are stranded on an uncharted midnight highway (Route 00) where every exit leads nowhere. Manage your fuel, battery, ammo, and hull integrity across kilometers of winding asphalt, loot roadside industrial facilities, fend off relentless anomalous pursuers with your vehicle weapons and EMP, and destroy the final Boss entity to break the blockade and escape.
Core Survival Loop
1. Pre-Run Map Scouting & Selection: Preview the procedurally generated highway on an interactive 2D tactical map. Choose a seed (100M+ possibilities or 24 named presets), difficulty (⁠D1⁠–⁠D4⁠), route length (⁠6 / 8 / 12 KM⁠), and game mode before starting the engine.
2. Drive, Dodge & Survive: Use the 650m safe start zone to build speed and get comfortable with the road. Balance cruise speed, sharp cornering, and ⁠NITRO⁠ bursts while watching the real-time rear-view optic mirror for threats.
3. Scavenge & In-Car Refuel: Slow down near any of the 7 roadside industrial facility types and press ⁠E⁠ / ⁠FIRE⁠ to loot fuel, spare fuel cans, scrap, ammo, hull repairs, and battery charge. Your car has a 160L main tank and starts with 2 spare fuel cans—press ⁠R⁠ or tap ⁠⛽Refuel⁠ anytime while driving to smoothly pour ⁠+48L⁠ into the tank without stopping.
4. Deplete & Repel Pursuers: Stalkers are fast and actively track your lane, but they have 260 stamina. Use ⁠NITRO⁠, evasive steering, turret shots (⁠E⁠ / ⁠Space⁠), and ⁠EMP⁠ (⁠F⁠) to drain their stamina and force them to retreat into the fog.
5. Final Boss Blockade Loop: Near the end of the highway, a massive anomalous Boss intercepts you. If you reach the finish line while the Boss is still alive, the road seamlessly loops the final 650m blockade segment until you destroy it.
Key Features
￼ Dual Game Modes:
￼ ☾ Survival Mode (⁠SURVIVAL · HDR⁠): Midnight atmosphere with ACESFilmic HDR tone mapping, procedural 1024px PBR asphalt and wet-puddle textures, dynamic headlight cones, 6-light sodium streetlamp pool, lightning flashes revealing a giant distant silhouette, and full enemy/Boss AI.
￼ ☀ Scout Mode (⁠SCOUT · ∞⁠): Clear daytime visibility, no enemies, infinite fuel, and automatic ⁠180m⁠ sharp-curve callouts so you can memorize tough seeds before attempting Survival.
￼ Interactive 2D Topology Preview: Curvature-colored road map with clickable factory nodes showing exact loot contents, plus live topology verification (⁠0 overlaps · min gap ≥ 90m⁠).
￼ 7 Lootable Roadside Facilities (with guaranteed fuel-station pity spawning):
￼ Auto Repair Shop, Petrochemical Fuel Depot, Substation, Cold-Chain Warehouse, Radio Relay, Military Salvage Yard, and Anomaly Containment Workshop.
￼ 360° Atmospheric Horizon & Real-Time Mirror: Layered mountain ridges, starry aurora sky dome, rotating distant wind turbines, blinking shoulder wreck hazards, overhead highway gantries, and a scissor-rendered rear-view mirror that glows red during close pursuits.
￼ PC & iPad Ergonomic Controls: Full keyboard support via physical ⁠e.code⁠ (immune to IME/CapsLock issues) and multi-touch mobile UI with a self-centering steering slider and auto-cruise toggle.
￼ Adaptive Dark Industrial Synthwave BGM & Psychological Audio: Real-time Web Audio synthesized 128–146 BPM soundtrack, heartbeat, stress low-pass filter, and low-frequency drone that dynamically escalate as tension rises—and cleanly mute/suspend when a run ends or the tab goes to the background.
Controls
PC Keyboard (⁠e.code⁠)
Key
Action
W / ↑
Accelerate
S / ↓
Brake / Slow down
A / ← · D / →
Steer Left / Right
Shift
Nitro boost (drains battery, rapidly exhausts pursuers)
E / Space
Loot nearby facility / Fire roof pulse cannon
F
Trigger radial EMP (stuns & heavily drains enemy stamina)
R
Refuel in-car using a spare fuel can (+48L)
L
Toggle high-beam headlights
V
Switch First-Person / Third-Person camera
M
Toggle industrial synthwave BGM

iPad / Touch Controls
￼ Left Steering Slider: Slide your thumb left/right for smooth steering; automatically re-centers on release.
￼ Right Action Grid: ⁠CRUISE ON⁠ is enabled by default for comfortable one-handed throttle control alongside ⁠FIRE⁠, ⁠EMP⁠, ⁠⛽Refuel⁠, ⁠Light⁠, ⁠Cam⁠, ⁠BGM⁠, ⁠NITRO⁠, and ⁠Brake⁠.
Internal Algorithms
1. Deterministic Non-Overlapping Spline Road Generator
￼ Seeded PRNG: Uses Mulberry32 initialized from the 8-digit seed so the 2D preview, Scout Mode, and Survival Mode generate the exact same highway.
￼ Equal-Arc-Length Integration: Advances in fixed ￼ steps with smoothed curvature ￼ and difficulty-scaled minimum turn radius R_{\min}(D) = \max(58,\; 165 - 35(D - 1)).
￼ Right-Handed Basis & Winding: Forward tangent ￼ and right normal ￼ keep steering, centrifugal force, streetlamp cantilevers, and road triangle winding (⁠+Y⁠ upward normals) strictly aligned.
￼ Spatial Hash Backtracking: Every node is indexed into a ⁠90m × 90m⁠ 2D spatial hash grid. Each step checks its ￼ neighborhood for minimum distance (￼) or segment intersection (⁠segIntersect⁠). On collision, the generator backtracks 12 nodes (60m) and flips curvature; every 8th backtrack steers away from the road centroid to guarantee 0 overlaps even on high-difficulty long maps.
￼ Fuel Pity Spawner: Tracks dry mileage between stations; if more than ⁠1700m⁠ passes without a fuel depot, the next straight segment (￼) forcibly spawns a Petrochemical Fuel Depot.
2. Enemy AI, Stamina & Pursuit Balancing
￼ 650m Safe Start Gate: Enemies stay dormant (⁠lurk⁠) until the player crosses ⁠650m⁠.
￼ Stalker State Machine (⁠lurk⁠ → ⁠chase⁠ → ⁠exhausted⁠): Active stalkers match and exceed cruising speed, track the player's lane with dodgeable inertia, and telegraph periodic lunges (orange-yellow eyes). Chasing, player ⁠NITRO⁠, gunfire, and ⁠EMP⁠ drain their ⁠260⁠ stamina pool; at ⁠0⁠, they fall back into the fog to recover.
￼ Boss Blockade: Tracks the player on an oscillating distance wave (⁠8m–32m⁠), applies knockback on impact, and loops the last ⁠650m⁠ of the road until ⁠boss.hp <= 0⁠.
3. Asymmetric Tension & Psychological Horror System
4. Rendering & Audio Performance Optimizations
￼ GPU Instancing: Guardrails, glowing cat-eye road studs, streetlight poles/arms/bulbs, and roadside pine forests are batched via ⁠THREE.InstancedMesh⁠ with ⁠frustumCulled = false⁠.
￼ Dynamic Point-Light Pool: Only 6 real ⁠PointLight⁠ instances exist in the scene, snapping each frame to the 6 closest streetlights around the car to deliver rich pools of sodium light at high mobile FPS.
￼ Sloped Embankments & Cached Procedural PBR: A downward-sloping embankment extends to a ⁠-18m⁠ valley floor so the highway never clips underground, while 1024px asphalt/roughness/puddle, factory, and sky dome textures are generated once via ⁠ImageData⁠ and cached by mode.
￼ Single-File CDN Resilience: Automatically falls back across ⁠cdnjs⁠ → ⁠unpkg⁠ → ⁠jsDelivr⁠ for Three.js ⁠r128⁠.
How to Run Locally
1. Open ⁠route00_dead_signal.html⁠ directly in any modern browser (Chrome, Edge, Safari, or iPadOS Safari).
2. Choose Survival or Scout, pick a seed/difficulty/length on the preview map, and click 发动引擎 (Start Engine).
3. Enable sound for the best horror atmosphere and adaptive synthwave soundtrack.
