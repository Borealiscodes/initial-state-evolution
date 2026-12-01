# Preprint VIII: Darkness as an Active Adversary — Finite Lantern Oil, Kryll/Grue Shadow Swarm Dynamics, and Aesthetic Coherence in `Harbor-Lantern-Pocket-World`

**Authors:** Borealis Architecture Note  
**Date:** December 2026  
**Target Codebase:** `Borealiscodes/Harbor-Lantern-Pocket-World` (Post-Milestone `c9fc422` $\rightarrow$ v1.2 Survival Architecture)  
**Upstream Target:** `Borealiscodes/RI-Haunted-Township` (v2.0.0 Pillar 1 & Pillar 2)  
**Keywords:** Darkness-as-Hazard, Finite Light-Oil Economy, *Zork* Grue / *Gears of War* Kryll Mechanics, `Q16.16` Resource Decay, 2.5D Silhouette Coherence, `CLUT8` Atmospheric Composition

---

## Abstract

Live Playtest III (`commit c9fc422`) marked a functional breakthrough for `Harbor-Lantern-Pocket-World`: Evelyn successfully traversed the harbor platforms to the upper belfry ledge, recovered the Manor Deed, and decrypted the quarantined truth (`LORE_02: "Archivist Vane forged the deed inside the belfry."`). Yet stepping back from the code to evaluate the player experience revealed a deeper artistic and systemic gap. While the underlying `Q16.16` cellular sheaf and `CLUT8` brick relief worked reliably, the visual presentation felt fragmented: an unexplained crimson square looped endlessly across the harbor floor, a dense cellular grid hovered like static noise above Evelyn’s lantern, blocky `4 × 4` mist tiles clashed with the crisp masonry, and Evelyn’s wide triangular silhouette lacked the delicate Gothic poise of v1.7.

More fundamentally, the lantern itself was merely cosmetic—an infinite, cost-free spotlight in a horror world where light ought to be precious. Drawing on the lineage of interactive horror—from ***Zork*’s unseen Grue** lurking just beyond the torchlight, to ***Gears of War*’s photophobic Kryll** boiling at the edge of streetlamps, to ***Amnesia: The Dark Descent*’s dwindling oil lamp**—this preprint reimagines darkness as an active, mathematical adversary. We present a unified **`Q16.16` Light-Oil & Shadow-Swarm Architecture** that binds survival, visual restraint, and faction economics into a single cohesive loop.

---

## 1. Narrative & Atmospheric Framing: The Harbor After Midnight

In the salt-choked harbor of Blackwater Township, light is not merely a convenience for seeing where to jump—it is the thin, flickering boundary holding back what rises from the tide. When the lighthouse beacon went dark at `02:14` (`LORE_01`), the Wardens sealed the harbor gate and rationed whale-oil reserves, leaving investigators like Evelyn to navigate the wet cobblestones with nothing more than a hand-carried brass storm lantern and a crimson wool scarf whipping in the Atlantic gale.

Until now, our prototype treated that lantern as an inexhaustible sun. Without the threat of fuel exhaustion or creatures that actively hunt the unlit dark, the player had no reason to fear the shadows between platforms, no urgency to weigh a detour toward a hidden clue against the fuel required to return, and no personal stake in the price multipliers fluctuating inside `TownshipSpatialSheaf`. By making darkness lethal and fuel scarce, every mechanical subsystem in the engine suddenly acquires narrative weight:
* **The Brick Wall (`LanternNormalLitSurface`):** No longer just a shader demo, the illuminated circle of warm amber mortar becomes Evelyn’s shrinking sanctuary—the only safe ground where shadows cannot coalesce.
* **The Faction Economy (`TownshipSpatialSheaf`):** When Warden hostility drives Old Mill prices up to `1.45×`, Evelyn feels the squeeze directly in her lantern tank, forcing her to seek contraband oil from Smugglers in the Black Market Cellar.
* **The Clue Gate (`ClueQuarantineGate`):** Uncovering Archivist Vane’s forged deed isn't just reading text in a HUD box; it is the key to breaking the Wardens' chokehold on the harbor’s light supply.

---

## 2. Deep Dive: Darkness & Resource Mechanics in Horror Game Design

Across five decades of game design, darkness evolves from passive scenery into a palpable antagonist when governed by **three interlocking design pillars**:

### 2.1 Comparative Design Lineage

| Archetype | Narrative & Mechanical Essence | Psychological Tension Created | Translation to `Q16.16` / `CLUT8` Pocket World |
| :--- | :--- | :--- | :--- |
| ***Zork* (1977) — The Grue** | In the Great Underground Empire, stepping into an unlit room without a glowing brass lantern triggers an immediate, deterministic countdown: *"It is pitch black. You are likely to be eaten by a grue."* | Establishes a binary existential rule: **Light equals life; absolute darkness is a ticking clock.** Even without rendering a monster, the boundary of light becomes sacred. | **Darkness Exposure Counter (`grueExposureQ16`):** Whenever Evelyn lingers outside her lantern's `R_oil` sanctuary—or lets her wick burn dry—an exposure accumulator climbs toward `1.0`, accompanied by rising low-frequency WebAudio tension (`≤ 760 Hz`) before a shadow-grue strike knocks her back. |
| ***Gears of War* (2006) — The Kryll** | At nightfall in Jacinto, nocturnal, razor-winged Kryll swarms fill every unlit alley, visibly swirling and chittering against the edges of streetlights and burning barrels, tearing apart anyone who steps into shadow. | Makes light **physical, spatial, and reactive**. The player watches the enemy physically recoil from moving light pools, turning illumination into a shield you herd through the dark. | **Photophobic CA Shadow-Kryll (`kryllCA`):** Rather than rendering abstract blocks in the sky or looping a meaningless red square, our 18-bit CA becomes a **photophobic harbor shadow-swarm**. Cells inside Evelyn's lantern circle (`dist² ≤ R_oil²`) are forcibly cleared (`s_i = 0`), causing dark tendrils to boil and recoil right along the warm amber perimeter! |
| ***Amnesia* (2010) & *Darkwood* — Finite Lantern Oil** | Light is a perishable currency (`oilQ16 ∈ [0, 1]`). Turning the wick up illuminates distant hazards but burns fuel rapidly; dimming or dousing the lantern preserves oil at the cost of near-blindness and rising dread. | Forces continuous **micro-decisions under uncertainty**: *Do I burn bright to spot the next ledge and ward off the swarm, or dim my flame to make my last drop of oil reach the belfry?* | **Two-Stage Wick & Magnesium Flare (`oilQ16`):** Evelyn can toggle between **High Beam** (wide `165 px` sanctuary, fast burn) and **Low Wick** (tight `64 px` glow, 4× fuel conservation), or expend a burst of oil to trigger a **Magnesium Flare Parry** that vaporizes encroaching Kryll. |

---

## 3. Mathematical Formulation: Coupled Light-Oil & Kryll-CA System

### 3.1 Dynamic Lantern Radius & Exponential Oil Drain (`Q16.16`)
Let `oilQ16` $\in [0,\, 65536]$ represent Evelyn's remaining lantern oil (`1.0` = full brass reservoir, `0.0` = dry wick). Two player-controlled wick states govern fuel consumption and sanctuary radius (`🔦 Wick: HIGH / LOW`):
* **High Beam (`HIGH`):** Drain rate $\delta_{\text{high}} = 24_{Q16}/\text{frame}$ ($\approx 45.5\text{ s}$ at $60\text{ Hz}$), casting a wide protective sanctuary radius:
  $$R_{\text{oil}} = 38 + \left\lfloor \frac{\text{oilQ16} \cdot 127}{65536} \right\rfloor \in [38,\, 165]\text{ px}$$
* **Shuttered / Low Wick (`LOW`):** Drain rate $\delta_{\text{low}} = 6_{Q16}/\text{frame}$ ($\approx 182\text{ s}$ duration), shrinking the safe circle to $R_{\text{oil}} \in [28,\, 68]\text{ px}$—ideal for conserving oil on familiar ledges while forcing the shadow swarm closer to Evelyn’s heels.
* **Extinguished (`oilQ16 === 0`):** $R_{\text{oil}} = 14\text{ px}$ (a dying red-orange ember on the wick; `grueExposureQ16` begins climbing rapidly).

### 3.2 Photophobic CA Kryll Swarms (Replacing the Looping Red Square)
To eliminate the uncontextualized looping crimson square (`bolt`), we unify the hazard with the cellular automata layer:
1. **Light-Boundary Repulsion:** At each simulation step, any CA cell $(x,y)$ falling inside Evelyn's active lantern circle $(x - x_L)^2 + (y - y_L)^2 \le R_{\text{oil}}^2$ has its binary state and history zeroed (`s_i = 0, h_i = 0`). Visually, the swarm parts cleanly around the golden lantern halo and surges inward the instant the flame shrinks.
2. **Kryll Tendril Lunge & Magnesium Flare Parry:** When `oilQ16` drops below $35\%$ ($R_{\text{oil}} < 82\text{ px}$) or during `MIDNIGHT` phase, a cohesive **Kryll Tendril** coalesces from the dark right-hand harbor edge (`x = 465 → ex`). Triggering **`⚔ Flare Parry`** ignites a 6-frame **Magnesium Lantern Flare** (`R_flare = 205 px`, costing `2048 Q16` $\approx 3.1\%$ oil) that scatters the Kryll swarm and broadcasts reputation tension across `TownshipSpatialSheaf`.

### 3.3 The Sheaf Survival Loop: Oil Flasks & Faction Prices
To close the gameplay loop, lantern oil flasks are placed at harbor resupply points governed by `TownshipSpatialSheaf`:
* **Old Mill Stall (Wardens):** Base refill cost scaled by `getPriceMultiplierQ16("OLD_MILL_STALL")`. Parrying recklessly near the gate drives Warden paranoia up (`1.45×`), starving Evelyn of affordable oil.
* **Black Market Cellar (Smugglers):** Offers discounted contraband oil (`0.75×`) once Evelyn unlocks `CLUE_MANOR_DEED` or `CLUE_SMUGGLER_LEDGER`, rewarding exploration and clue decryption with tangible survival relief.

---

## 4. Aesthetic Coherence Audit: Restoring v1.7 Visual Poise

Great horror atmosphere relies on **visual restraint**—letting clean silhouettes, warm light gradients, and quiet negative space carry the mood rather than noisy particle clutter. To resolve the visual dissonance noted in Playtest III (`image_dVzCs6.png`):


| Visual Element | Playtest III (`c9fc422`) Issue | v1.2 Aesthetic Restoration |
| :--- | :--- | :--- |
| **Evelyn’s Silhouette (`v1.7` Proportions)** | Wide triangular skirt (`halfW = 2..6`) with a harsh `1 px` yellow edge looked rigid and geometric. | Restore the slender, expressive **v1.7 Gothic silhouette** (`20 px` tall: narrow `4–5 px` rain-cloak torso, rounded `5×5` hood with a subtle `1 px` warm lantern-facing cheek highlight, and nimble `2 px` stride boots) scaled harmoniously to the `16×8 px` brick masonry. |
| **Fluid 12-Node Verlet Scarf** | `7` coarse segments (`5 px` each) with heavy damping (`60293`) moved like a stiff wire. | Refine to **`12` fine segments × `2.5 px` (`30 px`)** with lighter damping (`62500`) and dual-harmonic sea breeze (`sin(t) + 0.5 sin(2.3t)`), letting the crimson wool ripple organically behind Evelyn’s shoulders. |
| **Lantern Flame & Delicate Sparks** | The `32×48` CA grid above the lantern looked like a noisy static box. | Replace the CA box with a **crisp 3-pixel flickering lantern flame** (`index 127` white-gold core, `index 112` warm amber halo) and **6 single-pixel drifting sparks** (`1×1 px`) that rise lazily and vanish into the dark. |
| **Low-Lying Harbor Mist Filaments** | `4×4` CA squares looked blocky against `1×1` brick mortar. | Render **1-pixel-tall horizontal mist filaments** (`y = 214..231`) driven by the CA row popcount, drifting softly across Evelyn’s boots while leaving the brick wall and night sky clean and atmospheric. |
