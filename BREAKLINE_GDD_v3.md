# **BREAKLINE — Master Game Design & Build Doc (LOCKED v3.4)**

**Status:** Design LOCKED v3.4 (Synced w/ BREAKLINE\_ART\_AUDIO\_BIBLE v1.5 & GEMINI v3.4, Dec 30, 2026 — One-Job-Per-Lift Loop, Combat-Only DropTiles, Mandatory Overpressurized Piñata Dive-Lock, 0.40 Cold Bail / 0.65 Hot Launch, Still Hot Re-Entry Perk, Sky Tray Rear Brass Winch & Reverse De-Merge Locked; All 5 Pairs \+ Megalith & Action Directions \+ Monoliths \#1–\#3 Deep-Dives Locked; Ready for Concept Art & 3D Modeling) \| **Target Platform:** Roblox (Windows Studio dev, mobile-first players) \| **Build Path:** Google Antigravity \+ Roblox Studio MCP \| **Place File:** Breakline.rbxlx (Zero-Blender Pipeline) \| **Export Note:** Export via `File -> Download -> Markdown (.md)` into `MunchiesInc-Roblox` as `BREAKLINE_GDD_v3.md` and remove stale `BREAKLINE_GDD_v1.md`.

# **Project Snapshot & Design Pillars**

* **10-Second Pitch:** Drop into a sun-scorched sandstone colosseum beneath a towering armored Vault wearing a pressurized **Containment Gyro-Suit with 3 liquid-chrome ferrofluid tentacles (2 flank \+ 1 dorsal scorpion-tail) and 3-zone carry**. Undergo an automated **0.65s symbiote merge**, smash glowing amber struts, gulp tumbling loot straight into your translucent glass belly until you bloat into a heavy wrecking ball, brawl rivals with 3-hit combos, Flying Furnace-Arcs, Perfect Slips, and **Hold-to-ADS SPIT** belly-cannon blasts, siphon finite zero-sum HEAT to temper your haul, blow fuses (`0 HP` comic deflate knockdowns—no respawns), extract via solo HOT Lift-Pods to your Temporary Sky Tray, defend or raid Sky-Obbies, plunge via **Tear-Down Chute Breach Dive**, and hit **METEOR DIVE** straight onto the next Monolith's skull.  
* **Core Genre:** Destructive Physics **Heist-Brawler / Greed-Trip Extraction Scrambler** (NOT Last Man Standing, NOT permanent elimination) featuring zero-buffer endless waves, real-time Excavation Cradles (Geodes), cross-genre **Vault Anomalies**, Sky-Obby Raids, and rare Player Mutation Boss events.  
* **Server Sizing:**`MaxPlayers = 12` per Pit instance. `MinRealPlayersToStart = 2` (`StudioSoloTestOverride = true` for solo Studio testing). Bots (`BreakerBotService`) fill up to `6` total combatants when real players \< `6` (`0` bots at `6+` real players). Bots stay strictly pit-bound (no obby raids or complex feints).  
* **Zero-Blender Mandate:** Studio-Native \+ AI Pipeline (Google Antigravity \+ Roblox Studio MCP): modular non-CSG Parts and dynamic hard-surface fixtures (Gyro-Sphere belly, 8-notch Ratchet-Halo, wing-rails \+ petal brackets, 3 tentacles) built directly in Roblox Studio; Gemini 2D turnarounds \-\> Meshy Image-to-3D for solid organic/character meshes ONLY; Blender 4.x allowed strictly for light cleanup (stray floating bits, decimation, normals, origin to base). Never call SubtractAsync or UnionAsync at runtime.  
* **Four Non-Negotiable Core Pillars:**  
1. **Every Mechanic Is Physical:** HP, bloat/loot cargo, HEAT/Temper, ammo, Apex status, Geode chiseling, and Anomaly evolution read visibly on 3D bodies and structures—zero text walls.  
2. **First-30-Seconds Clarity & Guaranteed First Win:** Always-visible Scale buttons on Desktop AND Mobile, muted-friendly expanding visual telegraph rings, diegetic world cues (`SMASH`, `GRAB`, `HOT POD` arrows), and a guaranteed `2`\-minute Starter Common Geode awarded on a player's first Hatch bank OR first Pod launch.  
3. **Zero Pay-to-Win / Zero Paid RNG:** Cosmetics, Puffer-Suit/Tentacle/Anomaly collar skins, Sanctuary themes, and server-wide Chaos Drops monetize hype and ego. Geodes, Anomaly Cores, hatch timers, Rigs, and Core Mods are strictly earned through play—zero paid mystery eggs or Robux timer skips.  
4. **Zero Real-Time CSG:** Pre-fractured modular `Part` assemblies wired to server-authoritative struts only. Never call `SubtractAsync` or `UnionAsync` at runtime.

# **1\. Visual Theme, IP-Safety, Visual Craft & Player Body**

## **1.1 Default World Aesthetic: Sun-Bleached Sunken Colosseum meets Sleek Sci-Fi-Industrial Containment Alchemy & Eldritch Glass/Clockwork Anomalies**

Smooth matte ceramic-composites, brushed satin gold with flush countersunk fasteners, glowing geometric conduits, liquid-chrome ferrofluid, stepped sun-scorched sandstone colosseum masonry, oxidized scrap steel, billowing ochre dust plumes, cerulean/amber core glow, and molten smelter bounce light.  
**ANTI-CLICHÉ VISUAL RULE (STRICTLY PROHIBITED):** Strictly ban medieval plate armor, heavy cast-iron rivets, literal mechanical pincer claws, wooden wagon wheels, and feathered angel wings across all player gear, monoliths, and constructs.

* **STRICT IP-SAFETY BLOCKLIST (11 Words — NEVER USE):** Do NOT use these words anywhere in Roblox titles, scripts, attributes, tags, Instance names, comments, UI strings, descriptions, or thumbnails: *Dune, Fremen, Arrakis, Harkonnen, Sardaukar, Stillsuit, Spice, Melange, Shai-Hulud, Crysknife, Thumper*. (Specifically replace any accidental "spice-amber" with "furnace-amber" or "amber".)  
* **Original World Vocabulary:** Map 1 Arena: **Folding Sandstone Colosseum (Sector 09\)** \| Default Scavenger Look: **Dust-Walker** \| Currencies & Props: **Alloy Shards**, **Vault Cores**, **The Keystone**, **Sealed Geodes**, **Rift Crystals**, **Oddity Relics**, **Vault Anomalies**, **Monolith Stamps**, **Cracked Name-Plates** \| Audio Pulse: **Basin Drum / Seismic Pulse**.

## **1.2 Color Palette, PBR Craft, Lighting & Audio**

* 

| Element | Hex / Tone | Material & Treatment |
| :---- | :---- | :---- |
| Pit Floor & Colosseum Stone | `#C9AE89` / `#8C7860` | Matte Concrete / Sandstone PBR (`Roughness 0.85–0.95`) |
| Outer Static Rim & Basalt Walls | `#23201E` / `#1F2228` | Dark Slate / Basalt, crisp figure-ground contrast |
| Load-Bearing Struts (Weak Points) | `#FF5E00` \-\> `#F59E0B` pulse | Neon recessed inside flush-fastened satin brass clamps |
| Alloy Shards (Everyday Currency) | `#00E5FF` / `#38BDF8` | Faceted Neon / Glass wedges w/ satin gold base cap (`#C89B4B`) |
| Vault Cores (High-Risk Loot) | `#FFB703` / `#FFD166` | Spinning brushed satin-gold Metal \+ Neon slits |
| Rift Crystals (Sanctuary Tier-Up) | `#9D4EDD` / `#B388FF` | Translucent Violet prism (faked SSS: Glass \+ Neon inner core) |
| The Keystone (Crown Prize) | `#FFF4B8` \+ `#E6C36A` / `#F59E0B` gimbals | White-gold orb \+ `200`\-stud vertical sky beam |
| Furnace HEAT / Temper Glow | Raw Amber \-\> Cobalt \-\> Violet \-\> Molten-Peak Gold | Live belly-porthole plasma tint & exhaust plumes |
| Hot Extract Pods Open Glow | `#00FF66` \+ golden spotlights | High-contrast beacon cutting through dust/dusk |
| Floor Hazard States | Amber fissures (`CRACKED`) \-\> Crimson `#E53935` (`CRITICAL`) | `SurfaceGui` crack overlay \+ dust `ParticleEmitter` \+ shake |

* **PBR & Shader Standard:**`ColorMap` (with **baked AO**), `NormalMap`, `RoughnessMap`, `MetalnessMap` (`512x512` props, `1024x1024` heroes). Crisp material contrast between matte stone (`0.85–0.95`), flush-fastened satin brass (`0.28–0.38`), and glossy glass/cores. Faked subsurface scattering (layered `Glass` \+ inner `Neon` core) on Belly Portholes, Rift Crystals, and Geodes. Warm orange smelter bounce static non-shadow `PointLight` (`#FF6B1A`, Range: 18, Brightness: 0.75) under smelter grates from the abyss below.  
* **2026 Unified Lighting & Streaming Settings:**`LightingStyle = Enum.LightingStyle.Soft`, `PrioritizeLightingQuality = false`, `ShadowSoftness = 0.50 (0.40–0.65 range)`, `Lighting.EnvironmentSpecularScale = 0.85–1.00`, `Lighting.EnvironmentDiffuseScale = 0.45`, crisp visibility inside `140` studs, subtle `ColorCorrectionEffect` \+ `BloomEffect`. 3-Tier Dynamic Wave Lighting shifts across consecutive waves (**Waves 1–2 Sun-Bleached Noon \-\> Waves 3–5 Golden Dusk \-\> Waves 6+/7+ Crimson Meltdown**) to fight visual fatigue without adding new geometry. `StreamingEnabled = Opportunistic` (`MinRadius: 64`, `TargetRadius: 256`; Pit shell, active Monolith, & North Billboard `ModelStreamingMode = Persistent`). Hard cap max 31 (\<= 31\) simultaneous `Highlight` instances; `Box` / `Hull` collision fidelity on modular parts.  
* **Adaptive Audio & Bus Hierarchy (Muted-Safe):** Basin Drum heartbeat, brass klaxon horns, tea-kettle steam whistles, metallic furnace GULP, muffled `0.6s` Pod low-pass exhale. Governed by the locked 5-tier Audio Bus Priority Hierarchy (Bus 1: PA & Milestones \[0 dB, ducks 4 & 5 by \-6 dB\]; Bus 2: Combat Counterplay \[-1 dB, ducks 4 & 5 by \-4 dB\]; Bus 3: Hero & Loot \[-3 dB\]; Bus 4: World & Megalith \[-7 dB\]; Bus 5: Ambient Beds \[-16 to \-22 dB, hard duck \-8 dB on collapse\]; reference BREAKLINE\_ART\_AUDIO\_BIBLE v1.5 Section 10.4 for full voices, rolloff, EQ & SFX stems). Every combat cue (`0.35s` Heavy telegraph, `SLIP` window, Pod open, Tray under raid) MUST read clearly **without audio** via bright expanding rings, flashes, and screen-edge flares.

## **1.3 Locked Player Body: Containment Gyro-Suit, Identity Split & 3-Zone Carry (Pair \#1 v1.2)**

**Identity Split:** At Sky Sanctuary / Base, players display their 100% personal custom Roblox R15 avatar (hair, layered clothing, accessories completely untouched; optional "Suit Up / Flex" emote toggle). Dropping into the Pit triggers an automated **`0.65s` liquid-chrome symbiote merge** encapsulating torso, limbs, and head into the aerodynamic shark-fin Containment Gyro-Suit. Retains base R15 hierarchy; recursive `character:FindFirstChild(att, true)` is preserved for 2026 Avatar Joint Upgrade compatibility; slanted luminous eyes flicker behind visor at \>=75% Heat.

* **3-Zone Carry Architecture:**  
  * **Zone 1 — Glass Gyro-Sphere Furnace Belly:** Smooth radial scaling (1.0x \-\> 1.45x via Back/Out tween), hinged front hatch, holding 12–16 client-only `CanCollide = false, Massless = true` props swirling in plasma. Stores Common Alloy Shards, Sandstone/Brass materials, and loaded rubble/canister ammo.  
  * **Zone 2 — Retractable Wing-Array & Floating Shard-Petals:** 2 shoulder emitter pods deploy translucent amber blade-rails \+ 6 floating 4-point crystal petal brackets (3 per side) on magnetic tether filaments. Stores Sealed Geodes (Amber/Cobalt/Violet), Rift Crystals, and overflow high-tier Alloy Shards. Petals shatter and spill on 66%/33% HP damage; wing-array tucks flush in white-gold at \>=75% Heat, during Heavy dash, and in Meteor Dive.  
  * **Zone 3 — 8-Notch Ratchet-Halo & Dorsal Orbital Arc:** Inner satin-gold chronograph halo rotating 45 deg on heavy loot lock-in, Temper tier jumps, or Perfect SLIP \+ outer semicircular arc of up to 5 floating magnetic cradles for high-value items (Vault Cores, Oddity Relics, Pet Cores, Mythic Obsidian-Gold Geodes). Center hub docks The Keystone with its 200-stud vertical sky beam.  
* **3 Ferrofluid Tentacles & Movement Dynamics:** 2 flank tentacles manage Zone 1 belly swallowing and Zone 2 petal racks; 1 dorsal scorpion-tail tentacle manages Zone 3 orbital halo docks. Heel ball-rollers provide skating strides with ground friction sparks. 3-layer CFrame spring secondary motion drives dynamic realism: orbital cores overshoot forward on stops, wing petals tilt and chime on turns, and the Gyro-Sphere belly jiggles backward during sprints. Dynamic camera zoom-out compensates for increased visual mass; hurtbox expands up to \+35% at full bloat.  
* **Physical Loot-Pickup Effort Tiers:**

| Tier | Duration & Speed | Target Drops & Storage Zone | Interruption & Feedback |
| :---- | :---- | :---- | :---- |
| **Tier 1: Quick Lash** | `0.12s`, 100% speed | Bulk Alloy Shards \-\> Zone 1 Belly; overflow high shards \-\> Zone 2 wing-tips | Uninterruptible; instant tentacle flick \+ belly chime |
| **Tier 2: Tech Drag** | `0.45–0.60s`, 75% speed | Geodes & Rift Crystals \-\> Zone 2 Petals; Cores/Relics/Pet Cores \-\> Zone 3 Halo (+45° tick) | Severed by 1 rival LIGHT strike; Raw-\>Rewritten liquid-chrome circuit coat |
| **Tier 3: Triple-Clamp** | `1.2–1.5s`, 35% speed | The Keystone \-\> Zone 3 center hub; Mythic Geode \-\> top orbital slot | Tug-of-War ring; interrupted by HEAVY strike or lost tug; heavy hydraulic clamp lock |

| Action | Sleek (0–1 Loot) | Bloated (Max Loot) | VFX / Audio Juice |
| :---- | :---- | :---- | :---- |
| **Idle & Run** | Skating strides on heel ball-rollers, 3 tentacles trail like chrome ribbons | Duck-waddle lean, Gyro-Sphere belly sloshing on turns, petals vibrating | Brass pressure-hiss footsteps \+ ground sparks \+ rattling loot clinks |
| **LIGHT (3-Hit Combo)** | L-Flank Whip \-\> R-Flank Whip \-\> Overhead Dorsal Tail Stinger Slam (0.24s / 0.24s / 0.30s beats; \~0.25s avg) | Heavy Flank Slap \-\> Dual-Whip Cross \-\> Bouncy Gyro-Sphere Belly-Pop | Snappy THWUMP / BONK \+ ferrofluid spark puffs |
| **HEAVY (Flying Furnace-Arc)** | 3 tentacles coil (`0.35s` flash), wings tuck flush \-\> slingshot rocket-kick | Tentacles brace floor, wings flare \-\> blazing flaming cannonball\! | Metallic inhale \+ glowing streak arc \+ expanding shock-ring |
| **Feint (Cancel HEAVY)** | Tentacles snap short mid-coil, wings un-tuck | Brief wobble bluff with false collar steam hiss | Fake dust puff, zero recovery lag |
| **SLIP / BRACE** | Perfect SLIP: Flank tentacles vault sideways, Ratchet-Halo ticks 45°, snagging 1 item | Rhythm BRACE: All 3 tentacles slap wobbling Gyro-Sphere belly upright | Brass CHING\! \+ `0.06s` hit-stop on Slip; rubbery squeak on Brace |
| **Hit / FUSE BLOWN** | Brief stumble skid on heel rollers | Pressure-Pop Butt-Slide: Legs kick up, front hatch blows, petals shatter, collar erupts 65% loot\! | Tea-kettle whistle \+ sliding scrape \+ spinning sparks |
| **SPIT (Tap \+ Hold-to-ADS)** | Dorsal tail whips grabbed canister; Hold-to-ADS aims tight crosshair | Hatch opens, amber cone projects; belly squeezes launching top loot item | Hollow THOOMP\! \+ instant shrink toward sleek weight |
| **Wing-Array Flare** | Shoulder pods idle flush with chassis | Petal rails deploy wide, glowing bright at \>=75% Heat | Resonant crystal humming \+ white-gold rim trails |

## **1.4 Skin Lines (Cosmetic Reskins Only — Identical Hitboxes)**

| Skin Line | Access | Silhouette & VFX on Gyro-Suit \+ 3 Tentacles (Pair \#1 v1.2) | Fair-Play Guarantee |
| :---- | :---- | :---- | :---- |
| **Dust-Walker (Default)** | Free Starter | Smoked obsidian matte shell (`#26282E`), sculpted ivory-sand ceramic plates (`#DDD4C4`), brushed satin gold trim (`#C89B4B`), amber-smoke tinted glass belly (`#1A1715`, glow `#FF9F2E`), 3 dark liquid-chrome tentacles (`#2B2E35`) | Base R15 hitbox, zero stat change |
| **Obsidian Foundry** | `1,200` Alloy | Charred matte slate (`#1B1C20`), gunmetal plates (`#4E4F56`), molten-orange seams (`#FF4800`), smoked magma belly glass, glowing charcoal embers | High-contrast orange seam outline |
| **Salt-Wraith** | `1,600` Alloy | Bleached enamel ceramic (`#EAE6DF`), pale slate trim (`#6E7682`), frost-cyan veins (`#00E5FF`), polar glacial glass belly, mercury-slick frost tentacles | High-contrast pale silhouette |
| **Gilded Sovereign** | `3,000` Alloy or Apex Peak \>= 4 | Ivory gloss chassis (`#F3EEE3`), royal satin gold trim (`#E6C36A`), white-gold veins (`#FFF4B8`), opalescent pearl glass dome, mirror-chrome tentacles | Cosmetic clout only |
| **Cyber-Scrapper** | Game Pass (`199 R$`) | Industrial slate (`#31363D`), hazard-yellow stripes (`#F5C400`), arc-amber conduits (`#FFC400`), oiled amber glass belly, braided industrial cable tentacles | Identical reach & timing |
| **Void-Basalt** | Game Pass (`249 R$`) | Cracked basalt charcoal (`#1D1824`), pewter trim (`#2B2038`), void-violet conduits (`#8A2BE2`), dark amethyst glass belly, translucent violet wing blades | Mandatory bright violet rim highlight (zero camouflage) |

# **2\. Three Nested Loops (Moment \-\> Session \-\> Meta)**

5. 

| Loop | Timeframe | Core Verbs | How It Hooks & Feeds Back |
| :---- | :---- | :---- | :---- |
| **Moment Loop** | `2–30 sec` | Crack \-\> Gulp \-\> Bloat \-\> Combo/Slip/Spit \-\> Trip or Brawl | Every item changes HP, knockback, wobble, and glass-belly visibility live; zero-sum `HEAT` rewards fighting and punishes whiffing. |
| **Session Loop** | `30+ min` (No Base Needed) | Endless `120s` Waves \-\> HOT Lift-Pod \-\> **Sky Tray** \-\> Obby Raid/Defend \-\> **METEOR DIVE** | Zero-buffer waves with combat-only DropTiles (solid CenterPad/rim), 0.40 Cold Bail vs. 0.65 Hot Launch Pods, **Brass Checkpoint Clamps** every `3` Hot Launches (\>=0.65 HEAT), upstairs shield decay \+ cooling multiplier, Overpressurized Piñata Dive-Lock targets beneath your glass tray, Still Hot Re-Entry Perk on METEOR DIVE, and Rear Brass Winch Cash Out to Sanctuary. |
| **Meta Loop** | Days–Weeks | Crack Geodes \-\> Appraise Relics \-\> Expand Sky Citadel \-\> Evolve Anomalies \-\> Sidegrade Rigs/Mods | Violet `Rift Crystals` drive targeted chases; Citadel wings add sidegrade functionality; spare hatched Anomalies power `8–10s` Overdrives AND defend Trays as `Guard Cards`; Apex Crown paints a server bounty. |

* **Action-Only Player Loop:** Players who ignore Sanctuary crafting still thrive inside endless waves—chasing finite `HEAT`, `FUSE BLOWN` streaks, live skybox Raid-Boss clout (*Most Heat Stolen* / *Longest Run*), and rare **Player Mutation Boss** transformations.  
* **Zero-Tutorial Onboarding & Tear-Down Chute Breach Dive:**  
  * **Sky Sanctuary Drop-Deck:** \-22° tilted translucent glass launch ramp directly facing live Sector 09 below. Appraisal Table, Excavation Cradles, and Cosmetic Racks are cleanly tucked behind the return pad so players immediately face the pit upon spawning.  
  * **Auto-Break Check-In Ribbon & Silent Stencil Wall:** Running across the deck snaps an auto-break ribbon accompanied by 5 physical pull cues and a 3-Panel Silent Stencil Wall (1. Fist \-\> Amber Crack \-\> Cube enters Belly, 2\. Glowing Full Belly \-\> Steam, 3\. Blue Hatch / Green Pod \-\> Gold Checkmark), completely free of intrusive guide mascots.  
  * **5–7s Tear-Down Chute Mini-Game (Target 6.0s):** Sanctuary \-\> Pit entry mini-game (distinct from mid-wave Sky Tray METEOR DIVE). Features 3 rotating chute skins on Runs 2+: Corporate Elevator Shaft, Supermarket Loading Bay, and Sandstone Furnace Funnel (with Fast-Drop skip button; equipped Pet rides along cosmetically). Plays across 3 beats: Crash & Swell (0–2s), Dodge & Boom (2–4.5s), and Target & Beacon Lock (4.5–6s).  
  * **Drop Charge Entry Buff Tiers:** Passive (0–2 nodes: 4-stud clean landing puff); Bronze (3–5 nodes: 8-stud ring, 10s \+15% swing speed / \+0.10 (+10%) HEAT); Silver (6–9 nodes: 12-stud shockwave, 12s \+20% move speed / \+25% smash damage against Tier A-B clutter \+ 1 pre-loaded rubble ammo); Gold (10+ nodes & Bullseye & 0 red hits: 18-stud shockwave, 15s \+30% move & swing speed, non-lethal pushback, \+0.25 (+25%) HEAT).  
  * **10 Voiced & Stamped PA Micro-Callouts (\<=1.2s, 1–3 words, Muted-Safe):** "BREAK. BAG. BAIL.", "SMASH IT\!", "DODGE RED\!", "DROP IN\!", "BANK IT.", "PODS HOT\!", "FUSE BLOWN\!", "KEYSTONE LIVE.", "BREACH\! RUN.", "CLEAN GETAWAY."  
  * **Guaranteed First Win:** First Hatch bank OR first Pod launch awards the guaranteed 2-minute Starter Common Geode.

# **3\. Three Rotating Worlds & Six Incursion Vaults**

All incursions run on **one shared modular codebase** inside a locked **Single Central Pit Topology (Folding Sandstone Colosseum, Sector 09\)** where all Monoliths rotate and drop into the same arena bowl.  
**Post-Launch Alt Mode Backlog Note (Sector March):** A large-scale multi-monolith desert expedition featuring moving containment lock-in perimeter walls and roaming armored Relay-Pods is cataloged for post-launch evaluation after the Core Single-Pit loop is fully tuned.

* 

| \# / Incursion Monolith | Visual Identity & Aesthetic Blend | Signature Architecture & Scale | Release Status |
| :---- | :---- | :---- | :---- |
| **\#1 The Sunken Monolith** | \~55% Ancient Sandstone Vault x \~25% 1990s Brutalist Corporate Office x \~20% Corner Supermarket & Suburban Kitchen | `~95` studs; folding sandstone slabs, 7 landmarks, skylight crown | **MVP Launch — Deep-Dive Locked (Easy–Medium)** |
| **\#2 The Kiln-Cistern** | \~50% Ancient Terracotta Pottery Kiln x \~30% Retro Tiled Swimming Pool x \~20% Corner Coin-Op Laundromat (industrial copper cooling pipes & flooded mosaic tile basins) | `~100` studs; twin kiln chimney stacks, 7 landmarks, steam geysers, washer-drum gallery, Lazy-Susan turntables, stamp pistons, skylight crown | Post-MVP Queue — Deep-Dive Locked (Medium) |
| **\#3 Cathedral Bell-Cage** | \~55% Oxidized Acoustic Cathedral x \~45% Industrial Pipe Foundry (verdigris-bronze `#474B44`, raw bronze cracks `#7D5A36`, tarnished gold/brass pipes `#A07D42`/`#C89B4B`, smoked stained-glass lancets) | `~105` studs; 7 landmarks, shattering organ panes, tuning-chimes, acoustic flasks, swinging clapper pendulums, rolling sound rings, zipline cables, drum-skin trampoline | Update 1+ / Mutated — Deep-Dive Locked (Medium–Hard) |
| **\#4 Leviathan Rib-Vault** | Carved Architectural Bone-Limestone Vault (zero gore) x Hydraulic Pressure Rig (bleached chalk-limestone, bronze tension cables, amber resin sacs) | `~120` studs; popping amber resin pods, hinged arched rib ramps, hydraulic spine-lifts, monkey-bar rib swings | Update 1+ / Mutated |
| **\#5 Orbital Drop-Tower** | Industrial Foundry Shaft x Orbital Control Tower (gunmetal slate, hazard yellow-black striping, perforated grating, plexiglass booths) | `~200` studs; shearing cable clamps, sweeping crane booms, radial wind-tunnel fans, scissor-lifts, rocket-tube extract docks | Update 3+ (Map 2\) |
| **\#6 Inverted Reliquary** | Floating Clockwork Astral Sanctuary x Mirror Observatory (charred basalt, ivory porcelain seals, mirror-gold astrolabe rings, violet rift-glass) | `~110` studs; mirror sun-reflectors, domino pillar rings, rotating wall faces, disappearing stepping tiles, low-G tilt bridges | Update 3+ (Map 3\) |

**Monolith \#1 Deep-Dive (The Sunken Monolith — 7 Iconic Landmarks):**

| \# | Landmark | Visual Structure & Atmosphere | Gameplay Role & Interactions |
| :---- | :---- | :---- | :---- |
| **1** | **The Pharaoh's Check-In (South Skirt — Ground)** | Sandstone arch jammed with crooked supermarket sliding glass doors & monolithic reception desk flanked by turnstiles | Entry choke & first-5s pop-bait: Assay Jars, stuck Shopping Carts, towering Soda Pyramid, smashable monitors pop Shards; brittle sliding glass doors lead into Atrium; desk provides low cover |
| **2** | **Aisle 4: Soap & Oil (West Skirt — Ground)** | Checkered supermarket linoleum crashing straight into raw sandstone with collapsed gondola shelving | Chemical hazard pit: Cooking-Oil drums (1.4x slip), Soap-Foam jugs (pinball \+ 5s coating), Aerosol Rocket Crates, Porcelain Dish racks; instant grease-drift & rolling fuel-explosion zone |
| **3** | **The Copier Ramp (East Exterior Folding Slab)** | Sandstone Folding Slab bolted to a tilted beige steel office hallway & industrial copier unit | Snap 120 HP clamp \-\> hinges down at 28 deg as tilted carpeted pedestrian ramp lined with topple-able filing cabinets to Mid-Belt galleries |
| **4** | **Glass Conference Tunnel (East Mid-Belt Wing, Y=24–40)** | Tilted 90s corporate wing & shatterable acoustic glass bridge jutting across/beside the central shaft | High-risk lane: 6-pane Glass Domino Wall, ink/fuel-leaking Copiers & CRT monitors, rolling swivel chairs, sparking Breaker Box; HEAVY shatters glass beneath rivals; flanked outside by Spring-Loaded Piston Kickers |
| **5** | **Atrium Core & Fire Gong (Hollow Center, Y=0–58)** | Vaulted sandstone cylinder jammed with floating cubicle walls & central spinning reactor cage | Spinning 3-Point Brass Tumbler Reactor Cage (spills top Cores & Keystone; mixed-height HEAVY/SPIT locks), Revolving Sand-Sweep Bar (jam hub-pin 6s), 4 Steam Riser Pipes (32-stud launch), 2 Counterweight Slabs, wall-mounted Brass Fire Gong (triggers 10s Basin Drum pulse) |
| **6** | **The Half-Kitchen Overlook (North Mid-Belt, Y=38–54)** | Cantilevered suburban tiled kitchen & living room tilted 12 deg into basalt with stainless sink & dangling cabinets | Hold-to-ADS SPIT sniper balcony; hanging copper pans & mugs, humming Freezer Door (shatter for frost-steam push\!), ripped Leather Couch Trampoline launching up to Crown |
| **7** | **Boardroom Skylight Crown (Roof Apex, Y=58–95)** | Pyramid peak fused into massive shattered fluorescent brass-framed skylight dome | Overturned boardroom chairs circling 20x20-stud Brittle Amber Skylight plunging straight onto Reactor Cage — \#1 METEOR DIVE bullseye\! Exterior bookmark: Dangling Filing-Cabinet Pendulum above North climb stairs (snipe cable bolt w/ Hold-to-ADS SPIT) |

**Monolith \#2 Deep-Dive \[LOCKED — Post-MVP Queue\]: The Kiln-Cistern (\~100 studs, Shared Sector 09 Pit)**  
Drops onto the exact same 48x48 CenterPad in Folding Sandstone Colosseum (Sector 09). Incursion blend: \~50% Ancient Terracotta Pottery Kiln x \~30% Retro Tiled Swimming Pool x \~20% Corner Coin-Op Laundromat (integrating industrial copper cooling pipes and flooded mosaic tile basins). Uniform \~20% sun-bleached desert dust wash over matte clay/burnt terracotta (\#8C583A / \#B86B4B, R: 0.88–0.92), crackle-glazed celadon ceramic (\#7FA69D, R: 0.28–0.38), retro aqua/cream mosaic tile (\#4DA6A1 / \#E3DAC9, R: 0.35–0.45), scorched copper pipes (\#9A5A3A, R: 0.32–0.42, M: 0.88), blown glass vats (\#D8E4E0, Tr: 0.45–0.55), and brushed satin-brass valve collars (\#C89B4B, flush countersunk fasteners only). Zero cast-iron rivets, medieval masonry, wooden barrels/wagons, pincer claws, or angel feathers. Vertical framing: Skirt (Y=0–22), Mid-Belt (Y=22–60), Crown (Y=60–100). Human-scale anchors: standard chrome coin-washers jammed in 25-ft kiln flues, fiberglass pool springboards jutting from clay chimneys, laundry baskets beside amphorae.  
**7 Iconic Landmarks:**

| \# | Landmark & Vertical Zone | Visual Structure & Reality Blend | Gameplay Role, Props & Interactions |
| :---- | :---- | :---- | :---- |
| **1** | **The Coin-Slot Arch (South Skirt — Ground, Y=0–16)** | Terracotta arched kiln mouth jammed sideways with a retro coin-op laundromat vestibule and twin glass-door dryers | Entry choke & first-5s Tier A pop-bait: towers of crackle-glazed celadon jars, plastic detergent jugs, porcelain mugs, and brittle dryer-window glass discs leading straight into the flooded atrium; dryer frame gives low cover. |
| **2** | **Wash-Cycle Alley (West Skirt — Ground, Y=0–18)** | Checkered retro aqua-and-cream pool tile deck colliding with terracotta brick baffles and cracked blown-glass detergent vats | Chemical & pinball hazard pit: Laundry-Detergent Soap-Foam vats (pinball bounce \+ 5s white coating, extinguishes fire), Hot Glaze / Oil-Grease runoffs (1.4x slick skid), arcing dryer power cords across wet tiles (shock-stutter puddles), and rhythmic **Kiln Stamp Pistons** (vermilion floor telegraph \-\> yeets fighters / pops jars). |
| **3** | **The Tile-Chute Ramp (East Exterior Folding Slab, Y=0–34)** | Curved terracotta kiln heat-shield bolted to a steel cooling-pipe ladder and blue retro pool-lane bulkhead | Snap 120 HP satin-brass latch clamp \-\> slab hinges down at 28 deg as a wet mosaic-tile slide-ramp lined with smashable ceramic urn racks and topple-able copper conduit stanchions ascending to Mid-Belt. |
| **4** | **Drying-Drum Gallery (East Mid-Belt Wing, Y=24–44)** | Tilted corner laundromat corridor jammed sideways through the kiln wall with 4 front-loading glass washer drums and cooling tubes | Smash circular glass portholes for Tier A/B shard pops (intact drums intermittently spin and knock players sideways); 6-pane Blown-Glass Cooling Tube Domino Wall, leaking boiler-fuel canisters, and exterior **Lazy-Susan Ceramic Turntables** (rotating CFrame discs flinging loose loot/fighters). |
| **5** | **Kiln-Boiler Core & Dampers (Hollow Center, Y=0–62)** | Vaulted stepped terracotta chimney dome encircling a shallow flooded mosaic cistern basin and central spinning reactor cage | **Spinning Enamel-Drum & Copper Boiler Reactor Cage** (3 concentric tilted washing-drum rings w/ mixed-height HEAVY/SPIT weak-point locks spilling Cores & Keystone), **Rotating Scorched-Copper Valve-Sweep Arm** (jam brass relief pin for 6s), 4 **Vertical Steam Geyser Vents** (32-stud launch), 2 hanging Kiln-Counterweight Bricks, and **Brass Boiler Pressure Gong** (triggers bonus 10s Basin Drum pulse \+ steam burst shaking upper jars loose). |
| **6** | **The Diving-Board Mezzanine (North Mid-Belt, Y=40–58)** | Cantilevered turquoise retro swimming pool deck tilted 10 deg inside burnt clay ribs, complete with tiled starting blocks and underwater mosaic steps | High-visibility copper handrail perch for **Hold-to-ADS SPIT** sharpshooting down into the flooded atrium; **Ripped Fiberglass Springboard** (reuses Couch Trampoline impulse launching fighters straight up to the Crown\!). |
| **7** | **Twin Kiln-Chimney Crown (Roof Apex, Y=62–100)** | Paired towering terracotta smoke stacks framing a central blown-glass boiler skylight dome | **22x22-stud Brittle Blown-Glass Boiler Skylight** plunging straight through steam haze onto the Spinning Boiler Reactor Cage — **\#1 METEOR DIVE bullseye\!** Exterior bookmark: **Dangling Ceramic Kiln-Bell Counterweight** suspended above North pool-ladder stairs (snipe satin-brass tension bolt w/ Hold-to-ADS SPIT to drop onto climbers or burst Tier C ammo below). |

* **Macro Integrity & Thermal Shift Twist:** Permanent 100% \-\> 0% Macro Integrity collapse pops celadon-ceramic & copper boiler shards; every 25–30s Thermal Shift, brass kiln-damper shutters slam closed venting scalding white quench-steam plumes before new `#FF5E00` blisters iris open across cooled tile panels.  
* **Zero-New-System Reuse:** Reuses Monolith \#1's 2-Stage Chemistry verbatim (kiln fuel drums \= 0.15s rolling flashwave; detergent foam \= pinball suds \+ extinguishes fire; hot glaze \= 1.4x slick; flooded mosaic \+ breaker box \= shock-stutter) and reuses existing CFrame/impulse toy controllers (Lazy-Susan Turntables \= rotation, Stamp Pistons \= timed knockback, Washer Drums \= radial bounce, Springboard \= Couch Trampoline vector, Steam Geysers \= Steam Riser 32-stud launch).  
* **Post-MVP Queue Guardrail:** Design-locked for Post-MVP Queue — do NOT build in Breakline.rbxlx until MVP v1.0 ships and is playtest-validated.

**Monolith \#3 Deep-Dive \[LOCKED — Update 1+ / Mutated\]: Cathedral Bell-Cage (\~105 studs, Shared Sector 09 Pit \| Difficulty: Medium–Hard)**  
Drops onto the exact same 48x48 CenterPad in Folding Sandstone Colosseum (Sector 09). Incursion blend: \~55% Oxidized Acoustic Cathedral x \~45% Industrial Pipe Foundry. Uniform \~20% sun-bleached desert dust wash over oxidized verdigris-bronze (`#474B44`, R: 0.44, M: 0.85), raw bronze cracks (`#7D5A36`, R: 0.40, M: 0.85), tarnished gold/organ-pipe brass (`#A07D42`/`#C89B4B`, R: 0.28–0.38, M: 0.88–0.90, flush countersunk fasteners only), smoked stained-glass lancets (`#2E3440`/`#6B4C7A`/`#9A743B`, Tr: 0.40–0.55), and foundry basalt/grated steel (`#1F2228`/`#2E323A`). Boss silhouette safety vs. Update 3+ Maw-Bell: upright ribbed belfry tower using amber/white-gold (`#FFB703`/`#FFF4B8`) harmonic rings vs. the hovering upside-down Maw-Bell boss's hostile vermilion (`#E53935`) core. Zero medieval plate armor, cast-iron rivets, wooden scaffolding/pews/wagons, pincer claws, or feathered angel statues. Vertical framing: Skirt (Y=0–22), Mid-Belt (Y=22–62), Crown (Y=62–105). Human-scale anchors: folding metal choir-bench racks, steel foundry pouring ladles, sheet-music lecterns, and chained welding tanks beneath 30-ft organ pipes.  
**7 Iconic Landmarks:**

| \# | Landmark & Vertical Zone | Visual Structure & Reality Blend | Gameplay Role, Props & Interactions |
| :---- | :---- | :---- | :---- |
| **1** | **The Foundry Vestibule (South Skirt — Ground, Y=0–18)** | Oxidized verdigris-bronze lancet arch jammed crookedly with sliding foundry blast baffles, metal choir-bench racks, and welding carts | Entry choke & first-5s Tier A pop-bait: acoustic resonance flasks, hanging brass tuning-chimes, brittle smoked stained-glass door lancets, and slag mugs leading into the nave; steel pouring benches offer low cover. |
| **2** | **Quench-Pipe Nave (West Skirt — Ground, Y=0–20)** | Dark basalt foundry casting trenches colliding with stepped cathedral nave aisles under low slit windows and steam-condenser pipes | Chemical \+ timing pit: Quench-Oil drums (1.4x slick skid \+ 0.15s rolling flashwave), Pickling-Foam vats (pinball bounce \+ 5s coating, extinguishes fire), live arc-cables in condensate puddles (shock-stutter), and floor-skimming Rolling Sound Rings (jump or Perfect SLIP for bonus HEAT, else bounces bloated players sideways). |
| **3** | **The Organ-Pipe Ramp (East Exterior Folding Slab, Y=0–38)** | Curved verdigris-bronze acoustic louver shield bolted to tarnished-gold organ flue pipes and steel gantry walkway | Snap 120 HP satin-brass tension clamp \-\> hinges down at 28 deg as a ribbed bronze pipe slide-ramp lined with smashable tuning-chimes and glass conduit lamps ascending to Mid-Belt. |
| **4** | **Stained-Glass Clerestory (East Mid-Belt Wing, Y=24–46)** | Tilted cathedral gallery jutting sideways out of the foundry frame with a 6-pane organ-pane domino bridge over open drops | High-risk brawl lane: 6-pane Shattering Organ-Pane & Stained-Glass Domino Wall, fuel-leaking casting flasks, brittle metal lecterns, and anchored exterior Zipline Cables shooting diagonally to North Mezzanine (fast vertical rotation, snipeable mid-ride via Hold-to-ADS SPIT). |
| **5** | **Bell-Foundry Belfry Core (Hollow Center, Y=0–64)** | Ribbed bronze-and-steel belfry shaft framing inverted giant foundry casting bells hung upside down inside the steel cage | Spinning Pipe-Organ Reactor Cage (3 tilted chime rings w/ mixed-height HEAVY/SPIT weak-point locks spilling Cores & Keystone), 2 Swinging Clapper Pendulums (floor-arc telegraph; snap 120 HP brass pivot pin to drop as Tier C wrecking ball), 4 Organ-Blower Air Shafts (32-stud launch), 2 Foundry Counterweight Bells, and wall-mounted Resonance Tuning-Bell (bonus 10s Basin Drum pulse \+ expanded sound ring). |
| **6** | **Choir-Gantry Mezzanine (North Mid-Belt, Y=42–60)** | Cantilevered perforated-steel foundry catwalk tilted 10 deg against curved verdigris balustrades and an oxidized brass organ console | Prime Hold-to-ADS SPIT perch watching Belfry Core & Zipline Cables; Tensioned Acoustic Drum-Skin Trampoline (reuses Couch Trampoline impulse straight to Crown); exterior Resonator Counter-Seal (Tier D skill lock — SLIP-reflect harmonic/slag hit for bonus high-tier loot). |
| **7** | **Rose-Window Belfry Crown (Roof Apex, Y=62–105)** | Jagged verdigris spire-cage laced with taut steel zipline tension cables framing an apex skylight oculus | 22x22-stud Brittle Smoked Stained-Glass Rose Skylight plunging straight onto Reactor Cage — \#1 METEOR DIVE bullseye\! Exterior bookmark: Dangling Bronze Bell-Mold Counterweight above North catwalk stairs (snipe satin-brass tension bolt w/ Hold-to-ADS SPIT). |

* **Macro Integrity & Thermal Shift Twist:** Critical (39%–1%): inverted bells hum into a dissonant chord while pipes vent crimson steam; 0% Collapse pops glass-harmonica shatter \-\> bronze bell toll \-\> cascading pipe avalanche. Every 25–30s Thermal Shift, bronze acoustic louver dampers slam closed venting scalding white quench-steam plumes (0.6s dead-silence beat\!) before fresh `#FF5E00` blisters iris open across cooled bronze panels.  
* **Zero-New-System Reuse:** Reuses existing controllers — Zipline Cables (Updraft linear spline \+ mid-air SPIT snipe flag), Swinging Clapper Pendulums (oscillating CFrame hinge \+ 120 HP drop-pin), Rolling Sound Rings (Basin Drum expanding ring scaled to floor lanes), Organ-Blower Air Shafts (32-stud Steam Riser), Drum-Skin Trampoline (Couch Trampoline vector), and Quench-Oil / Pickling-Foam / Condensate Arc (exact 2-stage chemistry from \#1/\#2).  
* **Build Guardrail:** Queue under Update 1+ — do NOT build in Breakline.rbxlx before MVP v1.0 ships and is playtest-validated.

**Macro-Pinata Grammar, Regeneration & Chemistry:**

* **Macro-Pinata of Micro-Pinatas:** Tier A Instant-Pop rage-room clutter (0 loose rubble slots, instant shard puffs), Tier B Structural Crunch (2–4 hits to collapse into ramps), Tier C Chain-Reaction Toys (falling fixtures, exploding fuel lines), Tier D Skill Locks & Fights Back (pressure valves and counter-attack cores).  
* **2-Layer Regeneration:** Permanent Macro Integrity degrades 100% \-\> 0% per wave; 25–30s Thermal Shifts reseal surface blisters and restore light clutter to maintain platforming flow.  
* **5 Universal Vault Counter-Attacks:** Directional Steam Blow-Offs (0.5s pale-orange strobe, 18-stud horizontal windblast knocking climbers), 10s Basin Drum Seismic Wave (0.4s contracting ring, 32-stud/s expansion; jump or SLIP grants \+0.15 (+15%) free HEAT on 0.00–1.00 gauge), Rotational Collar Buck (30 deg CFrame snap shaking perimeter ledges), Molten Slag Lobbers (1.0s shrinking crimson target circles; Hold-to-ADS SPIT returns to sender), and Pinch-Clamp Aperture Doors (0.6s amber-red strobe, 1.8s slam catching hasty sprinters).  
* **2-Stage Chemistry & Rim Breakable Clutter:** Ignited fuel spills cause a 0.15s rolling WHOOSH-BOOM-BOOM flashwave; cooking oil/motor grease creates 1.4x slick skids; soap foam causes pinball bounces and 5s blinding coats; water cooler puddles conduct shock stun; water/foam extinguishes burning oil. Rim is populated by destructible crates, power junction boxes, and floodlights.

## **Four Mandatory Anti-Boring-Box Vault Rules (All Maps)**

6. **Towering Scale:** `2.5–3x` monumental towering scale relative to `48x48 CenterPad`;  
7. **Destruction Reshapes the Map:** broken outer slabs fold into **climbable ramps/bridges**;  
8. **Readable Heartbeat:** `~10s` telegraphed **seismic Basin Drum pulse** nudges fighters and scatters rubble ammo;  
9. **Nested Reveal:** nested **spinning inner brass reactor cage** revealed inside.

**Escalating Wave Drop Ladder:** Waves `1–2` Standard (`1.0x–1.5x` richness) \-\> Wave `3`**Checkpoint Clamp \#1** \+ Overcharged Vaults (`2.0x`) \-\> Waves `4–5` Mutated Vaults \+ denser `Rift Crystals` \-\> Wave `6`**Checkpoint Clamp \#2** \+ guaranteed *Breach Rift Boss* \-\> Wave `7+` Meltdown Tier (crimson dusk lighting \+ top drop tables).

# **4\. Zero-Buffer Endless `120s` Wave Cycle (Replaces Old 3-Phase Flow)**

NO Last Man Standing. NO permanent elimination. NO forced lobby return between waves. The 48x48 CenterPad and outer basalt rim stay permanently SOLID so players may remain in the Pit across multiple waves without dying to a map timer. The 12 DropTiles over the smelter abyss break STRICTLY from combat and chaos (airborne HEAVY Dive-Slams, METEOR DIVE craters, Volatile Canisters, localized Monolith hits / Basin Drum spikes—local crimson `#E53935` warning zones, never a global timed collapse). Initial entry from Sanctuary runs via the **Tear-Down Chute Breach Dive**, while mid-wave drops from Sky Trays plunge via **METEOR DIVE**. Every wave runs continuously on a crisp **`120s` clock**:

| Window | Clock | N/S Bank Hatches | E/W Solo Hot Pods | Exact Mechanics |
| :---- | :---- | :---- | :---- | :---- |
| **Drop & Crack** | `0:00–0:20` | OPEN | CLOSED | Monolith slams onto `CenterPad` (accepts incoming **METEOR DIVE** impacts from Sky Trays\!). `4–6` amber load-bearing struts glow. First cracks pop Shards/rubble and trigger **3-icon Micro-Perk Pill Strip** (`3.5s`, top-center, non-blocking, auto-picks center). |
| **Scramble & Bank Trips** | `0:20–1:25` | OPEN | CLOSED | Outer slabs fold into ramps; inner reactor cage bursts (`45` studs/s non-lethal push) spilling **Vault Cores**, **1 Keystone**, **Sealed Geodes**, **Rift Crystals**, and **Oddity Relics**. Variable Wave Roll (*Quiet Greed / Swarm / Glutton Feast / Pinball Chaos / Breach Rift*). N/S Hatches safely bank **`100%` Alloy \+ `60%` Cores** and deflate you sleek (**strictly block** Keystone, Geodes, Rift Crystals; never advance Streak or Checkpoints; rejected items rebound 4 studs w/ red X flash). |
| **HOT Pod Window / Next Wave Incoming** | `1:25–2:00` | SLAMMED SHUT | OPEN (`#00FF66`) | Dusk tween \+ industrial klaxon. East/West **Solo Pneumatic Lift-Pods** unlock with a two-tier HEAT rule: **`HEAT 0.40–0.64 = Cold Bail`** (saves loot to Sky Tray Hot Cache, keeps current RUN STREAK without \+0.5x tick, does NOT tick Checkpoint Clamp, grants minimal Re-Entry Perk: \+0.05 HEAT only); **`HEAT >= 0.65 (Overcharged) = Hot Launch`** (saves loot to Sky Tray, ticks RUN STREAK \+0.5x up to 3.0x cap, ticks Brass Checkpoint Clamp every 3rd Hot Launch on Waves 3/6/9..., and grants full "Still Hot" Re-Entry Perk). (`COLD CORE` warning if \<0.40). **`1` passenger per launch**, `10s` cycle (**max `3` launches/Pod \= `6` total escapes/wave**), `2.0s` seal (`1.4s` w/ `QuickSeal`), **`CONTESTED!`** timer pause. **`+15s` Hard Sudden Death** if contested right at `2:00`. Uncontested launch triggers `0.6s` low-pass exhale \+ skyward tether to your **Sky Tray** (always lands on your Sky Tray first; hold the Rear Brass Winch Pad 2.2s to Cash Out to Sky Sanctuary). |
| **Zero-Buffer Reset** | `2:00` | RESET | RESET | Combat-broken DropTiles snap back (`State = "Solid"`), increments Wave Counter, shifts lighting tier, and slams the next Monolith onto CenterPad with a non-lethal outward radial push wave onto the solid rim/pad edge. Players holding unbanked Pod-only loot or full Core racks through a skipped Pod window enter **Overpressurized**. |

**One-Job-Per-Lift Route Lock (Zero Overlap):**

| Route | Direction | Exclusive Job | Extraction & Streak Rule |
| :---- | :---- | :---- | :---- |
| **N/S Bank Hatches** | Stay in Pit | Fast mid-wave dump (100% Alloy \+ 60% Cores); deflates sleek immediately | Safe partial only (blocks Keystone, Geodes, Rift Crystals; zero Streak/Clamp) |
| **E/W HOT Lift-Pods** | Pit \-\> Your Sky Tray | ONLY exit for Pod-only loot (6 seats/wave, 1:25–2:00, CONTESTED\! pause) | Yes: 0.40–0.64 Cold Bail (saves loot, no Streak/Clamp) vs. \>=0.65 Hot Launch (ticks Streak \+0.5x, Clamp counter, full Still Hot Re-Entry Perk) |
| **Rim Steam Updrafts \[U1\]** | Pit \-\> Someone Else's Sky Tray | Pure pirate raid entry into 12–15s Sky-Obby (3.5s smoke ribbon, snipeable by SPIT; max 2 climbers) | No — NEVER visits your own Tray; stolen parcel drops you back into the Pit for a manhunt until 1:25–2:00 HOT Pods |
| **METEOR DIVE** | Your Sky Tray \-\> Pit | Blazing 1.4s comet drop onto next Monolith skylight OR an Overpressurized Piñata below | N/A — keeps RUN STREAK, activates Still Hot Re-Entry Perk, re-pressurizes Tray shield |
| **Rear Brass Winch** | Your Sky Tray \-\> Sky Sanctuary | Hold 2.2s (2.0–2.5s) crane lift permanently banking Hot Cache & triggering reverse de-merge into personal R15 avatar | Yes — Run Ends (resets RUN STREAK to 1.0x, cools TEMPER, forfeits Re-Entry Perk) |
| **Abyss Steam-Vent** | Below Y \<= \-28 \-\> Mid-Air over Pit | Fallback recovery from combat-broken DropTiles: 35 HP dmg \+ spills 65% items / 50% Alloy onto nearest solid rim \+ 2.0s launch 45 studs up | No — height lets survivors chain straight into airborne HEAVY Dive-Slam |

**Update 1 Extraction Twists:** Introduces Rotated Compass Sockets (shifting Hatch/Pod positions), Express/Surge Pod Pairs (half cycle time), Jammed Release Latches (quick tap minigame to seal), and Wave 7+ Meltdown Flash-Hatches (brief 10s emergency banking windows).

# **5\. Combat, `HP` Bars, `FUSE BLOWN` & Zero-Sum `HEAT` / Rarity Split**

## **5.1 Four Always-Visible Action Buttons (Desktop AND Mobile)**

Explicit Scale-based `TextButton`s anchored bottom-right inside `LocalPlayer.PlayerGui` (`ResetOnSpawn = false`, `ScreenInsets` safe from phone cutouts, thumbstick, and Jump button) so BOTH mouse clickers and mobile thumbs see live cooldown sweeps. Keyboard binds work identically.

10. **LIGHT `[LMB / J]` — 3-Hit Rapid Combo (0.24s / 0.24s / 0.30s beats; 0.04s finisher hit-stop):**  
    Sleek: *L-Whip \-\> R-Whip \-\> Overhead Dorsal Tail Stinger Slam (0.24s / 0.24s / 0.30s beats; 0.04s finisher hit-stop)*.  
    Bloated: *Heavy Slap \-\> Cross-Whip \-\> Bouncy Belly-Pop Finisher* (stronger knockback).  
    Cancel Beat 1 or Beat 2 directly into `HEAVY` or `Feint`. Beat 3 knocks target backward out of melee range (zero stunlock\!).  
11. **HEAVY `[Shift / F]` — `Flying Furnace-Arc` (`2.2s` cd, `0.35s` flash telegraph):**  
    Rocket-kick lunge (sleek) or blazing flaming cannonball (bloated). `~16`\-stud range, `65` studs/s.  
    **Feint:** Slide finger off button / cancel during windup \-\> snaps short w/ fake dust puff.  
    **Airborne Dive-Slam (Replaces removed `SLAM [Q]`\!):** Pressing `HEAVY` mid-air triggers `-95 Y` meteor slam (`14`\-stud shockwave; `20` w/ `SeismicBoots`, double-cracks DropTiles, pops loot `+25/+35 Y`).  
    Strut `40` dmg (`3` hits snaps `120 HP` strut); Rival `35` dmg (scales up w/ bloat\!), `~0.8s` butt-slide spilling `1–3` loose items, heavy `HEAT` siphon.  
12. **SLIP / BRACE `[Space / K]` — Single Context Button (`0.30s` window \+ `100ms` server grace):**  
    Inside an incoming enemy `0.35s` telegraph flash \-\> **Perfect SLIP** (slick tentacle vault sideways, dodges hit, **double `HEAT` siphon**, steals `1` item, staggers attacker). Client-buffered so `150–250ms` mobile ping feels fair\!  
    While wobbling \-\> **Rhythm BRACE** (tentacles slap wobbling belly back to center).  
13. **SPIT `[E]` — Belly-Cannon / Hurl (Tap \+ Hold-to-ADS Spec):**  
    **Tap (\< 0.18s):** 0.22s quick-fire blast with 2-stud recoil toward auto-assist target.  
    **Hold (\>= 0.18s):** Smooth camera FOV tighten (70° \-\> 50°) over-the-shoulder wobble-aim clearing Gyro-Sphere belly sightline. The front belly hatch pops open, projecting a pulsing amber warning cone so rivals read sniper intent. Displays a pinpoint reticle at Sleek (0–1 loot) and an oscillating amber wobble bracket at high bloat (stabilized at center pinch or via Rhythm BRACE). Local client projects an 18-stud dotted amber trajectory arc. Release to fire; slide finger off button or tap LIGHT/SLIP to cancel with zero ammo lost.  
    **Ammunition & Damage:** Grabs rubble (35 strut / 50 w/ `ArmorPierce`, 30 rival) or Fuel Canisters (65 AoE in 14 studs). If empty-handed, squeezes belly to launch top loose loot piece (40-stud range, 20 dmg, instant bloat reduction, snipes updraft climbers). Airborne HEAVY Dive-Slam directly combos with Monolith \#1 Skylight Crown. Skins alter cosmetic visuals and SFX only; alternate ranges or arcs are strictly Alloy-only Core Mod sidegrades (Zero-P2W).

## **5.2 HP Bars, `FUSE BLOWN` Knockdowns (NO Respawn) & Anti-Cheese**

* **No Respawn on `0 HP`:**`MaxHP = 100` (scales smoothly to **`135` HP** at max bloat). Sleek duels: `~6–10s` (`12–18s` w/ Slips); bloated juggernaut: `~12–25s`.  
* **Incremental Threshold Spills:** Crossing **`66%`** and **`33%`** HP pops `1–2` loose items onto the stone (`0.5sVictimLockout`).  
* **0 HP \= FUSE BLOWN:** Dramatic **`3.5s`** comic steam-out deflate sprawl (`2.6s` w/ `QuickVent`), dropping **`65%` of unbanked Cores/Geodes/Relics/items (Zones 1–3) and 50% of Alloy Shards per GameConfig** in a ring around you. Pop straight back up **sleek & empty at `65` HP** with a **`1.5s` spark shield**—smart rivals pivot to glowing bloated carriers (organic anti-grief), while you stand up thin, fast, and hungry for a genuine grudge rematch\!  
* **Kill Siphon (Attacker Reward):** Triggering a `FUSE BLOWN` grants **`+25` HP**, **full stability reset**, and a **`2.0s` speed snap** to fight off vultures.  
* **Abyss Fall Anti-Cheese (`Y <= -28`):** Deals **`35` HP damage \+ exact same `65%` unbanked Cores/Geodes/Relics/items and 50% Alloy Shards spill onto the nearest solid rim slab** (`0.5sVictimLockout`) before a `2.0s` Steam-Vent launch shooting 45 studs upward (prevents cliff-jumping to dodge 3v1 ganks\!).  
* **Overpressurized Piñata State (Mandatory Core Rule — MVP Slice 1.5):** Staying in the Pit while carrying unbanked **Pod-only loot** (Keystone, Sealed Geode, Rift Crystal, Oddity Relic, Pet Core) OR a **full Vault Core rack (5 base)** across **1 skipped HOT Pod Window** (`SkippedPodWindowsTrigger = 1`, tunable) triggers **Overpressurized** on the 2:00 rollover (sleek or low-cargo brawlers feel ZERO penalty). Effects until cleared by Pod launch, dumping down to non-Pod-only cargo, or FUSE BLOWN: glowing amber-crimson belly fissures & venting steam; **extra TEMPER bleed** (`+0.030/s` extra HEAT decay, cooling back toward Raw 1.0x); **\+1 extra loose item spilled** on threshold/heavy hits (respecting `0.5s` VictimLockout); and a **live pulsing crimson-amber Hawk Dive-Reticle** visible straight through Sky Tray glass floors to diving rivals overhead. Turns overloaded holdouts into walking piñatas so extraction tension concentrates strictly on loot carriers—not the whole arena.  
* **Anti-Passive, Anti-Whiff & Clashes:** Furnace lid **clamps shut mid-swing** (no self-spill when attacking unless countered by `Perfect Slip`). **Whiffing empty air adds `+25%` wobble recoil**—only honest impacts on rivals, enemies, bosses, or struts vent wobble. Simultaneous `HEAVY` arcs (`~120ms`) trigger **Multi-Spark Clash** \+ `Belly-Boing` head-ons \+ mid-air thrown loot rebound.

## **5.3 Unified Zero-Sum `HEAT` & Rarity vs. Temper Split (2 Clean Multipliers\!)**

*Fixes both dual-HEAT confusion AND multiplier inflation (30x+ banned\!).*

* **ONE `HEAT` Gauge (`0.00–1.00 normalized / 0–100%`):** Finite thermal pool spawned per wave across struts, enemies, and top cores. Leaks **`1.5%/sec`** while idle/avoiding contact. Hitting rivals **physically siphons** their `HEAT` into your furnace (anti-farm: zero `HEAT` gained from empty fresh-rise players). Combo chaining triggers purely **audio-visual `MOMENTUM`** sparks/drums (zero extra bar or multiplier\!).  
* **Rarity vs. Temper Split:**  
  * **Base Item Rarity (`Amber / Cobalt / Violet / Obsidian-Gold`):** Locked **FOREVER** on drop by Vault / Wave Tier (`4+`, `7+`) / Boss RNG. Kills NEVER turn Common eggs into fake Mythics\!  
  * **Multiplier 1 — `TEMPER` (In-Wave, Stealable):**`Raw (1.0x)` \-\> `Burnished (1.3x)` \-\> `Overcharged (1.7x)` \-\> `Molten-Peak (2.0x)`. Driven purely by finite zero-sum `HEAT` & Blowouts; mathematically only `~1–2` fighters hit `Molten-Peak`/wave\! Adds shiny VFX on hatched Anomalies \+ **`+1` bonus Geode crack roll**.  
  * **Multiplier 2 — `RUN STREAK` (Cross-Wave, Soft Cap `3.0x`):** Consecutive Hot Pod returns (`1.0x -> 1.5x -> 2.0x -> 2.5x -> 3.0x` max \+ bonus Geode odds). Advances (+0.5x up to 3.0x soft cap) strictly on **Hot Launches (HEAT \>= 0.65 Overcharged)** — Cold Bails (0.40–0.64) preserve current streak without advancing it, and Rear Brass Winch Cash Out resets live RUN STREAK to 1.0x. `The Apex` is simply whoever holds the highest live `RUN STREAK`.  
* **Non-Blocking Micro-Perk Pill Strip:**`3.5s` top-center translucent pill strip when a Vault cracks—tap 1 of 3 icons (*Double Jump, Explosive Rubble, Slip Refreshes Dash, Bigger Magnet*) with zero screen dim and zero thumb lock; auto-picks center after `3.5s`.

# **6\. All 9 Vault Drops & Carry Physics**

| \# | Drop Type | Visual Silhouette | Pickup / Carry Rules | Value & Extraction Rule |
| :---- | :---- | :---- | :---- | :---- |
| **1** | **Alloy Shards** | Faceted cerulean crystal wedge (`#00E5FF`, `1.2` studs) w/ satin gold base cap | Tier 1 Quick Lash \-\> Zone 1 Belly (overflow high-tier shards tip Zone 2 wing-rails); auto-magnet (`5` studs; `10` w/ `VaultMagnet`), unlimited | `10` Alloy (scales w/ `TEMPER` \+ `RUN STREAK` \+ `2x Pass`). `50%` drop on Blowout. Dual sink: Rigs/Skins \+ feeding Anomalies. |
| **2** | **Vault Cores** | Molten amber cylinder (`#FFB703`, `2.2` studs) | Tier 2 Tech Drag \-\> Zone 3 Dorsal Orbital Cradles (`5` base; heat-compressed at high bloat) | **Pod:**`100` Score \+ `35` Alloy \| **Hatch:**`60` Score \+ `25` Alloy. |
| **3** | **The Keystone** | White-gold gimbal orb (`#FFF4B8`) \+ `200`\-stud beam | Tier 3 Triple-Clamp \-\> Zone 3 Center Hub (`1` max; counts as `2` weight slots, `200`\-stud beam) | **Pod ONLY** (`350` Score \+ `150` Alloy \+ **`+1` Stamp Charge**). Stealing triggers **Surge Reset** (clears attacker `HEAVY` cd \+ `20`\-stud push wave). |
| **4** | **Sealed Geodes** | Crusted ceramic-basalt ovoid w/ flush satin-brass latch fissure bands leaking locked rarity light (zero dragon eggs) | Tier 2 (Amber/Cobalt/Violet) \-\> Zone 2 Wing Shard-Petals; Tier 3 (Mythic Obsidian-Gold) \-\> Zone 3 top orbital slot (`1` carried/wave) | **Pod ONLY** \-\> Rim Excavation Cradle (*Amber 10m / Cobalt 45m / Violet 3h / Obsidian-Gold 8–12h (10h default in GameConfig); 2m Starter guarantee\!*). |
| **5** | **Sanctuary Materials** | `Sandstone`, `Forged Brass`, violet `Rift Crystal` | Tier 1 (Sandstone/Brass) \-\> Zone 1 Belly; Tier 2 (Rift Crystal) \-\> Zone 2 Wing Shard-Petals | Build & upgrade Sky Citadel wings; violet `Rift Crystal` scarce (`2–3`/wave) \-\> drives targeted belly-hunting\! |
| **6** | **Oddity Relics \[Update 2\]** | Blind brass compasses, warped statuettes, broken masks | Tier 2 Tech Drag \-\> Zone 3 Orbital Cradle (Pod extraction ONLY) | **Pod ONLY** \-\> revealed at Sanctuary **Appraisal Table** (*"Seller's Regret"*: sell now vs. hoard gamble). |
| **7** | **Volatile Canisters & Rubble** | Loose masonry chunks \+ striped red fuel barrels | SPIT / Grab ammo (held in front chute until fired; NOT swallowed as loot) | Canister: `65` AoE dmg (`14`\-stud blast), pops `2` Cores. `MaxLooseRubble = 40` FIFO (`4.0s` fade). |
| **8** | **Pet Cores \[MVP / Update 1\]** | Glowing anomaly core spheres | Tier 2 Tech Drag \-\> Zone 3 Orbital Cradle | Hatch **Vault Anomalies** (`Scrap -> Active -> Giant -> Sovereign`). |
| **9** | **Specials** | `Monolith Stamps` & Apex `Cracked Name-Plates` | Awarded via Geodes / Dethrone / Mutation | Spawn mutated Vaults/Bosses OR mount engraved victim plates on Trophy Rack. |

**Loot Pickup & Temper Surface Treatment:** Picking up drops applies a dynamic Raw-to-Rewritten liquid-chrome circuit coat over item hulls. TEMPER tiers add an emissive shader overlay directly onto existing geometry—zero extra meshes generated.  
**Carry Speed Curve (`BaseWalkSpeed = 22` studs/s):**`0–1` Cores `100% (22.0)` \| `2` Cores `93% (20.5)` \| `3` Cores `86% (19.0)` \| `4–5` Cores `78% (17.2)` \| Keystone Only `84% (18.5)` (`92%` w/ `OverclockCore`) \| Keystone \+ Heavy Cores floor `72% (15.8)`. Atomic `OwnerLock` mutex \+ `SetNetworkOwner(nil)` \+ `0.5sVictimLockout` \+ `0.45s` Knockdown Grace on all loose loot.

# **7\. Enemies, *Breach Rift* Bosses, Player Mutation & Vault Anomalies**

## **7.1 Five Fast Pit Enemies (`2–10s` TTK)**

* **Ankle-Biter** (*MVP — `~2s`*): Low clockwork crab targeting the fattest player's ankles; 1 `LIGHT` shove pops it.  
* **Warden Drone** (*MVP — `~4s`*): Floating brass turret emitting a crisp `0.35s` flash ring—teaches muted players `SLIP` timing\!  
* **Glutton-Puff** (*Update 1 — `~4–6s`*): Round ceramic vacuum beast eating loose floor loot & bloating; `HEAVY` bursts it like a piñata.  
* **Pinball Brute** (*Update 1 — `~10s`*): Heavy ramming charger turning bloated fighters into ricocheting bowling balls.  
* **Thief-Crow / Siren-Snatcher** (*Update 1 — `~3s`*): Swoops onto spilled drops after butt-slides unless swatted fast.

## **7.2 Five *Breach Rift* Bosses (`45–60s` Temp-Truce at `100%` Server Fracture Meter or Mythic Stamp)**

* **Chain-Bound Colossus** (`140` studs, *Update 1 First\!*) • **Panopticon Dial** (`120` studs overhead eye) • **Rift-Wyrm** (`200+` studs iron centipede) • **Titan's Hand** (`95` studs rising fist) • **Maw-Bell** (`100` studs inhaling bronze bell).

## **7.3 Rare Player Mutation Boss (`45–60s` Server Raid — Update 1\)**

* **Trigger (Anti-AFK Guarded):** Escalating `5% -> 15% -> 25%` chance starting **Wave `3+`** ONLY if carrying **`>= 80%` bloat**, **`0` Blowouts**, **active `HEAT`**, AND **real rival damage/Blowouts contributed** (`1` active Mutant/server).  
* **Event:** Sky dims crimson; Puffer-Suit swells **`2.5x`** taller with molten hull cracks & slamming tentacle-hammers (`~5s` extended Blowout knockdowns on victims). Banner: `"WARNING: [DisplayName] HAS MUTATED — SERVER RAID!"`  
* **Payouts:** Mutant wins (`3+` Blowouts OR survives `60s` \>`30%` HP) \-\> exclusive molten-vein cosmetic aura/skin tint \+ Mythic Stamp \+ high-tier Geode (zero P2W stats). Server wins \-\> piñata loot explosion for all contributors \+ permanent **`"CONTAINED: [DisplayName] — WAVE X"`** Monument plaque on their Sky Sanctuary\!

## **7.4 Vault Anomalies (Cross-Genre Slapstick Pets — Zero Pokémon Vibes)**

* **Visual Glue & 3-Faction Color Code:** Every Anomaly wears a sleek brushed satin-brass containment collar (flush countersunk fasteners) \+ swinging hexagonal target tag (1.6x white-gold Overdrive telegraph), matte clay/wood/brass/stone PBR, slapstick jiggle animation, and rarity rim aura. Adheres to universal 3-Faction Color Code: Players \= obsidian/ivory/amber; Friendly Anomalies \= matte clay/plaster/porcelain \+ satin-brass collar; Hostile Pit Enemies \= basalt/oxidized bronze \+ Hostile Vermilion \#E53935; Breach Bosses \= basalt/monument bronze \+ crimson/violet/magenta.  
* **Roster:**`King Nibbles` (bottle-cap crown rat — *MVP*), `Sir Chalk` (tiny buff gymnast — *MVP*), `Tongs of Hunger` (animated chopsticks), `Sky-Carp` (flying brass-tagged trout), `The Unblinking` (eldritch floating eyes), `Scab-Gob` (pocket gremlin), `Kiln-Wyrm` (cracked ceramic serpent), `Wick-Bird` (lantern moth/crow).  
* **Gameplay:** Hatch strictly from **Sealed Geodes** \-\> feed spare Alloy Shards (`Scrap -> Active -> Giant -> Sovereign`) \-\> Phase 1 cosmetic drop-in flex \+ **`1–2` earned `8–10s` Overdrive Call-Ins (9.0s default in GameConfig) per wave** (`1.5s` loud telegraph roar \+ shadow; hitting the brass collar tag dismounts the rider & showers Alloy\!) \-\> **spare Anomalies slot as Tier `1–4` skill-beatable `Guard Cards` on Sky Trays (Update 1\)**.

# **8\. Temporary Sky Tray, Sky-Obby Raid & Sky Sanctuary Economy**

## **8.1 Temporary Sky Tray & Anti-Alt-F4 Escrow Rule**

Riding a solo `HOT` Lift-Pod deposits you onto your individual **Suspended Sky Tray** hovering visibly above the arena rim on heavy brass chains.

* **Two Distinct Zones (Closes Safe-Clamp vs. Alt-F4 Exploit\!):**  
  * **Brass Checkpoint Clamp (Locks every `3` Hot Launches — `HEAT >= 0.65` on Wave `3/6/9...`):** Auto-locks clamped loot into **permanent Sanctuary escrow** with a vertical sky-beam launch—immune to obby thieves AND disconnects\!  
  * **Exposed `Hot Cache` Basket:** Holds unclamped recent-wave haul. Vulnerable to Sky-Obby raiders **AND requires a live HOT Pod \-\> Sky Tray \-\> Rear Brass Winch Cash Out sequence (or auto-securing via every 3rd Hot Launch Brass Checkpoint Clamp)** to ship permanently to your Sky Sanctuary; disconnecting/Alt-F4 mid-wave or mid-Tray forfeits unclamped Hot Cache.  
* **Tug-of-War Pull Back Down, Two Deck Zones & Flipped "Still Hot" Re-Entry Perk:** `25s` Idle Tray Timer (floor vents blast you straight back down\!), `22s` upstairs shield decay (weakens tray defenses while camping and exposes unattended Hot Cache to raiders once vacated), visibly cooling `TEMPER` pipes, and the next mutated Vault/Boss crashing directly beneath your glass floor.  
  * **Center Glass Hatch (METEOR DIVE):** Blazing 1.4s plunge straight into the next Monolith OR onto glowing **Overpressurized Piñatas** marked by live pulsing dive-reticles through the glass floor. Retains RUN STREAK, re-pressurizes Tray shield, and activates the **Still Hot Re-Entry Perk** (strictly for Pod escapers—never for pit holdouts\!): Hot Launch (`>=0.65`) grants **12s** \+15% move speed, **2.0s** spark shield, **\+0.20** starter HEAT, and upgraded **18-stud** Meteor Dive crater; Cold Bail (`0.40–0.64`) grants minimal **\+0.05** starter HEAT only.  
  * **Rear Brass Winch Pad (CASH OUT, Hold 2.2s):** Permanently banks Hot Cache into Sanctuary storage/Geode Cradles and runs a **2.4s Crane & Reverse De-Merge** animation: `0.0–0.6s` satin-brass tether ring locks onto dorsal Ratchet-Halo hub while Hot Cache Basket slams shut as a sealed cargo sling; `0.6–1.6s` vertical ascent trailing cooling cyan-white steam; `1.6–2.4s` Sanctuary Return Pad touchdown triggers **"CLEAN GETAWAY."** PA stamp and runs the **0.80s reverse symbiote de-merge** (shark-fin helmet splits, 3 tentacles retract, hauled Geodes/Cores pop onto pad rails, personal custom R15 avatar steps free facing the \-22° Drop-Deck). Resets live RUN STREAK to 1.0x, cools TEMPER, and forfeits the Re-Entry Perk.

## **8.2 Sky-Obby Raid (`Update 1`)**

* **Pirate-Raid Only Rule & Pit Protection:** Rim Steam Updrafts lift raiders **strictly to someone else's unattended Sky Tray** (NEVER your own Tray). Hard cap **`max 2` active Obby climbers** server-wide at once (prevents empty pits\!). Cannot raid an owner actively standing on their Tray (`ACTIVE SHIELD`).  
* **Raid Flow & Stolen-Parcel Manhunt Twist (`40s` Raid Timer):** Rim **Steam Updrafts** lift raiders upward over `~3.5s` trailing a bright smoke ribbon (**snipeable mid-air via `SPIT`/Shard throws\!**) \-\> fast `12–15s` spinning/crumbling chain-and-ring obby \-\> **Guard Cards** (spare Tier `1–4` Vault Anomalies, always skill-beatable via collar weak-point timing\!) \-\> **`6s` Lock-Cracker Puzzle Box** (brass dial / 3-node glow / valve crank; **saves `2s` sub-checkpoints** so grazes never wipe progress\!) \-\> stealing a parcel does **NOT** bank it—it drops you **back into the Pit** holding a loud, flashing, heavy parcel (so mid-wave thieves, e.g. at 0:30, must survive a manhunt against the owner until the 1:25–2:00 HOT Pod Window to extract and keep it).

## **8.3 Sky Sanctuary & "Seller's Regret" Economy**

* **Progression:**`Rim Bay` (*MVP*) \-\> `Floating Disc` \-\> **Sky Citadel** (*Update 2, live floating overhead, snap-grid modular wings: `Foundry Anvil`, `Tether Shrine`, `Pet Roost`, `Storage Vault` w/ limited rack capacity*).  
* **Rim Excavation Cradles:** Lit glass bays showing plasma chisels stripping Geodes in real time (`2m` starter / `10m` Common / `45m` Rare / `3h` Epic / `8–12h` Mythic).  
* **Appraisal Table & Market (`Update 2`):** Unidentified Oddity Relics appraise into quirky treasures forcing **"Seller's Regret"** choices (sell now for instant Alloy vs. gamble hoarding for rotating Forge Orders / Pet Cravings / future **Alloy-only Timed Auction Board**—strictly NO live P2P trading and NO Robux auctions).

# **9\. Social, Sidegrade Loadouts, Monetization & Compliance**

* **The Apex:** Highest live `RUN STREAK` (`1.0x–3.0x` soft cap, **economy/bounty only, zero combat buff**). North Pedestal cloned R15 statue, `5s` Stamp Vote, Dethrone Bounty (`+75 * Streak`, max `+375` Alloy) \+ `Cracked Name-Plates` (`6` free / `16` w/ `TrophyRackPlus`), `45s` anti-camp bleed, Nemesis Chevron, 5-icon Chat-Free **Callout Wheel**.  
* **Impact Rigs (Choose 1 — Alloy ONLY):**`Pilebunker` (Free, balanced) \| `ShockRam` (`800`, pops `2` Cores \+ delayed push ring) \| `SeismicBoots` (`1,200`, amplifies **Airborne `HEAVY` Dive-Slam** to `20` studs, double-cracks slabs, `+35 Y` pop) \| `MagClaw` (`1,500`, `18`\-stud grab range, `7`\-stud magnet, `85` hurl speed).  
* **Core Mods (Choose 1 — Alloy ONLY):**`ShrapnelToss` (`600`) \| `ArmorPierce` (`750`) \| `QuickSeal` (`900`, Pod `2.0s -> 1.4s`) \| `OverclockCore` (`1,000`, Keystone speed `0.84 -> 0.92`) \| **`QuickVent`** (`700`, renamed from `FastReset`; shortens `FUSE BLOWN 3.5s -> 2.6s`) \| `VaultMagnet` (`850`, Shard pickup `5 -> 10` studs).  
* **Monetization (Zero P2W / Zero Paid RNG):**  
  * *Game Passes:*`DoubleAlloyPass` (`299 R$`, Alloy only), `CyberScrapperPack` (`199 R$`), `VoidBasaltPack` (`249 R$`), `ApexFinisherPack` (`149 R$`), `TrophyRackPlus` (`99 R$`), plus Anomaly collar/saddle themes & Sanctuary themes.  
  * *Idempotent Dev Products (Social Chaos):*`DropGoldMonolith` (`79 R$`), `DropDoubleKeystone` (`99 R$`), `MutatorZeroG` (`49 R$`), `MutatorGlassFloor` (`49 R$`), `DropSupplyCanisters` (`29 R$`).  
  * *Hard Prohibitions:* NO paid Geodes/eggs, NO hatch timer skips, NO raw Alloy packs, NO combat stat boosts, NO crown shields. Any future paid random item MUST fail closed behind `PolicyService:GetPolicyInfoForPlayerAsync(player).ArePaidRandomItemsRestricted`.

# **10\. Technical Architecture, Explorer Tree & DataStore Schema**

## **10.1 Reconciled Explorer Tree (`Breakline.rbxlx`)**

Preserve existing Slice 1 names (`GameConfig`, 4 existing remotes, `MonolithService`, `BreaklineSignals`, `MonolithTemplate`).

```
ReplicatedStorage/
├── Config/



│   ├── GameConfig.luau                       # MVP (v3.4 defaults)
│   ├── LoadoutCatalog.luau                   # Update 1/2
│   ├── CosmeticsCatalog.luau                 # Update 1/2
│   ├── GeodeCatalog.luau                     # MVP
│   └── AnomalyCatalog.luau                   # MVP (King Nibbles, Sir Chalk) -> Update 2
└── Remotes/
    ├── RequestBreach (RemoteEvent)           # Existing -> wire HEAVY / Dive-Slam
    ├── RequestGrabHurl (RemoteEvent)         # Existing -> wire SPIT / Belly-Cannon
    ├── RequestSlam (RemoteEvent)             # Existing (legacy hook; redirect to airborne HEAVY)
    ├── RequestLightCombo (RemoteEvent)       # New Slice 1.1: 3-hit combo
    ├── RequestSlipBrace (RemoteEvent)        # New Slice 1.1: SLIP/BRACE context
    ├── RequestMeteorDive (RemoteEvent)       # New Slice 1.5: Sky Tray -> Monolith dive
    ├── RequestAnomalyOverdrive (RemoteEvent) # MVP/Update 1
    ├── RequestApexStamp (RemoteFunction)     # Slice 2
    ├── EquipLoadout (RemoteFunction)         # Update 1/2
    ├── PurchaseUnlock (RemoteFunction)       # Update 1/2
    ├── FeedAnomaly (RemoteFunction)          # MVP/Update 2
    ├── ClaimGeode (RemoteFunction)           # MVP
    ├── ObbyRaidAction (RemoteEvent)          # Update 1 (Lock-Cracker / Guard / Return-Vent)
    ├── SendCallout (RemoteEvent)             # Update 2
    ├── PitStateBroadcast (RemoteEvent)       # Existing S->C
    ├── HitFeedback (RemoteEvent)             # S->C
    └── PitFeedEvent (RemoteEvent)            # S->C

ServerStorage/
├── BreaklineSignals/                         # BindableEvents (primitives/Instances ONLY!)

├── MonolithTemplate / Monoliths/             # SunkenMonolith (MVP), KilnCistern (Post-MVP), BellCage, RibVault (U1+), DropTower, Reliquary (U3+)
└── Maps/                                     # Map1_Colosseum (MVP), Map2_DropShaft, Map3_Reliquary

ServerScriptService/
├── MatchController.server.luau               # Slice 1.1 (120s endless wave loop)
├── MonolithService.server.luau               # Existing Slice 1
├── FloorCollapseService.server.luau          # Slice 1.1
├── CombatService.server.luau                 # Slice 1.1/1.5 (HP, FUSE BLOWN, HEAT siphon)
├── BreakerBotService.server.luau             # Slice 1.5 (pit-bound ONLY)
├── LootService.server.luau                   # Slice 1.5

├── SkyTrayService.server.luau                # Slice 1.5 (Clamp escrow + Meteor Dive + Rear Brass Winch + Hawk Dive-Reticles)
├── ApexService.server.luau                   # Slice 2
├── GeodeService.server.luau                  # MVP
├── AnomalyService.server.luau                # MVP (2 starters) -> Update 2
├── ObbyRaidService.server.luau               # Update 1 (max 2 climbers, Guards, Lock-Cracker)
├── MutationBossService.server.luau           # Update 1
├── SanctuaryService.server.luau              # Update 2 (Citadel wings, Appraisal, Market)
├── DataService.server.luau                   # MVP Hardening
└── MonetizationService.server.luau           # MVP Hardening

StarterPlayer/StarterPlayerScripts/
├── PitHUD.client.luau                        # Slice 1.1 (always-visible HUD + 4 buttons!)
├── InputController.client.luau               # Slice 1.1 (desktop + mobile Scale buttons)

├── PufferSuitVisuals.client.luau             # Slice 1.5 (Containment Gyro-Suit: 3-zone carry, tentacles, client-only belly props, Hold-ADS arc)
├── JuiceFX.client.luau                       # Slice 2
├── NemesisUI.client.luau                     # Slice 2
└── CalloutWheel.client.luau                  # Update 2
```

*Audio bus priorities and memory budgets strictly reference BREAKLINE\_ART\_AUDIO\_BIBLE v1.5.*

## **10.2 DataStore Schema (`BreaklineData_v1`)**

Fields: `AlloyShards`, `GeodeCradles` (`{ GeodeId, Rarity, SlottedAtUnix, ReadyAtUnix, SeedHint }`), **`OwnedAnomalies`*** **(replaces legacy `OwnedBeasts`)* (`{ AnomalyId, Species, Tier, FedAlloy, SkinId, TemperFinish }`), `EquippedAnomaly`, **`GuardCardSlots`** (*Update 1*), **`SkyTrayEscrow`** (`HotCache`, `ClampedVault`, `WaveCount`), `StarterGeodeGranted`, `RelicSculptures`, `MonolithStamps`, `MutationMonuments`, `SanctuaryLayout`, `UnlockedRigs`, `EquippedRig`, `UnlockedMods`, `EquippedMod`, `UnlockedSkins`, `EquippedSkin`, `EquippedPose`, `NamePlates` (`max 50`), `ProcessedReceipts` (ring buffer `max 50`), `Stats`, `LastPlayedAt`.

## **10.3 Engine Safety & Edge-Case Guardrails**

* `Workspace.FallenPartsDestroyHeight = -180`; dropped tiles parked `Y <= -28`.  
* `Workspace.StreamingEnabled = true` (`Opportunistic`); pit shell, active Monolith, & North Billboard `ModelStreamingMode = Persistent`.  
* `IsDescendantOf(Workspace)` guard on every `CollectionService:GetTagged(...)` scan.  
* `BindableEvent` payloads strictly primitives/Instances only.  
* `MaxLooseRubble = 40` FIFO (`4.0s` fade); zero runtime CSG.  
* `DataService`: `UpdateAsync`, `BindToClose`, schema versioning; `MonetizationService`: idempotent `ProcessReceipt`.  
* `Highlight` count cap max 31 (\<= 31); `UseJumpPower = false`, `JumpHeight = 9.5`.

# **11\. Four-Phase Ship Roadmap (MVP First — Avoid Scope Stall\!)**

14. **Launch MVP (`v1.0` — Playtest & Validate Core Feel First\!):**  
    `Map 1` (*Folding Sandstone Colosseum*), `Sunken Monolith` (+ Gold Coating Event modifier; 7 landmarks \+ 2-stage Fuel/Oil/Soap/Shock chemistry; \~45.7-stud greybox SunkenMonolith scales toward \~95 studs), combat-only DropTiles w/ solid CenterPad & rim, mandatory **Overpressurized Piñata** state \+ Hawk Dive-Reticles, **0.40 Cold Bail vs. 0.65 Hot Launch** \+ **Still Hot Re-Entry Perk**, Sky Tray **METEOR DIVE** hatch \+ **Rear Brass Winch** (2.2s hold, 2.4s crane/reverse de-merge to Sanctuary), **Containment Gyro-Suit \+ 3 liquid-chrome ferrofluid tentacles (2 flank \+ 1 dorsal scorpion-tail) & 3-zone carry**, **4-Button Combat** (`LIGHT` 3-hit / `HEAVY` \+ Airborne Dive-Slam \+ Feint / `SLIP-BRACE` / `SPIT` \+ Hold-to-ADS SPIT), **FUSE BLOWN** knockdowns, **1 `HEAT` \+ 2 Multipliers (`TEMPER` \+ `RUN STREAK`)**, **`120s` endless wave cycle** \+ `6`\-seat Hot Pods \+ N/S Hatches, **`Ankle-Biter` \+ `Warden Drone`**, **`King Nibbles` \+ `Sir Chalk`**, `Rim Bay` \+ Excavation Cradles (`2m` Starter Geode) \+ Basic Safe Clamp Sky Trays, Sky Sanctuary Drop-Deck \+ Check-In Ribbon \+ 5–7s Tear-Down Chute (Drop Charge) \+ 10 PA micro-callouts, `DataService` \+ `MonetizationService` hardening; LootService enforces split 65% Cores/Geodes/Relics/items \+ 50% Alloy Shards.  
15. **Update 1 (`Sky Heists & Raids`):** Sky-Obby Raiding (Steam Updrafts \-\> Sky-Obby operates strictly as unattended-Tray pirate raids dropping stolen parcels back into the Pit for a HOT Pod manhunt; `max 2` climbers, Updraft sniping, Tier `1–4` Anomaly `Guard Cards`, `6s` Lock-Cracker w/ `2s` checkpoints), `Glutton-Puff`, `Pinball Brute`, `Thief-Crow`, `Chain-Bound Colossus` boss, **Player Mutation Boss**, plus Monolith \#3 Cathedral Bell-Cage & \#4 Leviathan Rib-Vault \[Mutated/U1+ queue\] (Monolith \#2 Kiln-Cistern sits in Post-MVP Queue — all 3 deep-dives \#1–\#3 design-locked).  
16. **Update 2 (`Sky Citadels & Market`):**`Floating Disc -> Sky Citadel` modular wings, **Appraisal Table** ("Seller's Regret"), Rotating Forge Orders / Alloy-only Timed Auction Board, remaining `6` Vault Anomalies, Chat-Free Callout Wheel.  
17. **Update 3+ (`New Sectors`):**`Map 2` (*Orbital Drop-Shaft*), `Map 3` (*Shattered Reliquary*), Map 2/3 Vaults (Orbital Drop-Tower, Inverted Reliquary) & Bosses (`Panopticon Dial`, `Rift-Wyrm`, `Titan's Hand`, `Maw-Bell`).

# **Appendix A: Starter `GameConfig.luau` (v3.4 — Synced w/ Art & Audio Bible v1.5, `-- TUNE AFTER PLAYTEST`)**

```
--!strict




-- BREAKLINE GameConfig v3.4 — Synced w/ Art & Audio Bible v1.5 (-- TUNE AFTER PLAYTEST)
local GameConfig = {}

GameConfig.MaxPlayers = 12
GameConfig.MinRealPlayersToStart = 2
GameConfig.StudioSoloTestOverride = true
GameConfig.MinCombatantsWithBots = 6 -- Bots stay pit-bound (no obby raids)

GameConfig.Arena = {
    CenterPadSizeStuds = 48,
    VoidKillY = -28,
    FallenPartsDestroyHeight = -180,
    TotalDropTiles = 12,
    HatchInteractionRadius = 6.0,
    HatchRejectBounceStuds = 4.0,
    ExtractPodRadius = 7.0,
    ExtractSealDurationSec = 2.0,
    ExtractSealQuickModSec = 1.4,
    PodCycleSec = 10.0,
    PodMaxSeatsPerWave = 3, -- Per Pod (6 total across East/West)

    HotPodHeatThreshold = 0.40, -- Cold Bail minimum (saves loot, no Streak/Clamp)
    HotLaunchHeatThreshold = 0.65, -- Overcharged Hot Launch (ticks Streak, Clamp & full Re-Entry Perk)
    CombatOnlyDropTiles = true, -- CenterPad & rim stay solid; DropTiles break solely from combat/chaos
}

GameConfig.Wave = {
    WaveDurationSec = 120,
    DropAndCrackEndSec = 20,      -- 0:00-0:20
    HotPodWindowStartSec = 85,    -- 1:25-2:00 (Hatches shut, Pods open)
    SuddenDeathBonusSec = 15,
    HeartbeatIntervalSec = 10.0,
    MicroPerkDisplaySec = 3.5,

    ClampEveryHotWaves = 3, -- Counts Hot Launches (HEAT >= 0.65) only
}

GameConfig.Player = {
    BaseMaxHP = 100,
    BloatedBonusMaxHP = 35,       -- Scales to 135 HP at max bloat
    BaseWalkSpeed = 22,
    JumpHeight = 9.5,
    FuseBlownDurationSec = 3.5,
    QuickVentFuseBlownSec = 2.6,
    FuseBlownDropRatio = 0.65,
    RiseHP = 65,
    RiseSparkShieldSec = 1.5,
    KillSiphonHP = 25,
    KillSiphonSpeedSec = 2.0,
    AbyssFallDamage = 35,
    AbyssVentLaunchSec = 2.0,
    AbyssVentLaunchStuds = 45,
    LatencyReachBufferStuds = 4.0,
}

GameConfig.Combat = {
    LightBeatSec = 0.25,
    LightBeatTimings = { 0.24, 0.24, 0.30 },
    LightComboHits = 3,
    LightFinisherHitstopSec = 0.04,
    HeavyCooldown = 2.2,
    HeavyWindupSec = 0.35,
    HeavyRange = 16,
    HeavyDashSpeed = 65,
    HeavyDashDuration = 0.28,
    HeavyStrutDamage = 40,
    HeavyPlayerDamage = 35,
    HeavyButtSlideSec = 0.8,
    AirSlamDownVel = -95,
    AirSlamRadius = 14,
    SeismicBootsSlamRadius = 20,
    SlipWindowSec = 0.30,         -- Mobile ping-safe + 0.10s server grace
    SlipServerGraceSec = 0.10,
    SlipHitstopSec = 0.06,
    ClashWindowSec = 0.12,
    WhiffWobblePenalty = 0.25,
    GrabRange = 9.0,
    MagClawGrabRange = 18.0,
    HurlSpeed = 110,
    MagClawHurlSpeed = 85,
    CanisterBlastRadius = 14,
    CanisterDamage = 65,
    CanisterCoresPopped = 2,
    SpitLootRange = 40,
    SpitLootDamage = 20,
    HitstopSec = 0.05,
    WhiteFlashSec = 0.08,
}

GameConfig.HeatAndMultipliers = {
    HeatDecayPerSec = 0.015,      -- 1.5%/sec idle leak
    BasinDrumHeatReward = 0.15, -- +15% on 0.00-1.00 gauge
    TemperTiers = {
        { Name = "Raw",         MinHeat = 0.00, Mult = 1.0 },
        { Name = "Burnished",   MinHeat = 0.35, Mult = 1.3 },
        { Name = "Overcharged", MinHeat = 0.65, Mult = 1.7 },
        { Name = "Molten-Peak", MinHeat = 0.90, Mult = 2.0 },
    },
    RunStreakMultipliers = { [0] = 1.0, [1] = 1.5, [2] = 2.0, [3] = 2.5, [4] = 3.0 }, -- Soft cap 3.0x
    DethroneBaseBountyAlloy = 75,
    DethroneMaxBountyAlloy = 375,
    AntiCampWindowSec = 45,
}


GameConfig.Overpressurized = {
    SkippedPodWindowsTrigger = 1, -- Skipped HOT Pod windows w/ Pod-only loot or full Cores
    ExtraHeatDecayPerSec = 0.030, -- Extra bleed cooling TEMPER toward Raw (1.0x)
    ExtraHitSpillBonus = 1,       -- Extra loose item popped on threshold/heavy hits
    RequirePodOnlyOrFullCores = true,
}

GameConfig.Monolith = {
    DefaultStrutMaxHP = 120,
    CoreShatterPushSpeed = 45,
    MaxLooseRubble = 40,
    RubbleFadeSec = 4.0,
    BaseVaultCoresSpawned = 10,
    BaseCanistersSpawned = 6,
}

GameConfig.Loot = {
    ShardAlloyValue = 10,
    ShardAutoPickupRadius = 5.0,
    VaultMagnetPickupRadius = 10.0,
    ShardDropRatioOnBlowout = 0.50,
    MaxVaultCoresBase = 5,
    VaultCorePodScore = 100,
    VaultCorePodAlloy = 35,
    VaultCoreHatchScore = 60,
    VaultCoreHatchAlloy = 25,
    KeystonePodScore = 350,
    KeystonePodAlloy = 150,
    KeystoneBeamHeightStuds = 200,
    KeystoneSurgePushRadius = 20,
    VictimPopLockoutSec = 0.5,
    SpeedMultByCores = { [0] = 1.0, [1] = 1.0, [2] = 0.93, [3] = 0.86, [4] = 0.78, [5] = 0.78 },
    KeystoneOnlySpeedMult = 0.84,
    KeystoneOverclockSpeedMult = 0.92,
    MinCarrySpeedMult = 0.72,
}

GameConfig.SkyObbyAndMutation = {
    MaxActiveObbyClimbers = 2,    -- Server cap prevents empty pit
    UpdraftRiseSec = 3.5,
    SkyObbyRaidTimerSec = 40,
    TrayIdleTimerSec = 25,
    TrayShieldDecaySec = 22,
    LockCrackerDurationSec = 6.0,
    LockCrackerCheckpointSec = 2.0,
    MeteorDiveDescentSec = 1.4,
    MeteorDiveCraterRadius = 16,
    MutationMinWave = 3,
    MutationMinBloatRatio = 0.80,
    MutationOddsByStreak = { 0.05, 0.15, 0.25 },
    MutationEventSec = 60,
    MutationBlowoutTarget = 3,
}

    TrayWinchHoldSec = 2.2,         -- Hold Rear Brass Winch Pad (2.0-2.5s range)
    TrayWinchAnimSec = 2.4,         -- 0.6s lock + 1.0s ascent + 0.8s reverse de-merge
    ReEntryBuffDurationSec = 12,    -- "Still Hot" Re-Entry Perk duration
    ReEntryHotBonusHeat = 0.20,     -- Hot Launch (>= 0.65) starter HEAT
    ReEntryColdBonusHeat = 0.05,    -- Cold Bail (0.40-0.64) minimal starter HEAT
    ReEntryMoveSpeedBuff = 0.15,    -- +15% move speed on Hot Launch METEOR DIVE
    ReEntrySparkShieldSec = 2.0,    -- Brief dive-in spark shield
    ReEntryMeteorCraterRadius = 18, -- Upgraded from 16 on Hot Launch
GameConfig.Geodes = {
    StarterQuickHatchSec = 120,   -- 2 min guarantee
    TimersSec = {
        Amber = 600,              -- 10 min
        Cobalt = 2700,            -- 45 min
        Violet = 10800,           -- 3 hr
        ObsidianGold = 36000,     -- 10 hr
    },
    MaxCarriedPerWave = 1,
}

GameConfig.Anomalies = {
    OverdriveDurationSec = 9.0,
    MaxOverdrivesPerWave = 2,
    TelegraphRoarSec = 1.5,
    Tiers = { "Scrap", "Active", "Giant", "Sovereign" },
}


GameConfig.PickupTiers = {
    Tier1LashSec = 0.12,
    Tier2DragMinSec = 0.45,
    Tier2DragMaxSec = 0.60,
    Tier2SpeedMult = 0.75,
    Tier3ClampMinSec = 1.2,
    Tier3ClampMaxSec = 1.5,
    Tier3SpeedMult = 0.35,
}

GameConfig.SpitADS = {
    AdsHoldThresholdSec = 0.18,
    QuickFireSec = 0.22,
    BaseFov = 70,
    AdsFov = 50,
    PreviewArcStuds = 18,
}

GameConfig.GyroSuitVisuals = {
    SuitUpMergeSec = 0.65,

    SuitDeMergeSec = 0.80,
    BellyMaxScale = 1.45,
    Zone2WingPetalSlots = 6,
    Zone3OrbitalCradleSlots = 5,
    RatchetHaloNotches = 8,
    WingFlareHeatThreshold = 0.75,
}

GameConfig.ChuteAndDropCharge = {

    ChuteMinSec = 5.0,
    ChuteMaxSec = 7.0,
    ChuteTargetSec = 6.0,
    Beat1EndSec = 2.0,
    Beat2EndSec = 4.5,
    CraterRadiiStuds = { Passive = 4, Bronze = 8, Silver = 12, Gold = 18 },
    DropChargeBuffs = {

        Bronze = { Duration = 10, SwingSpeedBuff = 0.15, BonusHeat = 0.10 }, -- +10% HEAT on 0.00-1.00 gauge
        Silver = { Duration = 12, MoveSpeedBuff = 0.20, SmashBuff = 0.25, PreloadAmmo = 1 },

        Gold = { Duration = 15, MoveSpeedBuff = 0.30, SwingSpeedBuff = 0.30, Shockwave = true, BonusHeat = 0.25 }, -- +25% HEAT on 0.00-1.00 gauge
    },
}

GameConfig.MonolithChemistry = {
    ThermalShiftMinSec = 25,
    ThermalShiftMaxSec = 30,
    FuelFlashwaveStaggerSec = 0.15,
    SteamRiserLaunchStuds = 32,
    SteamBlowOffRangeStuds = 18,
    BasinDrumExpandSpeed = 32,
    CollarBuckDeg = 30,
    SlagTelegraphSec = 1.0,
    PinchClampHoldSec = 1.8,
}

GameConfig.Streaming = {
    Mode = "Opportunistic",
    MinRadius = 64,
    TargetRadius = 256,
    EnvSpecularScale = 0.92,
    EnvDiffuseScale = 0.45,
}

return table.freeze(GameConfig)

```

