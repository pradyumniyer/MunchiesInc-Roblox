# **BREAKLINE — Art, Visual, Animation & Audio Bible (v1.5)**

Standalone Companion to BREAKLINE\_GDD\_v3.md & GEMINI.md \| Status: Pair \#1 (Player Character, 3-Zone Carry & Villain Boss) LOCKED (v1.2 — Hold-to-ADS SPIT Patch) \+ Pair \#2 (Vault Anomalies / Companions) LOCKED (v1.0) \+ Pair \#3 (Loot Archetypes & World Props) LOCKED (v1.0) \+ Pair \#4 (Pit Enemies & Breach Rift Bosses) LOCKED (v1.0) \+ Pair \#5 (Arena Environment, Sunken Monolith Incursion, Tear-Down Chute Dive & Extraction) LOCKED (v1.0) \+ Megalith (Monolith) Visual & Audio Direction LOCKED (v1.1) \+ Complete Action Choreography, Diving, Extraction & Audio Mix Bus LOCKED (v1.1) \| FULL PRE-PRODUCTION ART & AUDIO LOCK \| ALL 5 PAIRS LOCKED \| Synced w/ BREAKLINE\_GDD\_v3 (v3.4) & GEMINI (v3.4) — Dec 30, 2026 (One-Job-Per-Lift Loop, Combat-Only DropTiles, Mandatory Overpressurized Piñata, 0.40 Cold Bail / 0.65 Hot Launch, Still Hot Re-Entry Perk & Rear Brass Winch Reverse De-Merge Locked; Monoliths \#1–\#3 Deep-Dives Locked; \#4–\#6 Concept-Locked & Parked Post-MVP; Sheet 5H Added — Ready for Concept Sheet Batch Generation) \| Target Platform: Roblox Studio (Breakline.rbxlx, mobile-first, 60 FPS target) \| Local Concepts Directory: assets/concepts/

# **Section 1: Core Aesthetic Pillars & IP-Safety Mandate**

* **Visual Identity:** "Sun-Bleached Sunken Colosseum meets Sleek Sci-Fi-Industrial Containment Alchemy & Eldritch Glass/Clockwork Anomalies." Built from smooth matte ceramic-composites, brushed satin gold, glowing geometric energy channels, and glossy liquid-chrome ferrofluid. Strictly prohibited: medieval plate armor, heavy cast-iron rivets, literal mechanical pincer claws, wooden wagon wheels, and feathered angel wings.  
* **Goofy vs. Cool Readability Principle:** Sleek and low-loot states read razor-sharp, agile, aerodynamic, and heroic. Maximum-loot bloated states read unmistakably goofy, round, bottom-heavy, and bowling-ball comedic across all 360-degree angles.  
* **Muted-First Mobile Rule:** The majority of mobile Roblox players play without sound. Every combat telegraph, Heat threshold, pickup effort tier, and extraction state must read immediately through high-contrast visual flashes, expanding floor decals/rings, glowing silhouette borders, and radical physical body silhouettes—never audio cues alone.  
* **Strict IP-Safety Scrub:** Zero references, tags, strings, comments, or Instance names matching any of the 11 banned desert-sci-fi terms. Automated grep validation enforced per GEMINI.md. All artistic inspirations are distilled into 100% original silhouette geometry and proprietary naming.

# **Section 2: Global PBR, Lighting, Shader & Performance Standards**

| Rendering Vector | Engine Implementation | PBR & Configuration Parameters | Performance & Budget Enforcements |
| :---- | :---- | :---- | :---- |
| **Texture Packaging** | Native SurfaceAppearance | ColorMap (albedo \+ baked AO seams), NormalMap, RoughnessMap, MetalnessMap | 512x512 props/loot/geodes/debris; 1024x1024 hero suits, bosses, panels, pods |
| **Surface PBR Ramps** | Direct PBR Roughness/Metal | Matte stone (R: 0.85–0.95, M: 0.00), Satin gold (R: 0.28–0.38, M: 0.90), Liquid-chrome (R: 0.08–0.15, M: 0.95) | Crisp separation; zero muddiness between armor shell and liquid tendrils |
| **Subsurface Scattering** | Smart Fake: Nested Meshes | Semi-transparent outer shell (`Glass` or `SmoothPlastic`, Tr: 0.35–0.60) wrapping bright `Neon` core | Applied to Rift Crystals, Alloy Shards, Geode cracks; zero real-time raytraced SSS |
| **Specular Reflections** | Global Environment | `Lighting.EnvironmentSpecularScale` \= 0.85–1.00; `EnvironmentDiffuseScale` \= 0.45 | No planar mirrors; liquid-chrome and gold catch warm sky and colosseum bounce |
| **Global Bounce Light** | Smart Fake: Static Emitters | Non-shadow-casting `PointLight` (\#FF6B1A, Range: 18, Brightness: 0.75) under smelter grates | Illuminates sandstone undersides; zero performance drag on low-tier mobile chips |
| **Shadows & Engine** | Roblox Future / ShadowMap | `LightingStyle` \= Soft, `PrioritizeLightingQuality` \= false, `ShadowSoftness` \= 0.50 | Softens harsh desert sun edges; keeps frame drops eliminated during explosions |
| **Fresnel Rim Lighting** | Roblox `Highlight` Instances | Hard Engine Cap: max 31 active `Highlight` instances simultaneously | Reserved: Keystone carrier, Apex Crown, 0.35s Heavy flash, Tier 2/3 drags, hit-flashes |
| **Physics Collisions** | Engine Collision Fidelity | `Box` or `Hull` strictly on all loose dynamic physics props, rubble, and loot items | `PreciseConvexDecomposition` is banned. `MaxLooseRubble` \= 40 FIFO cap with 4.0s fade |
| **World Streaming** | Roblox `StreamingEnabled` | Mode: `Opportunistic`; MinRadius: 64, TargetRadius: 256; Pit, Vault, Billboard Persistent | Ensures 60 FPS on 4GB RAM mobile devices while keeping arena landmarks loaded |

# **Section 3: Asset Creation Pipeline, Budgets & Free Toolchain**

| Pipeline Stage | Primary Tooling | Operational Role & Licensing Gate | Handoff & Optimization Rules |
| :---- | :---- | :---- | :---- |
| **Arena & Enclosure** | Modular Studio Parts \+ MCP | Modular non-CSG Parts via Antigravity \+ Studio MCP \+ SurfaceAppearance (zero SubtractAsync / UnionAsync) | Physics-accurate hitboxes, zero mesh collision recalculation overhead |
| **Hard-Surface & Modular Fixtures** | Native Studio Parts \+ Luau | Build Glass Gyro-Sphere belly (with hinged hatch), 8-notch Ratchet-Halo, orbital magnetic cradles, retractable wing-rails \+ floating shard-petals, and 3 segmented tentacles directly in Roblox Studio | Zero melted AI meshes, crisp dynamic scaling/rotation, exact mobile-friendly draw calls |
| **Organic & Character Solids** | Gemini 2D \-\> Meshy Image-to-3D | Batch-generate multi-angle 2D turnarounds first, then convert ONLY solid meshes one by one (Base Suit Body \+ Helmet A-pose, Geodes, Vault Cores, Relics, Boss shell); verify commercial terms before monetized launch | Optional later upgrade: Sculta / Hullyeah only if complex watertight hard-surface parts are needed |
| **Blender Conditioning** | Blender 4.x (Light Cleanup Only) | Use only when Meshy output needs fixes: remove stray floating bits, decimate to poly budget, face normals outward, set origin to base/feet | Export clean .fbx to Roblox Studio; avoid Tripo Free for monetized final hero assets |
| **Rigging & Skeletons** | Studio R15 \+ Luau Spring CFrames | Standard Roblox R15 rig \+ welded armor shells; drive tentacles, wing petal drift, orbital core overshoot, and gyro-belly jiggle via lightweight client-side Luau spring/IK CFrame transforms | Zero physics constraint overhead or network jitter; smooth 60 FPS mobile performance |
| **Audio Prototyping** | ElevenLabs SFX Free tier | Rapid gameplay feel iteration and internal scratch tracks (Personal Use Only\!) | Must swap to CC0 / licensed Creator Store stems or Audioscape before ship |
| **Mesh Budgets** | Geometry Budget Caps | Loot/Shards/Geodes: 500–1,500 tris | Hero Suit (Shell \+ Glass \+ Tentacles): 3,500–5,000 tris |
| **Boss / Enemy Budgets** | Geometry Budget Caps | Vault Anomalies: 1,500–5,000 tris | Breach Rift Bosses & Mutated 2.5x Villain Boss: 8,000–12,000 tris |

# **Section 4: PAIR \#1 \[LOCKED\] — Player Character: Containment Gyro-Suit & Mutated Villain Boss**

## **4.1 Concept Reference Files**

Local Assets Directory: `assets/concepts/pair1_player/`

* `hero_gyro_suit_base_turnaround.png`: Sheet 1A (Clean A-Pose Base Suit Front / Left Side / Back Orthographic Turnaround for Image-to-3D, modular carry attachments detached)  
* `hero_3zone_carry_showcase.png`: Sheet 1B (Front 3/4 Sleek Low-Loot, Front 3/4 Max-Bloated 3-Zone Carry Goofy Showcase, Rear 3/4 Loaded Wing-Array & 5-Orb Dorsal Arc)  
* `hero_modular_carry_fixtures.png`: Sheet 1C (Isolated Hard-Surface Reference: 8-Notch Ratchet-Halo \+ Orbital Cradles, Wing-Array Folded/Deployed \+ Floating Shard-Petals, Single Ferrofluid Tentacle)  
* `villain_mutated_boss_turnaround.png`: Sheet 1D (Locked 2.5x Corrupted Villain Mirror Turnaround: Front, Side, Back with jagged 8-tooth saw-gear wheel, 5 corrupted void orbs, shattered floating violet wing shards, widened astrolabe waist ring, smooth glossy serrated ferrofluid scythe tentacles)

## **4.2 Identity Split (Sanctuary vs. Pit)**

* **At Sky Sanctuary / Base:** 100% the player's personal custom Roblox R15 avatar (hair, cosmetics, layered clothing, face accessories untouched). Players may activate an optional "Suit Up / Flex" emote toggle to trigger the symbiote merge for inspection and photos.  
* **Dropping into the Pit:** An automated 0.65s liquid-chrome symbiote merge encapsulates the torso, limbs, and head into the Containment Gyro-Suit, retaining the base R15 skeletal hierarchy for zero-clipping procedural animation.

## **4.3 5-Way Conceptual Fusion Summary**

* **Heavy Clockwork Automaton:** Inner 8-notch Ratchet-Halo \+ outer semicircular arc of up to 5 floating orbital magnetic cradles (plus center Keystone hub) rotating 45 degrees with a mechanical clunk-chime on heavy item lock-in, Temper tier jump, or Perfect SLIP.  
* **Sealed Containment Shell:** Shark-fin aerodynamic helmet with narrow angled visor apertures, smooth ceramic deflection plates, pressurized blow-off front belly hatch with mechanical sealing clasp.  
* **Symbiote Liquid-Metal:** 0.65s organic liquid-chrome merge sequence; flowing mercury physics driving the 3 tentacles; slanted luminous eyes flickering beneath the visor glass above 75% Heat (fanged jaws and plasma tongue strictly reserved for the Villain Boss).  
* **Tech-Rewrite Conduit:** Molten-amber geometric circuit traces along armor seams and tentacle skins; tentacles physically coat and rewrite raw vault stone into chrome-gold tech during Tier 2 & Tier 3 pickups.  
* **High-Speed Striker:** Swept shark-fin crest, sleek aerodynamic heel ball-rollers plus retractable dorsal wing-rails projecting floating faceted crystal shard-petals that scale with carried crystal/geode load (producing sparks during dashes, skating strides, and butt-slides), aggressive forward-leaning skate posture.

## **4.4 Base Material Palette & PBR Spec (Starter Skin: Dust-Walker)**

| Component MeshPart | Material / Surface Class | Hex Color | Roughness | Metalness | Transparency / Emissive | Modeling & Rigging Notes |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Primary Armor** | Smoked Obsidian Composite | \#26282E | 0.55–0.65 | 0.25–0.35 | Opaque; Emissive: None | Matte deflection shell, chamfered edge bevels |
| **Secondary Plates** | Sculpted Ivory-Sand Ceramic | \#DDD4C4 | 0.45–0.55 | 0.05 | Opaque; Emissive: None | Contrast plates on shins, chest rim, forearm guards |
| **Trim & Halo Arcs** | Satin Brushed Gold | \#C89B4B | 0.28–0.38 | 0.90 | Opaque; Emissive: None | Dorsal hub, halo segments, boot clasps, visor rim |
| **Circuit Veins** | Heat-Reactive Conduits | Dynamic | 0.20 | 0.10 | Neon; Warm Amber \#FF9F2E (0–40%), Molten \#FF5A00 (41–75%), White-Hot \#FFF0C8 (76–99%) | Dynamic color-lerp via script linked to Player Heat value |
| **Gyro-Sphere Dome** | Tinted Containment Glass | \#1A1715 | 0.05 | 0.10 | Glass; Transparency: 0.72–0.78, Reflectance: 0.15 | Standalone MeshPart; scales 1.0x \-\> 1.45x; front hatch unlatches |
| **3x Tentacles** | Flowing Ferrofluid Chrome | \#2B2E35 | 0.08–0.15 | 0.95 | Opaque; Glowing \#FF9F2E circuit lines etched | 2 flank \+ 1 dorsal scorpion-tail; procedural spring chains |
| **Heel Ball-Rollers** | Recessed Roller Caster | Hub: \#FF9F2E | 0.20 | 0.85 | Hub: Neon; Shroud: \#26282E Matte Obsidian | Spherical roller mesh recessed inside boot soles; emits sparks |
| **Hard-Light Wings** | Faceted Glass Blade-Rails | \#FF9F2E | 0.10 | 0.05 | Glass / ForceField; Transparency: 0.50–0.55 | Slim shoulder emitter pods deploy 2 swept geometric rails \+ 4 staggered crystal tips per side |
| **Wing Shard-Petals & Orbital Cradles** | Magnetic Containment Brackets | Rarity-matched / \#C89B4B | 0.15–0.30 | 0.80 | Glass brackets (Tr: 0.40) \+ Neon amber tether filaments | 6 floating 4-point wing petal slots (3/side) hold Geodes/Rift Crystals; 5 dorsal curved orbit cradles hold Cores/Relics |

## **4.5 Cosmetic Skin Lines (Visual Reskins — Zero Hitbox/Stat Perks)**

| Skin Name | Primary Shell | Secondary Trim | Accent / Veins | Glass Dome Tint | Distinct Visual Details |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Dust-Walker** *(Default)* | \#26282E Obsidian | \#DDD4C4 Ivory Sand | \#FF9F2E Amber | Amber-smoke tint | Scuffed ceramic plating, desert-weathered satin gold rim |
| **Obsidian Foundry** | \#1B1C20 Charred Matte | \#4E4F56 Gunmetal | \#FF4800 Molten Lava | Smoked magma tint | Heat ripples along seams, burning charcoal embers in belly |
| **Salt-Wraith** | \#EAE6DF Bleached Enamel | \#6E7682 Pale Slate | \#00E5FF Frost Cyan | Polar glacial tint | Crystalline frost creep along tentacles, frosted glass belly |
| **Gilded Sovereign** | \#F3EEE3 Ivory Gloss | \#E6C36A Royal Gold | \#FFF4B8 White Gold | Opalescent pearl | Polished royal filigree, flawless mirror chrome tentacles |
| **Cyber-Scrapper** | \#31363D Industrial Slate | \#F5C400 Hazard Stripe | \#FFC400 Arc Amber | Oiled amber tint | Braided industrial cable tentacles, caution decal bands |
| **Void-Basalt** | \#1D1824 Cracked Basalt | \#2B2038 Pewter | \#8A2BE2 Void Violet | Dark amethyst tint | Translucent violet wing blades, deep fissure glows |

## **4.6 Modular Rigging & Carry Architecture**

* **Skeletal Foundation:** Standard Roblox R15 Humanoid root; rigid modular armor MeshParts welded to Torso, Head, and Limbs.  
* **Zone 1 — Glass Gyro-Sphere Furnace Belly (Bulk Fuel & Ammo):** Standalone Glass MeshPart \+ hinged front hatch attached to LowerTorso. Stores Common Alloy Shards, Sanctuary Materials (Sandstone/Brass), and loaded Volatile Canister/Rubble ammo in the front chute until SPIT. Scales radially via TweenService (EasingStyle.Back, EasingDirection.Out) from 1.0x to 1.45x (primary X/Z expansion, subtle Y), spinning 12–16 client-only CanCollide=false, Massless=true mini-props in an amber convection swirl.  
* **Zone 2 — Retractable Wing-Array & Floating Shard-Petals (Crystals & Geodes):** Two slim dorsal shoulder emitter pods stay folded flush against the shoulder blades at 0 crystal loot. As crystalline loot accumulates, pods lift into an airy geometric V-fan tipped with faceted amber blade-rails, spawning 3 floating 4-point crystalline petal brackets behind each wing (6 dedicated slots total) held solely by glowing amber magnetic tether filaments (no rigid metal bars). Stores Sealed Geodes (Amber, Cobalt, Violet — visibly radiating their locked rarity color so rivals read loot value from across the Pit), Rift Crystals, and overflow high-tier Alloy Shards (stacking along wing-tip facets). During Meteor Dive, Heavy Furnace-Arc, or Heat \>= 75%, wing-petals tuck back into the slipstream and flare white-gold. Shatters individual petal brackets in crystal burst particles whenever a stored item spills (66%/33% HP) or gets banked, giving an instant visual countdown of remaining load.  
* **Zone 3 — Ratchet-Halo & Dorsal Orbital Arc (Heavy Relics, Cores & Keystone):** Offset 1.2 studs behind the UpperTorso dorsal turbine hub, tilted \~15 degrees forward to frame the helmet cleanly from front and rear views. Combines two concentric elements: (a) an inner satin-gold 8-notch chronograph Ratchet-Halo (beveled 3-segment split-arc rail enclosing 8 crisp triangular radial index prongs, zero clunky wagon spokes) that ticks forward 45 degrees (1 notch) with a heavy clunk-chime on heavy item lock-in, Temper tier jump, or Perfect SLIP; and (b) an outer horseshoe/semicircular dorsal orbital arc floating up to 5 compact magnetic cradle spheres (Vault Cores, Oddity Relics, Pet Cores, and Mythic Obsidian-Gold Geodes take priority slots in the arc, matching the 5-Core base carry cap). Dead-center hub docks The Keystone, firing a 200-stud vertical amber sky beam.  
* **Tentacle Routing & 3-Layer Secondary Motion:** Left and Right Flank tentacles whip Tier 1 scrap into Zone 1 (Belly) and arc crystalline Geodes/Rift Crystals sideways over the shoulders into Zone 2 (Wing-Array petals). Dorsal Scorpion-Tail tentacle owns Zone 3, sweeping heavy rewritten Vault Cores, Relics, Pet Cores, and The Keystone overhead into the dorsal orbital arc or center hub. All floating wing petals and orbital cores use lightweight client-side CFrame spring transforms (zero physics constraints). On sharp turns or stops, three distinct inertia layers sell weight: orbital cores overshoot forward slightly, wing shard-petals tilt and chime subtly, and the bloated furnace belly jiggles backward.  
* **Camera & Hurtbox Dynamic Rules:** Dynamic camera zoom-out compensates as the belly expands (1.0x \-\> 1.45x) while keeping Zone 2 wing-petals and Zone 3 orbital cradles arranged upward/outward in a clean curved silhouette that never blocks the center viewport on mobile. Server-authoritative hurtbox expands radially by up to \+35% at max belly bloat.

## **4.7 Physical Loot-Pickup Effort Tiers**

| Effort Tier | Time / Movement Impact | Target Loot Category | Visual & Rewrite Manifestation | Sever / Interruption Rule |
| :---- | :---- | :---- | :---- | :---- |
| **Tier 1: Quick Lash** | 0.12s; zero speed penalty | Common Alloy Shards, Sandstone/Brass (Sealed Geodes are Tier 2/3; 2m Starter Common Geode is a first-win reward) | Flank tentacle snaps item along amber streak into Zone 1 Belly iris (overflow high-tier shards snap into Zone 2 wing-tip facets) | Uninterruptible; auto-queues while sprinting |
| **Tier 2: Tech Drag** | 0.45–0.60s; speed clamped to 75% | Vault Cores, Rift Crystals, Sealed Geodes (Amber/Cobalt/Violet), Oddity Relics, Pet Cores | Tentacle splashes liquid chrome across stone with scrolling circuits; Rift Crystals & Geodes toss upward into Zone 2 Floating Wing Shard-Petals; Vault Cores, Relics & Pet Cores dock via dorsal scorpion-tail arc into Zone 3 Orbital Cradles (+45-deg ratchet tick) | Severed instantly by 1 rival Light attack; drops item to ground |
| **Tier 3: Triple-Clamp** | 1.2–1.5s; speed clamped to 35% | The Keystone, Mythic Obsidian-Gold Geodes | All 3 tentacles encase prop in liquid chrome; Tug-of-War ring on contention; winner arcs Keystone into Zone 3 Center Hub (200-stud sky beam) or Mythic Geode into top dorsal orbit slot (+45-deg ratchet tick) | Interrupted by Heavy slam or lost Tug-of-War; winner surges Temper |

## **4.8 Master Animation, VFX & Layered SFX Sheet**

```
Rule: Every audio event triggers 2–3 stacked stems with 0.92x–1.08x pitch randomization.
Telegraphs must provide 100% visual readability for muted mobile players.
```

### **1\. Symbiote Suit-Up Merge**

* **Duration:** 0.65s  
* **Animation & Rig:** Avatar crouches slightly; liquid-chrome pours outward from dorsal hub, wrapping limbs and torso; shark-fin helmet snaps shut over face.  
* **VFX & Telegraph:** Bright amber ring expands across floor (radius: 4 studs); chrome splash particles; glowing visor aperture cuts through liquid metal.  
* **Layered SFX Stems:**  
  * *Stem A:* Viscous liquid-metal surge / suction whoosh (`sfx_merge_liquid.wav`)  
  * *Stem B:* Heavy pneumatic latch click / pressurized hiss (`sfx_containment_seal.wav`)  
  * *Stem C:* Resonant low-frequency brass chime (`sfx_chime_bell.wav`)

### **2\. Idle & Run Cycles — Sleek vs. Bloated**

* **Duration:** Looping (0.80s cycle)  
* **Animation & Rig:**  
  * *Sleek (0–30% capacity):* Aggressive forward lean, smooth roller-blade strides, tentacles trailing tightly like aerodynamic ribbons.  
  * *Bloated (31–100% capacity):* Wide comedic waddle, heavy foot-plants, belly jiggles with backward inertia, tentacles struggling to stabilize the load; upper dorsal orbital cores gently bob and overshoot forward on turns, Zone 2 floating wing shard-petals tilt softly with faint rarity motes, and Zone 1 glass belly jiggles backward with heavy foot-plants.  
* **VFX & Telegraph:** Sleek state produces faint amber friction sparks from heel rollers; bloated state leaves glowing heat-scuff decals on floor.  
* **Layered SFX Stems:**  
  * *Stem A:* Continuous mechanical roller skate whir with pitch modulation (`sfx_skate_loop.wav`)  
  * *Stem B:* Sloshing liquid-glass convection hum inside belly (`sfx_belly_slosh.wav`)  
  * *Stem C (Bloated only):* Heavy pneumatic shock-absorber wheeze on footsteps (`sfx_heavy_step.wav`)

### **3\. Tier 1 Quick Lash / GULP\!**

* **Duration:** 0.12–0.20s  
* **Animation & Rig:** Flank tentacle lashes forward, snaps around scrap, and whips it into the belly iris (overflow high-tier Alloy Shards snap up to the Zone 2 wing-tip facets with a crisp crystalline spark chime while bulk scrap drops into Zone 1 belly iris); upper torso does a comedic micro-hiccup.  
* **VFX & Telegraph:** Amber motion ribbon connects ground to belly; instant 1.05x squash-and-stretch pulse on gyro-sphere.  
* **Layered SFX Stems:**  
  * *Stem A:* Sharp bullwhip snap / wet splash (`sfx_lash_snap.wav`)  
  * *Stem B:* High-pitch cartoon vacuum suction pop / gulp (`sfx_gulp_pop.wav`)

### **4\. Tier 2 Tech-Rewrite Drag & Halo Lock-In**

* **Duration:** 0.45–0.60s  
* **Animation & Rig:** Dual routing: Geodes & Rift Crystals flick sideways over the shoulder into a materializing Zone 2 Floating Shard-Petal bracket (glass crystallization chime), while Vault Cores, Oddity Relics, and Pet Cores arc overhead via the dorsal scorpion-tail into the Zone 3 Orbital Cradle (45-deg ratchet clunk-chime).  
* **VFX & Telegraph:** Glowing amber circuit texture scrolls across the stone prop; Highlight instance pulses on prop; expanding spark ring upon halo docking.  
* **Layered SFX Stems:**  
  * *Stem A:* Gritty stone scraping across pavement (`sfx_stone_drag.wav`)  
  * *Stem B:* High-voltage digital circuitry hum (`sfx_tech_rewrite.wav`)  
  * *Stem C:* Heavy metallic ratchet clunk-chime upon halo notch (`sfx_halo_latch.wav`)

### **5\. Tier 3 Triple-Clamp / Tug-of-War**

* **Duration:** 1.2–1.5s  
* **Animation & Rig:** All 3 tentacles clamp down on prop; player leans back into a deep anchor crouch; contesting rival pulls opposite; victor jerks prop skyward.  
* **VFX & Telegraph:** High-contrast radial UI beat ring on floor; prop turns blazing white-gold; shockwave ring expands 12 studs upon resolution.  
* **Layered SFX Stems:**  
  * *Stem A:* Strained hydraulic cable whine under extreme tension (`sfx_cable_strain.wav`)  
  * *Stem B:* Deep pulsing sub-bass reactor heartbeat (`sfx_sub_pulse.wav`)  
  * *Stem C (Win):* Explosive kinetic shockwave boom with glass resonance (`sfx_kinetic_blast.wav`)

### **6\. LIGHT 3-Hit Rapid Combo**

* **Duration:** 0.24s (Hit 1\) / 0.24s (Hit 2\) / 0.30s (Hit 3\)  
* **Animation & Rig:**  
  * *Hit 1:* Left flank tentacle horizontal slash.  
  * *Hit 2:* Right flank tentacle backhand swipe.  
  * *Hit 3 (Sleek):* Overhead dorsal scorpion-tail stinger vertical slam (0.24s / 0.24s / 0.30s beats; 0.04s finisher hit-stop).  
  * *Hit 3 (Bloated):* Belly thrust forward, bouncing enemy back with a comedic jiggle pop.  
* **VFX & Telegraph:** Curved amber motion trails; Hit 3 triggers a 6-stud radial dust crater and screen hit-stop (0.04s).  
* **Layered SFX Stems:**  
  * *Hit 1 & 2:* Fast metallic swish (`sfx_swish_metal.wav`) \+ wet impact thud (`sfx_hit_impact.wav`)  
  * *Hit 3 Sleek:* Heavy anvil whip strike (`sfx_anvil_strike.wav`) \+ sub punch (`sfx_sub_drop.wav`)  
  * *Hit 3 Bloated:* Deep bass drum kick (`sfx_kick.wav`) \+ rubber bowling-ball bounce (`sfx_boing_bass.wav`)

### **7\. HEAVY Flying Furnace-Arc / Slide-Off Feint**

* **Duration:** 0.35s telegraph \-\> 0.28s airborne flight (Feint window: 0.15–0.32s)  
* **Animation & Rig:** Player crouches; Sleek tucks wings flush into slipstream while Bloated braces tentacles and flares wings wide, thrusters ignite white-gold; player launches forward in spinning corkscrew (flaming cannonball when bloated); Feint aborts into a grounded sideways power-slide.  
* **VFX & Telegraph:** Bright red/amber warning reticle projects onto landing floor; player flashes full-body Highlight; flaming jet trails behind wings.  
* **Layered SFX Stems:**  
  * *Telegraph:* High-pitched turbine intake spool-up (`sfx_turbine_rev.wav`)  
  * *Release:* Roaring blowtorch rocket burst (`sfx_rocket_launch.wav`)  
  * *Feint:* Sizzling friction skid with cold air valve hiss (`sfx_skid_vent.wav`)

### **8\. SLIP / BRACE**

* **Duration:** 0.30s active buffer \+ 0.10s server grace  
* **Animation & Rig:** Player pivots smoothly on single heel roller, letting incoming attack deflect harmlessly past curved ceramic armor.  
* **VFX & Telegraph:** Transparent white-gold geometric barrier flashes for 0.15s; bright golden deflection sparks cascade across screen.  
* **Layered SFX Stems:**  
  * *Stem A:* Clean crystal clock-bell chime (`sfx_perfect_chime.wav`)  
  * *Stem B:* Deflected ricochet spark snap (`sfx_ricochet.wav`)

### **9\. SPIT Belly-Cannon / Hurl**

* **Duration:** Tap (\<0.18s) \= 0.22s quick-fire; Hold (\>=0.18s) \= ADS wobble-aim (release to fire; slide off button or tap LIGHT/SLIP to cancel cleanly with zero ammo loss)  
* **Animation & Rig:**  
  * *Tap SPIT (Quick-Fire):* Front hatch unlatches explosively; belly compresses 1.45x \-\> 1.0x; player recoils backward 2 studs toward auto-assist target.  
  * *Hold SPIT (ADS Wobble-Aim):* Smooth FOV tighten (70 deg \-\> 50 deg) with slight over-shoulder offset clearing the Gyro-Sphere belly sightline; front hatch latches pop visibly open projecting a pulsing amber warning cone so rivals read the sniper intent. Reticle stays tight at Sleek (0–1 loot) and widens into a gently oscillating amber wobble bracket at high bloat unless timed at center pinch or stabilized with BRACE.  
* **VFX & Telegraph:** Amber muzzle flash cone (45 deg), hot steam puff, comet-trailed projectile (rubble 110 studs/s, Fuel Canister 65 AoE, belly loot 40-stud range / 20 dmg); ADS renders a local-only dotted amber trajectory arc (first 18 studs, muted-safe). Cosmetic skins alter shoot animations, barrel silhouette, SFX, and reticle graphics only; alternate projectile ranges/arcs are strictly Alloy-only Core Mod sidegrades (Zero-P2W).  
* **Layered SFX Stems:**  
  * *Stem A:* Heavy pneumatic pressure cannon thump (`sfx_cannon_thump.wav`)  
  * *Stem B:* High-pressure steam release hiss (`sfx_steam_pop.wav`)  
  * *Stem C:* Mechanical hatch spring snap-shut (`sfx_hatch_snap.wav`)  
  * *Stem D (Hold-ADS only):* Rising magnetic sight-lock hum (`sfx_ads_charge.wav`)

### **10\. Wing-Array Dynamic Escalation & Flare**

* **Duration:** Dynamic 3-stage visual escalation / 0.15s snap flare  
* **Animation & Rig:** 3 visual stages: Folded Flush (0 wing loot) \-\> Semi-Deployed Crystalline Fan (1–6 Geodes/Rift Crystals hovering in floating shard-petals) \-\> Swept White-Gold Overdrive Flare (0.15s snap during Meteor Dive, Heavy Furnace-Arc, or Heat \>= 75%, tucking wing-cargo into trailing comet streaks).  
* **VFX & Telegraph:** Bright flash at shoulder hubs; trailing geometric energy particles while moving; persists while Heat \>= 75%.  
* **Layered SFX Stems:**  
  * *Stem A:* Crisp switchblade deployment snick (`sfx_blade_flick.wav`)  
  * *Stem B:* Resonant plasma blade ignition hum (`sfx_plasma_ignite.wav`)

### **11\. Pressure-Pop Spill (Health Threshold: 66% & 33%)**

* **Duration:** 0.80s forced recovery slide  
* **Animation & Rig:** Armor seams vent steam; belly pops outward slightly, expelling 1–2 loose items per HP threshold (66% & 33%); player knocked into flat butt-slide along heel rollers.  
* **VFX & Telegraph:** Radial burst of amber sparks; white steam clouds billowing from joints; spilled loot scatters with bouncing trajectory arcs. Whenever a Geode/Rift Crystal spills from Zone 2, its floating shard-petal bracket visibly shatters in a crystalline glass burst (acting as a muted-safe load countdown); Zone 3 orbital items pop free off the arc and drop 1 ratchet tick.  
* **Layered SFX Stems:**  
  * *Stem A:* High-pressure boiler relief valve pop (`sfx_boiler_pop.wav`)  
  * *Stem B:* Metallic clatter of tumbling loot canisters layered with subtle crystalline glass-shatter foley (`sfx_loot_drop.wav`)  
  * *Stem C:* Friction rubber-slide screech (`sfx_slide_screech.wav`)

### **12\. FUSE BLOWN (0 HP Defeat State — NO Instant Respawn)**

* **Duration:** 3.5s standard duration / 2.6s with QuickVent skill  
* **Animation & Rig:** Containment seal catastrophically ruptures; front hatch blows wide open, scattering 65% unbanked Cores/Geodes/Relics/items and 50% Alloy Shards; player knocked to knees; stands up sleek at 65 HP.  
* **VFX & Telegraph:** Massive 20-stud smoke and spark explosion; blinding white-hot flash; player surrounded by pulsating 1.5s blue invulnerability spark shield.  
* **Layered SFX Stems:**  
  * *Stem A:* Industrial catastrophic boiler explosion (`sfx_boiler_explode.wav`)  
  * *Stem B:* Cascading metallic shower of scattering loot (`sfx_scatter_shower.wav`)  
  * *Stem C:* Electric shield reactivation recharge hum (`sfx_shield_boot.wav`)

### **13\. METEOR DIVE (Sky Tray \-\> Arena Pit)**

* **Duration:** \~1.4s airborne descent  
* **Animation & Rig:** Player curls into aerodynamic cannonball dive, arms clamped, hard-light wings fully flared, driving vertically downward.  
* **VFX & Telegraph:** Blazing atmospheric re-entry cone; expanding red impact ring on target pit landing zone; 16-stud radial dust crater on landing.  
* **Layered SFX Stems:**  
  * *Descent:* Howling wind shear \+ screaming jet burn (`sfx_dive_wind.wav`)  
  * *Impact:* Earth-shattering cinematic seismic slam (`sfx_meteor_slam.wav`)  
  * *Decay:* Heavy sub-bass rumble reverberating through arena walls (`sfx_sub_rumble.wav`)

### **14\. Villain Boss Transformation & Corrupted Roar**

* **Duration:** 2.2s cinematic transformation  
* **Animation & Rig:** Boss scales to 2.5x volume; shark-fin helmet rips open into jagged fanged jaws; tentacles morph into serrated liquid scythes; unfurls jagged torn void-crystal wings surrounded by shattered floating violet shard-petals and a reverse-spinning 8-tooth saw-gear wheel encircled by 5 corrupted magenta-veined void orbs.  
* **VFX & Telegraph:** Void-violet shockwave expands 35 studs; ground cracks with magenta energy fissures; purple lightning bolts arc across armor.  
* **Layered SFX Stems:**  
  * *Stem A:* Distorted pitch-dropped monster roar layered with furnace drone (`sfx_boss_roar.wav`)  
  * *Stem B:* Heavy tectonic stone grind and tearing metal plates (`sfx_metal_tear.wav`)  
  * *Stem C:* Glitched eldritch rift frequency howl (`sfx_void_howl.wav`)

### **15\. Overpressurized Piñata State (Mandatory Holdout Telegraph — MVP Slice 1.5)**

* **Duration:** Persistent until cleared by Pod launch, dropping to non-Pod-only cargo, or FUSE BLOWN.  
* **Animation & Rig:** Gyro-Sphere belly seams pulse erratically with pressurized steam vents; player retains slow bloated waddle while amber-crimson crack decals race across the dome.  
* **VFX & Telegraph:** Pulsing amber-crimson (\#FF5E00 \-\> \#E53935) fissures \+ Priority Highlight slot (within global 31 cap); **live pulsing crimson-amber Hawk Dive-Reticle** projected cleanly over the player ONLY inside Sky Tray players' glass-floor sightlines (muted-safe\!).  
* **Layered SFX Stems:**  
  * *Stem A:* Rising pressurized boiler warning hiss (`sfx_overpressure_hiss.wav`)  
  * *Stem B:* Low rhythmic pressure-valve danger tick (`sfx_pressure_warn_tick.wav`)

### **16\. Rear Brass Winch Cash-Out & Reverse Symbiote De-Merge (Sky Tray \-\> Sanctuary)**

* **Duration:** 2.4s total (after 2.2s pad hold; 0.6s crane lock \+ 1.0s cooling ascent \+ 0.8s touchdown & reverse de-merge).  
* **Animation & Rig:** 0.0–0.6s satin-brass tether ring drops onto dorsal Ratchet-Halo hub while Hot Cache Basket slams shut as a sealed cargo sling; 0.6–1.6s vertical ascent up golden tension cable trailing cooling cyan-white steam (\#B8F2FF / \#EDEAE1, distinct from fiery combat Pod exhaust); 1.6–2.4s Sanctuary Return Pad touchdown runs exact reverse of 0.65s merge (shark-fin helmet splits, 3 liquid-chrome tentacles retract into dorsal hub, hauled Geodes/Cores pop cleanly onto Return Pad rails, personal custom R15 avatar steps free facing the \-22 deg glass Drop-Deck).  
* **VFX & Telegraph:** Cooling cyan-white vertical steam column \+ **"CLEAN GETAWAY."** PA stamp on Return Pad touchdown; clears Run Streak flames & Re-Entry Perk glow.  
* **Layered SFX Stems:**  
  * *Stem A:* Heavy satin-brass crane hook lock \+ cargo basket slam (`sfx_winch_lock.wav`)  
  * *Stem B:* Clean cooling pneumatic cable ascent (`sfx_winch_ascend.wav`)  
  * *Stem C:* Soft pneumatic visor split & tentacle retract sigh (`sfx_demerge_sigh.wav`)

## **4.9 Mutated Villain Boss Mirror Spec (2.5x Scale — LOCKED)**

| Visual Feature | Hero Containment Gyro-Suit | Mutated 2.5x Villain Boss Inversion |
| :---- | :---- | :---- |
| **Identity / Base Color** | Selected player cosmetic skin palette | Player's exact equipped colors peeking through torn obsidian fissures |
| **Helmet & Visor** | Aerodynamic shark fin, narrow clean visor slits | Visor shattered into jagged iron fangs, glowing eyes, writhing plasma tongue |
| **Energy & Circuitry** | Warm Amber (\#FF9F2E) to White-Hot (\#FFF0C8) | Void Violet (\#8A2BE2–\#B54CFF) with razor-sharp Magenta (\#FF3B8D) fractures |
| **Carry Halo & Wings** | Concentric 8-notch Ratchet-Halo \+ 5 floating dorsal orbital cradles; folded shoulder emitter pods escalating into crystalline wing-array with 6 floating shard-petals | Jagged reverse-spinning 8-tooth saw-gear wheel encircled by 5 corrupted magenta-veined void orbs (peeling off during Boss attacks); permanently unfurled torn void wings with shattered floating violet shard-petals that burst as AoE projectiles on stagger |
| **Gyro-Sphere Belly** | Transparent amber convection snow-globe | Churning void-singularity core trapped inside twisted astrolabe rings |
| **Tentacles & Rollers** | Smooth glossy liquid-chrome ribbons, clean rollers | Serrated liquid-metal scythe blades; rollers carve scorched violet lightning trails |
| **Acoustic Signature** | Pure turbine hum, clockwork chimes, steam vents | Turbine pitch-shifted \-25%, ominous tolling church bell, demonic sub roar |

## **4.10 Copy-Paste AI Audio Generation Prompt Sheet**

| Audio Event | ElevenLabs / Audioscape Clean Text Prompt | Target Length | Stem Stacking & Pitch Jitter Notes |
| :---- | :---- | :---- | :---- |
| **Suit-Up Merge** | `Sci-fi mechanical liquid metal surge, heavy pressurized pneumatic suit latch, closing visor seal, deep metallic clunk, studio clean` | 0.65s | Pitch jitter: 0.95x–1.05x; stack with clean low-end sine boom |
| **Tier 1 GULP\!** | `Fast cartoon liquid suction pop, quick whip snap, swallowed metallic drop, sharp high frequency bubble gulp, clean foley` | 0.20s | High randomization: 0.90x–1.10x to prevent ear fatigue during farming |
| **Tier 2 Lock-In** | `Heavy stone block dragging on concrete, futuristic digital circuit hum, finished with heavy solid brass mechanical ratchet clunk` | 0.55s | Drag stem loops; ratchet stem triggers with sharp transient spike |
| **LIGHT Combo 3** | `Violent metallic whip crack followed by heavy resonant iron anvil gong strike, low sub punch, crisp debris scatter` | 0.35s | Hit 1/2 short transients (0.15s); Hit 3 includes massive low-end weight |
| **HEAVY Launch** | `Jet engine spool turbine buildup, abrupt massive pressurized rocket blast, echoing sci-fi thruster flame burst` | 0.65s | Split into pre-fire spool (0.35s) and release detonation (0.30s) |
| **Perfect SLIP** | `Clean pristine crystal bell chime, high frequency clockwork gear click, deflection spark ricochet, resonant harmonic ring` | 0.40s | Zero distortion; pristine high frequencies cutting through combat mix |
| **SPIT Cannon** | `Heavy industrial pneumatic slug cannon fire, deep air tank thump, rapid steam release hiss, metallic chamber spring latch` | 0.30s | Dry mechanical thump; minimal reverb tail for rapid consecutive shots |
| **Butt-Slide Spill** | `Boiler pressure safety valve burst, violent steam explosion, bouncing hollow metal canisters tumbling on stone floor, rubber tire skid` | 0.85s | Steam hiss layers over top of rhythmic metal canister rattles |
| **FUSE BLOWN** | `Catastrophic factory boiler rupture, massive metal tearing detonation, cascading shower of dropped coins and metal pipes, electrical power surge` | 2.50s | Cinematic weight; hard high-frequency ducking for 0.5s after detonation |
| **METEOR DIVE** | `Screaming atmospheric re-entry wind howling, supersonic jet pass, followed by apocalyptic seismic meteor ground impact explosion` | 1.80s | Build-up ramps exponentially; impact contains sub-bass content below 40Hz |
| **Villain Roar** | `Demonic mechanical monster roar, heavily pitch-shifted furnace growl, grinding tectonic plates, dark void rift electric static` | 2.20s | Layer with organic tiger snarl pitch-dropped two octaves |

## **4.11 Saved Multi-Angle 2D Concept Image Prompts (Pair \#1 — Ready for Batch Generation)**

Ready for Batch Generation (All Pairs \#1–\#5 Locked). Keep Dust-Walker starter palette (\#26282E smoked obsidian, \#DDD4C4 ivory-sand ceramic, \#C89B4B satin brushed gold, \#FF9F2E molten amber conduits, \#2B2E35 liquid chrome). Zero medieval armor/rivets, wooden wagon wheels, mechanical pincers, or angel feathers.

* **Sheet 1A — Base Hero Suit Turnaround (Clean A-Pose for Image-to-3D):**

`Clean orthographic character turnaround sheet showing front, left side, and back views in symmetrical A-pose of a sleek futuristic sci-fi containment suit on a plain flat mid-gray studio background, even shadowless lighting, game asset modeling reference. Smooth chamfered smoked-obsidian composite armor plates (#26282E) layered with sculpted ivory-sand ceramic panels (#DDD4C4) on chest rim, forearms, and shins, trimmed with brushed satin gold (#C89B4B), recessed thin glowing warm-amber geometric energy seams (#FF9F2E). Aerodynamic shark-fin helmet with narrow angled dark reflective visor slits, fully sealed head. Heavy armored boots with glowing amber spherical heel ball-rollers recessed neatly into each heel. Open recessed circular waist mounting ring on the lower torso for a separate glass dome, clean circular dorsal turbine mount on the upper back, two slim folded ceramic emitter packs flush along the shoulder blades. NO tentacles, NO floating halo, NO extended wings, NO orbiting orbs, NO glass belly sphere attached, NO props, NO text, NO dramatic shadows, stylized polished PBR look for mobile 3D game.`

* **Sheet 1B — Sleek vs. Max-Bloated 3-Zone Carry Showcase (Proportion & Readability Sheet):**

`Stylized 3D game concept illustration sheet showing three poses of the same sleek futuristic containment suit against a flat warm-gray neutral background, crisp even lighting. Left (front 3/4 view, sleek low-loot state): athletic forward-leaning skating pose on recessed amber heel ball-rollers, slim dark-tinted glass gyro-sphere dome (#1A1715) mounted at the belly showing a faint warm amber swirl, three glossy dark liquid-chrome ferrofluid tentacles (#2B2E35) etched with glowing amber circuit lines (two sweeping out from the flanks, one arcing overhead like a sleek scorpion tail), folded sleek shoulder emitter packs, compact satin-gold 8-notch ratchet halo wheel floating behind the upper back. Center (front 3/4 view, max-bloated goofy 3-zone carry state): hilariously wide, round, bottom-heavy bowling-ball silhouette with the tinted glass gyro-sphere belly massively inflated sideways and packed with glowing cyan alloy shards and brass debris tumbling in an amber convection swirl, knees braced wide, arms pushed outward; contrasting with a majestic upper silhouette where shoulder emitter pods fan open into sleek translucent faceted amber-glass wing-rails framed by 6 floating 4-point crystalline petal brackets (3 per side, tethered only by faint amber light filaments) cradling glowing amber, cobalt, and violet sealed geodes, plus a curved semicircular halo arc behind the shoulders with 5 compact floating dark-brass magnetic orb relics hovering in clean spaced intervals. Right (rear 3/4 view, full loaded crown & wings): clear back view of the concentric floating 8-notch satin-gold ratchet halo tilted slightly forward with a radiant white-gold caged orb docked in its center hub emitting a rising vertical beam, 5 spaced floating glowing vault cores and relics orbiting in a graceful upper horseshoe arc outside the wheel, swept translucent faceted amber wing-rails flanked by the 6 floating crystal petal brackets cradling glowing rarity-tinted geodes and cyan shard-tips, three smooth glossy dark liquid-chrome tentacles radiating asymmetrically. Smooth matte ceramic, satin gold, liquid chrome; NO text, NO angel feathers, NO medieval iron rivets, NO wooden wagon wheel, NO rigid metal bars holding the floating petals or orbs.`

* **Sheet 1C — Modular 3-Zone Carry Fixtures & Attachments (Isolated Hard-Surface Reference):**

`Clean 3D game prop turnaround sheet on a plain flat mid-gray background, even studio lighting, four isolated modular hard-surface sci-fi attachments spaced cleanly apart with NO character attached. Far Left (front & 3/4 view): concentric floating rear magnetic carry wheel made of 3 smooth curved brushed satin-gold split-arc rail segments enclosing a dark obsidian turbine hub ringed by 8 crisp triangular brass radial index notches, surrounded by an outer semicircular floating horseshoe arc of 5 compact slim magnetic cradle rings spaced evenly (NO spokes, NO rigid connecting rods). Center-Left (folded & deployed states): sleek obsidian-and-gold dorsal shoulder emitter pod opening into swept translucent faceted amber-glass wing-rails flanked by 3 floating 4-point geometric crystalline petal brackets glowing amber/cobalt/violet with faint tether filaments (NO feathers, NO solid arms holding petals). Center-Right (front & side): standalone tinted containment glass gyro-sphere dome (#1A1715) with a slim brushed satin-gold waist collar ring and hinged front circular blow-off hatch clasp. Far Right (side profile): single smooth glossy dark liquid-chrome ferrofluid tentacle tapering cleanly to a sleek curved tip with thin molten-amber geometric circuit lines etched along its surface (NO mechanical pincers, NO claws). Crisp stylized PBR materials, NO text, NO drop shadows.`

* **Sheet 1D — Mutated 2.5x Villain Boss Turnaround (Front, Side, Back):**

`Clean orthographic character turnaround sheet showing front, side, and back views of a massive towering corrupted 2.5x mutated villain version of a futuristic containment suit on a plain flat mid-gray background, even studio lighting, 3D modeling reference. Cracked charred obsidian armor shell (#1B1C20) with flecks of smoked-obsidian, ivory-sand ceramic, and brushed gold peeking through wide glowing fractures emitting void-violet (#8A2BE2) and sharp magenta (#FF3B8D) energy. Aerodynamic shark-fin helmet shattered open at the front into jagged glossy fangs, slanted glowing magenta eyes, and a short writhing energy tongue. Massively bloated torso framing a churning dark void-singularity vortex trapped inside wide chunky twisted dark-brass astrolabe rings instead of glass. Behind the back: a chunky jagged reverse-spinning 8-tooth saw-gear wheel encircled by an outer horseshoe arc of 5 corrupted magenta-veined floating void orbs, flanked by permanently unfurled torn ragged translucent violet hard-light crystal wings surrounded by shattered floating violet shard-petals. Three thick smooth glossy dark liquid-chrome serrated scythe-tentacles (two flank, one arched overhead scorpion tail) streaked with glowing magenta fissures. Heavy dark boots with scorched glowing violet heel ball-rollers. Stylized high-contrast PBR game art, NO text, NO angel feathers.`

# **Section 5: PAIR \#2 \[LOCKED\] — Vault Anomalies / Companions (All 8 Species)**

## **5.1 Scope Tags & Concept Reference Files**

* **Scope Tags:** \[MVP\] King Nibbles & Sir Chalk \| \[Update 2\] Remaining 6 Species \| Guard Card Showcase: \[Update 1\]  
* **Local Assets Directory:** `assets/concepts/pair2_anomalies/`  
  * `king_nibbles_turnaround.png`: Sheet 2A \[MVP\] (Orthographic Front / Left Side / Back)  
  * `sir_chalk_turnaround.png`: Sheet 2B \[MVP\] (Orthographic Front / Left Side / Back)  
  * `anomaly_collar_evolution_sheet.png`: Sheet 2C \[MVP\] (Sleek Brass Collar \+ 1.6x Overdrive Tag, Guard Card Plinth, 4-Tier Evolution Scale Ladder)  
  * `anomalies_roster_lineup_1.png`: Sheet 2D \[Update 2\] (Tongs of Hunger, Sky-Carp, The Unblinking)  
  * `anomalies_roster_lineup_2.png`: Sheet 2E \[Update 2\] (Scab-Gob, Kiln-Wyrm, Wick-Bird)

## **5.2 Aesthetic Glue, Pipeline Split & Anti-Cliché Rules**

* **Zero Creature-Battler Mascot Vibes:** No smooth glossy toy-plastic bodies, oversized sparkly cartoon eyes, or generic elemental beasts. Every Anomaly reads as a weird slapstick museum curio / kiln-fired folk relic brought to life inside a containment arena: matte clay, cracked porcelain, weathered lacquered wood, chalky plaster, brushed satin brass, and smoked glass.  
* **Sleek Containment Collar Standard:** Replace chunky medieval cast-iron rivets with a sleek brushed satin-brass containment band (\#C89B4B) featuring flush countersunk fasteners, matching Pairs \#1 and \#3.  
* **Universal Weak-Point Target Tag (Muted-First Gameplay Cue):** Standardized Studio-native modular fixture welded outside the AI mesh — beveled hexagonal satin-brass plate with glowing amber seam (\#FF9F2E). Idle pets show it compact and swinging gently via spring CFrame. During Overdrive (9.0s) or Guard Card vulnerability windows, it scales to 1.6x, flashes white-gold, and pulses an angled ring outline so muted mobile players instantly read "hit the tag."  
* **Anti-Cliché Guardrails:** Zero feathered angel wings (Wick-Bird uses charred brass-ribbed lantern-parchment wings), zero medieval plate armor (Scab-Gob wears chipped pottery shards), zero bulky mechanical pincers (Tongs of Hunger are slender tapered chopsticks), zero wooden wagon wheels, and zero banned IP-blocklist terms.  
* **Highlight Budget Discipline (Global Cap: 31):** Idle companion pets do NOT burn persistent Highlight instances in a 12-player server. Rarity reads via colored collar-tag neon seams \+ soft translucent floor-ring decals (Amber \#FF9F2E / Cobalt \#00A8FF / Violet \#9D4EDD / Obsidian-Gold \#1B1C20 \+ \#FFF4B8). Highlight instances are reserved strictly for active Overdrive Call-Ins and Guard Card telegraph windups.  
* **Modular Pipeline Split:**  
  * **Gemini 2D \-\> Meshy Image-to-3D (Solid Bodies Only):** Main ceramic/clay/wood body meshes (1,500–3,200 tris base mesh; single 512x512 SurfaceAppearance PBR atlas per species; optional 1024x1024 for MVP hero duo).  
  * **Native Roblox Studio \+ Luau (Dynamic/Floating Parts):** Universal satin-brass collar \+ swinging hex Target Tag, orbiting eyes/astrolabe rings on The Unblinking, chalk-dust particle puffs, Guard Card hexagonal pedestal plates, and Sovereign evolution aureole rings. All follow-bob, squash-stretch, and slapstick jiggle run via lightweight client-side Luau spring CFrames (zero physics constraints on cosmetic followers).

## **5.3 Evolution Tiers, Temper Overlay & 3 Gameplay Visual States**

| Tier / State | Visual Scale & Modular Add-Ons (Shared Base Mesh) | Gameplay Role & Muted-Safe Read |
| :---- | :---- | :---- |
| **Scrap (Tier 1\)** | 0.65x scale; duller tarnished brass collar band, tiny static tag | Starter shoulder/hip sidekick right out of a Geode; tight comic hop/bob |
| **Active (Tier 2\)** | 1.00x scale; polished satin-brass collar, active glowing rarity seam on tag | Full slapstick idle quirk \+ unlocked Overdrive Call-In & Tier 2 Guard Card |
| **Giant (Tier 3\)** | 1.65x scale; double-band heavy brass collar crest \+ subtle drifting rarity smoke | Looms noticeably behind owner; larger dust/footstep thumps; louder visual presence |
| **Sovereign (Tier 4\)** | 2.20x scale (capped on mobile UI framing); floating 3-segment broken satin-gold halo-arc drifting behind collar \+ bright emissive rune cracks | Prestige Sanctuary flex \+ Tier 4 Guard Card \+ commanding Overdrive presence |
| **Temper Finish Overlay (Zero Extra Meshes)** | Matches Pair \#3: Raw (baseline) \-\> Burnished (warm rim pulse) \-\> Overcharged (crackling amber wisps) \-\> Molten-Peak (white-gold shimmer aura) | Preserves permanently locked Geode rarity hue while visibly flexing heat-forged finish |
| **Overdrive Call-In (9.0s, 1–2/wave)** | 1.5s telegraph roar \+ growing dark floor shadow \+ 1.6x pulsing collar target tag \+ owner-linked amber energy tether | Unmissable arrival even with sound muted; hitting the oversized glowing tag dismounts & spills Alloy |
| **Guard Card (\[Update 1\] Sky Tray)** | Anchored above an etched hexagonal stone-and-brass Tray Pedestal Card glowing with rarity rim; distinct windup ring before every attack | Every Tier 1–4 Guard Card opens its collar tag for a crisp timing strike — always skill-beatable |

*Individual species rarity weights, Alloy feeding thresholds, and exact Overdrive/Guard Card damage numbers remain open for AnomalyCatalog.luau balancing.*

## **5.4 Master 8-Species Vault Anomaly Spec Table**

| \# & Scope | Species (Archetype) | Silhouette & Anti-Cliché Shape Language | Primary PBR Palette & Materials | Slapstick Idle Quirk & Jiggle | Overdrive Telegraph (1.5s) & Guard Card Read |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1\. \[MVP\] | **King Nibbles** (Bottle-Cap Crown Rat) | Chubby pear-shaped clay sewer-prince rat with round oversized ears, stubby tucked paws, thick spring-coiled tail (stubby crimped brass cheek-tufts, zero fragile whiskers), tilted crushed crimped satin-brass bottle-cap crown wedged between ears | Matte warm-slate clay (\#6E6A67, R: 0.86, M: 0.00); sandy biscuit belly (\#C9B8A3, R: 0.90); brushed brass crown/collar (\#C89B4B, R: 0.30, M: 0.90); glossy dark glass bead eyes (\#181A1F, R: 0.08) | Scuttles in bouncy figure-eights; crown wobbles sideways and gets nudged straight by its ear; sniffs air with rapid head-bob hiccups | Hops skyward casting massive rat-shadow \-\> lands in heroic squeak-roar puffing cheeks, glowing giant collar tag swinging low at chest height |
| 2\. \[MVP\] | **Sir Chalk** (Tiny Buff Gymnast) | Hilariously exaggerated inverted-triangle miniature strongman carved from matte white-chalk plaster; tiny tapered peg legs, barrel chest, chunky oversized chalk-caked mittens, smug sculpted unibrow & tiny handlebar mustache notch; vintage terracotta-and-gold singlet painted into albedo | Powdery white plaster/chalk (\#EDEAE1, R: 0.96, M: 0.00); matte terracotta singlet (\#A84632, R: 0.88) \+ gold trim (\#C89B4B); oversized championship belt-collar with hanging brass hex tag | Constantly strikes quick double-bicep flex poses, slips slightly, recovers by clapping hands to puff white chalk clouds onto the floor | Slams fists together creating thick chalk-cloud ring \+ flexing telegraph arrow around waist belt-tag; dives onto targets like an exaggerated mini-wrestler |
| 3\. \[Update 2\] | **Tongs of Hunger** (Animated Chopsticks) | Two long sleek tapered lacquered-wood / dark-ceramic chopsticks joined at top hinge by springy satin-brass fulcrum collar with hanging target tag (slender utensil profile, NOT mechanical pincer claws); beveled fluted tips glow faintly warm when snapping | Weathered dark-mahogany lacquer (\#4A2E25, R: 0.42, M: 0.05) \+ smoked obsidian tips (\#26282E); satin brass fulcrum collar (\#C89B4B, R: 0.28, M: 0.92); emissive tip seam \#FF9F2E | Hovers upright hopping like frantic pogo-sticks; snaps tips together nervously whenever nearby Alloy Shards roll past | Pulls wide open like giant snapping jaws casting scissor-shaped floor shadow; brass hinge tag drops straight to hit-height while cooling between snaps |
| 4\. \[Update 2\] | **Sky-Carp** (Flying Brass-Tagged Trout) | Plump swimming river trout sculpted in crackle-glazed celadon ceramic with rigid carved porcelain dorsal/pectoral/tail fins, O-shaped whistling mouth, bulbous dark marble eyes, and bold notched brass gill-tag wired into collar band | Celadon glazed ceramic (\#7FA69D, R: 0.28, M: 0.00) with ivory underbelly (\#DDD4C4) & subtle crazing; matte bone porcelain fins (\#EAE4D8, R: 0.50); satin brass collar/gill-tag (\#C89B4B, R: 0.30, M: 0.90) | Flops and paddles smoothly through dry desert air like an underwater balloon, spitting tiny harmless translucent steam bubbles on sharp turns | Inflates slightly with spinning corkscrew belly-roll telegraph, emitting wide circular ripple rings on sandstone floor; big brass gill-tag stays exposed on flank |
| 5\. \[Update 2\] | **The Unblinking** (Eldritch Floating Eyes) | Clockwork-stone eldritch curio (zero fleshy gore/veins): 1 central alabaster-stone eyeball sphere \+ 2 smaller satellite eyes orbiting a sleek hovering brass astrolabe containment collar (tag hangs beneath bottom arc); recessed dark obsidian pupils ringed by geometric amber-gold irises | Smooth carved alabaster (\#E6E0D3, R: 0.35, M: 0.00); glossy obsidian pupils (\#14161A, R: 0.05) \+ Neon amber/rarity concentric iris ring; brushed brass gimbal collar (\#C89B4B, R: 0.28, M: 0.92) | All three eyes rotate independently tracking nearest rival or player camera; tiny panicked triple-blink stutter whenever owner gets hit | Eyes align vertically into triangle laser-sight telegraph (thin muted-safe amber cone decal on floor); exposed bottom pendulum tag sways wide during charge |
| 6\. \[Update 2\] | **Scab-Gob** (Pocket Gremlin) | Squat hunched clay gremlin cobbled from matte ochre pottery body patched asymmetrically with glued chipped sandstone/ceramic cup shards (zero medieval armor plates), wide slotted grin, one oversized brass-button eye \+ one squinting cracked bead eye, waving bent scrap spoon-stub | Raw terracotta-ochre clay (\#B87A56, R: 0.92, M: 0.00); mismatched ivory (\#DDD4C4) & slate (\#4E4F56) shard patches; tarnished brass button eye & collar (\#B08946, R: 0.38, M: 0.88) | Waddles hunched over like it just stole pocket change, occasionally tapping its spoon on its own brass collar tag and flinching | Rattles pottery patches loudly inside jagged dust-cloud telegraph ring; leaps in wild slapstick lunges exposing oversized back-collar tag between swings |
| 7\. \[Update 2\] | **Kiln-Wyrm** (Cracked Ceramic Serpent) | Sinuous articulated coil of 6–7 cracked ivory-and-terracotta porcelain cylinder segments wrapped loosely around a glowing internal molten-orange kiln-core spine; blunt pug-nosed ceramic teapot snout venting wisps of orange steam; hollow bell-pot tail segment | Cracked bone-white porcelain (\#E5DDD0, R: 0.42, M: 0.00) with scorched kiln-ochre rim smudges (\#8C583A); Neon inner core slits (\#FF6B1A); satin brass collar/tail cap (\#C89B4B, R: 0.30, M: 0.90) | Slithers vertically in bouncy S-curves; teapot snout occasionally hiccups tiny ember spark puff; tail bell wobbles after quick stops | Coils upward into glowing kiln chimney ring on ground before lunging; large neck-collar tag shines brightly between segmented plates |
| 8\. \[Update 2\] | **Wick-Bird** (Lantern Moth/Crow) | Hunched matte soot-black ceramic corvid perched with broad low-slung charred lantern-parchment moth-crow wings stretched across thin satin-brass umbrella ribs (strictly zero feathered angel wings); chest opens into frosted glass oil-lantern cage framing flickering warm flame wick | Matte soot ceramic (\#242224, R: 0.88, M: 0.05); translucent scorched rice-parchment wings (\#5A4E44, Tr: 0.30, R: 0.85) with brass ribs (\#C89B4B); Glass chest lantern (Tr: 0.45) \+ Neon flame (\#FFB703) | Tilts crow head sharply at 45-degree angles; wing ribs flutter like paper moth tapping glass; lantern belly brightens subtly on owner Heat rise | Wings spread flat casting giant moth-lantern silhouette decal across floor as wick flares blinding white-gold; hanging brass collar tag sits clearly beneath glowing lantern |

## **5.5 Master Anomaly VFX, Animation & Layered SFX Sheet**

```
Rule: 2–3 stacked stems with 0.92x–1.08x pitch randomization; 100% muted-safe visual telegraphs first.
```

### **1\. Geode Hatch Reveal & First Drop-In Flex**

* **Duration:** 1.2s crack \-\> 0.6s pop-out  
* **Animation & Rig:** Cracked Geode snaps brass latches open; Anomaly shoots upward 3 studs, bounces with squash-and-stretch (1.2x width \-\> 0.85x \-\> 1.0x), lands beside owner, performs idle quirk.  
* **VFX & Telegraph:** Rarity-colored 8-stud glint pillar, ceramic dust burst, collar tag clink.  
* **Layered SFX Stems:** Crack pop (`sfx_geode_pop.wav`) \+ unlock chime (`sfx_anomaly_chime.wav`) \+ species chirp/squeak.

### **2\. Idle Follow & Slapstick Jiggle Loop**

* **Duration:** 0.7–1.1s Luau spring  
* **Animation & Rig:** Secondary offset drag on turns; overshoot lean on stops; brass collar tag swings independently.  
* **VFX & Telegraph:** Subtle floor rarity ring only \+ micro chalk puffs (Sir Chalk), micro bubbles (Sky-Carp), or ember wisps (Kiln-Wyrm / Wick-Bird).  
* **Layered SFX Stems:** Low-volume (\< 10 studs) swinging brass clink (`sfx_tag_clink.wav`).

### **3\. Alloy Feeding & Evolution Tier-Up**

* **Duration:** 0.45s feed / 1.4s tier-up  
* **Animation & Rig:** Bounces to Alloy Shards, gulps; on Tier-Up spins mid-air, freezes briefly at apex, slams down at new scale with upgraded collar / Sovereign broken halo arc.  
* **VFX & Telegraph:** Spiral cyan shard ribbons \+ 6-stud gold-and-rarity ring burst.  
* **Layered SFX Stems:** Crystal feeding crunch (`sfx_feed_crunch.wav`) \+ heavy ratchet clunk-chime (`sfx_evolve_ratchet.wav`).

### **4\. Overdrive Call-In Telegraph (1.5s) & Active Loop (9.0s)**

* **Duration:** 1.5s telegraph / 9.0s active  
* **Animation & Rig:** Growing dark shadow beneath target; rockets out swollen, holds exaggerated 1.5s windup exposing 1.6x glowing brass collar tag, loops slapstick sweeps linked to owner by translucent tether.  
* **VFX & Telegraph:** 10–12 stud warning ring, active Highlight rim, blinking white-gold collar arrow.  
* **Layered SFX Stems:** Low fanfare horn (`sfx_overdrive_horn.wav`) \+ species roar/squeak/clack \+ active countdown clock (`sfx_od_tick.wav`).

### **5\. Brass Collar Tag Dismount Hit & Alloy Shower**

* **Duration:** 0.06s hit-stop \-\> 0.75s tumble  
* **Animation & Rig:** Target tag flashes solid white and snaps sideways; Anomaly spins dizzily, shrinks back to stowaway scale, zips to owner collar slot.  
* **VFX & Telegraph:** 10-stud gold parry burst sparks, floating starburst decal, radial shower of cyan Alloy Shards.  
* **Layered SFX Stems:** Crisp brass ring ping (`sfx_tag_shatter_ping.wav`) \+ cartoon head bonk (`sfx_cartoon_bonk.wav`) \+ shard cascade (`sfx_shard_scatter.wav`).

### **6\. Sky-Obby Guard Card Spawn & Skill-Break Defeat (\[Update 1\])**

* **Duration:** 0.8s materialize / 0.6s open-tag recovery window  
* **Animation & Rig:** Hexagonal stone-and-brass Guard Card plinth pops upright out of Sky Tray slot; executes telegraphed sweeps, flashing collar tag open for 0.6s after each whiff/recovery; defeated card flips flat into dimmed cooldown stone.  
* **VFX & Telegraph:** Floor-painted rarity attack lanes \+ open-tag flash decal.  
* **Layered SFX Stems:** Stone card lock (`sfx_card_slam.wav`) \+ brass tag clink (`sfx_tag_clink.wav`) \+ sandstone slab flip flat (`sfx_guard_flip.wav`).

## **5.6 Copy-Paste AI Audio Generation Prompt Sheet (Anomalies — Scratch Prototypes Only)**

| Audio Event | ElevenLabs / Audioscape Clean Text Prompt | Target Length | Stem Stacking & Pitch Jitter Notes |
| :---- | :---- | :---- | :---- |
| **King Nibbles Squeak-Roar** | `Comedic tiny cartoon rat squeak pitched down slightly layered with hollow toy horn fanfare, brass bottle cap rattle, dry studio foley` | 0.65s | Pitch jitter 0.93x–1.08x; layer brass rattle stem on crown bob |
| **Sir Chalk Flex & Puff** | `Crisp theatrical dusty hand-clap puff, tiny muffled grunt flex, squeaky plaster scrape, soft comedic drum rimshot` | 0.50s | High-pass chalk hiss; short dry punchy slap |
| **Tongs of Hunger Clack** | `Sharp hollow wooden chopsticks snapping together rapidly three times, crisp brass hinge spring twang, clean studio close mic` | 0.55s | Pitch jitter 0.92x–1.10x for snappy repeated chomps |
| **Sky-Carp Bubble Flop** | `Hollow glazed ceramic flop thud followed by cartoonish bubbling underwater gurgle rising into airy whistle pop, brass tag clink` | 0.70s | Keep gurgle short & dry so it cuts through desert wind |
| **The Unblinking Gaze Hum** | `Subtle eerie antique brass astrolabe spinning whir, stone marble clicking softly against glass, resonant clockwork chime chord` | 0.85s | Avoid sci-fi synth screech; museum clockwork vibe |
| **Scab-Gob Pottery Rattle** | `Clattering chipped ceramic shards shaking in a cloth pouch, bent metal spoon ping, mischievous muffled goblin snicker` | 0.60s | Layer spoon ping separately on melee swing |
| **Kiln-Wyrm Steam Hiccup** | `Heavy cracked porcelain clack sliding on stone, warm teapot kettle steam hiss puff, muffled terracotta hollow bell rattle` | 0.75s | Balance bell decay cleanly inside 0.4s |
| **Wick-Bird Lantern Flutter** | `Dry fluttering parchment paper wings, thin brass umbrella rib tick, soft flickering oil lamp flame whoosh, quiet hollow crow caw` | 0.80s | Keep paper flutter crisp in upper-mids; subtle caw |
| **Collar Tag Dismount Clang** | `Loud satisfying solid brass dog-tag struck cleanly with a wrench, crisp high harmonic ping, hollow ceramic comedic spin whistle, scattering gems` | 0.90s | Loud unmistakable transient for counterplay feedback |
| **Alloy Feed & Evolution** | `Crisp crunchy glass crystal bite, ascending heavy brass ratchet clicks culminating in bright warm museum bell chord` | 1.10s | Split crunch (0.3s) from tier-up chord (0.9s) |
| **Guard Card Stone Flip** | `Heavy carved sandstone slab popping upright out of brass pedestal frame, crisp stone click lock, low resonant hum` | 0.60s | Low reverb tail so fast Sky-Obby raids stay crisp |

## **5.7 Saved Multi-Angle 2D Concept Image Prompts (Pair \#2 — Ready for Batch Generation; All Pairs \#1–\#5 Locked)**

All Pairs \#1–\#5 Locked. Consistent PBR language (matte clay / cracked porcelain / chalky plaster / weathered lacquer wood / brushed satin brass \#C89B4B), flat mid-gray studio backdrop, even shadowless lighting, zero text, zero feathered angel wings, zero glossy toy/creature-collector mascot vibes, zero chunky medieval rivets, zero mechanical pincers.

* **Sheet 2A \[MVP\] — king\_nibbles\_turnaround.png (Orthographic Modeling Sheet):**

`Clean orthographic 3D game asset turnaround sheet showing front, left side, and back views of a quirky stylized slapstick rat creature made of matte ceramic clay on a plain flat mid-gray studio background, even shadowless lighting. Chubby pear-shaped warm-slate matte clay body (#6E6A67) with a sandy biscuit clay belly patch (#C9B8A3), large rounded slightly chipped ears, stubby tucked paws, thick spring-coiled tail, glossy dark glass bead eyes, and short crimped brass cheek-tufts (NO fragile thin whiskers). Tilted jauntily between the ears sits a crushed crimped brushed satin-brass bottle-cap crown (#C89B4B). Around the neck fits a sleek brushed satin-brass containment collar band with flush countersunk fasteners and one oversized dangling beveled hexagonal brass target tag etched with a glowing warm-amber geometric seam (#FF9F2E). Tactile matte clay and brushed brass PBR, quirky folk-curio proportions (NOT cute glossy mascot style), NO text, NO drop shadows.`

* **Sheet 2B \[MVP\] — sir\_chalk\_turnaround.png (Orthographic Modeling Sheet):**

`Clean orthographic 3D game asset turnaround sheet showing front, left side, and back views of a hilarious tiny buff gymnast miniature carved from powdery white-chalk plaster on a plain flat mid-gray studio background, even shadowless lighting. Absurdly exaggerated inverted-triangle barrel chest and oversized thick chalk-caked blocky fists tapering down to tiny stubby peg legs, smug carved stone face with thick unibrow and curled mustache notch, wearing a vintage painted matte terracotta singlet (#A84632) trimmed with brushed satin gold (#C89B4B). Around the waist wears a thick sleek brushed satin-brass containment belt-collar with flush countersunk fasteners and an oversized dangling hexagonal brass target tag glowing with an amber center seam (#FF9F2E). Matte chalky plaster dust texture (#EDEAE1) with subtle chipped seams, comedic miniature folk-sculpture charm (NOT glossy toy plastic), NO text, NO drop shadows.`

* **Sheet 2C \[MVP\] — anomaly\_collar\_evolution\_sheet.png (Collar Fixture, Scale Ladder & Guard Card Plinth):**

`Clean 3D game prop and scale-reference sheet on a plain flat mid-gray studio background, even studio lighting, stylized PBR materials. Top left: isolated close-up of a sleek brushed satin-brass containment collar band (#C89B4B) with flush countersunk fasteners (NO chunky medieval rivets) suspending a beveled hexagonal brass target tag with a glowing warm-amber inset seam (#FF9F2E), shown in compact idle size and enlarged glowing white-gold Overdrive warning state (1.6x). Top right: isolated hexagonal matte sandstone and satin-brass Sky-Obby Guard Card pedestal plinth with glowing amber edge slots. Bottom row: clean silhouette scale ladder showing the same matte clay rat wearing four progressive collar evolution upgrades left to right: tiny Scrap (0.65x, tarnished brass band), Active (1.0x, polished glowing collar), Giant (1.65x, double-band heavy brass collar crest), Sovereign (2.2x, radiant floating 3-segment broken satin-gold halo-arc drifting behind the collar tag). NO text, NO letters, NO drop shadows.`

* **Sheet 2D \[Update 2\] — anomalies\_roster\_lineup\_1.png (Tongs of Hunger, Sky-Carp, The Unblinking):**

`Stylized 3D game asset lineup sheet on a plain flat mid-gray studio background, even shadowless lighting, three distinct quirky museum-weird companion curios shown in front and 3/4 views spaced cleanly apart. Left — Tongs of Hunger: two slender tapered weathered dark-mahogany wood chopsticks (#4A2E25) with smoked obsidian chamfered tips (#26282E) lashed at the upper fulcrum by a sleek brushed satin-brass hinge collar (#C89B4B) with dangling glowing amber hex tag (NO chunky mechanical pincer claws). Center — Sky-Carp: plump hovering river trout sculpted in crackle-glazed celadon ceramic (#7FA69D) with ivory belly, rigid matte porcelain fins, O-shaped mouth, bulbous dark glass marble eyes, and a brass containment collar wired to an oversized notched brass gill-tag. Right — The Unblinking: eldritch clockwork-stone floating curio (NO flesh or gore) made of one large central and two smaller orbiting smooth alabaster-stone eyeball spheres (#E6E0D3) with glossy obsidian pupils and concentric glowing amber geometric iris rings encircling a sleek hovering brass astrolabe collar with hanging glowing hex tag. Tactile matte ceramic, wood, stone, and satin brass PBR; NO glossy cartoon mascot style, NO text, NO drop shadows.`

* **Sheet 2E \[Update 2\] — anomalies\_roster\_lineup\_2.png (Scab-Gob, Kiln-Wyrm, Wick-Bird):**

`Stylized 3D game asset lineup sheet on a plain flat mid-gray studio background, even shadowless lighting, three distinct quirky museum-weird companion curios shown in front and 3/4 views spaced cleanly apart. Left — Scab-Gob: squat hunched tiny ochre-terracotta clay gremlin (#B87A56) patched asymmetrically with glued chipped ivory and gunmetal pottery shards (NO medieval armor plates), wide slotted grinning mouth, one brass-button eye and one squinting cracked glass bead eye, clutching a bent scrap spoon-stub, wearing a tarnished brass collar and glowing amber hex tag. Center — Kiln-Wyrm: coiled articulated ceramic serpent built from 6 cracked ivory-and-terracotta porcelain cylinder segments (#E5DDD0) wrapping a glowing molten-orange inner kiln core (#FF6B1A), blunt ceramic teapot snout venting tiny amber steam, hollow bell-pot tail, sleek brass neck-collar with glowing hex tag. Right — Wick-Bird: hunched matte soot-black ceramic corvid (#242224) housing a glowing frosted-glass oil-lantern chest filled with a warm amber flame wick (#FFB703), splayed wide charred translucent rice-parchment moth-crow wings stretched across thin satin-brass umbrella ribs (NO feathered angel wings), wearing a sleek brass neck-collar with dangling glowing hex tag. Tactile ceramic, clay, scorched paper, and satin brass PBR; NO glossy cartoon mascot style, NO text, NO drop shadows.`

# **Section 6: PAIR \#3 \[LOCKED\] — Loot Archetypes & World Props**

## **6.1 Locked Design Decisions & Scope**

* **Alloy Shards:** Faceted cerulean crystal wedges (\#00E5FF over \#38BDF8 core with \#C89B4B satin gold base cap) so overflow shards stack cleanly as crystalline wing-tip accents in Zone 2\.  
* **Sealed Geodes:** Crusted ceramic-basalt ovoids split by recessed brushed-brass pressurized fissure bands leaking locked rarity light (zero organic/dragon-egg spotting or scales).  
* **Release Scope:** All 9 Vault Drop categories locked now and clearly tagged \[MVP\] or \[Update 2\] (with Pet Cores tagged \[MVP / Update 1\]) so the visual bible does not need reopening later.

## **6.2 Concept Reference Files**

Local Assets Directory: `assets/concepts/pair3_loot/`

* `loot_core_currency_sheet.png`: Sheet 3A (Alloy Shard, Vault Core, The Keystone — Raw Sunken-Vault vs. Tech-Rewritten states)  
* `loot_geodes_materials_sheet.png`: Sheet 3B (4 Sealed Geode rarities: Amber, Cobalt, Violet, Mythic Obsidian-Gold \+ Sandstone Block, Forged Brass Ingot, Rift Crystal)  
* `loot_props_specials_sheet.png`: Sheet 3C (Volatile Fuel Canister, Pre-Fractured Rubble, Pet Core Sphere, 3 Oddity Relics, Monolith Stamp, Cracked Apex Name-Plate)

## **6.3 Global Loot PBR, Raw-vs-Rewritten & Temper Overlay Rules**

* **Geometry & Texture Budgets:** 500–1,000 tris for Alloy Shards, Sanctuary Materials, Rubble, and Canisters; 1,000–1,500 tris for Vault Cores, Sealed Geodes, Oddity Relics, Pet Cores, and The Keystone. Single 512x512 SurfaceAppearance texture atlas per prop family (ColorMap with baked AO crevices, NormalMap, RoughnessMap, MetalnessMap).  
* **Collision & Debris Caps:** Strictly Box or Hull collision on all dynamic props (PreciseConvexDecomposition banned). MaxLooseRubble \= 40 FIFO cap with 4.0s fade.  
* **Fake Subsurface Scattering:** Nested semi-transparent outer shell (Glass / SmoothPlastic, Tr: 0.35–0.60) wrapping bright Neon core for Alloy Shards, Geode fissure seams, Rift Crystals, Pet Cores, and The Keystone.  
* **Raw vs. Rewritten State Transition:** Tier 2 and Tier 3 loot spawns in a weathered Raw Sunken-Vault finish (matte stone/ceramic, tarnished brass). During tentacle drag/clamp rewrite, scrolling liquid-chrome and molten-amber circuit veins coat the housing into a crisp Contained/Rewritten finish before docking in Zone 2 or Zone 3\.  
* **Temper Glow Overlay (Zero Extra Meshes):** Base rarity color is locked permanently on drop. The 4 Temper tiers modulate only additive emissive intensity / heat shimmer: Raw (1.0x) \= Baseline glow, zero shimmer; Burnished (1.3x) \= Faint warm rim pulse; Overcharged (1.7x) \= Crackling amber arc wisps; Molten-Peak (2.0x) \= White-gold shimmering aura halo.  
* **Highlight Budget Discipline:** Within the global 31-instance Highlight cap, reserve active loot Highlights for The Keystone (continuous), active Tier 2/3 drags, and pulsing armed Fuel Canisters.

## **6.4 Master Loot Specification Table (All 9 Vault Drop Categories)**

| \# & Tag | Drop Type (Scale) | Silhouette & Anti-Cliché Rules | Material / PBR Spec | Pickup Tier & 3-Zone Slot | Idle / Floor VFX & Muted Read |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1\. \[MVP\] | **Alloy Shards** (1.2 studs) | Faceted cerulean crystal wedge / beveled prism (no flat coins) with inner core seam | Outer Glass (\#00E5FF, Tr: 0.45, R: 0.08, M: 0.05) over Neon (\#38BDF8), satin gold cap (\#C89B4B, R: 0.32, M: 0.90) | Tier 1 Quick Lash (0.12s) \-\> Zone 1 Belly (overflow high-tier shards tip Zone 2 wing-rails) | Slow float spin \+ crisp cyan ground ring decal; auto-magnet pulse inside 5–10 studs |
| 2\. \[MVP\] | **Vault Cores** (2.2 studs) | Pressurized brass-collared gyro-cylinder with vertical amber slits and beveled ceramic end-caps | Body: matte obsidian-slate (\#26282E, R: 0.58, M: 0.30); Collars: brushed satin gold (\#C89B4B, R: 0.30, M: 0.90); Slits: Neon \#FFB703 / \#FFD166 | Tier 2 Tech Drag (0.50s) \-\> Zone 3 Orbital Cradle (up to 5 base) | Counter-rotating brass rings, warm amber floor bounce, rising heat motes |
| 3\. \[MVP\] | **The Keystone** (3.2 studs) | White-gold containment orb caged inside 3 nested tilted clockwork gimbal rings (smooth ceramic/brass, zero ornate medieval filigree) | Core: Neon \#FFF4B8; Inner Glass shell (Tr: 0.35); Gimbals: mirror-satin gold \#E6C36A (R: 0.22, M: 0.95) \+ \#F59E0B etched tracks | Tier 3 Triple-Clamp (1.3s / Tug-of-War) \-\> Zone 3 Center Hub | 200-stud vertical amber-white sky beam \+ Highlight rim \+ rotating floor compass ring |
| 4\. \[MVP\] | **Sealed Geodes** (2.4 studs) | Crusted ceramic-basalt ovoid split by recessed brass-latched fissure bands leaking locked rarity light (zero dragon-egg spotting) | Crust: matte sandstone/basalt (R: 0.88–0.94, M: 0.00); Seams: nested Glass/Neon by locked rarity: Amber (\#FF9F2E, 10m), Cobalt (\#00A8FF, 45m), Violet (\#9D4EDD, 3h), Mythic Obsidian-Gold (\#1B1C20 crust \+ \#FFF4B8 seams, 8–12h; 10h default in GameConfig) | Tier 2 (Amber/Cobalt/Violet) \-\> Zone 2 Floating Wing Shard-Petals; Tier 3 (Mythic) \-\> Zone 3 top orbital slot | Subtle rhythmic seismic wiggle \+ thin rarity-colored fissure smoke; Mythic adds dark-gold halo ring |
| 5\. \[MVP\] | **Sanctuary Materials** (1.4–1.8 studs) | Distinct no-text silhouettes: Sandstone Block (stepped bevel slab), Forged Brass Ingot (chamfered double-bar collar), Rift Crystal (hexagonal spire prism) | Sandstone \#C9AE89 (R: 0.92, M: 0.00); Brass \#C89B4B (R: 0.32, M: 0.90); Rift Crystal: Glass \#9D4EDD (Tr: 0.45) over Neon \#B388FF | Tier 1 \-\> Zone 1 (Sandstone/Brass); Tier 2 \-\> Zone 2 Floating Wing Shard-Petals (Rift Crystal) | Rift Crystal casts soft violet floor halo \+ thin vertical shard-glint so hunters spot carriers |
| 6\. \[Update 2\] | **Oddity Relics** (1.8–2.2 studs) | Quirky museum-weird sci-fi/clockwork curios: Blind Brass Compass (sealed face, spinning needle inside glass), Warped Ceramic Statuette (abstract hunched figure, halo dent), Broken Visor Mask (cracked half-mask leaking light) | Aged ceramic \#DDD4C4 (R: 0.55), weathered satin brass \#B08946 (R: 0.36, M: 0.88), smoked glass (Tr: 0.50), pale cyan/amber slit | Tier 2 Tech Drag \-\> Zone 3 Orbital Cradle (Pod extraction ONLY) | Unsteady tiny tilt-wobble \+ crooked glyph sparkle (signals mystery hoard value vs. combat core) |
| 7\. \[MVP\] | **Volatile Canisters & Rubble** (1.8–2.5 studs) | Rubble: angular pre-fractured sandstone chunks (no smooth pebbles). Canister: ribbed pressurized drum, hazard bands, pressure glass window, top blow-valve cap | Rubble: \#C9AE89 / \#8C7860 (R: 0.92, M: 0.00). Canister: matte crimson \#D93829 (R: 0.48, M: 0.25) \+ diagonal cream/amber hazard bands \+ Neon \#FF5E00 gauge strip | SPIT / Grab ammo (E, 9–18 studs) — NOT swallowed as loot | Armed canister vents whistling puff \+ blinking \#FF5E00 gauge \+ instant red 14-stud blast ring before 65 AoE boom |
| 8\. \[MVP / Update 1\] | **Pet Cores** (1.8 studs) | Translucent containment sphere holding a miniature swirling silhouette echo (brass-collared spark node \+ orbiting micro-rings) | Outer Glass dome (Tr: 0.40, R: 0.06) \+ satin brass equatorial band \+ inner Neon pulse matching Anomaly family | Tier 2 Tech Drag \-\> Zone 3 Orbital Cradle | Gentle bob \+ tiny orbiting collar-spark motes; crisp contrast on sandstone |
| 9\. \[MVP\] | **Specials: Monolith Stamps & Apex Name-Plates** (1.6–2.0 studs) | Stamp: chunky octagonal brass-and-obsidian seal disc with abstract fracture rune. Name-Plate: fractured gunmetal plaque split down middle with target glyph and burnt edge | Stamp: \#26282E \+ \#E6C36A rim \+ rarity Neon inlay. Name-Plate: scorched gunmetal \#4E4F56 \+ Neon \#FF5A00 fracture seam | Direct inventory/UI award (physical display props on Sanctuary Trophy Rack & Vault pedestal) | Slow gleaming pedestal glint; Name-Plates crack with faint ember trail on dethrone |

## **6.5 Master Loot VFX & Layered SFX Sheet**

```
Rule: 2–3 stacked audio stems with 0.92x–1.08x pitch randomization; 100% muted-safe visual telegraphs.
```

### **1\. Alloy Shard Spawn & Drop**

* **Duration:** 0.40s bounce  
* **VFX & Telegraph:** Sharp cyan glint flash \+ settling floor ring decal.  
* **Layered SFX Stems:** Crystalline chime glint (`sfx_shard_ping.wav`) \+ light glass bounce (`sfx_glass_clink.wav`).

### **2\. Raw-to-Rewritten Circuit Coat**

* **Duration:** During Tier 2/3 drag  
* **VFX & Telegraph:** Scrolling molten-amber geometric texture sweeps stone/brass surface; sparks peel off seams.  
* **Layered SFX Stems:** Digital circuitry crackle (`sfx_tech_rewrite.wav`) \+ warm metallic polish hum (`sfx_alloy_coat.wav`).

### **3\. Temper Surge Escalation**

* **Scope:** Raw \-\> Burnished \-\> Overcharged \-\> Molten-Peak  
* **VFX & Telegraph:** Instant additive emissive flash \+ ring burst around held item; Molten-Peak leaves faint white-gold shimmer ribbon.  
* **Layered SFX Stems:** Escalating harmonic bell chord (`sfx_temper_up.wav`) \+ forge quench hiss (`sfx_quench_hiss.wav`).

### **4\. Sealed Geode Idle Pulse & Unlock Crack**

* **Duration:** 0.60s loop wiggle / 1.2s crack  
* **VFX & Telegraph:** Rhythmic micro-hop leaking rarity smoke; on hatch, brass bands snap outward revealing rarity beam.  
* **Layered SFX Stems:** Muffled hollow heartbeat knock (`sfx_geode_knock.wav`) \+ crystalline fracture split (`sfx_geode_crack.wav`) \+ rarity chime fanfare.

### **5\. Vault Core Dynamo Idle & Dock**

* **Duration:** Continuous / 0.25s lock  
* **VFX & Telegraph:** Counter-rotating brass rings \+ heat motes; white-gold flare ring on Zone 3 cradle dock.  
* **Layered SFX Stems:** Muffled turbine dynamo loop (`sfx_core_hum.wav`) \+ solid brass ratchet lock (`sfx_halo_latch.wav`).

### **6\. The Keystone Reveal & Sky Beam**

* **Duration:** Continuous  
* **VFX & Telegraph:** 200-stud vertical amber-white sky column \+ rotating compass floor ring \+ Highlight rim visible through dust/dusk.  
* **Layered SFX Stems:** Rising harmonic turbine drone (`sfx_keystone_drone.wav`) \+ deep thunderous lock-in gong (`sfx_keystone_gong.wav`).

### **7\. Rift Crystal Carrier Glint**

* **Duration:** Continuous  
* **VFX & Telegraph:** Soft violet floor halo \+ thin vertical glint line from Zone 2 wing-petal slot.  
* **Layered SFX Stems:** Resonant hollow glass chord (`sfx_rift_chord.wav`).

### **8\. Volatile Canister Arm & 65-AoE Detonation**

* **Duration:** Fuse telegraph \-\> 0.35s blast  
* **VFX & Telegraph:** Rapid blinking \#FF5E00 strip \+ sharp red 14-stud ground blast ring \-\> expanding crimson/amber smoke sphere \+ flying debris fragments (MaxLooseRubble cap).  
* **Layered SFX Stems:** Metallic hollow clang (`sfx_canister_clang.wav`) \+ rising steam siren hiss (`sfx_canister_hiss.wav`) \+ heavy industrial explosion boom (`sfx_canister_boom.wav`).

### **9\. Destructible Rubble Impact & FIFO Fade**

* **Duration:** 0.20s hit / 4.0s decay  
* **VFX & Telegraph:** Dust puff on bounce \+ alpha-fade crumble.  
* **Layered SFX Stems:** Dry sandstone crunch (`sfx_rubble_crunch.wav`) \+ falling gravel clatter (`sfx_gravel_scatter.wav`).

### **10\. Oddity Relic Wobble & Trophy Stamp Lock**

* **VFX & Telegraph:** Crooked glyph sparkles on floor; Stamp impacts Sanctuary Trophy pedestal with amber spark ring.  
* **Layered SFX Stems:** Hollow brass clock tick / warped porcelain chime (`sfx_relic_chime.wav`) \+ heavy stone stamp thunk & furnace sear hiss (`sfx_stamp_thunk.wav`).

## **6.6 Copy-Paste AI Audio Generation Prompt Sheet (Loot — Scratch Prototypes Only)**

| Audio Event | ElevenLabs / Audioscape Clean Text Prompt | Target Length | Stem Stacking & Pitch Jitter Notes |
| :---- | :---- | :---- | :---- |
| **Alloy Shard Ping** | `Crisp bright crystalline cyan glass ping, delicate metallic chime glint, tiny gem bouncing on stone floor, clean studio foley` | 0.30s | Pitch jitter 0.90x–1.12x to prevent fatigue during dense shard sweeps |
| **Vault Core Dynamo** | `Muffled compact sci-fi industrial dynamo hum, low rotating brass gyroscope whir, subtle warm electrical buzz, seamless loop` | 2.00s | Low-volume proximity loop; fades smoothly outside 18 studs |
| **Keystone Gong & Drone** | `Massive reverberating temple bronze gong strike layered with deep rising harmonic sci-fi reactor drone, crystalline shimmer tail` | 2.50s | Broadcast globally on spawn/claim at ducked mix level |
| **Geode Pulse & Crack** | `Hollow stone egg muffled knock heartbeat, followed by sharp ceramic fracture snap, pressurized gas hiss, sparkling crystal chime burst` | 1.20s | Split pulse loop (0.6s) from unlock crack burst (1.2s) |
| **Rift Crystal Chord** | `Ethereal resonant violet crystal chord, ringing hollow glass harmonica tone, soft eerie sci-fi shimmer, clean tail` | 1.40s | Pitch shift up \+4% on pickup lock-in |
| **Canister Alarm & Boom** | `Hollow red metal drum clang, rising pressurized steam whistle siren, erupting into tight heavy punchy industrial explosion boom, stone scatter` | 1.60s | Separate arm hiss (0.9s loop) from detonation (0.7s impact) |
| **Rubble Crunch** | `Heavy dry sandstone masonry chunk slamming pavement, crumbling gravel scatter, hollow rocky bounce, crisp close foley` | 0.50s | Pitch jitter 0.88x–1.10x on rapid SPIT impacts |
| **Oddity Relic Chime** | `Quirky slightly detuned antique brass pocketwatch tick followed by warped hollow porcelain bell chime, subtle eerie sparkle` | 0.85s | Low-volume proximity curiosity cue on floor |
| **Monolith Stamp Thunk** | `Heavy solid brass seal stamping hot dense stone slab, deep bass thunk followed by crisp furnace sear sizzle hiss` | 0.70s | Clean UI/pedestal award punch, zero muddy reverb |

## **6.7 Saved Multi-Angle 2D Concept Image Prompts (Pair \#3 — Ready for Batch Generation; All Pairs \#1–\#5 Locked)**

All Pairs \#1–\#5 Locked. Keep consistent PBR language (matte ceramic-stone, brushed satin gold \#C89B4B, smoked obsidian \#26282E, nested translucent glass over Neon cores). Strictly zero text, zero flat coins, zero dragon eggs, zero medieval filigree.

* **Sheet 3A — Core Currency & Keystone (Raw vs. Rewritten Reference):**

`Clean 3D game prop turnaround sheet on a plain flat mid-gray studio background, even shadowless lighting, stylized PBR asset reference. Three distinct futuristic sci-fi vault loot items arranged cleanly in horizontal rows showing Raw weathered state on the left and Sleek Tech-Rewritten state on the right. Top row (small wedge): sharp faceted translucent cerulean crystal wedge Alloy Shard (#00E5FF outer glass over glowing #38BDF8 core) capped at the base with brushed satin gold (#C89B4B), raw dusty stone crust turning pristine glowing chrome-trimmed crystal. Middle row (front & 3/4 view): chunky pressurized cylindrical Vault Core with matte smoked-obsidian body (#26282E), beveled ceramic end caps, two counter-rotating brushed satin-gold collar rings (#C89B4B), and recessed glowing vertical furnace-amber slits (#FFB703 / #FFD166), raw weathered sandstone seams rewritten with molten-amber liquid-chrome circuit veins. Bottom row (front & 3/4 view): The Keystone — radiant white-gold translucent containment orb (#FFF4B8) suspended inside three nested tilted sleek smooth mirror-gold clockwork gimbal rings (#E6C36A) etched with crisp amber geometric tracks (#F59E0B), emitting a soft vertical light glint upward. Crisp mobile PBR look, NO flat gold coins, NO medieval ornate filigree, NO text, NO drop shadows.`

* **Sheet 3B — Sealed Geodes & Sanctuary Materials (Orthographic Prop Sheet):**

`Clean 3D game prop turnaround sheet on a plain flat mid-gray studio background, even studio lighting, stylized PBR modeling reference. Top row: four crusted ceramic-basalt ovoid Sealed Geodes (front & side view paired), smooth matte volcanic sandstone/basalt outer shells split by recessed brushed satin-gold mechanical latch fissure bands leaking bright inner crystal light (NO organic spots, NO dragon scales): Amber rarity (#FF9F2E seams), Cobalt rarity (#00A8FF seams), Violet rarity (#9D4EDD seams), and Mythic Obsidian-Gold (#1B1C20 cracked dark basalt shell + blazing #FFF4B8 white-gold seams). Bottom row (distinct silhouettes, front & 3/4 view): stepped beveled matte sandstone block (#C9AE89), chamfered double-bar brushed satin-brass ingot (#C89B4B), and sharp hexagonal spire Rift Crystal with translucent violet glass outer shell (#9D4EDD) wrapping glowing lavender core (#B388FF). Clean crisp mobile PBR materials, NO text, NO dramatic shadows.`

* **Sheet 3C — Interactive Props, Pet Cores, Oddity Relics & Specials (Orthographic Prop Sheet):**

`Clean 3D game prop turnaround sheet on a plain flat mid-gray studio background, even shadowless lighting, stylized PBR modeling reference, spaced cleanly in a grid. Top row: matte crimson ribbed industrial Volatile Fuel Canister (#D93829) with diagonal cream/amber hazard bands, top brass blow-valve cap, and glowing orange-red vertical pressure glass gauge strip (#FF5E00); angular pre-fractured matte sandstone rubble chunks (#C9AE89 / #8C7860, sharp flat facets, NO smooth pebbles); translucent Pet Core glass containment sphere with satin brass equatorial band holding a glowing swirling core spark node and two tiny orbiting micro-rings. Middle row (3 quirky Oddity Relics): Blind Brass Compass (sealed smooth aged ceramic-and-brass casing #B08946 with smoked glass face and crooked glowing needle), Warped Ceramic Statuette (small abstract hunched ivory ceramic figure #DDD4C4 with dented satin-gold halo), Broken Visor Mask (cracked matte ceramic half-mask leaking pale cyan light). Bottom row: chunky octagonal Monolith Stamp disc (#26282E obsidian + #E6C36A brass rim + glowing abstract fracture rune inlay) and fractured gunmetal Apex Name-Plate plaque (#4E4F56) split down the center with a molten-orange glowing crack seam (#FF5A00). Crisp stylized PBR materials, NO text, NO letters, NO drop shadows.`

# **Section 7: PAIR \#4 \[LOCKED\] — Pit Enemies & Breach Rift Bosses**

## **7.1 Scope Tags & Concept Reference Files**

* **Scope Tags:** \[MVP\] Ankle-Biter, Warden Drone \| \[Update 1\] Glutton-Puff, Pinball Brute, Thief-Crow \+ Chain-Bound Colossus (first Breach Boss) \| \[Update 3+\] Panopticon Dial, Rift-Wyrm, Titan's Hand, Maw-Bell.  
* **Local Assets Directory:** `assets/concepts/pair4_enemies_bosses/`  
  * `enemies_mvp_turnaround.png`: Sheet 4A \[MVP\] (Ankle-Biter & Warden Drone — Front / Side / Back)  
  * `enemies_u1_lineup.png`: Sheet 4B \[Update 1\] (Glutton-Puff sleek vs. bloated pinata, Pinball Brute, Thief-Crow / Siren-Snatcher)  
  * `boss_chain_colossus_sheet.png`: Sheet 4C \[Update 1 First\!\] (Chain-Bound Colossus 140 studs — Hero Front, Rear Anchor & Weak-Point Fracture Close-Up)  
  * `bosses_u3_lineup_1.png`: Sheet 4D \[Update 3+\] (Panopticon Dial 120 studs & Rift-Wyrm 200+ studs \+ modular segment diagram)  
  * `bosses_u3_lineup_2.png`: Sheet 4E \[Update 3+\] (Titan's Hand 95 studs & Maw-Bell 100 studs)

## **7.2 Hostile Aesthetic Glue, Faction Separation & Pipeline Split**

Players on 4-inch mobile screens need instant friend-vs-foe readability with sound completely muted:

* **Unmistakable 3-Faction Color Code:**  
  * **Players (Pair \#1):** Smoked obsidian (\#26282E) \+ ivory-sand ceramic (\#DDD4C4) \+ molten amber (\#FF9F2E).  
  * **Friendly Vault Anomalies (Pair \#2):** Matte clay/plaster/porcelain folk curios wearing a satin-brass collar \+ rarity hex tag.  
  * **Hostile Pit Enemies (Pair \#4):** Oxidized dark bronze (\#3B312A) \+ pitted volcanic basalt (\#1D1A1C) \+ kiln-scorched slag plates, lit by Hostile Vermilion (\#E53935 / \#FF3D2E) optics, vents, and telegraph floor rings.  
  * **Breach Rift Bosses (Pair \#4):** Monumental basalt \+ tarnished monument bronze (\#4E3E2E) veined with Breach Crimson (\#E53935) \+ Rift Violet/Magenta (\#8A2BE2 / \#FF3B8D) fracture seams — tying directly to the Mutated Villain Boss's rift language without copying a player silhouette.  
* **Anti-Cliché Rules:** Flush countersunk fasteners only (no cast-iron lumps or thick plate straps). Sleek crescent bumper-blades and spring-skates replace heavy mechanical crab claws on Ankle-Biter; stamped copper-foil/parchment vane-wings replace feathers on Thief-Crow; split-arc brass chronograph rings replace spoked wooden wheels on Panopticon Dial.  
* **Shared Engine Budgets & Modular Split:**  
  * **Pit Enemies:** 1,200–2,500 tris (Ankle-Biter, Warden Drone, Thief-Crow) and 2,500–4,000 tris (Glutton-Puff, Pinball Brute); 512x512 SurfaceAppearance PBR atlas per archetype. Box/Hull collision only.  
  * **Breach Rift Bosses:** 8,000–12,000 tris max per active boss assembly; 1024x1024 SurfaceAppearance atlas. Modular Studio-native Parts \+ Luau CFrames handle chains, orbiting rings, Rift-Wyrm repeating body segments, Panopticon iris blades, and destructible weak-point nodes.  
  * **Highlight Cap (31 max):** Regular idling mobs carry zero persistent Highlight instances. Highlights fire strictly on active 0.35s SLIP flash windows (Warden Drone, Pinball Brute), over-bloated pinata states (Glutton-Puff), and open Breach Boss weak-point nodes (capped at 3–6 nodes simultaneously).  
* **Wave Roll Visual Synergy:** Variable waves shift arena cueing — Swarm (vermilion dust puffs), Glutton Feast (extra glowing amber ceramic trails), Pinball Chaos (bright lane arrows), and Breach Rift (overhead violet sky-fracture tear pulsing across the colosseum ceiling).

## **7.3 Master 5 Pit Enemies Spec Table (2–10s Fast TTK)**

| Scope & Name | TTK & Scale | Silhouette & Anti-Cliché Shape | PBR Material Palette | Idle / Patrol Quirk | Muted-First Telegraph & Counter Read |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1\. \[MVP\] **Ankle-Biter** | \~2s; 2.5 studs wide | Low flat octagonal clockwork-scarab chassis with 4 spring-flex skate legs, twin smooth curved ceramic bumper-blades in front (no pincer claws), exposed bright red wind-up drum on back | Basalt shell \#1D1A1C (R: 0.78, M: 0.10); oxidized bronze legs \#3B312A (R: 0.42, M: 0.82); Neon \#E53935 dorsal drum & optic slit | Scuttles in jittery zigzag straight toward the highest-bloat player's ankles; chassis ticks left-right like an agitated wind-up toy | Crisp red ankle-level dash arrow \+ bouncing target ring at victim's boots; 1 LIGHT shove snaps the back drum and pops it skyward |
| 2\. \[MVP\] **Warden Drone** | \~4s; 4.0 studs | Hovering truncated-cone brass-and-basalt sentry turret framed by 3 split-arc stabilizer fins, recessed shuttered cyclops lens emitting laser ticks | Tarnished turret brass \#785E38 (R: 0.36, M: 0.88); matte slate fins \#26282E (R: 0.62); Glass lens over Neon \#FF3D2E core | Slowly orbits mid-arena height (7–9 studs), shutter clicking open to scan carriers with a faint dotted sight-line | Teaches SLIP timing: shutter widens into a bold 0.35s pulsing white-vermilion flash ring \+ Highlight rim right before firing; Perfect SLIP deflects bolt back to shatter it |
| 3\. \[Update 1\] **Glutton-Puff** | \~4–6s; 4.5 \-\> 7.0 studs bloated | Squat rounded kiln-ceramic vacuum beast with accordion bellows ribs, wide brass intake funnel snout, stumpy hopping feet, rear translucent glowing glass overflow bulb | Crackled furnace-ceramic \#8C725D (R: 0.82, M: 0.00); basalt ribs \#23201E; brass funnel \#9A743B (R: 0.34, M: 0.88); Neon \#FF9F2E / \#E53935 intake glow | Waddles greedily toward spilled Shards/Cores, inhaling with comic accordion cheeks; scales up 1.0x \-\> 1.5x as swallowed loot glows inside rear bulb | Floor suction cone decal shows vacuum range; at high bloat its bulb pulses bright white-gold Highlight — 1 HEAVY strike pops it like a loot pinata |
| 4\. \[Update 1\] **Pinball Brute** | \~10s; 7.5 studs tall | Hulking wedge-shouldered heavy ramming construct: massive curved obsidian-and-bronze bumper prow across chest, twin exhaust vents on back, stubby coiled piston legs, zero head protrusion | Volcanic obsidian \#1B1C20 (R: 0.58, M: 0.30); heavy bronze bumper \#6B5130 (R: 0.32, M: 0.88); glowing recessed \#FF5A00 seam channels & vent grilles | Scrapes front bumper back on sandstone like an angry bull kicking grit; exhaust stacks belch twin gray smoke plumes | Paints a wide flashing crimson bowling-lane decal across the floor \+ 0.35s white-hot prow flash before roaring forward — ricochets bloated fighters like bowling pins; sidestep/SLIP slams it dizzy into stone walls (exposed glowing rear vents) |
| 5\. \[Update 1\] **Thief-Crow (Siren-Snatcher)** | \~3s; 4.2-stud wingspan | Sleek hunched scorched-bronze scavenger bird with wide angular stamped copper-foil & charred parchment vane-wings stretched across slim rods (zero feathers), long crooked whistling brass siren-beak, dangling grapple hook-talon loop | Matte soot-basalt body \#23201E (R: 0.75); tarnished copper-foil vanes \#8C5332 (Tr: 0.15, R: 0.38, M: 0.72); Neon \#E53935 siren throat slit | Circles lazily high above skirmishes, tilting its brass beak sharply toward players entering low-HP butt-slides | Drops a rapidly shrinking crimson bullseye circle straight over spilled loot 0.8s before swooping; 1 quick LIGHT/SPIT swat interrupts carry and drops stolen items immediately |

## **7.4 Master 5 Breach Rift Bosses Spec Table (45–60s Temp-Truce Raids)**

Triggered at 100% Server Fracture Meter, Wave 6+ Checkpoint Clamp escalation, or Mythic Monolith Stamp. Every boss shares one visual weak-point language: glowing fracture-amber (\#FFB703 / \#FFF4B8) pressurized anchor nodes (3–6 active nodes per phase) linked to Highlight outlines when exposed, shattering into pinata Alloy/Core/Geode/Pet Core explosions.

| Scope & Name | Scale & Arrival | Silhouette & Anti-Cliché Shape | PBR Palette | 2-Phase Signature Mechanics | Destructible Weak Points & Muted Read |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1\. \[Update 1 First\!\] **Chain-Bound Colossus** | 140 studs; Hauls itself up over North basalt rim cracking arena ceiling dust | Monumental faceless basalt-and-bronze titan torso & broad monolith forearms emerging chest-deep beside the Pit, bound by 4 giant diagonal tension chains bolted to outer rim pylons; hollow sunken furnace ribcage glowing molten inside (zero medieval helmet horns) | Weathered monolith basalt \#1F2228 (R: 0.88); tarnished monument bronze \#5A4632 (R: 0.40, M: 0.85); inner cage Neon \#E53935 \-\> \#8A2BE2 rift core; anchor seals \#FFB703 | P1: Heavy telegraphed slap/sweep palm slams across CenterPad \+ chain shock-ripples. P2 (\<50%): Snaps 2 chains free, roaring ribcage vortex nudges fighters outward while raining glowing slag boulders | 4 glowing brass Chain-Lock Seals on outer rim slabs \+ exposed sternum Reactor Heart between slams (giant crimson floor slam zones \-\> amber node rings) |
| 2\. \[Update 3+\] **Panopticon Dial** | 120 studs; Materializes overhead as a vertical violet rift tear opens like a giant iris | Colossal hovering celestial-brutalist surveillance eye: 2 concentric counter-rotating split-arc brass chronograph rings (zero wooden spokes) framing a smoked-basalt domed pupil housing a rotating blazing crimson-violet aperture beam | Smoked basalt shell \#1B1C20 (R: 0.65); satin tarnished brass arcs \#A07D42 (R: 0.30, M: 0.90); Glass dome over Neon \#FF3B8D / \#E53935 iris | P1: Sweeping conical spotlight gaze locks onto bloated carriers, firing telegraphed sky-lances. P2: Rings tilt horizontal casting rotating pie-slice safe zones across floor | 3 orbiting brass Shutter-Node Locks drop low to rim height via cables during beam cooldowns — smash with SPIT/HEAVY to blind the pupil open |
| 3\. \[Update 3+\] **Rift-Wyrm** | 200+ studs; Bursts straight upward out of smelter abyss DropTiles in looping arcs | Segmented articulated obsidian-and-bronze furnace centipede built from 14–18 repeating modular armor carapace rings separated by glowing violet plasma bellows joints; blunt tri-jawed crusher drill head | Charred basalt plates \#1E1B1F (R: 0.72, M: 0.20); bronze rib rims \#6E5333 (R: 0.35, M: 0.85); Neon \#8A2BE2 \+ \#FF3D2E inter-segment glow | P1: Weaves overhead plunging through 3 highlighted DropTile holes, leaving boiling crack-rings. P2: Coils tight around the outer static rim sweeping tail shockwaves | Glowing cracked amber bellows segments (every 4th ring) flash when plunging past floor height — breaking segments triggers a massive rolling stagger & core rain |
| 4\. \[Update 3+\] **Titan's Hand** | 95 studs; Breaks upward right through the central abyss haze | Monumental carved sandstone-and-obsidian colossal armored gauntlet wrapped in recessed bronze pressure conduits & glowing knuckle vents — completely detached at wrist inside a boiling violet rift collar | Weathered colosseum basalt \#2A2624 (R: 0.86); inlaid satin bronze conduits \#9E7840 (R: 0.34, M: 0.88); glowing knuckle seams \#E53935 / \#FF3B8D | P1: Five-finger sweeping flick, palm pancake drop (safe gaps between finger outlines painted onto floor), and grabbing pinch targeting Keystone holders. P2: Knuckle-slam tremor waves cracking DropTiles | 5 glowing Knuckle Pressure Valves lock flat against the CenterPad for 3.5s after every heavy palm slam — players pile onto the stone hand to shatter them |
| 5\. \[Update 3+\] **Maw-Bell** | 100 studs; Drops down on massive twin vertical chains hovering 18 studs above CenterPad | Towering cracked cathedral smelter-bell turned upside down in hostile bronze, interior ringed by glowing concentric acoustic ribs & an oversized swinging obsidian-and-amber striker clapper shaped like an inverted anvil | Oxidized verdigris-bronze \#474B44 \+ raw bronze cracks \#7D5A36 (R: 0.44, M: 0.85); scorched basalt clapper \#1B1C20; Neon \#E53935 / \#FFF4B8 harmonic rings | P1: Deep inhale pull drags bloated players inward toward the gaping bell rim, then blasts radial sound-ring shockwaves (jump/SLIP timing). P2: Clapper drops slamming CenterPad with rapid pulsing ripples | 3 glowing Hairline Fracture Clamps along the lower bell lip \+ the exposed central Clapper Core whenever it pauses mid-swing after a bell toll |

## **7.5 Master Enemy & Boss VFX, Animation & Layered SFX Sheet**

```
Rule: 2–3 stacked stems, 0.92x–1.08x pitch jitter; every cue reads 100% muted.
```

### **1\. Ankle-Biter Dash & Pop**

* **Duration:** 0.18s windup / 0.25s pop  
* **VFX & Telegraph:** Red boot-ring flash \+ rapid ticking hop \-\> sparks & tumbling spring coil on LIGHT shove.  
* **Layered SFX Stems:** `sfx_crab_tick.wav` \+ `sfx_crab_pop.wav`.

### **2\. Warden Drone 0.35s SLIP Flash**

* **Duration:** 0.35s flash window  
* **VFX & Telegraph:** Shutter expands into stark white-vermilion ring \+ Highlight \-\> laser tracer bolt.  
* **Layered SFX Stems:** `sfx_drone_warn.wav` \+ `sfx_drone_bolt.wav` \+ `sfx_drone_break.wav`.

### **3\. Glutton-Puff Vacuum & Pinata Burst**

* **Duration:** 0.50s burst  
* **VFX & Telegraph:** Expanding intake cone decal \+ belly swells 1.0x-\>1.5x \-\> HEAVY pops rear glass bulb showering items in confetti ring.  
* **Layered SFX Stems:** `sfx_glutton_suck.wav` \+ ceramic cork pop \+ `sfx_pinata_burst.wav`.

### **4\. Pinball Brute Charge & Wall-Dizzy**

* **Duration:** Charge \-\> wall impact  
* **VFX & Telegraph:** Crimson lane decal \+ exhaust roar \-\> ricochet boing on bloated rivals \-\> dizzy spark stars after wall slam exposing rear vents.  
* **Layered SFX Stems:** `sfx_brute_rev.wav` \+ `sfx_pinball_boing.wav` \+ `sfx_wall_dizzy.wav`.

### **5\. Thief-Crow Bullseye Swoop & Swat**

* **Duration:** 0.8s swoop  
* **VFX & Telegraph:** Shrinking red target decal \+ shadow wing sweep \-\> feathers-free foil scatter on swat.  
* **Layered SFX Stems:** `sfx_crow_siren.wav` \+ `sfx_foil_flap.wav` \+ `sfx_crow_swat.wav`.

### **6\. Breach Rift Sky-Tear Arrival**

* **Duration:** 2.2s server truce cue  
* **VFX & Telegraph:** Colosseum sky snaps dusk-violet, jagged horizon rift rips open overhead, Temp-Truce banner flashes ("BREAK THE SEAL — TEMP TRUCE\!"), boss breaches floor/rim.  
* **Layered SFX Stems:** `sfx_rift_horn.wav` \+ `sfx_sky_tear.wav`.

### **7\. Boss Weak-Point Node Shatter & Pinata Death**

* **Duration:** 0.08s flash \-\> core fountain  
* **VFX & Telegraph:** Node flashes solid white for 0.08s, hit-stop 0.06s, bronze bolts spin off; boss collapses into 30-stud amber-violet core fountain.  
* **Layered SFX Stems:** `sfx_node_break.wav` \+ `sfx_boss_collapse.wav`.

## **7.6 Copy-Paste AI Audio Generation Prompt Sheet (Scratch Prototypes Only)**

*Note: ElevenLabs Free tier \= Scratch Prototypes Only; swap to CC0 / licensed Creator Store stems or Audioscape before ship.*

| Audio Event | ElevenLabs / Audioscape Text Prompt | Length | Layering / Jitter Notes |
| :---- | :---- | :---- | :---- |
| **Ankle-Biter Scuttle & Pop** | `Tiny wind-up clockwork gear rattle rapidly accelerating, finishing with crisp hollow metal toy pop and bouncing spring twang` | 0.45s | Split rattle loop (0.3s) from pop (0.2s); jitter 0.92x–1.10x |
| **Warden Drone SLIP Ping & Bolt** | `Crisp futuristic radar warning ping building pitch over 0.35s, snappy dry laser zap burst, clean studio mix` | 0.55s | Keep warning ping unmistakable above combat mix |
| **Glutton-Puff Vacuum & Burst** | `Comedic heavy bellows vacuum suction whoosh, followed by giant hollow pottery balloon pop and scattering glass gems` | 0.80s | Pitch-shift suction upward proportionally to bloat scale |
| **Pinball Brute Charge & Boing** | `Heavy pressurized iron piston chug charge, booming freight-train bumper crash, resonant comedic metal-rubber bowling pin ricochet` | 1.10s | Split horn/charge from wall-dizzy crash |
| **Thief-Crow Siren & Foil Flap** | `Brief eerie brass air-raid whistle chirp layered with dry rattling thin copper foil wing flaps, tight close mic` | 0.60s | Crisp high-mid focus so it cuts over crowd noise |
| **Breach Rift Sky-Tear Horn** | `Apocalyptic colossal low brass foghorn blast layered with ripping glass thunder crack and deep sub-bass earthquake drop` | 2.60s | Server-wide ducked mix trigger; zero high-end screech |
| **Chain-Bound Colossus Slam** | `Massive titanic stone-on-sandstone impact boom with heavy rattling anchor chains echoing inside a giant colosseum pit` | 1.60s | Heavy low-pass decay below 250Hz |
| **Maw-Bell Inhale & Toll** | `Giant rushing wind vacuum pull reversing into a colossal cracked cathedral bronze bell toll shaking deep sub-bass` | 2.40s | Split inhale suction (1.0s) from toll ring-out (1.4s) |

## **7.7 Saved Multi-Angle 2D Concept Image Prompts (Pair \#4 — Ready for Batch Generation; All Pairs \#1–\#5 Locked)**

*All Pairs \#1–\#5 Locked. Note: Zero banned IP terms, zero medieval plate armor, zero heavy cast-iron rivets, zero literal crab pincers, zero wooden wagon wheels, zero feathered angel wings, zero text/labels.*

* **Sheet 4A \[MVP\] — enemies\_mvp\_turnaround.png (Ankle-Biter & Warden Drone):**

`Clean orthographic 3D game asset turnaround sheet showing front, side, and back views of two distinct hostile sci-fi-industrial arena automatons on a plain flat mid-gray studio background, even shadowless lighting. Top row — Ankle-Biter: low flat octagonal matte volcanic basalt carapace (#1D1A1C) with oxidized dark bronze spring-skate legs (#3B312A), two sleek curved matte ceramic bumper-blades at the front (NO crab pincer claws), flush countersunk fasteners, glowing vermilion-red optic slit (#E53935) and exposed bright glowing red wind-up drum on top. Bottom row — Warden Drone: compact hovering truncated-cone brass-and-basalt sentry turret (#785E38 tarnished brass, #26282E slate fins) framed by three sleek split-arc stabilizer vanes, shuttered glass cyclops lens housing a blazing vermilion core (#FF3D2E). Crisp stylized mobile PBR materials, NO text, NO cast-iron rivets, NO drop shadows.`

* **Sheet 4B \[Update 1\] — enemies\_u1\_lineup.png (Glutton-Puff, Pinball Brute, Thief-Crow):**

`Stylized 3D game asset lineup sheet on a plain flat mid-gray studio background, even shadowless lighting, three hostile sci-fi-industrial arena creatures spaced cleanly apart in front 3/4 views. Left — Glutton-Puff (shown small sleek AND swollen bloated): squat rounded crackled ceramic beast (#8C725D) with basalt accordion bellows ribs, wide brushed brass intake funnel snout (#9A743B), stumpy legs, and a glowing translucent rear glass overflow bulb packed with bright amber loot fragments when bloated. Center — Pinball Brute: hulking compact heavy ramming automaton built around a massive curved obsidian-and-bronze bumper prow (#1B1C20 obsidian, #6B5130 bronze), glowing furnace-orange recessed seams (#FF5A00), twin back exhaust stacks, coiled piston legs, zero protruding head. Right — Thief-Crow: hunched soot-basalt scavenger bird (#23201E) with angular stretched stamped copper-foil and charred parchment vane-wings on thin rods (NO feathers), whistling crooked brass siren-beak, vermilion throat slit (#E53935), dangling grapple hook-loop talons. Crisp mobile PBR, NO text, NO drop shadows.`

* **Sheet 4C \[Update 1 First\!\] — boss\_chain\_colossus\_sheet.png (Chain-Bound Colossus, 140 studs):**

`Monumental 3D game boss concept turnaround sheet on a plain flat mid-gray studio background, even studio lighting, showing front 3/4 hero pose, rear view, and close-up of a destructible glowing brass chain-lock seal. A towering faceless colossal basalt-and-tarnished-bronze titan torso and huge square monolith forearms (#1F2228 basalt, #5A4632 bronze, NO medieval helmet horns, NO cast-iron lumps), hollowed chest ribcage framing a churning crimson-and-violet energy furnace core (#E53935 / #8A2BE2). Bound diagonally across chest and shoulders by four colossal taut heavy bronze tension chains anchored to glowing amber-gold seal shackles (#FFB703 weak-point nodes). Crisp stylized brutalist PBR materials, tiny human scale silhouette dot for megalophobia reference ONLY, NO text, NO drop shadows.`

* **Sheet 4D \[Update 3+\] — bosses\_u3\_lineup\_1.png (Panopticon Dial & Rift-Wyrm):**

`Clean 3D game boss concept sheet on a plain flat mid-gray studio background, even studio lighting, two colossal sci-fi-industrial rift bosses. Left — Panopticon Dial: monumental hovering celestial surveillance eye formed by two concentric counter-rotating split-arc brushed tarnished brass chronograph rings (#A07D42, NO wooden spokes) surrounding a smoked-basalt domed iris housing a blazing magenta-crimson glass aperture core (#FF3B8D / #E53935), flanked by three glowing amber orbiting shutter-lock nodes (#FFB703). Right — Rift-Wyrm: colossal curving segmented mechanical-obsidian centipede built from repeating modular basalt-and-bronze armor carapace rings (#1E1B1F / #6E5333) separated by glowing violet plasma bellows (#8A2BE2), blunt tri-jawed crusher head, with one distinct glowing cracked amber bellows weak-point segment highlighted in close-up beside it. Stylized crisp PBR, NO text, NO drop shadows.`

* **Sheet 4E \[Update 3+\] — bosses\_u3\_lineup\_2.png (Titan's Hand & Maw-Bell):**

`Clean 3D game boss concept sheet on a plain flat mid-gray studio background, even studio lighting, two colossal sci-fi-industrial rift bosses. Left — Titan's Hand: monumental detached colossal armored gauntlet carved from weathered colosseum basalt (#2A2624) inlaid with sleek satin-bronze pressure conduits (#9E7840), emerging upward out of a flat boiling violet rift collar ring (#8A2BE2), featuring five clearly visible glowing vermilion-amber knuckle pressure valves (#FFB703 / #E53935) across the back of the fingers. Right — Maw-Bell: massive upside-down cracked oxidized verdigris-bronze smelter cathedral bell (#474B44 / #7D5A36) suspended on two thick vertical chains, glowing crimson concentric acoustic ribs inside the gaping rim, heavy obsidian anvil-shaped clapper hanging down revealing a blazing amber core, and three glowing amber hairline fracture clamps spaced along the lower lip. Stylized crisp PBR, NO text, NO drop shadows.`

# **Section 8: PAIR \#5 \[LOCKED\] — Arena Environment, Sunken Monolith Incursion, Tear-Down Chute & Extraction Infrastructure**

## **8.1 Scope Tags & Concept Reference Files**

* **Scope Tags:**  
  * **\[MVP\]:** Folding Sandstone Colosseum (Sector 09), 48x48 CenterPad \+ 12 DropTiles, Monolith \#1 The Sunken Monolith (Incursion Edition, \~95 studs), N/S Rim Bank Hatches, E/W Solo HOT Lift-Pods, Rim Bay & Excavation Cradles, Basic Sky Tray (Brass Checkpoint Clamp \+ Hot Cache Basket \+ Meteor Dive hatch), North Apex Pedestal & Billboard, Sky Sanctuary Drop-Deck \+ Sprint-Through Check-In Ribbon \+ 5–7s Tear-Down Chute Breach Dive \+ Recurring Voiced Micro-Callouts, Rim Breakable Clutter & 2-Stage Fuel/Oil Chemistry.  
  * **\[Update 1\]:** Rim Steam Updraft Vents (3.5s snipeable ribbon), 3-Chunk Procedural Sky-Obby (12–15s, max 2 climbers) \+ 3 rotating 6s Lock-Cracker puzzles (2s sub-checkpoints), Guard Card Pedestals, Extraction Twists (Rotated Compass Sockets, Express/Surge Pair, Jammed Latch, Meltdown Flash-Hatch), Thermal Shift compound locks. Monoliths \#2 The Kiln-Cistern \[Post-MVP Queue — Deep-Dive LOCKED in v1.3\] & \#3 Cathedral Bell-Cage \[Update 1+ / Mutated — Deep-Dive LOCKED in v1.4\]. Monolith \#4 Leviathan Rib-Vault remains Concept-Locked & parked for Update 1+ build.  
  * **\[Update 2\]:** Sky Citadel modular wings (Foundry Anvil, Tether Shrine, Pet Roost, Storage Vault, Appraisal Table).  
  * **\[Update 3+\]:** Map 2 (Orbital Drop-Shaft \+ Monolith \#5 Orbital Drop-Tower, \~200 studs), Map 3 (Shattered Reliquary \+ Monolith \#6 Inverted Reliquary, \~110 studs).  
  * **\[Post-Launch Alt Mode Backlog\]:** "Sector March" open multi-monolith desert mode (containment lock-in walls per entered site \+ roaming Relay-Pods).  
* **Local Assets Directory:** `assets/concepts/pair5_environment/`  
  * `colosseum_overview.png`: Sheet 5A \[MVP\] (Cutaway isometric Sector 09 arena, smelter abyss glow, N/S Hatches, E/W Pods, Sky Trays & rim clutter)  
  * `sunken_monolith_incursion_states.png`: Sheet 5B \[MVP\] (The Sunken Monolith Incursion Edition — sealed vs. folded Copier Ramp \+ interior atrium & 7-landmark cutaway)  
  * `extraction_pods_hatches.png`: Sheet 5C \[MVP\] (N/S Bank Hatch open/sealed \+ E/W Solo HOT Lift-Pod idle / \#00FF66 active / CONTESTED amber ring)  
  * `sky_tray_obby_kit.png`: Sheet 5D \[MVP / U1\] (Two-zone Sky Tray, Rim Steam Updraft vent, Sky-Obby ring-chain segment, 6s Lock-Cracker box)  
  * `sanctuary_dropdeck_cradles.png`: Sheet 5E \[MVP / U2\] (Sky Sanctuary tilted Drop-Deck \+ Sprint-Through Check-In Ribbon \+ 3-Panel Stencil Wall \+ Rim Excavation Cradles \+ Sky Citadel wing grid)  
  * `teardown_chute_dive.png`: Sheet 5F \[MVP\] (Vertical 3-beat Tear-Down Chute Incursion shaft cross-section plunging onto Sector 09 Skylight Crown)  
  * `kiln_cistern_incursion_states.png`: Sheet 5G \[Post-MVP Queue\] (The Kiln-Cistern \~100 studs — exterior sealed vs. folded Tile-Chute Ramp \+ flooded cistern atrium & 7-landmark cutaway)  
  * `cathedral_bell_cage_incursion_states.png`: Sheet 5H \[Update 1+\] (Cathedral Bell-Cage \~105 studs — exterior sealed vs. folded Organ-Pipe Ramp \+ inverted bells, swinging clapper pendulums, zipline cables & 7-landmark cutaway)

## **8.2 Shared Architecture, Lighting & Streaming Guardrails**

* **Locked Core World Topology:** Single central pit (Folding Sandstone Colosseum, Sector 09\) \+ Suspended Sky Trays \+ Sky-Obby \+ overhead Sky Sanctuary. Every monolith rotates and drops into the same central bowl to protect 120s extraction tension, Server Headcount density, Updraft/ADS SPIT sightlines, and METEOR DIVE targeting.  
* **Zero-CSG Modular Pipeline:** Pre-fractured modular native Studio Parts \+ SurfaceAppearance only (zero SubtractAsync / UnionAsync at runtime). Box or Hull collision fidelity strictly on dynamic props. MaxLooseRubble \= 40 FIFO (4.0s fade); Tier A rage-room candy props burst into non-colliding particle shards consuming 0 loose rubble slots.  
* **Mobile Figure-Ground Ladder:** Warm matte sandstone pit (\#C9AE89 / \#8C7860, R: 0.85–0.95) ringed by dark basalt outer walls (\#23201E / \#1F2228, R: 0.82–0.92) \+ desert-dust color wash over Incursion surfaces guarantees Alloy (\#00E5FF), Cores (\#FFB703), Cyan Hatches, Emerald Pods (\#00FF66), and Vermilion enemies (\#E53935) pop instantly muted on 4-inch phones.  
* **Anti-Cliche Rule:** Sleek industrial brutalism with flush countersunk fasteners and clean beveled masonry. Zero medieval castle stonework, zero wooden scaffolding/wagons, zero chunky cast-iron lumps.  
* **Dynamic 3-Tier Wave Lighting (Zero Extra Geometry):**  
  * **Waves 1–2 — Sun-Bleached Noon:** High warm desert sun, crisp dust visibility within 140 studs.  
  * **Waves 3–5 — Golden Dusk:** Lower warm-orange sun angle, deeper basalt contrast, brighter \#FF6B1A smelter grate bounce.  
  * **Waves 6+ (Wave 7+ Meltdown Tier) — Crimson Meltdown:** Deep crimson-violet dusk haze, pulsing sky-fracture ceiling veins, blazing \#00FF66 Pod sky-pillars.  
  * **Engine Settings:** LightingStyle \= Soft, PrioritizeLightingQuality \= false, ShadowSoftness \= 0.50, EnvironmentSpecularScale \= 0.85–1.00, EnvironmentDiffuseScale \= 0.45, static non-shadow PointLight (\#FF6B1A, Range: 18, Brightness: 0.75) under smelter grates.  
* **Streaming & Safety:** StreamingEnabled \= true (Opportunistic, MinRadius: 64, TargetRadius: 256); Pit Shell, active Monolith, and North Billboard flagged ModelStreamingMode \= Persistent (minimal child churn). FallenPartsDestroyHeight \= \-180; dropped tiles parked Y \<= \-28. Active Highlights capped max 31 (\<= 31\) client-side by proximity (prioritizing Keystone, 0.35s Heavy flashes, and closest active weak points).

## **8.3 Master Arena & Extraction Infrastructure Spec Table**

| Scope & Landmark | Scale / Spatial Anchor | Silhouette & Anti-Cliche Form | PBR Material Palette | Muted-First State Signifiers & Read |
| :---- | :---- | :---- | :---- | :---- |
| 1\. \[MVP\] **Folding Sandstone Colosseum (Sector 09\)** | 48x48 CenterPad (Y=0); 12 DropTiles over Y=-36 smelter abyss; outer basalt rim lined with respawning rage-room clutter (urns, sconces, canisters) | Stepped octagonal sandstone tiers wrapped by dark-basalt outer bulkhead ring and glowing under-floor smelter grates | Sandstone \#C9AE89 / \#8C7860 (R: 0.90, M: 0.00); Basalt \#23201E / \#1F2228 (R: 0.85, M: 0.05); Grate bounce \#FF6B1A | CenterPad & outer rim remain permanently SOLID; 12 DropTiles break strictly from combat/chaos (no timed global collapse), flashing amber fissure (CRACKED) \-\> crimson \#E53935 shake (CRITICAL) \-\> drop, then snapping back Solid with a blue-white wave at 2:00. |
| 2\. \[MVP\] **N/S Rim Bank Hatches** | 6.0-stud radius; North & South static rim bays | Recessed octagonal pneumatic chute doors flush with rim deck, angled hazard chevron collars, intake suction lip | Dark basalt frame \#1F2228; satin brass lip \#A07D42 (R: 0.32, M: 0.88); calm cyan-blue / amber intake glow | 0:00–1:25: lit pulsing chevron ring (accepts 100% Alloy \+ 60% Cores; rejects Keystone/Geode/Rift with red X bounce). 1:25–2:00: slams shut with crimson seal bar |
| 3\. \[MVP\] **E/W Solo HOT Lift-Pods** | 7.0-stud radius; East & West rim pylons (3 launches/Pod \= 6/wave; 10s cycle) | Compact vertical cylindrical curved-glass-and-brass pneumatic capsule on dual guide rails with overhead skyward cable tether | Brushed dark steel \#2E323A (R: 0.38, M: 0.82); thick curved Glass door; brass collar \#C99D4E; Neon \#00FF66 beacon | 1:25–2:00: blazing \#00FF66 vertical spotlight beacon \+ floor ring. HEAT \< 0.40 \= red COLD CORE lock ring. Cold Bail (0.40–0.64 HEAT) vs. Hot Launch (\>= 0.65 HEAT) visual split: Cold Bail displays muted amber-emerald ring (saves loot, no Streak/Clamp tick, minimal \+0.05 HEAT); Hot Launch blazes pure \#00FF66 sky-pillar \+ gold spark rim (ticks Streak, Clamp, full Still Hot Re-Entry Perk). Sealing (2.0s / 1.4s QuickSeal) \= rising white arc; CONTESTED\! \= flashing amber pause ring. (Update 1 twists: Rotated Compass Sockets, Express/Surge Pair, Jammed Release Latch, Wave 7+ Meltdown Flash-Hatch) |
| 4\. \[Update 1\] **Rim Steam Updraft Vents** | Four angled perimeter vents beside obby anchor pylons | Sunken louver-slit turbine nozzles in brushed brass baffles firing pressurized vertical plumes | Smoked basalt collar \#1E1F24; oxidized brass fins \#8C6A36 (R: 0.40, M: 0.86); bright white-ochre plume particles | Pirate-Raid Entry ONLY — lifts raiders strictly to someone else's unattended Sky Tray (NEVER your own); stolen parcels drop raiders back into the Pit for a manhunt until 1:25–2:00 HOT Pods. 3.5s rise ribbon trails every climber (explicitly snipeable mid-air via Hold-to-ADS SPIT\!); max 2 active climbers cap lights unused vents red-locked |
| 5\. \[Update 1\] **3-Chunk Procedural Sky-Obby & Lock-Cracker** | 12–15s aerial course rim \-\> Tray; 6s Lock-Cracker (2s checkpoints) | Chunk 1: Map-flavored snipeable approach (Steam Updraft). Chunk 2: Rotating obstacle (Spinning Brass Rings, Crumbling Ceramic Slabs, Counterweight Pendulums, Cross-Jet Steam Pipes). Chunk 3: 6s Lock-Cracker puzzle (Brass Dial Align, 3-Node Glow Sequence, or Pressure Valve Crank) | Tarnished bronze tension chains \#5A4632; matte ceramic pads \#DDD4C4; progress bars \#FFB703 \-\> \#00FF66 | Falling discs flash vermilion 0.6s before drop; Guard Cards subtly skin obby lanes (0.6s open-tag window unchanged); Lock-Cracker locks 3 glowing bars permanently at 2s and 4s |
| 6\. \[MVP\] **Suspended Sky Tray (Two-Zone Escrow)** | Hovering rim-height platform on twin tension chains above colosseum | Brutalist glass-bottomed platform split starkly Left: Brass Checkpoint Clamp (vault cage) vs. Right: Exposed Hot Cache Basket (open brass grate) \+ center Meteor Dive hatch | Basalt floor ring \#23201E; clear reinforced Glass deck (Tr: 0.45); Clamp \#00FF66 / \#F59E0B; Hot Basket \#FF9F2E | Glass floor frames the next Monolith dropping below and overlays live pulsing crimson-amber Hawk Dive-Reticles over Overpressurized Piñatas below\! Rear Brass Winch Pad (hold 2.2s, satin-brass tether ring & cargo sling \-\> cooling cyan-white steam lift up to Sanctuary Return Pad). Every 3rd Hot Launch (\>= 0.65 HEAT) fires a vertical gold clamp lock-beam; visible 22s perimeter shield bar & 25s idle floor-vent warning |
| 7\. \[MVP \-\> U2\] **Sky Sanctuary Drop-Deck, Cradles & Citadel** | Overhead Sanctuary insulated above Sector 09 | South edge \= tilted \-22 deg glass Drop-Deck ramp \+ sprint-through Check-In Ribbon \+ 3-Panel Stencil Wall (Appraisal Table, Cradles & Cosmetics tucked behind/beside return pad). \[MVP\] frosted-glass Rim Excavation Cradles with plasma chisel arms; \[U2\] octagonal snap-grid Sky Citadel wings | Frosted Glass tubes; satin brass gantry \#A07D42; cyan-white plasma chisels \#00E5FF; sandstone/basalt plaza decks | Live stone-dust \+ circular collar timer band (2m / 10m / 45m / 3h / 10h); glowing emerald pop when Geode cracks ready |

## **8.4 Monolith Design Grammar, 6 Incursion Identities & Monolith \#1 \[LOCKED\]**

* **Dispersed "Macro-Pinata of Micro-Pinatas" Grammar (Difficulty Independent of Height):** Every vertical band (Skirt / Mid-Belt / Crown) mixes easy wins, skill locks, and solid armor — never rigid "Floor 1 Easy \-\> Floor 3 Hard".  
  * **Tier A — Instant-Pop ("Rage-Room Candy", 1 hit, 0 loose rubble slots):** glass panes, ceramic urns, archive tablets, mugs, soda towers, chimes.  
  * **Tier B — Structural Crunch (2–4 hits):** folding blast slabs (hinge into climbable ramps), louver screens, brittle barricade walls, skylight dome panes.  
  * **Tier C — Chain-Reaction Toys:** 2-stage Fuel Spills (cracked drums bleed glossy iridescent puddles downhill across floors \-\> any spark triggers staggered 0.15s rolling WHOOSH-BOOM-BOOM flashwave), Steam Riser Pipes (launch 32 studs), hanging Counterweight Slabs, Domino Seal-Pillars, Aerosol Rocket Crates, Couch Trampolines.  
  * **Tier D — Fights Back & Skill Locks:** Anchor Legs, Cantilever High Pins (Hold-to-ADS SPIT), Sequence Chain-Locks, Seismic Pressure Plinths (Dive-Slam), Rotating Aperture Belt, Tethered Rim Pylons, Resonator Counter-Seal (SLIP reflect), Piston Kickers, Revolving Sweep Bar.  
* **Two-Layer Regeneration & Scaling:** Macro Structural Integrity (100% \-\> 0%, permanent, collapses entire vault into Keystone/Core/Geode explosion at 0%) vs. Shifting Surface Blisters (regenerate every \~25–30s Thermal Shifts as shutters close cooling sockets and sprout fresh weak points across previously solid sections). Dynamic proximity HP scaling \+ individual contribution pinata bursts prevent last-hit frustration in crowded lobbies.  
* **5 Universal Vault Counter-Attacks:** Directional Steam Blow-Offs, 10s Basin Drum Seismic Wave (jump/SLIP for \+0.15 HEAT), Rotational Collar Buck (pure CFrame tween), Molten Slag Lobbers (SPIT return-to-sender), Pinch-Clamp Aperture Doors.  
* **Traps & Slapstick Chemistry:** Cooking-Oil / Motor-Grease Slicks (zero friction 1.4x momentum slide), Supermarket Soap-Foam Patches (slippery suds pinballing \+ white suit coating 5s), Live Water-Cooler Shock Puddles (cyan pulsing zap stutters; water/foam extinguishes fire).

### **6 Incursion Monolith Identities (Lineup Locked — Gold Coating \= Event/Modifier Across Any Structure)**

| \# & Name | Scope & Status | Incursion Reality Blend | Palette & Material Family | Rage-Room & Takeshi Signature |
| :---- | :---- | :---- | :---- | :---- |
| 1\. **The Sunken Monolith** | \[MVP Launch\] \~95 studs — Deep-Dive LOCKED (Easy–Medium) | \~55% Ancient Sandstone Vault x \~25% 1990s Brutalist Corporate Office x \~20% Corner Supermarket & Suburban Kitchen | Matte sandstone (\#C9AE89/\#8C7860), dark basalt (\#23201E), dusty beige office drywall (\#B8AE9E), checkered linoleum (\#9A9288), satin brass (\#C89B4B), amber weak points (\#FF5E00) | Archive tablets, glass domino halls, soap/oil aisle, copier ramp, piston kickers, revolving sweep bar, couch trampoline, skylight Meteor Dive chute |
| 2\. **The Kiln-Cistern** | \[Post-MVP Queue\] \~100 studs — Deep-Dive LOCKED (Medium) | \~50% Ancient Terracotta Pottery Kiln x \~30% Retro Tiled Swimming Pool x \~20% Corner Coin-Op Laundromat (industrial copper cooling pipes & flooded mosaic basins) | Matte burnt terracotta (\#8C583A/\#B86B4B), crackle-glazed celadon ceramic (\#7FA69D), aqua/cream mosaic tile (\#4DA6A1/\#E3DAC9), scorched copper (\#9A5A3A), blown glass vats (\#D8E4E0), satin brass (\#C89B4B) | Hundreds of bursting glazed jars, cooling glass tubes, brick baffles, lazy-susan turntables, stamp pistons, steam geysers, washer-drum tumblers, fiberglass springboard |
| 3\. **Cathedral Bell-Cage** | \[Update 1+ / Mutated\] \~105 studs — Deep-Dive LOCKED (Medium–Hard) | \~55% Oxidized Acoustic Cathedral x \~45% Industrial Pipe Foundry | Oxidized verdigris-bronze (\#474B44), raw bronze cracks (\#7D5A36), tarnished gold/brass pipes (\#A07D42/\#C89B4B), smoked stained glass (\#2E3440/\#6B4C7A/\#9A743B), foundry steel (\#2E323A) | Shattering glass organ panes, brass tuning-chimes, acoustic resonance flasks, swinging clapper pendulums, rolling sound rings, zipline cables, drum-skin trampoline |
| 4\. **Leviathan Rib-Vault** | \[Update 1+ / Mutated\] \~120 studs — Concept Locked | Carved Architectural Bone-Limestone Vault (zero gore) x Hydraulic Pressure Rig | Bleached chalk-limestone, taut bronze tension cables, translucent amber resin sacs | Popping amber resin pods, chalk rib braces, spine discs, monkey-bar rib swings, hydraulic spine-lifts, sweeping rib-snaps |
| 5\. **Orbital Drop-Tower** | \[Map 2 / U3+\] \~200 studs — Concept Locked | Industrial Foundry Shaft x Orbital Control Tower | Gunmetal slate, hazard yellow-black striping, perforated grating, plexiglass booths | Relay pod monitors, shearing cable clamps, hanging fuel cages, sweeping crane booms, radial wind-tunnel fans, scissor-lifts |
| 6\. **Inverted Reliquary** | \[Map 3 / U3+\] \~110 studs — Concept Locked | Floating Clockwork Astral Sanctuary x Mirror Observatory | Charred basalt slabs, cracked ivory porcelain seals, mirror-gold astrolabe rings, violet rift-glass | Floating porcelain wards, mirror sun-reflectors, domino pillar rings, rotating wall faces, disappearing stepping tiles, low-G tilt bridges |

### **Monolith \#1 Deep-Dive \[LOCKED\]: The Sunken Monolith — 7 Iconic Landmarks**

| Landmark & Vertical Zone | Reality Blend | Destructible Props, Traps & Traversal | Ambient Audio / Read Cue |
| :---- | :---- | :---- | :---- |
| 1\. **The Pharaoh's Check-In (South Skirt — Ground)** | Sandstone arch jammed with crooked supermarket sliding glass doors & monolithic reception desk flanked by turnstiles | First-5s pop-bait: Assay Jars, stuck Shopping Carts, towering Soda Pyramid, smashable monitors; brittle sliding glass doors lead inside Atrium; desk gives low cover | Hollow desert wind \+ broken automatic door ding-dong |
| 2\. **Aisle 4: Soap & Oil (West Skirt — Ground)** | Checkered supermarket linoleum crashing straight into raw sandstone with collapsed gondola shelving | Cooking-Oil drums (1.4x slip), Soap-Foam jugs (pinball \+ 5s coating), Aerosol Rocket Crates, Porcelain Dish racks — instant grease-drift & rolling fuel-explosion pit | Squeaky wet linoleum taps \+ faint freezer hum |
| 3\. **The Copier Ramp (East Exterior Folding Slab)** | Sandstone Folding Slab bolted to a tilted beige steel office hallway & industrial copier unit | Snap 120 HP clamp \-\> hinges down at 28 deg as tilted carpeted ramp lined with topple-able filing cabinets to Mid-Belt | Heavy stone grind \+ metallic locker rattle |
| 4\. **Glass Conference Tunnel (East Mid-Belt Wing, Y=24–40)** | Tilted 90s corporate wing & shatterable acoustic glass bridge jutting sideways out of pyramid | 6-pane Glass Domino Wall, ink/fuel-leaking Copiers & CRT monitors, rolling swivel chairs, sparking Breaker Box; HEAVY shatters glass beneath rivals; flanked outside by Spring-Loaded Piston Kickers | Buzzing fluorescents \+ cascading glass ring |
| 5\. **Atrium Core & Fire Gong (Hollow Center, Y=0–58)** | Vaulted sandstone cylinder jammed with floating cubicle walls | Spinning 3-Point Brass Tumbler Reactor Cage (spills Cores & Keystone; mixed-height HEAVY/SPIT locks), Revolving Sand-Sweep Bar (jam hub-pin for 6s), 4 Steam Riser Pipes (32-stud launch), 2 hanging Counterweight Slabs, loud wall-mounted Brass Fire Gong (triggers 10s Basin Drum pulse) | Deep Basin Drum heartbeat \+ hissing steam valves |
| 6\. **The Half-Kitchen Overlook (North Mid-Belt, Y=38–54)** | Cantilevered suburban tiled kitchen & living room tilted 12 deg into basalt with stainless sink & dangling cabinets | Hanging copper pans & coffee mugs, humming Freezer Door (shatter for frost-steam push\!), ripped Leather Couch Trampoline launching up to Crown | Ceramic mug clatter \+ frantic mini-fridge hum |
| 7\. **Boardroom Skylight Crown (Roof Apex, Y=58–95)** | Pyramid peak fused into massive shattered fluorescent skylight dome | Overturned boardroom chairs circling 20x20-stud Brittle Amber Skylight plunging straight onto Reactor Cage — \#1 METEOR DIVE bullseye\! (Exterior bookmark: Dangling Filing-Cabinet Pendulum above North climb stairs, snipe cable bolt with Hold-to-ADS SPIT) | High desert wind \+ creaking metal skylight struts |

### **Monolith \#2 Deep-Dive \[LOCKED — Post-MVP Queue\]: The Kiln-Cistern — 7 Iconic Landmarks**

\~100 studs on shared 48x48 Sector 09 CenterPad \| Skirt (Y=0–22) \-\> Mid-Belt (Y=22–60) \-\> Crown (Y=60–100) \| Uniform \~20% sun-bleached desert dust wash; flush countersunk satin-brass fasteners only (zero cast-iron rivets, wooden wagons/barrels, pincers, or angel feathers) \| Human-scale anchors: chrome coin-washers in 25-ft kiln flues, pool springboards jutting from chimneys, laundry baskets beside amphorae.

| Landmark & Vertical Zone | Reality Blend | Destructible Props, Traps & Traversal | Ambient Audio / Read Cue |
| :---- | :---- | :---- | :---- |
| 1\. The Coin-Slot Arch (South Skirt — Ground, Y=0–16) | Terracotta arched kiln mouth jammed with a retro coin-op laundromat vestibule & twin glass-door dryers | First-5s Tier A pop-bait: crackle-glazed celadon jars, detergent jugs, porcelain mugs, brittle dryer-window glass discs into Atrium; dryer casing gives low cover | Hollow kiln wind \+ rattling coin-drop & tumbling dryer thump |
| 2\. Wash-Cycle Alley (West Skirt — Ground, Y=0–18) | Checkered aqua/cream pool tile deck colliding with terracotta brick baffles & blown-glass detergent vats | Soap-Foam detergent vats (pinball bounce \+ 5s white coating, extinguishes fire), Hot Glaze / Oil runoffs (1.4x skid), arcing dryer cords on wet tiles (shock-stutter), rhythmic Kiln Stamp Pistons (vermilion square telegraph) | Squeaky wet mosaic taps \+ steam hiss \+ piston thud |
| 3\. The Tile-Chute Ramp (East Exterior Folding Slab, Y=0–34) | Curved terracotta kiln heat-shield bolted to steel cooling-pipe ladder & blue pool-lane bulkhead | Snap 120 HP satin-brass latch clamp \-\> hinges down at 28 deg as wet mosaic slide-ramp lined with smashable urn racks & copper conduit stanchions to Mid-Belt | Heavy clay grind \+ brass hinge clank \+ rushing tile drip |
| 4\. Drying-Drum Gallery (East Mid-Belt Wing, Y=24–44) | Tilted laundromat corridor jutting sideways through kiln wall w/ 4 front-load glass washer drums & cooling tubes | Smash circular glass portholes (Tier A/B pop; intact drums spin & knock fighters sideways); 6-pane Blown-Glass Cooling Tube Domino Wall, boiler-fuel canisters, exterior Lazy-Susan Ceramic Turntables (rotating CFrame discs) | Tumbling drum rumble \+ cascading blown-glass ring |
| 5\. Kiln-Boiler Core & Dampers (Hollow Center, Y=0–62) | Vaulted stepped terracotta dome wrapping a shallow flooded mosaic cistern basin | Spinning Enamel-Drum & Copper Boiler Reactor Cage (3 tilted washer rings, mixed-height HEAVY/SPIT locks), Rotating Copper Valve-Sweep Arm (jam brass pin 6s), 4 Steam Geyser Vents (32-stud launch), 2 Kiln-Counterweight Bricks, Brass Boiler Pressure Gong (bonus 10s Basin Drum pulse \+ steam burst) | Deep Basin Drum resonance \+ boiling drain gurgle \+ brass pressure gong |
| 6\. The Diving-Board Mezzanine (North Mid-Belt, Y=40–58) | Cantilevered turquoise retro swimming pool deck tilted 10 deg inside burnt clay ribs w/ tiled starting blocks | High Hold-to-ADS SPIT perch overlooking flooded atrium; Ripped Fiberglass Springboard (trampoline launch straight up to Crown\!) | Hollow ceramic tile echo \+ fiberglass springboard twang |
| 7\. Twin Kiln-Chimney Crown (Roof Apex, Y=62–100) | Paired towering terracotta smoke stacks framing a blown-glass boiler skylight dome | 22x22-stud Brittle Blown-Glass Boiler Skylight plunging straight onto Reactor Cage — \#1 METEOR DIVE bullseye\! Exterior bookmark: Dangling Ceramic Kiln-Bell Counterweight above North stairs (snipe brass tension bolt w/ Hold-to-ADS SPIT) | Roaring chimney updraft howl \+ creaking blown-glass struts |

Thermal Shift (25–30s): brass kiln-damper shutters slam down venting scalding white quench-steam plumes before new \#FF5E00 blisters iris open across cooled tile panels.

### **Monolith \#3 Deep-Dive \[LOCKED — Update 1+ / Mutated\]: Cathedral Bell-Cage — 7 Iconic Landmarks**

\~105 studs on shared 48x48 Sector 09 CenterPad \| Difficulty: Medium–Hard \| Skirt (Y=0–22) \-\> Mid-Belt (Y=22–62) \-\> Crown (Y=62–105) \| \~55% Oxidized Acoustic Cathedral x \~45% Industrial Pipe Foundry \| Uniform \~20% sun-bleached desert dust wash; flush countersunk satin-brass fasteners only (zero medieval plate armor, cast-iron rivets, wooden scaffolding/pews/wagons, pincers, or feathered angel statues) \| Boss silhouette safety vs. Update 3+ Maw-Bell: upright ribbed belfry tower using amber/white-gold (\#FFB703/\#FFF4B8) harmonic rings (vs. hovering upside-down Maw-Bell vermilion \#E53935 core) \| Human-scale anchors: folding metal choir-bench racks, steel pouring ladles, sheet-music lecterns, and chained welding tanks beneath 30-ft organ pipes.

| Landmark & Vertical Zone | Reality Blend | Destructible Props, Traps & Traversal | Ambient Audio / Read Cue |
| :---- | :---- | :---- | :---- |
| 1\. The Foundry Vestibule (South Skirt — Ground, Y=0–18) | Oxidized verdigris-bronze lancet arch jammed crookedly with sliding foundry blast baffles, metal choir-bench racks & welding carts | Entry choke & first-5s Tier A pop-bait: acoustic resonance flasks, hanging brass tuning-chimes, brittle smoked stained-glass door lancets, slag mugs into nave; steel pouring benches offer low cover | Hollow pipe-organ draft \+ clinking brass chimes & baffle rattle |
| 2\. Quench-Pipe Nave (West Skirt — Ground, Y=0–20) | Dark basalt foundry casting trenches colliding with stepped cathedral nave aisles under low slit windows & steam-condenser pipes | Quench-Oil drums (1.4x skid \+ 0.15s flashwave), Pickling-Foam vats (pinball \+ 5s coating, extinguishes fire), live arc-cables in condensate puddles (shock-stutter), floor-skimming Rolling Sound Rings (jump or SLIP for bonus HEAT, else bounces bloated players sideways) | Condenser hiss \+ wet metal zap \+ low rising bell sweep |
| 3\. The Organ-Pipe Ramp (East Exterior Folding Slab, Y=0–38) | Curved verdigris-bronze acoustic louver shield bolted to tarnished-gold organ flue pipes & steel gantry walkway | Snap 120 HP satin-brass tension clamp \-\> hinges down at 28 deg as ribbed bronze pipe slide-ramp lined with smashable tuning-chimes & glass conduit lamps to Mid-Belt | Heavy bronze groan \+ brass hinge clank \+ organ air rush |
| 4\. Stained-Glass Clerestory (East Mid-Belt Wing, Y=24–46) | Tilted cathedral gallery jutting sideways out of foundry frame w/ 6-pane organ-pane domino bridge over open drops | 6-pane Shattering Organ-Pane & Stained-Glass Domino Wall, fuel-leaking casting flasks, brittle metal lecterns, anchored exterior Zipline Cables shooting diagonally to North Mezzanine (snipeable mid-ride via Hold-to-ADS SPIT) | Buzzing conduit lamps \+ cascading glass-harmonica shatter \+ cable hum |
| 5\. Bell-Foundry Belfry Core (Hollow Center, Y=0–64) | Ribbed bronze-and-steel belfry shaft framing inverted giant foundry casting bells hung upside down inside steel cage | Spinning Pipe-Organ Reactor Cage (3 tilted chime rings, mixed-height HEAVY/SPIT locks spilling Cores & Keystone), 2 Swinging Clapper Pendulums (floor-arc telegraph; snap 120 HP pivot pin to drop), 4 Organ-Blower Air Shafts (32-stud launch), 2 Foundry Counterweight Bells, wall-mounted Resonance Tuning-Bell (bonus 10s Basin Drum pulse) | Deep Basin Drum resonance \+ whistling organ air vents \+ heavy bronze toll |
| 6\. Choir-Gantry Mezzanine (North Mid-Belt, Y=42–60) | Cantilevered perforated-steel foundry catwalk tilted 10 deg against curved verdigris balustrades & oxidized brass organ console | Prime Hold-to-ADS SPIT perch watching Belfry Core & Zipline Cables; Tensioned Acoustic Drum-Skin Trampoline (launches fighters to Crown); exterior Resonator Counter-Seal (Tier D SLIP-reflect bonus loot) | Hollow grating footsteps \+ taut drum-skin twang |
| 7\. Rose-Window Belfry Crown (Roof Apex, Y=62–105) | Jagged verdigris spire-cage laced with taut steel zipline tension cables framing apex skylight oculus | 22x22-stud Brittle Smoked Stained-Glass Rose Skylight plunging straight onto Reactor Cage — \#1 METEOR DIVE bullseye\! Exterior bookmark: Dangling Bronze Bell-Mold Counterweight above North catwalk stairs (snipe satin-brass tension bolt w/ Hold-to-ADS SPIT) | High-altitude pipe howl \+ creaking tension cables |

Critical (39%–1%): inverted bells hum into a dissonant chord while pipes vent crimson steam; 0% Collapse pops glass-harmonica shatter \-\> bronze bell toll \-\> pipe avalanche. Thermal Shift (25–30s): bronze acoustic louver dampers slam venting white quench-steam plumes (0.6s dead-silence beat) before fresh \#FF5E00 blisters iris open.

## **8.5 Zero-Tutorial Onboarding: Drop-Deck, Sprint-Through Ribbon & 5–7s Tear-Down Chute \[LOCKED\]**

NO guide character (no floating mascot / Foreman Ding removed). Teaching happens purely through physical affordance, a tight 5–7 second playable cross-section dive, and short iconic recurring voiced \+ on-screen micro-callouts.

* **Sky Sanctuary Drop-Deck (Frame 1 Sightline):** Player spawns facing directly downhill down a tilted \-22 deg translucent glass launch ramp overlooking live Sector 09 (Monolith, sparks, players, Rim Hatch & HOT Pod beams visible immediately). Appraisal Table, Geode Cradles, and Cosmetics sit behind/beside the incoming Pod Return Pad so fresh spawns face straight down the action funnel.  
* **How Players Know to Run Through the Check-In Ribbon (Zero Text Affordance):**  
  * **Auto-Break on Touch (NO button press needed):** Simply pushing forward/sprinting down the slope tears cleanly through the frosted amber-cracked glass ribbon into confetti shards that magnetize into the Gyro-Sphere belly.  
  * **5 Stacked Physical Pull Cues:** (1) Downhill gravity slope \+ illuminated animated floor chevron runway aimed straight at the ribbon; (2) Translucent ribbon reveals the live sunlit Sector 09 Monolith right behind it; (3) 2–3 bright shimmering Alloy Shards sit visibly floating directly past the tape (bait line); (4) Suction wind pulls crack-edges & ribbon flutter physically forward toward the pit abyss; (5) After 3s idle, a subtle rolling golden light-wave pulses down the ramp straight through the ribbon inviting forward movement.  
  * **3-Panel Silent Stencil Wall beside Drop-Mouth:** Wordless industrial pictograms: (1) Fist \-\> Amber Crack \-\> Cube enters Belly; (2) Glowing Full Belly \-\> Steam; (3) Blue Hatch / Green Pod \-\> Gold Checkmark.  
* **5–7s "Tear-Down Chute" Breach Dive Mini-Game (Target: 6.0s; Sanctuary \-\> Pit ONLY):**  
  * Physical shaft slicing vertically through real Incursion floors (3 rotating chute skins on Runs 2+: Corporate Elevator Shaft, Supermarket Loading Bay, Sandstone Furnace Funnel; Fast-Drop skip button for veterans). Pet rides/surfs/glides visibly beside owner (pure cosmetic swagger).  
  * **Beat 1 (0.0–2.0s) — Crash & Swell (Whack-a-Mole):** Tap glowing glass conference panes / amber vault clamps flying past; shards physically fly straight into your Gyro-Sphere belly, inflating it before your eyes.  
  * **Beat 2 (2.0–4.5s) — Dodge & Boom (Slalom \+ Fuel):** Weave gently past red-telegraphed swinging I-beams / girders; tap 1–2 crimson Fuel Drums strapped to shelves to trigger a chain-explosion sweeping the floor clean for bonus shards.  
  * **Beat 3 (4.5–6.0s) — Target & Beacon Lock:** Shaft bursts open straight above Sector 09 revealing glowing Monolith Skylight Crown dead-center \+ tall Cyan Hatch and Emerald \#00FF66 Pod beacons around the rim; steer glowing Drop Ring onto Skylight or Jar Cluster for touchdown shockwave.  
  * **Drop Charge Temporary Entry Buff Table (Wears off cleanly; mid-wave Sky Tray trips use separate METEOR DIVE):**  
    * **Passive Drop (0–2 hits):** Standard clean landing puff.  
    * **Bronze (3–5 nodes):** 10s Spark Entry (+15% swing speed, \+0.10 (+10%) starter HEAT).  
    * **Silver (6–9 nodes):** 12s Kinetic Burst (+20% speed, \+25% smash dmg on Tier A/B props, 1 pre-loaded rubble shot).  
    * **Gold (10+ nodes \+ Bullseye, 0 red-beam hits):** 15s Overdrive (+30% move/swing speed, mini touchdown shockwave shattering nearby candy \+ non-lethal pushback, \+0.25 (+25%) starter HEAT).  
* **Iconic Recurring PA Announcer Voice \+ Stamped Micro-Phrases (1–3 Words Max, \<=1.2s, Muted-Safe):**

Same punchy industrial-stadium demolition voice \+ crisp lower-third comic stamp plays at exact milestone moments every run — memorable sonic brand signature without rambling or annoying veterans.

| Trigger Moment | Exact Spoken \+ On-Screen Stamp | Purpose & Mix Rule |
| :---- | :---- | :---- |
| Rip Check-In Ribbon / Drop-Deck Exit (0.0s) | **"BREAK. BAG. BAIL."** | Core loop ethos earworm; brass bell-clang hit |
| Beat 1 Glass Shelf (0.6s) | **"SMASH IT\!"** | Reinforces amber/glass tap cue (optional light chirp) |
| Beat 2 Red Beam / Fuel Drum (2.4s) | **"DODGE RED\!"** | Pairs with red beam flash (fuel boom speaks via explosion SFX) |
| Beat 3 Chute Opens Over Pit (4.6s) | **"DROP IN\!"** | Syncs with Skylight bullseye \+ rim beacon reveal |
| High-Bloat Belly Pulse (first spike/haul) | **"BANK IT."** | Teaches extraction before popping; flashes cyan/green rim cue |
| 1:25 HOT Pod Window Opens | **"PODS HOT\!"** | Pairs directly with \#00FF66 beacon pillars & Pod klaxon |
| 0 HP Knockdown | **"FUSE BLOWN\!"** | Marks comic deflate scatter cleanly |
| Keystone Claimed (Server-Wide) | **"KEYSTONE LIVE."** | Raises server hunt tension |
| Wave 3+ Player Mutation Drop | **"BREACH\! RUN."** | Signals corrupted villain boss raid arrival |
| First / Clean Pod Extraction | **"CLEAN GETAWAY."** | Celebratory return sting arriving at Sanctuary Pad |

## **8.6 Master Environment, Chemistry, Dive & Onboarding VFX/SFX Sheet**

```
Rule: 2–3 stacked stems, 0.92x–1.08x pitch jitter; every cue reads 100% muted.
```

* **1\. Check-In Ribbon Shatter & Drop Launch:** Amber-cracked frosted glass tape pops into sparkling shards vacuumed into belly \+ bright wind suction roar. Stems: `sfx_ribbon_shatter.wav` \+ `sfx_drop_whoosh.wav` \+ `vo_break_bag_bail.wav`.  
* **2\. Tear-Down Chute Tap & Drop Charge Land:** Ascending crystalline glass/clamp chimes per tap \-\> gold touchdown crater shockwave at Gold tier. Stems: `sfx_chute_pop.wav` (pitched up per streak) \+ `sfx_dive_land_boom.wav`.  
* **3\. Monolith Slam & Fold-Ramp Hinge (0:00 / 0:20):** Heavy dust torus wave \+ subtle camera thud \-\> slabs hydraulically hinge flat into Copier/Armor ramps with metallic sparks. Stems: `sfx_monolith_slam.wav` \+ `sfx_ramp_hinge.wav`.  
* **4\. 10s Seismic Basin Drum Pulse:** Expanding matte-amber concentric floor decal radiating from CenterPad (jump/SLIP window). Stems: `sfx_basin_drum.wav` \+ sub-bass thump.  
* **5\. 2-Stage Fuel Spill \-\> Rolling Flashwave:** Glossy dark iridescent puddle spreads downhill \-\> any spark ignites staggered 0.15s WHOOSH-BOOM-BOOM wave across linked puddles. Stems: `sfx_fuel_spill.wav` \+ `sfx_flashwave_whoosh.wav` \+ `sfx_fuel_boom.wav`.  
* **6\. Soap/Oil Slide, Water Shock & Fire Gong:** Zero-friction skate sparks \+ billowing white suds \+ cyan crackling cable arc \+ massive echoing bass gong shaking loose overhead candy. Stems: `sfx_oil_slide.wav` \+ `sfx_shock_zap.wav` \+ `sfx_fire_gong.wav`.  
* **7\. DropTile Crack \-\> Drop \-\> 2:00 Restore:** Fissure overlay \-\> rubble puff \-\> blue-white shockline resetting all 12 tiles flush. Stems: `sfx_tile_crack.wav` \+ `sfx_wave_reset.wav`.  
* **8\. Hatch Slam, Pod Seal & Sky Tray Clamp Beam:** Dusk lighting tween \-\> \#00FF66 sky pillars \-\> 0.6s muffled low-pass exhale \-\> vertical gold clamp lock-beam every 3rd hot return. Stems: `sfx_hatch_slam.wav` \+ `sfx_pod_klaxon.wav` \+ `sfx_pod_launch.wav` \+ `sfx_clamp_lock.wav`.

## **8.7 Copy-Paste AI Audio Generation Prompt Sheet (Scratch Prototypes Only)**

*Note: ElevenLabs Free tier \= Scratch Prototypes Only; swap to CC0 / licensed Creator Store stems or Audioscape before ship.*

| Audio Event | ElevenLabs / Audioscape Text Prompt | Length | Layering / Jitter Notes |
| :---- | :---- | :---- | :---- |
| **Check-In Glass Ribbon Tear** | `Crisp pressurized tempered glass ribbon shattering cleanly like a thin ice sheet, sparkling chime scatter, quick rush of wind suction` | 0.55s | Bright transient snap on contact; layer drop whoosh immediately |
| **Monolith Slam & Ramp Hinge** | `Colossal stone-and-brass monolith crashing onto dry sandstone colosseum floor, followed by heavy hydraulic metal slab locking flat into place` | 2.20s | Split crash (1.2s) from hinge clank (1.0s); low-pass below 200Hz |
| **Basin Drum Seismic Pulse** | `Single monumental resonant low desert kettle-drum strike with dry stone pit echo and subtle sub-bass floor tremor` | 1.10s | 0.95x–1.05x jitter on exact 10s heartbeat |
| **Fuel Flashwave Roll** | `Wet metallic canister puncture hiss transitioning into cascading roaring gasoline ignition whoosh chain explosions booming sequentially` | 1.80s | Chain-loop 0.15s offset hits across connected puddles |
| **Soap/Oil Slide & Shock Buzz** | `Hilarious rubbery fast slip-slide screech with bubbly wet splash, plus dry rhythmic high-voltage electrical puddle crackle` | 0.70s | Split slide foley from short 0.25s zap tick |
| **Wall Fire Gong Clang** | `Huge vintage brass industrial emergency alarm gong struck brutally with steel sledgehammer, deep booming metallic ring rattling loose debris` | 1.90s | Server-wide dramatic toy trigger; crisp 600ms transient |
| **HOT Pod Klaxon & Beacon** | `Crisp industrial brass double-blast containment horn signaling extraction open, clean modern reverb tail` | 1.50s | Ducked slightly under vo\_pods\_hot |
| **Pod Launch Low-Pass Exhale** | `Pressurized pneumatic tube seal snap immediately dropping into muffled underwater-style low-pass air whoosh shooting skyward` | 0.85s | Exact 0.6s exhale synced to Sky Tray camera whip |
| **Lock-Cracker Dial & Checkpoint** | `Precise heavy brass vault tumbler clicks escalating into clean glowing chime chord locking safely into place` | 0.55s | Pitch up \+2 semitones at 2s, 4s, 6s checkpoints |
| **Sky Tray Clamp Escrow Beam** | `Heavy armored vault clamp slamming locked followed by soaring crystalline gold ascending energy hum fading high overhead` | 1.80s | Milestone stinger on Waves 3 / 6 / 9 |
| **PA Announcer Voice Processing** | `Crisp slightly overdriven retro stadium/demolition intercom announcer voice, energetic punchy cadence, ultra-short 1–3 word barks, tight broadcast compression with subtle colosseum slapback echo` | 0.6–1.2s | Keep exact same voice profile across all 10 micro-callouts; never duck player impact punches |

## **8.8 Saved Multi-Angle 2D Concept Image Prompts (Pair \#5 — Ready for Batch Generation)**

*Note: Zero banned IP terms, zero medieval stonework, zero wooden scaffolding/wagons, zero chunky cast-iron rivets, zero text/labels.*

* **Sheet 5A \[MVP\] — colosseum\_overview.png:**

`High-angle isometric cutaway 3D game environment concept sheet of a sun-bleached brutalist sci-fi-industrial octagonal sandstone colosseum arena (#C9AE89 / #8C7860 matte sandstone stepped tiers) surrounded by a sleek dark volcanic basalt outer bulkhead ring (#23201E / #1F2228) lined with small breakable ceramic urns and glowing amber canisters. Tight central 48x48 fighting pad surrounded by 12 distinct modular stone drop-tiles revealing glowing molten orange smelter grates underneath (#FF6B1A bounce light). North and South recessed brass bank hatches glowing cyan-blue, East and West cylindrical glass-and-brass solo lift-pods glowing bright emerald green (#00FF66) with vertical sky-tethers rising toward suspended glass-bottomed sky trays hanging high on tension chains. Crisp desert daylight lighting, stylized mobile PBR materials, zero medieval castle arches, zero wooden beams, NO text, NO UI labels.`

* **Sheet 5B \[MVP\] — sunken\_monolith\_incursion\_states.png:**

`Clean 3D game architecture concept sheet on a plain flat mid-gray studio background, even lighting, showing a towering 95-stud brutalist sci-fi-industrial sandstone monolith warped by uncanny dimensional incursion collisions with a 1990s corporate office wing and a corner supermarket/suburban kitchen. Left view — Exterior Sealed/Cracking: matte stepped sandstone obelisk (#C9AE89) and dark basalt ribs (#23201E) brushed with satin gold clamps (#C89B4B) jammed crookedly with tilted glass office conference walls jutting sideways, crooked supermarket sliding glass doors at the south base archway, red fuel drums, and a shattered fluorescent skylight dome crowning the roof. Right view — Cutaway / Folded Open: eastern sandstone slab hinged flat outward revealing a carpeted corporate hallway ramp lined with teal filing cabinets, open hollow atrium showing spinning brass reactor cage and revolving sweep bar, checkered linoleum supermarket aisle corner with soap suds and dark oil drums, and a tilted tiled suburban kitchen ledge with a leather couch. Desert dust wash unifying all colliding textures, muted base tones so glowing amber weak points (#FF5E00 / #F59E0B) and crimson fuel drums (#D93829) pop clearly. Zero cast-iron rivets, NO text.`

* **Sheet 5C \[MVP\] — extraction\_pods\_hatches.png:**

`Clean orthographic 3D game prop turnaround sheet on a plain flat mid-gray studio background, even shadowless lighting. Top row — Perimeter Bank Hatch (shown OPEN glowing calm cyan-blue chevron throat vs. SEALED shut with dark red horizontal lock bar): sleek recessed octagonal dark basalt bulkhead frame (#1F2228) with brushed satin-brass beveled lip (#A07D42). Bottom row — Solo Pneumatic Lift-Pod (shown IDLE closed, ACTIVE blazing emerald-green #00FF66 beacon door open, and CONTESTED flashing amber seal ring): compact vertical cylindrical brushed-steel and curved-glass extraction capsule on dual smooth vertical guide rails with brass top collar and upward tether hook. Crisp stylized mobile PBR, NO text, NO drop shadows.`

* **Sheet 5D \[MVP / Update 1\] — sky\_tray\_obby\_kit.png:**  
* `Clean 3D modular game kit concept sheet on a plain flat mid-gray studio background, even studio lighting, four spaced sci-fi-industrial aerial infrastructure pieces. Top-left: Suspended Sky Tray platform featuring thick translucent reinforced glass floor, left side fortified gold-and-emerald brass checkpoint clamp vault cage (#F59E0B / #00FF66), right side exposed open hazard-amber loot basket (#FF9F2E), and circular center drop-hatch for diving, plus a rear brushed satin-brass winch pad with an overhead tether hook ring for Sanctuary extraction. Top-right: Sunken brass louver Rim Steam Updraft nozzle blasting a clean vertical white-ochre smoke ribbon upward. Bottom-left: Modular floating aerial obstacle segment made of horizontal bronze tension chains threaded with split-ring matte ceramic stepping discs. Bottom-right: Compact brass Lock-Cracker vault puzzle box featuring front mechanical dial, three glowing progress bars, and curved side valve crank. Crisp mobile PBR, NO text.`  
* **Sheet 5E \[MVP / Update 2\] — sanctuary\_dropdeck\_cradles.png:**

`Clean 3D game environment concept sheet on a plain flat mid-gray studio background, even lighting. Top half: Elevated Sky Sanctuary southern Drop-Deck featuring a steep downward-angled translucent glass launch ramp with glowing amber directional floor chevrons funneling toward a fragile frosted-glass amber-cracked barrier ribbon stretched across the open abyss mouth, shimmering cyan shards visible right behind the ribbon, flanked by a clean wall of three wordless minimalist safety pictogram icon tiles (NO letters, NO text), with curved sandstone/brass appraisal pedestal behind. Bottom left: Row of four cylindrical frosted-glass Rim Excavation Cradles framed in satin brass gantries (#A07D42) holding crusted stone geodes while slender cyan-white plasma chisel arms (#00E5FF) shave dust off the shells. Bottom right: Elevated overhead isometric modular floating Sky Citadel disc arranged in crisp octagonal snap-grid wings. Crisp mobile PBR, NO wood huts, NO text.`

* **Sheet 5F \[MVP\] — teardown\_chute\_dive.png:**

`Dramatic vertical cutaway 3D game concept illustration showing an open sky-plunge shaft crashing straight down through stacked mismatched dimensional incursion floors toward a bright sunlit desert colosseum far below. Upper section: floating shattered glass office conference panes and glowing amber vault clamps bursting inward toward a sleek diving obsidian-and-gold futuristic containment suit trailing bright cyan shard particles. Middle section: bright red-telegraphed swinging steel I-beam girders and strapped crimson fuel drums exploding with orange flashwaves beside falling office chairs and supermarket crates. Bottom opening: shaft bursts wide open directly over a towering 95-stud sandstone pyramid skylight crown glowing dead-center, framed far around the rim by tall glowing cyan-blue and emerald-green (#00FF66) extraction beacon pillars. Crisp stylized mobile PBR, NO text, NO UI labels.`

* **Sheet 5G \[Post-MVP Queue\] — kiln\_cistern\_incursion\_states.png:** `Clean 3D game architecture concept sheet on a plain flat mid-gray studio background, even lighting, showing a towering 100-stud brutalist sci-fi-industrial terracotta pottery kiln monolith warped by uncanny dimensional incursion collisions with a retro tiled swimming pool and a corner coin-op laundromat. Left view — Exterior Sealed/Cracking: matte stepped burnt terracotta clay chimney stacks (#8C583A / #B86B4B) and dark basalt base ribs (#23201E) brushed with satin brass valve collars (#C89B4B, flush countersunk fasteners), twin glass-door laundromat dryers jammed inside the south kiln arch, scorched copper cooling pipes (#9A5A3A), red fuel drums (#D93829), and a central 22x22 blown-glass boiler skylight dome crowning the roof. Right view — Cutaway / Folded Open: eastern terracotta heat-shield hinged flat at 28 deg revealing a wet aqua-and-cream mosaic tile slide-ramp (#4DA6A1 / #E3DAC9), open hollow flooded cistern atrium holding a spinning 3-ring enameled washer-drum and copper boiler reactor cage, checkered pool-tile alley splattered with soap foam and blown-glass detergent vats, tilted front-load washer-drum corridor with rotating lazy-susan ceramic turntables, and a turquoise cantilevered pool deck with a fiberglass diving springboard. Uniform ~20% sun-bleached desert dust wash unifying textures so amber weak points (#FF5E00 / #F59E0B), cyan glazed candy (#00E5FF), and red canisters pop clearly. NO cast-iron rivets, NO medieval brick arches, NO wooden barrels or wagons, NO text.`  
* **Sheet 5H \[Update 1+\] — cathedral\_bell\_cage\_incursion\_states.png:** `Clean 3D game architecture concept sheet on a plain flat mid-gray studio background, even lighting, showing a towering 105-stud brutalist sci-fi-industrial oxidized acoustic cathedral monolith fused crookedly with an industrial pipe foundry. Left view — Exterior Sealed/Cracking: upright verdigris-bronze lancet buttresses (#474B44 with raw bronze cracks #7D5A36), banks of tarnished-gold organ flue pipes (#A07D42 / #C89B4B, flush countersunk fasteners only), dark foundry steel gantry bracing (#2E323A), smoked stained-glass lancet windows (#2E3440 / #6B4C7A / #9A743B), taut diagonal steel zipline cables, red fuel drums (#D93829), and a central 22x22 smoked stained-glass rose skylight dome crowning the roof spire-cage. Right view — Cutaway / Folded Open: eastern verdigris louver slab hinged flat at 28 deg revealing a ribbed bronze organ-pipe ramp lined with glowing brass tuning-chimes, open hollow belfry shaft containing inverted giant casting bells around a spinning 3-ring brass chime reactor cage flanked by swinging clapper pendulums, dark grated casting-floor nave streaked with quench-oil and amber harmonic floor rings, tilted stained-glass domino bridge, and cantilevered steel choir mezzanine with a taut drum-skin trampoline. Uniform ~20% sun-bleached desert dust wash unifying textures so amber weak points (#FF5E00 / #F59E0B), cyan glass flasks (#00E5FF), and crimson drums pop clearly. NO medieval plate armor, NO cast-iron rivets, NO wooden scaffolding/wagons, NO feathered angel statues, NO text.`

# **Section 9: FINALIZED \[LOCKED v1.1\] — Megalith / Monolith Visual & Audio Master Direction**

## **9.1 Megalophobia Framing, Vertical Massing & Material Value Ladder**

* **Oppressive Upward Sightlines & 3 Vertical Bands:** Designed specifically for mobile framing from the tight 48x48 CenterPad, demanding a steep 55°–70° upward camera angle to take in the structure:  
  * **Skirt (Y=0–22):** Broad, battered, heavily stepped base. Ground-level pop-candy clustering, human-scale doorways, sliding glass entrance frames, and perimeter defense louvers. Provides immediate physical cover and tactile smash-gratification within the first 3 seconds of touchdown.  
  * **Mid-Belt (Y=22–58):** Cantilevered architectural clash. Folded sandstone slabs acting as 28° ramps, jutting corporate office wings, exterior catwalks, and exposed Atrium machinery. Houses spinning reactor tumblers, counterweight slabs, and steam riser pipes that reward upward vertical progression.  
  * **Crown (Y=58–95+):** Apex roof skylight bullseye, looming silhouette framing against the sky, overhead tension chains, and faint heat-mirage shimmer. Primary target for METEOR DIVE bullseye plunges and long-range Hold-to-ADS SPIT sharpshooting.  
* **Human-Scale Anchor Trick:** Sells colossal monumentality without blowing polygon budgets by contrasting recognizable real-world props directly against 20-foot monolith ribs: normal-sized grocery shopping carts jammed into giant sandstone archways, standard office desks split by monolithic ceramic struts, and familiar filing cabinets dangling from gargantuan bronze cranes.  
* **Value & Saturation Discipline:** A uniform \~20% sun-bleached desert dust wash covers all primary surfaces (\#C9AE89 sandstone R: 0.90, \#23201E basalt R: 0.85, \#B8AE9E dusty corporate beige, \#9A9288 checkered linoleum). Keeping environmental backgrounds low-contrast and desaturated guarantees high-saturation gameplay signifiers pop instantly on 4-inch mobile displays: weak-point blisters (\#FF5E00 / \#F59E0B), breakable glass candy (\#00E5FF), explosive Fuel Drums (\#D93829), and extraction beacon sky-pillars (\#00FF66).

## **9.2 Macro Integrity Damage States (100% \-\> 0% Visual & Audio Progression)**

| Integrity State | Visual & Structural Manifestation (Muted-Safe) | Audio Landscape & Mix Shift |
| :---- | :---- | :---- |
| **Intact (100%–75%)** | Clean brutalist silhouette, flush ceramic/sandstone slabs, lazy 2.0s amber seam pulse along structural struts, subtle desert dust motes drifting from upper ledges. | Subtle hollow desert wind whistling through ventilation louvers layered with low-frequency brass resonance (`sfx_mono_idle_hum.wav`, \-22 dB). |
| **Breached / Hinged Open (74%–40%)** | Outer blast slabs hydraulically hinge outward at 28° into climbable ramps, continuous dust curtains cascade down interior elevator shafts, warm \#FFB703 core glow spills across the Atrium floor, corporate office fluorescents flicker erratically. | Rhythmic metallic stress ticks, distant tumbling glass tinkles, Atrium core turbine hum escalates in presence (+4 dB warmth), echoing industrial creaks. |
| **Critical Failure (39%–1%)** | Structural fissure seams transition from amber to rapid pulsing crimson (\#FF3D2E, 0.6s pulse), heavy masonry dust sheets drop continuously, hanging I-beams sway violently, Reactor Cage spins at 2.0x velocity emitting electric arc flashes. | Groaning metal stress creaks, snapping cable pings, high-pitched rising turbine whine (`sfx_mono_crit_strain.wav`), audible heartbeat throbs. |
| **0% Macro Collapse & Pinata Burst** | 0.45s blinding white-gold core inhale flash (all outer strut lights dim for stark contrast) \-\> 0.08s full-screen hit-stop \-\> Crown skylight blowout, 40-stud expanding ochre/amber dust dome, massive fountain shower of Alloy Shards, Cores, and Geodes cascading across the CenterPad. | 0.35s sub-bass vacuum suck \-\> thunderous stone-and-bronze gong detonation \-\> 2.5s echoing rubble avalanche roar (`sfx_mono_collapse_symphony.wav`). |

## **9.3 Surface Blister Thermal Shift Cycle (\~25–30s Regeneration)**

* **Muted-Safe Visual Telegraph:** A 2.0s synchronized blinking warning sweeps across all active surface plates \-\> heavy brass louvers snap shut, venting thick plumes of white quench steam (\#EDEAE1) \-\> a rolling wave of warm-amber heat-crawl particles sweeps across previously solid armor panels \-\> fresh recessed amber weak-point blisters pop open with a 0.4s iris-expansion and a 1.5s bright Highlight pulse. Rivals see exactly where to attack without audio cues.  
* **Layered SFX Stems:** Synchronized clockwork warning tick (`sfx_shift_warn.wav`) \-\> heavy hydraulic guillotine slam \+ pressurized quench steam hiss (`sfx_shutter_quench.wav`) \-\> bright crystalline blister blossom chime (`sfx_blister_open.wav`).

## **9.4 All 5 Universal Vault Counter-Attacks**

| Counter-Attack | Muted-Safe Telegraph & Visuals | Gameplay Mechanics | Layered SFX Stems |
| :---- | :---- | :---- | :---- |
| **Directional Steam Blow-Offs** | 0.5s pale-orange louver strobe \+ flat ground projection cone. | Pressurized 18-stud horizontal windblast knocking climbers off ledges. | Mechanical valve click \+ sharp rising kettle shriek \+ loud pneumatic blast whoosh. |
| **10s Basin Drum Seismic Wave** | 0.4s contracting amber CenterPad ring pulsing toward center. | Expanding 32-stud/s concentric shock ring; jump or SLIP timing grants \+0.15 (+15%) free HEAT on 0.00–1.00 normalized gauge. | Deep desert kettle-drum strike \+ resonant stone pit echo \+ sub-bass 55Hz floor thump. |
| **Rotational Collar Buck** | Upper bronze belt locks rigid, golden spark ring races around the seam. | Sudden 30° CFrame snap of catwalk ledges flinging unbraced climbers outward. | Heavy ratcheted spring wind-up \+ abrupt hydraulic clamp clunk. |
| **Molten Slag Lobbers** | 1.0s shrinking crimson target circles projected on floor plates. | Arcing glowing slag bombs; Hold-to-ADS SPIT projectile intercept returns to sender. | Deep mortar tube pop \+ falling aerodynamic whistle \+ wet molten rock sizzle. |
| **Pinch-Clamp Aperture Doors** | 0.6s amber-red frame perimeter strobe. | Hydraulic door leaves slam shut for 1.8s; catches players in a comic ragdoll pinch. | Whining servo motor \+ heavy iron bulkhead slam \+ hollow metallic rebound bonk. |

## **9.5 Destructible Prop Feedback Ladder (Tier A / B / C / D Signatures)**

| Tier & Role | Target Props & Health | Visual Read & Debris Rules | Audio Foley Profile |
| :---- | :---- | :---- | :---- |
| **Tier A: Instant-Pop ("Rage-Room Candy")** | Glass conference panes, ceramic urns, clay tablets, coffee mugs, soda pyramids (1 hit). | Instant radial particle burst, zero loose physics rubble slots consumed, instant loot scatter. | Crisp high-frequency glass shattering, brittle pottery pop, soda can tinny rattle, delicate chime glint. |
| **Tier B: Structural Crunch** | Folding sandstone slabs, louver panels, brittle drywall, skylight dome panes (2–4 hits). | 3-stage fracture decal overlays, localized masonry dust puff, hinges drop flat into ramps. | Heavy stone cracking crunch, tearing metal reinforcement groans, solid slab hinge clank. |
| **Tier C: Chain-Reaction Toys** | Fuel Drums (2-stage flashwave), Steam Riser Pipes (32-stud jump), Counterweight Slabs, Domino Pillars, Couch Trampolines. | Downhill iridescent liquid puddles, expanding 14-stud red blast rings, billowing foam suds, dynamic cable snaps. | Staggered 0.15s WHOOSH-BOOM-BOOM flashwave, high-pressure steam siren, massive stone domino thuds, springy boing. |
| **Tier D: Skill-Locks & Heavy Plinths** | Cantilever High Pins (ADS SPIT), Sequence Chain-Locks (1-2-3), Seismic Plinths (Dive-Slam), Revolving Sweep Bar, Resonator Seal. | Glowing golden target brackets, ascending numbered indicator rings, SLIP reflect deflection sparks, jam-pin spark spray. | Ascending musical bell tones on sequence hits, heavy stone lock clunk, metallic friction screech when sweep bar halts. |

## **9.6 All 6 Incursion Monoliths \+ Gold Coating Event — Visual & Audio Signature Matrix**

| Monolith | Material & Color Code | Signature Landmark | Ambient Audio Bed | Destruction & Collapse Accent |
| :---- | :---- | :---- | :---- | :---- |
| **\#1 The Sunken Monolith \[MVP\]** | Sandstone \#C9AE89, basalt \#23201E, beige office drywall, checkerboard tile. | Pharaoh's Check-In, Aisle 4: Soap & Oil, Copier Ramp, Glass Conference Tunnel, Atrium Core & Fire Gong, Half-Kitchen Overlook, Boardroom Skylight Crown. | Hollow desert wind whistling through glass slits, buzzing fluorescent ballasts. | Cascading office glass showers, tumbling filing cabinets, bronze bell collapse gong. |
| **\#2 The Kiln-Cistern \[Post-MVP\]** | Burnt terracotta \#8C583A/\#B86B4B, celadon ceramic \#7FA69D, retro mosaic tile \#4DA6A1/\#E3DAC9, scorched copper \#9A5A3A, blown glass \#D8E4E0. | Coin-Slot Arch, Wash-Cycle Alley, Tile-Chute Ramp, Drying-Drum Gallery, Kiln-Boiler Core, Diving-Board Mezzanine, Twin Kiln-Chimney Crown. | Bubbling water drainage gurgle, muffled kiln fire roar, hollow pottery echoes. | Massive pottery shattering clatter, pressurized steam geyser bursts, splashing tile collapses. |
| **\#3 Cathedral Bell-Cage \[Update 1+\]** | Verdigris bronze \#474B44, raw bronze cracks \#7D5A36, tarnished gold/brass pipes \#A07D42/\#C89B4B, smoked stained glass \#2E3440/\#6B4C7A/\#9A743B, foundry steel \#2E323A. | Foundry Vestibule, Quench-Pipe Nave, Organ-Pipe Ramp, Stained-Glass Clerestory, Bell-Foundry Belfry Core, Choir-Gantry Mezzanine, Rose-Window Belfry Crown. | Eerie detuned pipe-organ wind chord, distant brass chime resonance, condenser hiss. | Acoustic flask & stained-glass harmonica shatters, swinging clapper clang, monumental bronze bell toll, cascading organ-pipe avalanche. |
| **\#4 Leviathan Rib-Vault \[Update 1+\]** | Bleached bone-limestone \#EAE4D8, taut bronze cables, glowing amber resin sacs. | Curved architectural ribcage arches, spinal column lifts, amber resin vats. | Creaking tension cables, hollow bone-wind howl, bubbling viscous resin hum. | Snapping stone rib cracks, bursting resin sacs with wet suction pops, heavy chalk falls. |
| **\#5 Orbital Drop-Tower \[Map 2/U3+\]** | Industrial gunmetal \#2E323A, hazard yellow \#F5C400 striping, grated steel. | Gantry crane arms, radial wind tunnel turbines, glass control pods. | Screaming jet-turbine wind tunnels, rhythmic relay telemetry beeps, gantry hum. | Heavy structural steel shearing screeches, falling plexiglass crates, explosive gantry collapses. |
| **\#6 Inverted Reliquary \[Map 3/U3+\]** | Charred basalt \#1D1824, mirror gold \#E6C36A, rift violet glass \#8A2BE2. | Concentric counter-rotating astrolabe rings, floating mirror monoliths, rift tears. | Reversed clockwork clicks, eerie celestial glass drones, warping gravity rumbles. | Shattering rift mirrors, celestial bell chord cascades, deep spatial distortion implosions. |
| **Gold Coating Event Modifier** | Mirror-gold foil cladding \#E6C36A (R: 0.20, M: 0.95) coating any active Monolith. | All exterior slabs and structural ribs gleam with polished royal gold filigree. | Shimmering metallic chime wind, resonant harmonic brass bed layered on all audio. | Cascading showers of gleaming gold confetti dust, bright alloy crack chimes on every smash. |

## **9.7 Copy-Paste AI Audio Generation Prompt Sheet (Megalith — Scratch Prototypes Only)**

| Audio Event | ElevenLabs / Audioscape Text Prompt | Length | Layering / Jitter Notes |
| :---- | :---- | :---- | :---- |
| **Megalith Idle Hum & Wind** | `Eerie hollow desert wind whistling through narrow stone slits, distant deep subterranean brass drone, subtle electrical buzz, seamless loop` | 3.00s | Master interior loop (-22 dB); high-pass above 80Hz for mobile speakers |
| **Critical Structural Strain** | `Massive architectural stone slabs groaning under extreme tectonic weight, snapping heavy steel cables, high-pitched mechanical resonance, studio clean` | 1.40s | Play on 39%–1% macro integrity; pitch jitter 0.94x–1.06x |
| **0% Macro Collapse Symphony** | `Sub-bass air vacuum inhale, erupting into titanic crumbling sandstone pyramid explosion, thunderous bronze gong reverberation, cascading rock avalanche` | 2.80s | Hard mix ducking (-8 dB) across ambient buses during explosion transient |
| **Thermal Shift Shutter Quench** | `Heavy mechanical hydraulic iron shutters slamming shut in rapid sequence, violent pressurized steam blast release, delicate crystal chime bloom` | 1.10s | Split hydraulic slam (0.4s) from steam quench hiss (0.7s) |
| **Molten Slag Mortar Pop** | `Deep mechanical mortar tube thump launch, falling artillery shell whistle, heavy wet lava splash impact on hard sandstone` | 1.20s | Separate launch thump from ground impact sizzle |
| **Pinch-Clamp Gate Slam** | `High-torque industrial servo whine, sudden brutal steel blast door slam, followed by hollow comedic metallic rattle reverberation` | 0.75s | Dry close mic; punchy transient cutting through player combat |
| **Rage-Room Candy Shatter Pack** | `Crisp thin tempered glass window pane shattering violently, brittle clay pot snap, tinny aluminum soda cans crumpling, clean close foley` | 0.40s | Rapid pitch jitter (0.88x–1.12x) for high-frequency smash chains |
| **Sequence Chain-Lock Chimes** | `Pristine tuned solid bronze bell strikes ascending in clean musical major chord intervals, heavy mechanical ratchet click finish` | 0.60s | Pitch up exactly \+2 semitones on hits \#1, \#2, and \#3 |
| **Kiln-Cistern Draft & Drain** | `Hollow terracotta kiln chimney wind draft layered with muffled ceramic pool drainage gurgle, distant furnace rumble, subtle coin-washer hum, seamless loop` | 3.00s | Master interior bed (-22 dB); high-pass above 80Hz |
| **Glazed Jar Avalanche** | `Dozens of thin crackle-glazed ceramic pottery jars crashing and bursting cleanly across wet mosaic tile, crisp high-frequency porcelain tinkle scatter` | 0.75s | Pitch jitter 0.88x–1.12x on Tier A smash chains |
| **Washer Drum Spin & Pop** | `Heavy front-loading commercial laundromat metal drum clunking into rapid spin, tempered circular glass door pop, bouncing metal rattle` | 0.90s | Split glass pop (0.25s) from spinning rumble (0.65s) |
| **Kiln Stamp Piston Thud** | `Pneumatic ceramic factory press hammer slamming wet clay down hard on tiled floor, sharp piston hiss release, hollow stone rebound` | 0.60s | Trigger 0.4s vermilion warning tick prior to thud |
| **Boiler Pressure Gong** | `Thick industrial brass boiler dome struck hard with mallet, booming resonant hollow ring venting high-pressure steam hiss tail` | 1.80s | Bonus Basin Drum toy trigger; crisp 500ms transient |
| **Fiberglass Springboard Twang** | `Wet retro swimming pool diving board flexing deep and snapping upward with comedic springy fiberglass twang and splash droplets` | 0.55s | Pitch up slightly for higher launch velocity |
| **Cathedral Bell-Cage Organ Bed** | `Eerie hollow wind blowing across distant detuned brass pipe organ flues inside a giant steel foundry cavern, subtle distant bronze chime resonance, seamless loop` | 3.00s | Master interior bed (-22 dB); high-pass above 90Hz |
| **Acoustic Flask & Stained-Glass Shatter** | `Thin blown-glass resonance vial bursting with ringing musical harmonica ping layered with heavy smoked stained-glass shard cascade, clean studio foley` | 0.65s | Pitch jitter 0.88x–1.12x on Tier A smash chains |
| **Clapper Pendulum Whoosh & Clang** | `Massive heavy bronze bell-striker beam sweeping rapidly through cavern air with deep metallic whoosh, ending in thunderous hollow casting-bell clang` | 1.10s | Split swing Doppler pass from impact clang |
| **Rolling Sound-Ring Harmonic Wave** | `Pulsing resonant brass singing-bowl shockwave sweeping low across stone floor, warm harmonic ring crescendoing cleanly, dry tail` | 0.85s | Sync pitch crest to player jump/SLIP window |
| **Zipline Cable Zip & Snap** | `Fast taut steel industrial cable pulley zip whine accelerating smoothly, sharp metallic brake clunk dismount, crisp close mic` | 0.75s | Layer high-pass wind hiss; pitch up slightly with speed |
| **Bell-Cage Collapse Pipe Avalanche** | `Giant cathedral stained-glass rose dome exploding in shimmering glass harmonica shards, monumental low bronze bell toll, cascading hollow metal organ pipes crashing down` | 2.40s | Hard mix duck (-8 dB) on ambient buses during toll transient |

# **Section 10: FINALIZED \[LOCKED v1.1\] — Complete Action Choreography, Diving, Extraction, Obby & Audio Mix Direction**

## **10.1 The 3 Vertical Drop Actions — Instant Readability Split**

| Drop Action | Origin \-\> Destination & Timing | Pose, Silhouette & Camera Feel | Landing Ring & Crater FX | Audio Pitch / Curve |
| :---- | :---- | :---- | :---- | :---- |
| **1\. Tear-Down Chute Breach Dive** | Sanctuary Drop-Deck \-\> Arena Pit (5–7s / Target: 6.0s); round-start entry only. | Aerodynamic forward plunge, camera pulls back (FOV 68°-\>78°), pet surfs alongside, glowing entry ring. | Tier-dependent: Bronze/Silver/Gold dust torus \+ radial candy-shatter shockwave. | Rising wind shear \+ ascending node chimes (+1 semitone/hit) \-\> brass touchdown boom. |
| **2\. METEOR DIVE** | Next Monolith Crown or Overpressurized Piñata below (\~1.4s); mid-wave return. | Aerodynamic cannonball tuck, arms clamped, hard-light wings fully flared white-gold, straight down. | 16-stud \-\> 18-stud w/ Hot Launch Still Hot Re-Entry Perk (+15% move speed, 2.0s shield, \+0.20 starter HEAT) radial dust crater \+ blazing re-entry atmospheric scorch ring. | Screaming jet burn whistle \-\> apocalyptic seismic sub-bass slam below 40Hz. |
| **3\. Airborne HEAVY Dive-Slam** | In-pit combat jump / ledge \-\> floor/slab (-95 Y max, 0.35–0.55s). | Overhead tentacle clamp, body curled downward, thruster ignition pulse, rapid linear descent. | 14-stud shockwave ring (20-stud w/ SeismicBoots; 6-stud dense core fracture decal) \+ radial amber spark burst \+ 0.04s hit-stop. | Short spool rev \-\> violent anvil hammer strike \+ dry gravel crunch. |

## **10.2 Tear-Down Chute Breach Dive — 3-Beat Choreography, Rotating Skins & Drop Charge**

* **Beat-by-Beat Choreography:**  
  * **Beat 0 — Check-In Ribbon Tear (0.0s):** Sprinting down the \-22° glass ramp shatters the frosted glass ribbon tape into sparkling confetti that vacuums into the belly. Voiced stamp: **"BREAK. BAG. BAIL."** (brass bell-clang hit).  
  * **Beat 1 — Crash & Swell (0.0–2.0s):** Speed stretch (FOV expands 68° \-\> 78°). Tapping glass conference panes and amber clamps feeds shards directly into the suit belly, visibly swelling it. Each successful tap pitches up \+1 semitone (up to \+10 cap). Voiced stamp: **"SMASH IT\!"**  
  * **Beat 2 — Dodge & Boom (2.0–4.5s):** Weave laterally past red-telegraphed swinging I-beams (Doppler whoosh). Tapping strapped crimson Fuel Drums triggers a lateral chain explosion clearing floor tiers for bonus shards. Voiced stamp: **"DODGE RED\!"**  
  * **Beat 3 — Chute Burst & Target Lock (4.5–6.0s):** The chute walls tear away, exposing the full open colosseum below with the glowing Monolith Skylight Crown dead-center and tall Cyan Hatch and Emerald Pod beacons along the rim. Steer target ring onto Skylight for bullseye crater. Voiced stamp: **"DROP IN\!"**  
  * **Companion Pet Ride-Along Swagger:** Equipped pets surf right alongside their owners during the dive: King Nibbles clings tightly to your shoulder guard with his bottle-cap crown wobbling; Sir Chalk strikes exaggerated double-bicep freefall poses in mid-air.

### **3 Rotating Chute Skins (Runs 2+):**

| Chute Skin | Shaft Walls & Hazards | Falling Props & Breakables | Signature Audio Texture |
| :---- | :---- | :---- | :---- |
| **Corporate Elevator Shaft** | Scorched steel guide rails, severed tension cables, flickering floor indicator dials. | Tempered glass conference panes, CRT monitors, flying ergonomic chairs, fluorescent tubes. | High-speed elevator cable whine, fluorescent electrical hum, cascading glass shatters. |
| **Supermarket Loading Bay** | Industrial yellow-black hazard girders, rolling conveyor tracks, hydraulic lift scissor-arms. | Towering soda pyramid tiers, rolling wooden crates, fluorescent supermarket signs. | Tinny soda can clatter, clanking conveyor rollers, resonant metallic barrel thuds. |
| **Sandstone Furnace Funnel** | Carved brutalist sandstone flues, glowing brass louver baffles, bubbling magma vents. | Brittle ceramic urn clusters, floating sandstone tiles, molten slag globules. | Roaring chimney updraft howl, hollow terracotta pops, deep furnace drone. |

### **Drop Charge Touchdown Tiers:**

| Tier & Nodes | Visual Aura & Shimmer | Crater FX & Touchdown Payoff | Boot-Trail & Audio Sting |
| :---- | :---- | :---- | :---- |
| **Passive (0–2 nodes)** | Baseline suit finish, zero glow. | Standard clean landing dust puff (4-stud radius). | Zero trail; standard footstep impact. |
| **Bronze (3–5 nodes)** | Subtle warm amber rim pulse on armor seams. | 8-stud dust ring; \+15% swing speed, \+0.10 (+10%) starter HEAT for 10s. | Faint amber sparks from heel rollers (10s); warm brass chime sting. |
| **Silver (6–9 nodes)** | Crackling amber arc wisps wrapping torso and limbs. | 12-stud crater shockwave; \+20% move speed, \+25% prop smash dmg, 1 pre-loaded rubble shot for 12s. | Amber friction ribbon trail (12s); resonant two-tone bell chord. |
| **Gold (10+ & Bullseye)** | Blazing white-gold shimmering aura halo (zero red hits). | 18-stud shockwave popping all nearby candy props \+ non-lethal pushback; \+30% move & swing speed, \+0.25 (+25%) starter HEAT for 15s. | White-gold comet flame trails (15s); triumphant harmonic orchestra brass sting. |

## **10.3 Complete Non-Suit Action Choreography, VFX & Layered SFX Matrix**

| System / Action | Visual Cues & Muted Read | Choreography & Timing | Layered SFX Stems |
| :---- | :---- | :---- | :---- |
| **Rim Bank Hatch Deposit** | Cyan chevron throat pulses; accepted: golden vacuum swirl; rejected (Keystone/Geode/Rift): red X flash \+ bounce. | Instant touch deposit (100% Alloy, 60% Cores); rejected items rebound 4 studs with a clear bounce trajectory. | Pneumatic vacuum whoosh \+ cash register chime; reject: harsh low-buzz buzzer \+ hollow tin ping. |
| **Solo HOT Lift-Pod Sequence (Cold Bail vs. Hot Launch)** | Cold Bail (0.40–0.64 HEAT): muted amber-emerald ring; Hot Launch (\>= 0.65 HEAT): \#00FF66 sky pillar beacon \+ gold spark rim; COLD CORE (\<0.40 Heat): red lock ring; CONTESTED: flashing amber ring; Sealing: rising white circular arc. | Enter pod \-\> 2.0s sealing timer (1.4s QuickSeal) \-\> door snaps shut \-\> 0.6s low-pass exhale launch shooting skyward. Pods always route to your Sky Tray first. | Pressurized pod seal click \+ rising turbine klaxon (vo\_pods\_hot) \-\> 0.6s pneumatic low-pass exhale whoosh. |
| **Abyss Fall & Steam Geyser** | Falling below Y \<= \-28 triggers a blinding white-ochre steam column centered over the abyss slot. | Player suffers 35 damage, spills 65% unbanked Cores/Geodes/Relics/items (50% Alloy Shards) onto the nearest solid rim slab, and rockets 45 studs upward on a 2.0s geyser plume. | Deep abyss wind howl \-\> sudden high-pressure boiler geyser shriek \+ metallic landing clatter. |
| **Sky Tray Escrow Systems** | Rear Brass Winch Pad (2.2s hold \-\> 2.4s cooling ascent \+ reverse de-merge \-\> Sanctuary); Clamp locks every 3rd Hot Launch (\>= 0.65) w/ vertical gold beam; Hawk Dive-Reticle sightlines through glass floor; 22s shield bar ticking down; 25s floor-vent amber strobe. | Every 3rd hot return locks banked loot permanently; lingering over 25s triggers pneumatic floor-vent eject back to pit. | Ascending crystalline gold lock hum \+ heavy vault clamp slam; warning buzzer on idle vent eject. |
| **Rim Updraft Ride & Snipe \[U1\]** | Vertical white-ochre smoke plume; 3.5s ascending trail; red lock light when max 2 climbers exceeded. | 3.5s linear ride to Sky-Obby (unattended rival Trays only; stolen parcel drops back into Pit for HOT Pod manhunt); explicitly snipeable mid-air by ground rivals via Hold-to-ADS SPIT (pops climber into tumble). | Continuous pressurized steam hiss loop; mid-air snipe hit triggers sharp bullet-crack ricochet. |
| **Sky-Obby & Lock-Cracker \[U1\]** | Ceramic stepping discs flash vermilion 0.6s before drop; Lock-Cracker: 3 progress bars shift amber \-\> \#00FF66. | 12–15s platforming run; 6s Lock-Cracker puzzle locks checkpoints permanently at 2s and 4s (+2 semitones per tier); stolen parcel triggers loud heavy pit drop & manhunt until 1:25–2:00 Pods. | Cracking ceramic snap \+ tumbling gravel; Lock-Cracker brass dial clicks escalating to harmonic bell chime. |
| **Sanctuary Cradle & Hatch** | Slender cyan-white plasma chisel arms shave stone dust; timer ring ticks down; emerald pop when ready. | Frosted glass tube incubates Geodes; cracking reveals Anomaly companion with squash-and-stretch pop. | Spatial plasma chisel buzz (\<12 studs) \+ ceramic pop crack \+ species unlock fanfare. |
| **Keystone Surge Reset** | 20-stud expanding white-gold floor wave radiating from carrier. | Instantly resets all active mobility cooldowns and flares wing-petals white-hot. | High-frequency crystal chime sweep \+ deep sub-bass reactor heartbeat pulse. |
| **Kill Siphon & Perk Strip** | Cyan siphon ribbon snaps to victor (+25 HP); soft glowing micro-perk pill disc pops on touch. | Instant 2.0s speed snap swirl on elimination; zero-dim pill pick granting temporary passive buff. | Crisp glass gem absorb ping \+ satisfying pill capsule snap click. |

## **10.4 Master Audio Mix Architecture, 5-Tier Bus Priority & Mobile Speaker Safety**

| Bus & Name | Target Offset | Max Voices | RollOff & Attenuation | Sidechain Ducking | Mobile Speaker Safety |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Bus 1: PA & Milestones** | 0 dB (Master) | 2 concurrent | Non-spatial (2D UI) | Ducks Bus 4 & 5 by \-6 dB | Tight compression, bandpass 250Hz–7kHz |
| **Bus 2: Combat Counterplay** | \-1 dB | 4 concurrent | InverseTapered, 12–70 studs | Ducks Bus 4 & 5 by \-4 dB | Crisp 2.5kHz–5kHz transient emphasis |
| **Bus 3: Hero & Loot** | \-3 dB | 6 concurrent | InverseTapered, 8–45 studs | Priority over world foley | High-pass above 100Hz on footstep whirs |
| **Bus 4: World & Megalith** | \-7 dB | 6 concurrent | InverseTapered, 18–140 studs | Ducked by Bus 1 & Bus 2 | Strict high-pass 90Hz; clean mono sub \<80Hz |
| **Bus 5: Ambient Beds** | \-16 to \-22 dB | 4 concurrent | Linear, 10–65 studs | Hard ducked (-8 dB) on collapse | High-pass 110Hz; prevents phone speaker buzz |

## **10.5 Copy-Paste AI Audio Generation Prompt Sheet (Diving & Actions — Scratch Prototypes Only)**

| Audio Event | ElevenLabs / Audioscape Text Prompt | Length | Layering / Jitter Notes |
| :---- | :---- | :---- | :---- |
| **Tear-Down Chute Wind** | `Rushing high-speed aerodynamic wind shear plunging down an industrial metal shaft, Doppler air whooshes, resonant hollow resonance` | 2.50s | Looping dive bed; layer node chimes over top |
| **Drop Charge Gold Chord** | `Triumphant soaring brass horn fanfare chord layered with crystalline gold bell shimmer, explosive kinetic shockwave ground boom` | 1.80s | Triggers on Gold-tier touchdown bullseye |
| **Airborne Dive-Slam Impact** | `Short jet thruster burst spool followed by brutal heavy iron anvil slam into stone floor, dry masonry gravel scatter` | 0.65s | Crisp combat transient; jitter 0.95x–1.05x |
| **Elevator Chute Accent** | `Fast spinning elevator cable whir with sudden fluorescent light bulb pop, electrical breaker zap, descending metal rattle` | 0.70s | Play on Beat 1 pass in Corporate chute skin |
| **Bank Hatch Reject Buzzer** | `Harsh industrial low-frequency electronic error buzzer followed by hollow springy metal canister ricochet clank` | 0.45s | Unmistakable negative audio cue on invalid banking |
| **Abyss Geyser Launch** | `Sudden explosive pressurized volcanic steam boiler eruption, screaming vertical geyser whistle whoosh launching player skyward` | 1.60s | Rising pitch curve matching 45-stud launch trajectory |
| **Sky Tray Vent Eject** | `Rapid warning buzzer beep followed by massive pneumatic air compression blast firing from steel floor grating` | 0.80s | Triggers after 25s camping on Sky Tray |
| **Rim Updraft Ride Loop** | `Smooth continuous high-velocity pressurized warm air column hiss with airy flute harmonic overtones, clean loop` | 2.00s | Seamless 3.5s ride loop; cuts cleanly on dismount |
| **Geode Plasma Chisel Loop** | `Close high-tech laser chisel buzzing softly against stone, delicate electric sizzle, rhythmic micro-clicks, quiet laboratory foley` | 1.50s | Attenuated within 12 studs of Sanctuary Cradles |
| **Kill Siphon & Perk Click** | `Bright vacuum fluid intake snap followed by crisp delicate plastic medicine capsule pill snap click, studio clean` | 0.35s | Instant dopamine sound; pitch jitter 0.98x–1.02x |
| **Overpressurized Seam Hiss** | `Pressurized industrial steel boiler seams leaking erratic high-pitched steam bursts, subtle rising metallic whine, tense warning pulse, clean studio foley` | 1.20s | Seamless loop on Overpressurized state; high-pass 150Hz on mobile |
| **Hawk Dive-Reticle Lock Ping** | `Crisp subtle tactical brass radar lock-on ping paired with low warm resonant chime, clean dry UI cue` | 0.35s | Plays once per reticle lock inside Sky Tray glass floor view |
| **Rear Brass Winch Crane Lock & Ascent** | `Heavy solid brass crane ring latching onto steel mount, cargo grate slamming shut, clean soaring cooling steam cable lift hum rising smoothly` | 1.60s | Split 0.6s latch/slam from 1.0s cooling ascent |
| **Reverse Symbiote De-Merge Sigh** | `Soft pneumatic containment visor unsealing, smooth liquid metal retracting cleanly into metal hub, gentle cooling white steam sigh, warm relief chime` | 0.80s | Exact soft acoustic inverse of 0.65s Suit-Up Merge; leads into vo\_clean\_getaway |

# **Section 11: Next Milestone Queue**

* **\[DONE — v1.5 One-Job-Per-Lift, Overpressurized Piñata & Rear Brass Winch Sync, Dec 30, 2026\]:** Synced BREAKLINE\_GDD\_v3 v3.4 & GEMINI v3.4 (combat-only DropTiles w/ solid CenterPad/rim, 0.40 Cold Bail vs. 0.65 Hot Launch, mandatory Overpressurized Piñata \+ Hawk Dive-Reticle, flipped Still Hot Re-Entry Perk, Rear Brass Winch 2.2s hold / 2.4s cooling ascent \+ 0.80s reverse de-merge, pirate-only Updrafts \+ stolen-parcel manhunt, Sheet 5D winch detail, Items \#15–\#16 in Sec 4.8, and 4 scratch audio prompts in Sec 10.5). All 25 concept sheets ready for Pass 1 batch generation.  
* **\[DONE — v1.4 Final Pre-Production Sync & Monolith \#3 Locked, Dec 30, 2026\]:** Fixed Section 8.4 Row 1/2 swap, fixed Section 8.8 Sheet 5F/5G prompt split, removed duplicate Section 9.7 table, synced Monolith \#1 landmarks, synced GDD v3.3 Audio Bus & Highlight rules, locked **Monolith \#3: Cathedral Bell-Cage** \[Update 1+ / Mutated\], added Sheet 5H \+ 6 scratch audio prompts. Monolith design phase CLOSED (\#1–\#3 deep-dives locked; \#4–\#6 remain concept-locked & parked Post-MVP).  
* **\[DONE — v1.3 Full Sync & Monolith \#2 Deep-Dive Locked, Dec 30, 2026\]:** Synced BREAKLINE\_GDD\_v3 v3.2 & GEMINI v3.2 (normalized \+0.15 Basin Drum HEAT, Mini-Geodes cleanup, LIGHT Beat 3 wording, HEAVY Sleek/Bloated wing split, FUSE BLOWN 65%/50% drop split, max 31 Highlight cap), locked full 7-landmark deep-dive for **Monolith \#2: The Kiln-Cistern** \[Post-MVP Queue\], added Sheet 5G concept prompt, and added 6 Monolith \#2 scratch audio prompts.  
* **\[DONE — v1.2 Cleaned & Reorganized, Dec 30, 2026\]:** Moved orphaned Sheet 5F prompt into Section 8.8, reordered Pair \#2 (Section 5\) before Pair \#3 (Section 6), updated stale pre-lock prompt notes, and synced Pressure-Pop spill count (1–2/threshold), Dive-Slam radius (14/20 studs), and Drop Charge HEAT decimals w/ BREAKLINE\_GDD\_v3 v3.1 & GameConfig.luau.  
* **\[DONE — Synced to v3.1, Dec 29, 2026\]:** Synced `BREAKLINE_GDD_v3` & `GEMINI.md` constants (Hold-to-ADS SPIT, Tear-Down Chute \+ Drop Charge, 10 recurring voiced PA micro-callouts, Incursion Monolith \#1 landmarks, 2-stage Fuel/Oil/Soap/Shock chemistry, and single-pit lock with Sector March parked post-launch).  
* **Monolith Design Status:** **DONE for Pre-Production** — \#1 Sunken Monolith (Easy–Medium, MVP), \#2 Kiln-Cistern (Medium, Post-MVP Queue), and \#3 Cathedral Bell-Cage (Medium–Hard, Update 1+) are fully deep-dive locked. \#4 Leviathan Rib-Vault, \#5 Orbital Drop-Tower, and \#6 Inverted Reliquary remain concept-locked & parked until Updates 1–3+.  
* Batch 2D Concept Sheet Generation (25 sheets into assets/concepts/, organized for 10-image turn cap — READY TO GENERATE NOW):  
  * Pass 1 — MVP Characters, Anomalies, Loot & Enemies (10 sheets): 1A, 1B, 1C, 2A, 2B, 2C, 3A, 3B, 3C, 4A.  
  * Pass 2 — MVP Environment, Monolith \#1, Extraction & Tear-Down Chute (6 sheets): 5A, 5B, 5C, 5D, 5E, 5F.  
  * Pass 3 — Post-MVP Updates 1–3+ (9 sheets): 1D, 2D, 2E, 4B, 4C, 4D, 4E, 5G, 5H.  
* Meshy Image-to-3D solid meshes (from Pass 1 sheets) \-\> Roblox Studio greybox & 3D plug-in verification build in Breakline.rbxlx via Google Antigravity \+ Roblox Studio MCP.