# Preprint IX: Synthesis of Whalebone Shadow-Magick, Sanity-Coupled Runic Holonomy, and Co-Evolutionary Cellular Automata (`Field A ↔ Field B`) in `Harbor-Lantern-Pocket-World` & `RI-Haunted-Township` v2.0

**Authors:** Borealis Architecture Note  
**Date:** December 2026  
**Target Codebases:** `Borealiscodes/Harbor-Lantern-Pocket-World` $\rightarrow$ `Borealiscodes/RI-Haunted-Township` (v2.0.0)  
**Architectural Lineage:** `Borealiscodes/roivas-manor-horror`, `Borealiscodes/tome-of-eternal-holonomy`, `Borealiscodes/initial-state-evolution` (Serhii Herasymov / `xcontcom`)  
**Keywords:** Whalebone Runic Magick, Co-Evolutionary Cellular Automata (`Field A/B`), 4-Alignment Cellular Sheaves, Sanity-Coupled `CLUT8` Rendering, Karplus-Strong Audio, `Q16.16` Fixed-Point Math

---

## Abstract

While Preprint VIII introduced finite lantern oil (`oilQ16`) and photophobic shadow swarms to elevate darkness from background scenery to active threat, framing harbor survival solely around merchant price multipliers (`Old Mill` vs. `Black Market` supply economics) under-utilizes the rich occult and topological machinery already built across our sister engines: **`roivas-manor-horror`**, **`tome-of-eternal-holonomy`**, and **`initial-state-evolution`**. In this ninth preprint, we synthesize those three systems into a single coherent narrative and computational architecture for Rhode Island's coastal horror world. Specifically: (1) we replace dry trade-price economics with **scrimshawed Leviathan Whalebone Runes** (*Dishonored* Outsider-mark phenomenology) and **3-to-5-point counter-alignment ritual circles** (*Eternal Darkness: Sanity's Requiem*); (2) we upgrade our single-grid CA into **Serhii Herasymov’s two-field co-evolutionary lattice (`Field A: Lantern/Astral Flux` $\leftrightarrow$ `Field B: Abyssal Shadow/Kryll`)**, where mutual boundary flickering (`test100and101steps` coupling) drives both visual particle phenomenology and `Q16.16` sanity tension; and (3) we unify Ledger 1 deterministic holonomy with Ledger 2 sanity hallucinations (crimson wall-bleed, scanline shear, and sanity-detuned bowed cello / Karplus-Strong waveguide audio).

---

## 1. Narrative & Phenomenological Shift: From Harbor Economics to Leviathan Occultism

### 1.1 Why Economics Alone Breaks Horror Immersion
In survival horror, checking a HUD to see whether grain prices at an Old Mill rose from `1.00×` to `1.12×` pulls the player out of visceral dread and into spreadsheet optimization. By contrast, when every mechanic is anchored in **material folklore and psychological vulnerability**, numbers disappear into atmosphere:
* **Whalebone & Leviathan Oil (*Dishonored* / *Moby-Dick* Coastal Gothic):** Blackwater Township was built on deep-water whaling. Refined Leviathan oil fuels Evelyn’s brass lantern—holding back the physical dark—while scrimshawed **Whalebone Runes** recovered from flooded bell-towers and smuggler caches channel Void/Astral geometry at the cost of human sanity.
* **The Three-Way Dominance Cycle & Sanity Cost (*Eternal Darkness*):** Instead of arbitrary mana bars, casting a ritual circle draws from the four-channel `Q16.16` sheaf vector $\mathcal{F}(v) \in \mathbb{Z}_{32}^4$ established in `tome-of-eternal-holonomy`:
  * **Chattur'gha (Crimson / Flesh):** Brute physical kinetic force—shatters barricades and repels physical Grue/Kryll swarms, but drains `sanityQ16` heavily.
  * **Ulyaoth (Azure / Astral Plane):** Spatial folding and **Shadow-Blink** (*Dishonored*-style short-range phase-step through dark alcoves), countering Chattur'gha.
  * **Xel'lotath (Emerald / Mind):** Whisper-sight and **Clue Decryption**—pierces `ClueQuarantineGate` illusions (`UNESTABLISHED` $\rightarrow$ `ESTABLISHED`) and reveals hidden Watcher patrol cones, countering Ulyaoth.
  * **Mantorok (Amethyst / Binding Regularizer):** The hidden $\mathbb{Z}_2$-twisted stabilizer ($\lambda_{Q16} = 98$) that damps cross-alignment Dirichlet frustration energy $\mathcal{E}$ and prevents total topological collapse.

---

## 2. Co-Evolutionary Cellular Automata (`Field A ↔ Field B`) as Magickal Phenomenology

### 2.1 Translating Herasymov’s `initial-state-evolution` into Live Gameplay
In `Borealiscodes/initial-state-evolution` (`GA2` / `automata.js`), two toroidal fields **Field A** and **Field B** share a coupled seam where each field's fitness is defined by how much boundary "flickering" (state transitions $s_i(t) \neq s_i(t-1)$) it induces in the opposing field. Rather than running an isolated static CA, we map **Field A** and **Field B** directly onto the physical struggle between **Light/Magick** and **Abyssal Shadow**:

| Co-Evolutionary Layer | Physical & Occult Meaning | Transition & Coupling Rule | Visual & Systemic Phenomenology |
| :--- | :--- | :--- | :--- |
| **Field A (`Astral / Lantern Flux`)** | Seeded by Evelyn's active lantern cone (`R_oil`) and inscribed Whalebone Rune vertices. | Evolves outward from lit pixels and rune nodes; high local activity represents **warding resonance**. | Renders as delicate **1-pixel golden-amber and astral-amethyst sparks** (`CLUT8` Bank 1 / Bank 7) curling along the edges of light and rune circles. |
| **Field B (`Abyssal Shadow / Kryll`)** | Seeded by unlit harbor zones, flooded cellars, and Watcher gaze shadows. | Photophobic outer-totalistic rule: quenched where Field A > 0, surging inward where Field A decays. | Renders as **dark indigo/crimson shadow-tendrils** (`CLUT8` Bank 0 / Bank 2) that visibly boil and recoil along the exact perimeter of Evelyn's lantern beam. |
| **Seam Flicker Energy ($\Phi_{A \leftrightarrow B}$)** | Counts cells flipping state along the contact boundary between Field A and Field B (`|s_i(t) - s_i(t-1)|`). | Replaces arbitrary bucket volatility with exact **co-evolutionary boundary friction** $\Phi_b(t)$. | High boundary flicker $\Phi_b(t)$ directly feeds **Dirichlet frustration energy ($\mathcal{E}$)** in `TownshipSpatialSheaf`, detuning the bowed cello / Karplus-Strong audio and triggering Ledger 2 sanity distortions! |

### 2.2 Mathematical Coupling: From Seam Flicker to Sheaf Cohomology & Sanity
Let $\Lambda_b$ be spatial bucket $b \in \{0, \dots, 15\}$. At tick $t$, define the **Co-Evolutionary Seam Flicker** $\Phi_b(t)$ as the count of cells in $\Lambda_b$ where Field A and Field B actively contest the boundary:

$$\Phi_b(t) = \sum_{i \in \Lambda_b} \Bigl(\bigl(s_i^{(A)}(t) \oplus s_i^{(A)}(t-1)\bigr) \lor \bigl(s_i^{(B)}(t) \oplus s_i^{(B)}(t-1)\bigr)\Bigr)$$

This integer seam activity drives two coupled systems in `Q16.16` fixed-point arithmetic:
1. **Coboundary Tension Gain ($\Omega_b(t) \in [1.0_{Q16}, 1.5_{Q16}]$):** Scales cross-alignment edge propagation in `TownshipSpatialSheaf` whenever opposing alignments (e.g., an *Ulyaoth* astral ward bordering a *Chattur'gha* blood-stained shrine) collide.
2. **Sanity Drain & Acoustic Detuning (`Ledger 2`):** When Evelyn stands inside a high-flicker seam ($\Phi_b > \Phi_{\text{crit}}$) with low lantern oil, `sanityQ16` drains proportionally, triggering `roivas-manor-horror` / `tome-of-eternal-holonomy` read-only Ledger 2 hallucinations:
   * **Crimson Wall-Bleed & Scanline Shear:** Downward crimson pixel drips injected into `CLUT8Framebuffer` after the brick relief pass without mutating Ledger 1 physics.
   * **Microtonal Audio Detuning:** The `≤ 760 Hz` bowed cello and Karplus-Strong waveguide delay line bend toward unsettling tritones (`F#` against `C` sub-bass drone), giving the player non-visual acoustic telemetry of encroaching madness.

---

## 3. Unified Tome Quick-Sigil & Whalebone Rune Mechanics (Mobile-First)

To avoid the mobile touch-recognition friction documented in `roivas-manor-horror` (`PREPRINT_V1_0_HORROR_PLATFORMER.md`), runic casting in `Harbor-Lantern-Pocket-World` and `RI-Haunted-Township` v2.0 uses a **3-Tap Whalebone Quick-Sigil Bar** paired with physical **Whalebone Rune Pickups** placed on hard-to-reach architectural ledges:

| Whalebone Rune Collectible | Alignment & Word of Power | Mechanical & Environmental Effect |
| :--- | :--- | :--- |
| **Rune I: Scrimshawed Rib (`Antorbok`)** | **Ulyaoth (Azure)** — *Project / Phase* | **Shadow-Blink (`48 px`):** Phase-steps Evelyn across dark gaps or past patrolling Watchers, leaving a burst of Field A astral sparks (`costs 15% oil` or `10% sanity`). |
| **Rune II: Barnacle Vertebra (`Bankorok`)** | **Chattur'gha (Crimson)** — *Protect / Ward* | **Magnesian Flame Ward:** Expands lantern sanctuary radius (`R = 195 px`) for `180 frames`, vaporizing Field B Kryll tendrils and staggering Watchers. |
| **Rune III: Carved Ear-Bone (`Narokath`)** | **Xel'lotath (Emerald)** — *Absorb / Reveal* | **Whisper-Sight:** Unlocks quarantined `ClueQuarantineGate` secrets (`UNESTABLISHED` $\rightarrow$ `ESTABLISHED`) and reveals hidden Watcher sightlines in emerald Bayer stipple. |
| **Rune IV: Leviathan Crown (`Pargon`)** | **Mantorok (Amethyst)** — *Power / Regularize* | **Harmonic Amplifier (`1.5× Q16.16`):** Multiplies spell radius and damps Dirichlet sanity drain when inscribed into a 3-point or 5-point Circle of Power. |

---

## 4. Architectural Convergence Map (`v2.0` Unification)


| Subsystem | Source Repository | Unified Role in `Harbor-Lantern-Pocket-World` & `RI-Haunted-Township` v2.0 |
| :--- | :--- | :--- |
| **Core `Q16.16` + Bhaskara Trig + LFSR** | `tome-of-eternal-holonomy` / `roivas-manor-horror` | 100% zero-float simulation kernel (`Ledger 1`) with deterministic `< 4 KB` FNV-1a replay receipts. |
| **4-Alignment Sheaf + Mantorok Clamp** | `tome-of-eternal-holonomy` (`sheaf_cosmology.js`) | Replaces merchant price tables with occult faction & alignment tension across harbor wards. |
| **Co-Evolutionary CA (`Field A ↔ Field B`)** | `initial-state-evolution` (`GA2/ca_core.js`) | Drives living light-vs-shadow boundary physics, Kryll swarms, and evolved boss sigil mandalas. |
| **2.5D Stealth, Alcoves & `CLUT8` Lighting** | `roivas-manor-horror` (`horror_renderer.js`) | Renders crisp v1.7 Gothic silhouettes, normal-mapped brick relief, stealth curtains, and sanity wall-bleed. |
| **Bowed Cello + Karplus-Strong Synth** | `roivas-manor-horror` & `tome-of-eternal-holonomy` | Low-pass (`≤ 760 Hz`) acoustic atmosphere that detunes dynamically with sanity and seam flicker. |
