# Preprint X: Embodied Combat Choreography, Orbital Swarm Dynamics, and the Abyssal Underworld ("Zero-Light / Zero-Sanity" Descent) in `Harbor-Lantern-Pocket-World` & `RI-Haunted-Township` v2.0

**Authors:** Borealis Architecture Note  
**Date:** December 2026  
**Target Codebases:** `Borealiscodes/Harbor-Lantern-Pocket-World` (`commit 939298f` $\rightarrow$ v1.3) $\rightarrow$ `Borealiscodes/RI-Haunted-Township` (v2.0.0)  
**Architectural Lineage:** *Legacy of Kain: Soul Reaver* (Spectral Shift), *Castlevania* (Whip-Flail Kinematics), `verlet_canopy.js` (Harmonic Bells), `bullet_hell_arena.js` (Evolved CA Mandalas)  
**Keywords:** 3-Hit Chain-Lantern Combo, Articulated Character Silhouette, Orbital Kryll Boid Steering, Zero-Light Abyssal Underworld, Harmonic Chime Resurrection, `Q16.16` Fixed-Point Math

---

## Abstract

Live Playtest IV (`commit 939298f`, `image_klFAci.png`) validated the core resource and occult systems: toggling `Wick: LOW` visibly contracted Evelyn's lantern sanctuary across the normal-mapped brick wall, the 1-px harbor mist filaments preserved architectural clarity, and the three Whalebone Runes (*Ulyaoth*, *Chattur'gha*, *Xel'lotath*) executed cleanly. However, critical phenomenological review exposed five remaining expressive gaps: (1) Evelyn's lantern arm moved as a rigid straight line and her 20-px silhouette lacked expressive posture, head-tilt, and directional facing; (2) the 12-node Verlet scarf floated stiffly behind her due to under-weighted gravity relative to wind impulse; (3) the Kryll swarm drifted linearly rather than swirling organically around the lantern perimeter; (4) `Flare Parry` lacked multi-frame martial animation and combo depth; and (5) reaching `0% Oil` and `0% Sanity` produced no state transition. Rather than imposing a conventional "Game Over" reset screen, this preprint introduces the **Abyssal Underworld Descent**—a subterranean cursed mirror-realm triggered at zero light/sanity, where Evelyn must survive pressing shadow tendrils and `GA2`-evolved cursed mandalas using a **3-hit *Castlevania*-style chain-lantern combo** and **harmonic belfry chimes** to fight her way back to the waking harbor.

---

## 1. Embodied Character & Cloth Kinematics (Solving the "Disconnected Sprite" Problem)

A tiny `20–24 px` character earns player empathy through **anticipation, weight, facing direction, and secondary motion**—not raw pixel count:

| Articulated Feature | Playtest IV (`939298f`) Defect | v1.3 Embodied Kinematic Upgrade |
| :--- | :--- | :--- |
| **Directional Facing & Posture** | Evelyn faced permanently right regardless of `moveDir`, with a static rectangular torso. | Track `facingDir ∈ {-1, +1}`; lean torso `1–2 px` forward into sprints, crouch `2 px` on jump anticipation/landing compression, and render a **hooded coat with distinct collar, lantern-lit profile, and expressive white-amber eye glint** (`1 px` eye dot facing `facingDir`). |
| **Two-Segment Lantern Arm & Hanging Bail** | A single straight `drawLine(ex, ey - 16, lanternX, lanternY)` looked like a stiff rod. | Compute an **elbow joint** (`shoulder → elbow → hand`) that swings forward when advancing and raises overhead during parries, suspending a **3×4 px brass lantern cage** by a 2-px swinging chain bail. |
| **Weighted Draping Verlet Scarf** | `gravity = 0.28` vs. `wind = -0.35` lifted the scarf horizontally like a rigid wire. | Increase scarf gravity to `GRAVITY_SCARF_Q16 = 0.62`, anchor at the collar (`ex - facingDir * 2, ey - 16`), and apply traveling sine-wave flutter (`sin(frame * 0.14 - i * 0.55)`), so the crimson wool drapes naturally down Evelyn’s back at rest and ripples in waves when running. |

---

## 2. *Castlevania*-Style 3-Hit Chain-Lantern Combo (`⚔ Strike / Parry`)

Inspired by Trevor Belmont’s weighted morningstar-whip choreography in the *Castlevania* animated series, tapping **`⚔ Lantern Lash`** within a `22-frame` combo window chains three distinct `Q16.16` arc attacks—turning the brass storm lantern on its chain into a tactile melee weapon that both **shatters Kryll swarms** and **parries incoming projectiles**:

1. **Hit 1 — Horizontal Chain Lash (`12 frames`):** Evelyn steps forward (`+6 px` lunge) and snaps the lantern outward horizontally (`reach = 34 px`), leaving an amber-gold chain arc (`index 118..127`) that disperses Kryll tendrils in front of her.
2. **Hit 2 — Rising Crescent Uppercut (`14 frames`):** Sweeps the lantern upward in a `120°` overhead crescent (`reach = 38 px`), knocking airborne shadow-wisps upward and extending airborne hang-time (`vyQ16 = -2.2`).
3. **Hit 3 — Overhead Flail Slam & Ember Nova (`18 frames`):** Slams the lantern down onto the floorboards, unleashing a **radial amber spark wave (`R = 56 px`)** that deflects cursed projectiles back at bosses and restores `+8% Sanity` on hit (`costs 1024 Q16` oil only on the finisher).

---

## 3. Orbital Kryll Boid Steering (`Field B` Swarm Dynamics)

To replace linear horizontal drift (`bolt.x += bolt.vx`), each Kryll bat/tendril particle $k \in \{0,\dots,15\}$ evolves under **tangential orbital steering** around Evelyn's lantern perimeter $R_{\text{oil}}$:

$$\vec{v}_k(t+1) = \text{clamp}\Bigl(\vec{v}_k(t) + \alpha_{\text{in}}(\vec{p}_{\text{Evelyn}} - \vec{p}_k) + \beta_{\text{tan}}\,\hat{z} \times (\vec{p}_k - \vec{p}_{\text{lantern}}) - \gamma_{\text{repel}}\,\mathbb{I}[r_k < R_{\text{oil}}](\vec{p}_k - \vec{p}_{\text{lantern}})\Bigr)$$

* **Visual Effect:** Outside $R_{\text{oil}}$, the Kryll swarm orbits and weaves in predatory figure-eights; whenever they touch the warm amber lantern perimeter ($r_k \le R_{\text{oil}}$), the radial repulsion term $\gamma_{\text{repel}}$ deflects them tangentially so they visibly **boil and circle around the light dome** without crossing inside.

---

## 4. The Abyssal Underworld: Zero-Oil / Zero-Sanity Descent & Chime Resurrection

Instead of a static "Game Over" screen when `oilQ16 === 0 && sanityQ16 === 0`, the harbor floorboards fracture and pull Evelyn into the **Abyssal Underworld** (`worldRealm = "ABYSS"`):

| Realm Attribute | Waking Harbor (`worldRealm = "HARBOR"`) | Abyssal Underworld (`worldRealm = "ABYSS"`) |
| :--- | :--- | :--- |
| **Visual Palette (`CLUT8`)** | Warm Lantern Amber (`64..127`) over brick relief + Silver Mist (`192..255`). | Deep Astral Violet / Crimson (`128..191` & `0..31`), inverted scanline parallax, and **encroaching floor/ceiling shadow tendrils** that narrow the safe corridor. |
| **Cursed CA Mandalas (`GA2`)** | Passive background mist. | **Evolved 32×32 Cursed Mandalas** (`AstralBossSigil` seeds from `initial-state-evolution`) bloom and rotate in mid-air, firing parryable astral bolts that Evelyn can deflect with her **3-hit Chain-Lantern Combo**. |
| **Escape Condition (Harmonic Belfry Chimes)** | Reach the Manor Deed or manage oil. | Three **Sunken Belfry Chimes** (`BELFRY_CHIME` harmonic bells coupled to `verlet_canopy.js`) hang in the Abyss. Striking all three chimes with the **Chain-Lantern Combo** builds harmonic resonance (`440 Hz → 554.37 Hz → 659.25 Hz` D-major/Phrygian triad), shattering the cursed mandala, refilling `50% Oil` & `50% Sanity`, and tearing Evelyn back up into the waking harbor! |

---

## 5. Implementation Roadmap (`v1.3` $\rightarrow$ `RI-Haunted-Township` v2.0)

1. **Stage A (`Harbor-Lantern-Pocket-World` v1.3):**
   * Add directional facing, articulated elbow + hanging lantern bail, weighted 12-node draping scarf, and the **3-Hit *Castlevania* Chain-Lantern Combo**.
   * Upgrade Kryll particles to tangential orbital steering around `R_oil`.
   * Implement the **Abyssal Underworld transition** at `oil === 0 && sanity === 0` with 3 strikeable **Harmonic Belfry Chimes** and a rotating **Cursed CA Mandala** that returns Evelyn to the harbor upon resonance completion.
2. **Stage B (`RI-Haunted-Township` v2.0 Upstream Merge):**
   * Map the 3-Hit Chain-Lantern Combo directly onto Evelyn's primary melee/parry input in `bullet_hell_arena.js` and use the Abyssal Underworld realm shift as the Manor Gatekeeper's Phase-2 reality inversion.
