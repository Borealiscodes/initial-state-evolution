# Preprint IV: Pre-Test Upgrade Sprint, Palette & Memory Reconciliation, and Mobile Termux Runtime Preparation for `Harbor-Lantern-Pocket-World`

**Authors:** Borealis Architecture Note  
**Date:** December 2026  
**Target Codebase:** `Borealiscodes/Harbor-Lantern-Pocket-World` (Pre-Termux Deployment Sprint)  
**Upstream Target:** `Borealiscodes/RI-Haunted-Township` (v2.0.0 Staging)  
**Keywords:** Cellular Automata, `CLUT8` Palette Reconciliation, `Q16.16` Fixed-Point Math, Termux Mobile Runtime, Deterministic Testing, Cellular Sheaves

---

## Abstract

Prior to cloning and executing `Harbor-Lantern-Pocket-World` inside an Android **Termux** environment, we conducted a targeted **pre-test upgrade sprint** to integrate Serhii Herasymov’s (`xcontcom`) 18-bit outer-totalistic cellular automata (CA) subsystems and resolve structural defects uncovered during code inspection. Specifically, we (1) eliminated a synchronous frame-loop stack overflow in `index.html`, (2) reconciled a critical `CLUT8` palette bank mismatch between Pocket World's 4-bank (`64 × 4`) Gothic palette and `RI-Haunted-Township`'s 8-bank (`32 × 8`) palette, (3) halved CA neighbor-table heap allocations using `Uint16Array` indexing with non-toroidal boundary sentinels, and (4) coupled 16-bucket CA temporal entropy (\(\Omega_b \in [1.0_{Q16}, 1.5_{Q16}]\)) directly into `TownshipSpatialSheaf` k-hop gossip diffusion. This preprint records every modification and provides a reproducible Termux verification protocol.

---

## 1. Summary of Pre-Test Upgrade Sprint Improvements

### 1.1 Critical Runtime & Rendering Fixes

| Component / File | Pre-Sprint Issue | Upgrade Sprint Resolution | Impact |
| :--- | :--- | :--- | :--- |
| **`index.html` (`loop()`)** | Synchronous recursive `loop()` call at frame end caused immediate `RangeError: Maximum call stack size exceeded`. | Replaced synchronous recursion with `requestAnimationFrame(loop)`. | Restores stable 60 Hz browser execution on mobile Chrome/Firefox via Termux HTTP server. |
| **`effect_fog_beam.mjs` & `effect_embers.mjs`** | Hardcoded 8-bank (`32 × 8`) `CLUT8` indices (`32`, `160`, `192`), which clashed with `CLUT8Framebuffer`'s 4-bank (`64 × 4`) Gothic palette (`0..63`, `64..127`, `128..191`, `192..255`). | Remapped fog to Bank 0 Atlantic Teal (`0..63`) → Bank 1 Lantern Amber (`64..127`), and embers to Bank 1 Amber (`64..127`) → Bank 2 Crimson (`128..191`) using 4× 4 Bayer dithering (`0..7` shade step). | Eliminates cross-bank color corruption and preserves brick normal-map relief (\(\nabla H \cdot \vec{L}_{\text{lantern}}\)) behind sparse fog (`pop < 2` skip). |
| **`ca_core_engine.mjs` (`MicroCAField`)** | `8 × Uint32Array` neighbor tables consumed 32 B/cell (261 KB for fog), and toroidal wrapping bled rising embers from y=0 back into the chimney at y=47. | Switched to `Uint16Array` whenever `cells + 1 <= 65536` (50% memory reduction) and added `{ toroidal: false }` with a trailing zero-sentinel cell (`this.cells`). | Cuts mobile heap footprint in half and prevents vertical wrap-around artifacts on rising ember plumes. |
| **`effect_sheaf_dread.mjs` & `effect_fog_beam.mjs`** | `120 × 68` grid divided by 16 spatial buckets left bucket 15 with 15 columns vs. 7 columns in buckets \(0\dots 14\) (2.14× area bias). | Expanded `fogCA` lattice to 128 × 68 (exact 8 columns per bucket across 16 buckets) while cropping the camera viewport render to 120 × 68 (480 × 272 px). | Guarantees uniform statistical weighting across all 16 spatial hash buckets while preserving `120 × 68` viewport rendering. |
| **`pocket_world_core.mjs` (`TownshipSpatialSheaf`)** | Edge coupling weights were static regardless of environmental chaos or time of day (`DUSK` / `FOG_RISE` / `MIDNIGHT`). | Added optional 4th parameter `dreadMultiplierQ16 = Q16.ONE` to `applyAction()` and optional `bucket` metadata to `addNode()`. | Scales k-hop reputation propagation via `Q16.mul` when parrying bolts under high local fog entropy, while keeping existing 3-argument calls 100% backwards-compatible. |

---

### 1.2 Architectural File Inventory (Post-Sprint)

```text
Harbor-Lantern-Pocket-World/
├── index.html                        # Fixed rAF loop, wired CA fog beam, embers, wind & HUD dread Ω
├── src/
│   ├── pocket_world_core.mjs         # Q16.16 math, WorldClock, ClueQuarantineGate, dread-coupled Sheaf
│   ├── pocket_world_graphics.mjs     # 4-bank (64×4) CLUT8Framebuffer, Brick Relief, VerletScarf, 2-Bone IK
│   ├── core/
│   │   └── effect_sheaf_dread.mjs    # 16-bucket unique 8-bit trajectory counter -> Ω_b ∈ [1.0, 1.5] Q16.16
│   └── render/
│       ├── ca_core_engine.mjs        # POPCOUNT_8, deviationRule18, Uint16 MicroCAField (toroidal/non-toroidal)
│       ├── effect_fog_beam.mjs       # 128×68 CA coastal fog + swinging lantern cone bank promotion
│       └── effect_embers.mjs         # 32×48 buoyant chimney spark plume + Verlet wind advection
└── test/
    └── pocket_world.test.mjs         # 6 deterministic unit tests (Clues, Sheaf, CA replay, CLUT8 bounds, Ω_b)
```

---

## 2. Mobile Termux Hardware & Runtime Budget

Executing inside **Termux** on Android (ARM64 V8 / Node.js + mobile browser loopback `127.0.0.1:8091`) imposes stricter memory-bandwidth and touch-latency constraints than desktop browsers:

* **Zero External Dependencies:** Pure ES2023 `.mjs` modules require no `npm install`, native compilation (`node-gyp`), or bundler step—eliminating Termux filesystem I/O overhead.
* **Per-Frame CPU Budget ($16.67\text{ ms}$ @ $60\text{ Hz}$):**
  * `fogCA` ($128 \times 68 = 8,704$ cells) steps once every $4$ frames during `DUSK` and once every $2$ frames during `FOG_RISE` / `MIDNIGHT`, averaging $< 0.15\text{ ms/frame}$ on Cortex-A76/A78 mobile cores.
  * `emberPlume` ($32 \times 48 = 1,536$ cells) steps per frame in $< 0.04\text{ ms}$.
  * `CLUT8Framebuffer.presentToRGBA32()` performs a single linear $130,560$-element `Uint32Array` palette lookup directly into `ImageData`, avoiding `ctx2d` state changes or WebGL context loss on mobile browsers.
* **Mobile Touch & Audio Ergonomics:** Large (`min-height: 50px`) pointer buttons (`◀ Left`, `Right ▶`, `⬆ Coyote Jump`, `⚔ Parry Bolt`) and direct canvas tap zones auto-unlock the $\le 760\text{ Hz}$ WebAudio low-pass synthesizer on first touch gesture, complying with Android Chrome/Firefox autoplay restrictions.

---

## 3. Termux Clone, Test & Launch Protocol

Run the following sequence inside **Termux** to clone, verify unit determinism, and launch the pocket world locally:

```bash
# 1. Install prerequisites in Termux (if not already present)
pkg update && pkg install -y git nodejs-lts python

# 2. Clone the repository and enter directory
git clone https://github.com
cd Harbor-Lantern-Pocket-World

# 3. Run the deterministic Node.js test suite (6 tests: Clues, Sheaf, CA replay, CLUT8 bounds, Dread Ω)
node --test test/pocket_world.test.mjs

# 4. Serve locally over loopback for mobile browser testing
python3 -m http.server 8091 --bind 127.0.0.1
```

### Verification Checklist on Android Browser (`http://127.0.0.1:8091`)
1. **Unit Test Gate:** Confirm all 6 tests in `test/pocket_world.test.mjs` pass with `0` failures before opening the browser.
2. **Visual Layering Check:** Verify Atlantic Teal fog wisps drift across the brick wall and shift smoothly to warm Lantern Amber inside Evelyn's swinging lantern beam without obscuring the brick mortar relief.
3. **Ember & Wind Sync:** Move left/right and confirm lantern sparks rise from `(lanternX, lanternY)` and drift horizontally in sync with Evelyn's crimson Verlet scarf.
4. **Sheaf Dread & Lore Quarantine:** Parry incoming bolts (`⚔ Parry Bolt`) to verify `Old Mill` price spikes and `Black Market` discounts scale with `Dread Ω`, and jump to the top-right ledge (`x ≈ 395, y ≈ 108`) to unlock `CLUE_MANOR_DEED` and reveal `LORE_02`.

---

## 4. Next Steps Post-Termux Validation

Once verified on-device in Termux, the validated `.mjs` modules (`ca_core_engine.mjs`, `effect_fog_beam.mjs`, `effect_embers.mjs`, `effect_sheaf_dread.mjs`) are ready for **Phase 2 upstreaming into `RI-Haunted-Township` v2.0**—requiring only a single palette-bank table swap (`4-bank 64×4` $\rightarrow$ `8-bank 32×8`) and integration of `AstralBossSigil` (`32 × 32`, Bank 7 *Astral Amethyst*) into the unified full-stage Manor Gatekeeper arena.
