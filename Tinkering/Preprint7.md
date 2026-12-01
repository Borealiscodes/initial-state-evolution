# Preprint VII: Live Playtest II Audit — Boundary Clipping Recovery, Mobile Air-Inertia Kinematics, Stipple Fog Compositing, and 2.5D Diorama Silhouette Rendering

**Authors:** Borealis Architecture Note  
**Date:** December 2026  
**Target Codebase:** `Borealiscodes/Harbor-Lantern-Pocket-World` (Post-Playtest II `commit 6145065`)  
**Upstream Target:** `Borealiscodes/RI-Haunted-Township` (v2.0.0 Pillar 2 & Pillar 3)  
**Keywords:** Boundary Clamping Invariants, Touch-Control Air Inertia, `CLUT8` Bayer Stipple Blending, 2.5D Silhouette Rasterization, `Q16.16` Physics

---

## Abstract

A second live playtest of `Harbor-Lantern-Pocket-World` (`commit 6145065`) on ARM64 Android hardware successfully demonstrated `FOG_RISE` world-clock transitions and sparse lantern spark advection, but uncovered four critical gameplay and visual defects: (1) **terminal stage-edge clipping**, where reaching `x = VIEW_W - 12` without zeroing horizontal velocity `vxQ16` or enforcing a hard floor invariant (`y ≤ 232`) allowed vertical fall-through at the right boundary; (2) **mobile touch-jump friction stall**, where `0.80×` per-frame friction (`52428 / 65536`) halted mid-air horizontal momentum whenever a touch user lifted off `Right ▶` to tap `⬆ Coyote Jump`, preventing traversal from Platform 2 to the `CLUE_MANOR_DEED` ledge; (3) **opaque `4×4` CA fog wash-out**, where dense `pop >= 4` blocks overwrote `LanternNormalLitSurface` brick relief; and (4) **1-pixel wireframe limb rendering** lacking 2.5D volumetric silhouette readability. This preprint specifies deterministic fixes for all four defects.

---

## 1. Root-Cause Audit & Mathematical Fixes

### 1.1 Stage-Boundary & Floor Clamping Invariant (Infinite Clipping Fix)
* **Defect:** Clamping `pxQ16` to `[12, VIEW_W - 12]` left residual `vxQ16` intact, while platform collision only checked `prevY <= p.y + 2 && curY >= p.y` without a global floor bound. High downward velocity or edge contact could bypass platform top-edge swept checks and fall infinitely (`y → +∞`).
* **Invariant Fix:**
  1. Zero `vxQ16 = 0` whenever `pxQ16` hits the left (`14 px`) or right (`VIEW_W - 14 = 466 px`) stage boundary.
  2. Enforce an unconditional ground-plane floor clamp (`GROUND_Y = 232`): if `pyQ16 >= Q16.fromFloat(232)`, clamp `pyQ16 = Q16.fromFloat(232)`, `vyQ16 = 0`, and `grounded = true`.

### 1.2 Touch-Friendly Air-Inertia Kinematics (`Coyote Jump` + `Manor Deed` Reach)
* **Defect:** Single-thumb mobile play requires sequential taps (`Right ▶` $\rightarrow$ `⬆ Coyote Jump`). Applying ground friction (`0.80` per frame) while airborne reduced horizontal velocity by $0.80^{10} = 10.7\%$ within 10 frames ($0.16\text{ s}$), causing Evelyn to drop vertically short of Platform 3.
* **Kinematic Fix:**
  * Split damping into `GROUND_FRICTION_Q16 = 52428` ($0.80$) and `AIR_FRICTION_Q16 = 62914` ($0.96$), preserving horizontal momentum across jumps.
  * Align the 3-tier platform staircase with overlapping horizontal launch windows:
    * **Platform 1:** `x: 52, y: 190, w: 125`
    * **Platform 2:** `x: 185, y: 154, w: 135`
    * **Platform 3 (Manor Deed):** `x: 310, y: 118, w: 140` (`Deed at x = 395, y = 118`)

### 1.3 Checkerboard Bayer Stipple Fog (`CLUT8` Relief Preservation)
* **Defect:** Writing solid `4×4` blocks for `fogCA` cells inside the lantern radius (`Bank 1: 64..127`) replaced the normal-mapped brick mortar pixels (`∇H · L_lantern`) with flat orange squares.
* **Compositing Fix:** Render `fogCA` using a **50% checkerboard stipple mask** (`((dstX ^ dstY) & 1) === 0`) with `pop >= 5` and lower-horizon bias (`cy >= 34`, `y >= 136 px`), preserving `50%` of underlying brick relief pixels at full crispness so mist visibly drifts *in front of* the lit brick wall without washing it out.

### 1.4 2.5D Diorama Silhouette Character (*Little Nightmares* Aesthetic)
* **Defect:** 1-pixel wireframe lines (`drawLine`) looked like a stick figure against the rich normal-mapped brick wall.
* **2.5D Upgrade:** Render Evelyn as a **tapered 2.5D dark silhouette cloak + hood** (`index 2..6` deep shadow with a `1 px` warm amber rim light `index 118` facing the lantern), animated boots, and the trailing crimson Verlet scarf (`index 176`), matching `ROADMAP_V2.md` Pillar 2's Gothic diorama aesthetic.
