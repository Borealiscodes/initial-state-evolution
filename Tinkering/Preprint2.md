# Preprint II: Comparative Analysis of v1.7.0 Procedural Effects and Causal Light-Cone Cellular Automata Integration in `RI-Haunted-Township`

**Authors:** Borealis Architecture Note  
**Date:** December 2026  
**Target Codebase:** `Borealiscodes/RI-Haunted-Township` (v1.7.0)  
**Keywords:** Cellular Automata, Cellular Sheaves, 8-Bank CLUT8 Rasterization, Fixed-Point Arithmetic (`Q16.16`), Bayer Dithering, Volumetric Light Cones, Procedural Evolution

---

## Abstract

Version `1.7.0` of **`RI-Haunted-Township`** runs a zero-dependency, pure ES2023 engine at $480 \times 272$ resolution using `Q16.16` fixed-point math to render a $1,920\text{ m}$ Rhode Island coastal horror world. This follow-up preprint benchmarks v1.7.0's visual and topological subsystems against the causal light-cone 2D cellular automata (CA) and 8-bit temporal signature formalism introduced by **Serhii Herasymov (`xcontcom`)**. It details architectural trade-offs, presents mathematical adaptations for v1.7.0's 8-bank `CLUT8` palette and 16-cell spatial hash, and supplies drop-in ES2023 integration code.

---

## 1. Architectural Comparison: v1.7.0 Effects vs. Herasymov CA

| Subsystem Domain | `RI-Haunted-Township` v1.7.0 Implementation | Herasymov (`xcontcom`) CA / GA2 Mechanism | Architectural Trade-off & Synergy |
| :--- | :--- | :--- | :--- |
| **Color & Shading Model** | **8-Bank `CLUT8` (`township_renderer.js`)**: 256 colors split into 8 material banks of 32 shades each + $4 \times 4$ Bayer dithering. | **Binary Lattice + 8-Bit History (`ca_core.js`)**: Cell state shifted into an 8-step trajectory with Hamming weight $\text{pop}(w_i(t)) \in \{0,\dots,8\}$. | v1.7.0's 32-shade banks provide structured materials, while $\text{pop}(w_i(t))$ maps cleanly onto any bank for organic particle decay. |
| **Atmospheric & Lighting Effects** | **Analytic Primitives**: Horizontal shading (`fillShadedRect`), roof shadows, and barycentric volumetric cones (`fillLightCone`). | **Alternating 18-Bit Outer-Totalistic Rules**: Moore-8 summation indexing odd/even rules with XOR background deviation. | Analytic cones render sharp searchlight beams, whereas CA generates coastal fog, sea-spray, and shadow tendrils at $O(1)$ per coarse cell. |
| **Cloth & Particle Physics** | **1D/2D Verlet Ribbons (`verlet_canopy.js`)**: Wind-driven nodes coupled to 5 harmonic bells and expanding halos. | **Causal Light-Cone Propagation**: Unit Chebyshev speed ($c=1$) boundary rings skipping quiescent interiors. | Verlet physics suits macro-scale ribbons and bells; causal-cone CA handles micro-scale ambient dissipation inside active camera windows. |
| **World Topology & Faction State** | **16-Cell Spatial Hash (`spatial_sheaf.js`)**: $120\text{ px}$ buckets across $1,920\text{ m}$ propagating $k=2$ hop alignment tension. | **Toroidal Quadrant Coupling ($\mathbb{T}_{2N}^2$)**: Seeded domains driving emergent signature diversity in observation quadrants. | Mapping spatial hash buckets to CA observation sub-grids allows ambient environmental dread to modulate $k=2$ tension deterministically. |
| **Boss Arena (`bullet_hell_arena.js`)** | **Parametric Danmaku**: Lissajous curves, sine-wave curtains, collapsing rings, $0.42\times$ Bullet-Time, and Parry. | **Evolved Bit-Packed Patterns (`ga_core.js`)**: Base64-serialized `Uint8Array` seeds evolved offline via fitness scores. | Offline GA2 search can evolve compact $32 \times 32$ sigil seeds that bloom into parryable formations inside Bank 7 (*Astral Amethyst*). |

---

## 2. Mathematical Adaptation to v1.7.0’s 8-Bank `CLUT8` & 16-Sheaf

* **Eight-Bank Palette Quantization:** Maps Herasymov's 8-step cell history $w_i(t)$ and Hamming weight onto any material bank $m \in \{0,\dots,7\}$ combined with v1.7.0's $4 \times 4$ Bayer threshold matrix $\mathcal{B}_{4\times 4}$ to eliminate hard stair-stepping.
* **Volumetric Light-Cone Modulation:** When CA fog cells intersect active searchlight cones from `fillLightCone()`, a bank-promotion blend shifts them into Bank 5 (*Lantern Amber*, indices `160–191`), making drifting harbor fog illuminate inside the beam.
* **Spatial Sheaf Coupling:** Counts distinct 8-bit micro-histories within each of the 16 spatial hash buckets to compute a `Q16.16` Atmospheric Dread Multiplier $\Omega_b(t) \in [\text{1.0}_{Q16},\, \text{1.5}_{Q16}]$, scaling edge tension deltas $\Delta \tau_{u \to v}$ during $k=2$ hop updates while preserving 100% deterministic replay.

---

## 3. Drop-In ES2023 Integration Code

The full ES2023 implementation for `src/render/ca_atmosphere.js`—including popcount lookups, 18-bit deviation rules, camera-window culling, and Bayer-dithered `CLUT8` viewport rendering—can be retrieved directly from the repository source and preprint documentation.

---

## 4. Recommended v1.7.0 → v2.0 Integration Hookups

1. **Coastal Fog & Lighthouse Beam Scattering (`src/render/township_renderer.js`)**: Run `caAtmosphere.stepCameraWindow(cameraXQ16)` per tick and invoke `caAtmosphere.renderViewportCLUT8(...)` right after `fillLightCone()` so fog particles inside the Blackwater beam promote to Bank 5 (*Lantern Amber*).
2. **Dynamic Faction Paranoia (`src/core/spatial_sheaf.js`)**: Scale $k=2$ hop alignment tension transfers in bucket $b$ by `caAtmosphere.bucketVolatilityQ16[b]` using `Q16.mul`.
3. **Evolved Danmaku Sigils (`src/physics/bullet_hell_arena.js`)**: Load offline-evolved $32 \times 32$ Base64 seeds via `seedPatchBase64(...)` rendered in Bank 7 (*Astral Amethyst*) behind the Manor Gatekeeper.

---

## References

1. **Herasymov, S. (`xcontcom`).** (2025–2026). *Evolving Cellular Automata* & `initial-state-evolution` (`GA2/ca_core.js`, `GA2/rng.js`). GitHub: `https://github.com`.
2. **Borealiscodes.** (2026). *RI-Haunted-Township (v1.7.0)* (`docs/PREPRINT_RI_HAUNTED_TOWNSHIP.md`, `src/render/township_renderer.js`, `src/core/spatial_sheaf.js`). GitHub: `https://github.com/Borealiscodes/RI-Haunted-Township`.
3. **Hansen, J., & Ghrist, R.** (2019). *Toward a Spectral Theory of Cellular Sheaves*. Journal of Applied and Computational Topology, 3(4), 315–358.
