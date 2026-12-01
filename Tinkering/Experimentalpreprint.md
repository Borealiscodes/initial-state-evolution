# Preprint: Causal Light-Cone Cellular Automata and Temporal Signature Coupling on
Deterministic Q16.16 Cellular Sheaves
**Authors:** Borealis Architecture Note
**Date:** December 2026
**Keywords:** Cellular Automata, Cellular Sheaves, Fixed-Point Arithmetic (`Q16.16`), Causal
Light Cones, Indexed Framebuffers (`CLUT8`), Procedural Evolution
---
## Abstract
Interactive pocket-world simulations require deterministic state propagation across both spatial
pixels and topological social graphs without floating-point drift or external runtime dependencies.
In this note, we formalize an integration between the causal light-cone 2D cellular automata
(CA) and genetic initial-state search developed by **Serhii Herasymov (`xcontcom`)** and the
**`Harbor-Lantern-Pocket-World`** architecture. Specifically, we show how Herasymov’s
alternating-rule toroidal transition operator, XOR background-deviation encoding, and 8-bit
temporal history signatures (`max_recovery`) map directly onto: (1) localized atmospheric
rendering in a 256-color `CLUT8Framebuffer`, and (2) discrete $k$-hop gossip excitation across
a `TownshipSpatialSheaf` protected by a 16-bit non-interpolation quarantine gate.
---
## 1. Introduction & Related Work
In *Evolving Cellular Automata* and the `initial-state-evolution` (`GA2`) codebase, **Serhii
Herasymov** demonstrates how non-trivial, persistent dynamical structures emerge when
candidate initial configurations are evolved via genetic search over alternating outer-totalistic 2D
Moore-neighborhood rules. Crucially, Herasymov introduces two computational optimizations for
evaluating local dynamics on a $2N \times 2N$ torus $\mathbb{T}_{2N}^2$ partitioned into
seeded quadrants ($A, B$) and initially quiescent observation quadrants ($C, D$):
1. **Causal Light-Cone Restriction:** Because signals in a Moore neighborhood propagate at
unit Chebyshev speed ($c = 1$ cell/step), cells at Moore distance $d > t$ from a seeded
boundary cannot deviate from the uniform background at step $t$.
2. **8-Bit Temporal Signature Tracking (`max_recovery`):** Rather than measuring static cell
density, dynamical richness is quantified by shifting each cell’s binary trajectory into an 8-bit
sliding window $h_i(t) \in \{0, \dots, 255\}$ and counting distinct active micro-histories across the
observation domain.
Meanwhile, **`Harbor-Lantern-Pocket-World`** implements a deterministic $480 \times 272$
pocket simulation using `Q16.16` fixed-point arithmetic, a 4-ramp 256-color indexed framebuffer
(`CLUT8Framebuffer`), a `TownshipSpatialSheaf` for $k$-hop faction gossip diffusion, and a `ClueQuarantineGate` that prevents unestablished narrative clues from interpolating across
faction stalks.
---
## 2. Mathematical Formulation
### 2.1 Alternating Outer-Totalistic CA with Background Deviation
Let a discrete lattice cell $i$ carry binary state $s_i(t) \in \{0,1\}$ with 8-neighbor Moore sum $
\sigma_i(t) = \sum_{j \in \mathcal{N}_8(i)} s_j(t) \in \{0,\dots,8\}$. Following Herasymov
(`ca_core.js`), an 18-bit rule table $R \in \{0, \dots, 2^{18}-1\}$ maps the local configuration to
the next state via bit-indexing:
$$s_i(t+1) = \left( R(t) \ggg \left(\sigma_i(t) + 9\,s_i(t)\right) \right) \land 1, \quad R(t) =
\begin{cases} R_A & t \equiv 1 \pmod 2 \\ R_B & t \equiv 0 \pmod 2 \end{cases}$$
To prevent rules with spontaneous background inversion ($R \ggg 0 = 1$) from requiring full-grid
updates across quiescent regions, we store the XOR deviation $\tilde{s}_i(t) = s_i(t) \oplus b(t)$
relative to the uniform background state $b(t) \in \{0,1\}$. The effective deviation rule $\tilde{R}$
transforms $R$ by bit-reversing its 18 entries when $b(t) = 1$ and bitwise-complementing
against $2^{18}-1 = 262143$ when $b(t+1) = 1$:
$$\tilde{R}(t) = \left( \text{rev}_{18}\big(R(t),\, b(t)\big) \right) \oplus \big(262143 \cdot b(t+1)\big)
$$
### 2.2 Mapping 8-Bit Temporal Signatures to `CLUT8` Palette Ramps
For each cell $i$, let $w_i(t) \in \{0,\dots,255\}$ denote its 8-step temporal bit-history:
$$w_i(t) = \left( (w_i(t-1) \ll 1) \land \text{0xFF} \right) \lor \tilde{s}_i(t)$$
The Hamming weight (popcount) $\text{pop}(w_i(t)) \in \{0,\dots,8\}$ measures local persistence
without floating-point averaging. In `CLUT8Framebuffer`, where palette indices are partitioned
into four 64-entry ramps ($B_{\text{ramp}} \in \{0, 64, 128, 192\}$ for night blue, lantern amber,
crimson, and grayscale), a popcount value maps deterministically to a palette index via bit-
shifting:
$$I_{\text{CLUT}}(i, t) = B_{\text{ramp}} + \min\left(63,\; (\text{pop}(w_i(t)) \ll 3) +
\delta_{\text{atten}}(i)\right)$$
where $\delta_{\text{atten}}(i)$ is an integer radial falloff from a lantern source, matching the
integer shading pipeline in `LanternNormalLitSurface.renderLitFacade`.
### 2.3 Sheaf-CA Coupling via `ClueQuarantineGate` Let $\mathcal{F}$ be a cellular sheaf over the township graph $G = (V, E)$, assigning to each
district vertex $v \in V$ a `Q16.16` stalk vector $\mathbf{x}_v(t) \in \mathbb{Z}^{m}$
representing faction rumor intensities, and linear restriction maps $\mathcal{F}_{v \trianglelefteq
e}$ along edges $e=(u,v) \in E$. Standard sheaf diffusion updates stalks via the sheaf Laplacian
$L_{\mathcal{F}}$:
$$\mathbf{x}_v(t+1) = \mathbf{x}_v(t) - \alpha \sum_{e=(u,v)} \mathcal{F}_{v \trianglelefteq e}
^\top \left( \mathcal{F}_{v \trianglelefteq e}\mathbf{x}_v(t) - \mathcal{F}_{u \trianglelefteq e}
\mathbf{x}_u(t) \right)$$
However, continuous diffusion violates discrete narrative constraints when a clue is
`UNESTABLISHED`. We couple Herasymov’s causal-cone CA to $\mathcal{F}$ by:
1. **Quarantine Masking:** Passing edge transport through a 16-bit quarantine mask $M_v \in
\{0, \dots, 65535\}$ (`ClueQuarantineGate`), zeroing restriction components for any bit $k$
where $(M_v \ggg k) \land 1 = 0$ so unestablished clues cannot linearly interpolate into
neighboring stalks.
2. **CA-Driven Faction Excitation:** Associating each district $v$ with an $N \times N$ CA
observation quadrant $C_v$. The normalized temporal diversity score $D(C_v, t) = \text{uniq}
(w(t)) / 255$, computed in fixed-point `Q16.16` as:
$$D_{Q16}(C_v, t) = \left\lfloor \frac{\text{uniq}(w(t)) \ll 16}{255} \right\rfloor$$
acts as a deterministic ambient volatility multiplier on established gossip edges.
---
## 3. Zero-Dependency JavaScript (`.mjs`) Integration
Drop the following self-contained module into `src/pocket_world_ca.mjs`. It adapts Herasymov’s
`xorshift32` PRNG (`rng.js`), Base64 bit-packed seeds (`ga_core.js`), XOR background-
deviation stepping (`ca_core.js`), and 8-bit popcount history tracking into `Harbor-Lantern-
Pocket-World`’s `Q16.16` and `CLUT8Framebuffer` pipeline.
```javascript
// src/pocket_world_ca.mjs
// Zero-dependency deterministic CA & Sheaf-CA coupling for Harbor-Lantern-Pocket-World
// Adapts Serhii Herasymov's (xcontcom) alternating-rule CA, XOR background deviation,
// and 8-bit temporal signature tracking to Q16.16 fixed-point & CLUT8 rendering.
import { Q16 } from "./pocket_world_core.mjs";
// Precomputed 8-bit Hamming weight lookup table (cf. Herasymov ga_core.js)
export const POPCOUNT_8 = Uint8Array.from({ length: 256 }, (_, i) => { let c = 0;
let v = i;
while (v) {
v &= v - 1;
c++;
}
return c;
});
// Deterministic xorshift32 PRNG (cf. Herasymov rng.js)
export function createXorShift32(seed) {
let state = (seed >>> 0) || 0x6d2b79f5;
return () => {
state ^= state << 13;
state ^= state >>> 17;
state ^= state << 5;
state >>>= 0;
return state;
};
}
// Transform 18-bit outer-totalistic rule for XOR background deviations (cf. Herasymov
ca_core.js)
export function deviationRule18(rule, background, nextBackground) {
let transformed = rule & 0x3ffff;
if (background) {
let rev = 0;
for (let i = 0; i < 18; i++) {
rev |= ((transformed >>> i) & 1) << (17 - i);
}
transformed = rev;
}
return nextBackground ? (transformed ^ 0x3ffff) : transformed;
}
export class HarborCellularField {
/**
* @param {number} width Grid width (e.g., 120 for 4x upscale onto 480x272)
* @param {number} height Grid height (e.g., 68 for 4x upscale onto 480x272)
* @param {number} ruleA 18-bit rule applied on odd ticks
* @param {number} ruleB 18-bit rule applied on even ticks
*/
constructor(width = 120, height = 68, ruleA = 0x00ca8, ruleB = 0x01d18) {
this.width = width | 0; this.height = height | 0;
this.cells = this.width * this.height;
this.ruleA = ruleA & 0x3ffff;
this.ruleB = ruleB & 0x3ffff;
this.field = new Uint8Array(this.cells);
this.next = new Uint8Array(this.cells);
this.history = new Uint8Array(this.cells); // 8-bit sliding temporal window
this.histCounts = new Uint32Array(256);
this.histCounts[0] = this.cells;
this.uniqueSignatures = 0;
this.background = 0;
this.tickCount = 0;
// Precompute toroidal Moore-8 neighbor lookup tables
this.neighbors = Array.from({ length: 8 }, () => new Uint32Array(this.cells));
for (let y = 0; y < this.height; y++) {
const ym = (y + this.height - 1) % this.height;
const yp = (y + 1) % this.height;
for (let x = 0; x < this.width; x++) {
const xm = (x + this.width - 1) % this.width;
const xp = (x + 1) % this.width;
const i = y * this.width + x;
this.neighbors[0][i] = ym * this.width + xm;
this.neighbors[1][i] = ym * this.width + x;
this.neighbors[2][i] = ym * this.width + xp;
this.neighbors[3][i] = y * this.width + xm;
this.neighbors[4][i] = y * this.width + xp;
this.neighbors[5][i] = yp * this.width + xm;
this.neighbors[6][i] = yp * this.width + x;
this.neighbors[7][i] = yp * this.width + xp;
}
}
}
// Load a compact bit-packed Base64 pattern evolved offline via GA2 (cf. Herasymov
ga_core.js)
Use code with caution.
seedFromBase64(base64Str, offsetX = 0, offsetY = 0, patchW = 32, patchH = 32) {
const bin = typeof atob === "function"
? Uint8Array.from(atob(base64Str), (c) => c.charCodeAt(0))
: Uint8Array.from(Buffer.from(base64Str, "base64"));
for (let py = 0; py < patchH; py++) { const ty = (offsetY + py) % this.height;
for (let px = 0; px < patchW; px++) {
const bitIdx = py * patchW + px;
const bit = (bin[bitIdx >>> 3] >>> (bitIdx & 7)) & 1;
const tx = (offsetX + px) % this.width;
this.field[ty * this.width + tx] = bit ^ this.background;
}
}
}
// Deterministic pseudo-random seeding via xorshift32
seedDeterministic(seed, densityQ16 = 0x2000) {
const rng = createXorShift32(seed);
for (let i = 0; i < this.cells; i++) {
const rQ16 = rng() >>> 16; // [0, 65535]
this.field[i] = rQ16 < densityQ16 ? 1 : 0;
}
}
step() {
this.tickCount++;
const rule = (this.tickCount & 1) ? this.ruleA : this.ruleB;
const nextBg = (rule >>> (this.background ? 17 : 0)) & 1;
const devRule = deviationRule18(rule, this.background, nextBg);
const [N0, N1, N2, N3, N4, N5, N6, N7] = this.neighbors;
const f = this.field;
const nxt = this.next;
const hist = this.history;
const counts = this.histCounts;
let activeUnique = 0;
for (let i = 0; i < this.cells; i++) {
const n =
f[N0[i]] + f[N1[i]] + f[N2[i]] + f[N3[i]] +
f[N4[i]] + f[N5[i]] + f[N6[i]] + f[N7[i]];
const devState = (devRule >>> (n + 9 * f[i])) & 1;
nxt[i] = devState;
const prevCode = hist[i];
const currCode = ((prevCode << 1) & 0xff) | devState;
if (prevCode !== currCode) {
counts[prevCode]--;
counts[currCode]++;
hist[i] = currCode;
}
}
for (let sig = 1; sig < 256; sig++) {
if (counts[sig] > 0) activeUnique++; }
this.uniqueSignatures = activeUnique;
this.background = nextBg;
const swap = this.field;
this.field = this.next;
this.next = swap;
}
getVolatilityQ16() {
return ((this.uniqueSignatures << 16) / 255) | 0;
}
renderToCLUT8(fb, scale = 4, rampBase = 0, lanternX = -1, lanternY = -1, radius = 140) {
const px = fb.pixels;
const fbW = fb.width;
const fbH = fb.height;
const rSqMax = radius * radius;
for (let cy = 0; cy < this.height; cy++) {
const y0 = cy * scale;
if (y0 >= fbH) break;
const rowOff = cy * this.width;
for (let cx = 0; cx < this.width; cx++) {
const pop = POPCOUNT_8[this.history[rowOff + cx]];
if (pop === 0) continue;
const x0 = cx * scale;
if (x0 >= fbW) break;
let activeRamp = rampBase;
let boost = pop << 2;
if (lanternX >= 0) {
const dx = lanternX - x0;
const dy = lanternY - y0;
const distSq = dx * dx + dy * dy;
if (distSq < rSqMax) {
activeRamp = 64;
boost += (((rSqMax - distSq) * 24) / rSqMax) | 0;
}
}
const shade = boost > 63 ? 63 : boost;
const colorIdx = activeRamp + shade;
for (let sy = 0; sy < scale && y0 + sy < fbH; sy++) {
const dstRow = (y0 + sy) * fbW + x0;
const maxSx = Math.min(scale, fbW - x0);
px.fill(colorIdx, dstRow, dstRow + maxSx);
}
}
} }
}
export function diffuseQuarantinedSheafQ16(
stalkU,
stalkV,
quarantineMaskV,
baseAlphaQ16,
caVolatilityQ16
) {
const effectiveAlphaQ16 = baseAlphaQ16 + Q16.mul(baseAlphaQ16, caVolatilityQ16);
const len = Math.min(16, stalkU.length, stalkV.length);
for (let k = 0; k < len; k++) {
if (((quarantineMaskV >>> k) & 1) === 0) continue;
const delta = stalkU[k] - stalkV[k];
stalkV[k] = (stalkV[k] + Q16.mul(effectiveAlphaQ16, delta)) | 0;
}
}
---
## 4. Recommended Integration Pipeline
1. **Offline Rule & Seed Discovery (`GA2`):** Run Herasymov’s `evolveOnePopulation`
(`ga_core.js`) offline with `score = 'max_recovery'` to discover pairs of 18-bit rules $(R_A, R_B)$
and compact bit-packed seeds that sustain high `uniqueSignatures` without saturating to
uniform background. Export the winning initial state via `packFieldToBase64`.
2. **Harbor Fog & Lantern Plume Overlay (`pocket_world_graphics.mjs`):** Instantiate a
`HarborCellularField(120, 68, ruleA, ruleB)` seeded with the evolved pattern. Call
`renderToCLUT8(fb, 4, 0, lanternX, lanternY)` after `LanternNormalLitSurface.renderLitFacade`
so `POPCOUNT_8` wisps modulate the night-blue ramp (`0–63`) and warm lantern ramp (`64–
127`) in pure integer math.
3. **Deterministic Sheaf Coupling (`pocket_world_core.mjs`):** Pass `caField.getVolatilityQ16()`
into `diffuseQuarantinedSheafQ16` during each world tick so harbor atmospheric turbulence
drives faction gossip propagation while `ClueQuarantineGate` strictly blocks
`UNESTABLISHED` clue bits.
---
## References
1. **Herasymov, S. (`xcontcom`).** (2025–2026). *Evolving Cellular Automata* & `initial-state-
evolution` (`GA2/ca_core.js`, `GA2/ga_core.js`, `GA2/rng.js`). GitHub Repository: `https://
github.com`.
2. **Borealiscodes.** (2026). *Harbor-Lantern-Pocket-World: Zero-Dependency Q16.16 CLUT8
Gothic Harbor Pocket World, Cellular Sheaf Faction Memory & UNESTABLISHED Clue
Quarantine* (`src/pocket_world_graphics.mjs`). GitHub Repository: `https://github.com`. 3. **Hansen, J., & Ghrist, R.** (2019). *Toward a Spectral Theory of Cellular Sheaves*. Journal
of Applied and Computational Topology, 3(4), 315–358. (Foundational sheaf Laplacian diffusion
formalism).
