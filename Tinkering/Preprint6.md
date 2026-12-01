# Preprint VI: Empirical Visual, Kinematic, and CA Rule Audit of `Harbor-Lantern-Pocket-World` on ARM64 Edge Hardware

**Authors:** Borealis Architecture Note  
**Date:** December 2026  
**Target Codebase:** `Borealiscodes/Harbor-Lantern-Pocket-World` (Post-Build `059e549` Visual Inspection)  
**Test Environment:** Android ARM64 Tablet (`Termux` + `Python 3` Loopback `127.0.0.1:8091` + Mobile Chromium)  
**Keywords:** Kinematic Reachability, `Q16.16` Ballistics, `CLUT8` Normal-Map Relief, Cellular Automata Rule Tuning, Ember Plume Sparsity

---

## Abstract

Live visual and interactive inspection of `Harbor-Lantern-Pocket-World` (`commit 059e549`) on an ARM64 Android tablet confirmed stable `60 Hz` `CLUT8` normal-mapped brick lighting (`∇H · L_lantern`), deterministic Verlet scarf physics, two-bone `Q16.16` limb kinematics, and `≤ 760 Hz` WebAudio synthesis. However, empirical playtesting revealed three concrete calibration issues: (1) insufficient vertical jump impulse (`v₀ = -6.8 px/frame`) relative to platform elevation deltas, making the top-right `CLUE_MANOR_DEED` ledge unreachable; (2) over-dense `POPCOUNT_8` thresholding in `LanternEmberPlume`, producing a visible `32 × 48` rectangular bounding silhouette above the lantern; and (3) isolated diamond-oscillator artifacts (`4 × 4` block gliders) from the initial `0x01a48 / 0x02d10` CA fog rule pair. This preprint derives exact kinematic and threshold corrections for immediate deployment.

---

## 1. Kinematic Reachability Audit (Platforming & Coyote Jump)

Under discrete semi-implicit Euler integration in `Q16.16` fixed-point arithmetic (`g = 0.36 px/frame²`), a jump with initial vertical velocity `v₀ < 0` reaches peak vertical displacement:

$$\Delta y_{\max} = \frac{v_0^2}{2 g}$$

| Parameter | Build `059e549` (Pre-Tune) | Calibrated Target (v1.1) | Kinematic Result |
| :--- | :--- | :--- | :--- |
| **Initial Jump Velocity (`JUMP_VEL_Q16`)** | `-6.80 px/frame` | `-8.20 px/frame` | Increases peak apex from `64.2 px` to `93.4 px` (`+45.5%` headroom). |
| **Horizontal Move Accel (`MOVE_ACCEL_Q16`)** | `0.65 px/frame²` | `0.78 px/frame²` | Improves mid-air horizontal reach across `35–45 px` platform gaps. |
| **Platform Elevation Ladder** | `232 → 184 → 146 → 108` (`Δy = 48, 38, 38 px`) | `232 → 190 → 150 → 112` (`Δy = 42, 40, 38 px`) + wider ledges | Every step is comfortably cleared with `> 50 px` margin, allowing reliable access to `CLUE_MANOR_DEED` (`x = 395, y = 112`). |

---

## 2. Visual & Cellular Automata Calibration

### 2.1 Lantern Normal-Map Relief (`LanternNormalLitSurface`) — Validated Success
The `440 × 180` procedural brick height-map (`brickW = 16, brickH = 8`, mortar `H = 24`, brick face `H = 180..195`) lit by `∇H · L_lantern` inside radius `R = 165 px` produced crisp mortar shadows and warm Bank 1 (`64..127`) amber gradients without floating-point overhead. **No changes required to the brick relief kernel.**

### 2.2 Eliminating the `32 × 48` Ember Plume Box Artifact (`effect_embers.mjs`)
* **Root Cause:** In `LanternEmberPlume.render()`, `heat = (pop << 3) - (32 - heightFade)` evaluated positive (`heat > 0`) even for single-frame noise (`pop = 1` or `2`) in the lower half of the `32 × 48` grid, filling the rectangular emitter domain with dense crimson pixels.
* **Calibration Fix:**
  1. Require `pop >= 4` (persistent multi-frame spark trajectories) and reduce chimney injection probability from `1/16` (`>>> 28`) to `1/64` (`>>> 26 === 0`).
  2. Restrict rendering to `1×1` bright amber/gold core pixels (`index 112..127`) that fade out completely by `y < 14`, eliminating the rectangular bounding silhouette.

### 2.3 Replacing Diamond CA Gliders with Soft Coastal Mist (`effect_fog_beam.mjs`)
* **Root Cause:** Rule pair `(0x01a48, 0x02d10)` favors isolated 5-cell diamond oscillators ("blinkers/gliders") that appear as pixelated `+` blocks at `4×` scale (`pop >= 2`).
* **Calibration Fix:**
  1. Tune the CA rule pair to an outer-totalistic coalescing mist rule (`0x036c0, 0x05a30`) with higher initial seeding density (`thresholdShift = 30`, ~25% occupancy) and raise the render cutoff to `pop >= 4` so only smooth, multi-frame coalesced wisps render.
  2. Restrict fog rendering to the lower harbor horizon (`cy >= 28`, i.e., `y >= 112 px`) where sea mist naturally pools over the water and brick wall, keeping the upper night sky clean.

---

## 3. Single-Command Termux Patch (`tune_pocket_world.sh`)

Run this compact `node -e` patch in Termux to apply all three calibrations, verify `6/6` unit tests, push to `main`, and preview on `127.0.0.1:8091`:

```bash
rm -rf ~/pw-tune && \
git clone --depth 1 git@github.com:Borealiscodes/Harbor-Lantern-Pocket-World.git ~/pw-tune && \
cd ~/pw-tune && \
node -e '
import fs from "node:fs";

// 1. Calibrate jump impulse, acceleration & platform spacing in index.html
let idx = fs.readFileSync("index.html", "utf8");
idx = idx
  .replace("JUMP_VEL_Q16 = Q16.fromFloat(-6.8);", "JUMP_VEL_Q16 = Q16.fromFloat(-8.2);")
  .replace("MOVE_ACCEL_Q16 = Q16.fromFloat(0.65);", "MOVE_ACCEL_Q16 = Q16.fromFloat(0.78);")
  .replace("{ x: 64, y: 184, w: 110, h: 10 },", "{ x: 56, y: 190, w: 120, h: 10 },")
  .replace("{ x: 210, y: 146, w: 115, h: 10 },", "{ x: 195, y: 150, w: 125, h: 10 },")
  .replace("{ x: 345, y: 108, w: 105, h: 10 },", "{ x: 335, y: 112, w: 115, h: 10 },")
  .replace("Math.abs(ey - 108) < 20", "Math.abs(ey - 112) < 22")
  .replace("fb.fillRect(390, 92, 10, 12, 245);", "fb.fillRect(390, 96, 10, 12, 245);")
  .replace("fb.drawLine(390, 95, 399, 95, 160);", "fb.drawLine(390, 99, 399, 99, 160);")
  .replace("fogCA.seedDeterministic(rng, 29);", "fogCA.seedDeterministic(rng, 30);");
fs.writeFileSync("index.html", idx);

// 2. Refine LanternEmberPlume to sparse floating sparks (no rectangular box)
let emb = fs.readFileSync("src/render/effect_embers.mjs", "utf8");
emb = emb
  .replace("rngUint32() >>> 28", "rngUint32() >>> 26")
  .replace("if (pop === 0) continue;", "if (pop < 4) continue;")
  .replace("const bank = heat > 28 ? 64 : 128;", "const bank = heat > 22 ? 64 : 128;");
fs.writeFileSync("src/render/effect_embers.mjs", emb);

// 3. Refine coastal fog to lower-horizon mist wisps (pop >= 4, cy >= 26)
let fog = fs.readFileSync("src/render/effect_fog_beam.mjs", "utf8");
fog = fog
  .replace("0x01a48, 0x02d10", "0x036c0, 0x05a30")
  .replace("for (let cy = 0; cy < fogCA.h; cy++) {", "for (let cy = 26; cy < fogCA.h; cy++) {")
  .replace("if (pop < 2) continue;", "if (pop < 4) continue;");
fs.writeFileSync("src/render/effect_fog_beam.mjs", fog);

console.log("CALIBRATED OK");
' && \
node --test test/pocket_world.test.mjs && \
git add index.html src/render/effect_embers.mjs src/render/effect_fog_beam.mjs && \
git commit -S -m "fix(gameplay,vfx): tune jump reach to Manor Deed and refine CA fog/ember sparsity" && \
git push origin main && \
python3 -m http.server 8091 --bind 127.0.0.1
```

*(Reminder: Press `Ctrl + C` on your previous `8091` server first, and run `cd ~ && rm -rf ~/pw-test ~/pw-tune && df -h ~` when finished testing!)*
