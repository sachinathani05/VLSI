# StrongARM Latch Comparator — GPDK045 45nm
 
**Tool:** Cadence Virtuoso IC615 · Spectre MMSIM121 · ADE L / ADE XL · Assura DRC / LVS / RCX
**PDK:** GPDK045 v5.0 · 45nm · signed off at the PDK-nominal **VDD = 1.1V**
**OS:** CentOS 6 32-bit Linux · VMware Workstation Pro
**Library:** `OTA_Projet` · Cells: `strongarm_latch`, `strongarm_tb`, `strongarm_tb_os`, `strongarm_tb_kb`, `strongarm_tb_fmax` · Extracted view: `av_extracted3`
 
> **Project 5 of 6** in a mixed-signal IC design portfolio targeting Analog Layout and AMS Design Engineer roles. This cell becomes the transistor-level comparator of the SAR ADC (next project).
 
---
 
> **Project narrative:** A StrongARM dynamic latch comparator, designed from first principles, characterized pre-layout (decision time vs input, offset, kickback, energy, PVT, maximum clock rate), laid out with an ABBA common-centroid input pair and dummies, and signed off post-layout across all 9 PVT corners at the PDK-nominal 1.1V. The reference guide's topology turned out to burn **static current during reset**; it was replaced with Razavi's 11-transistor version. The PDK's Monte Carlo applies mismatch **globally**, so offset was measured with a custom per-device `delvto` script, later rebuilt to run on the **extracted** netlist (per finger). The first extraction **failed the energy spec** (103.7 fJ); a three-way netlist experiment (devices / wire C / wire R) located the penalty, and shrinking the P/Q precharge switches (which had 8× reset margin) recovered it. A manual **electromigration** check found the tail-source via at **3× its RMS limit**; a 2×2 via array fixed it. The extraction also showed that **ABBA cannot cancel a U-shaped well-proximity profile**; the resulting systematic offset was measured at 1mV and accepted. Final result: **48.7ps** decision time at 10mV, **82.4fJ** per comparison, **9.8mV** kickback, all post-layout.
 
---
 
## Table of Contents
 
1. [What Is a StrongARM Latch and Why Build One](#1-what-is-a-strongarm-latch-and-why-build-one)
2. [Design Specifications](#2-design-specifications)
3. [Topology and Sizing](#3-topology-and-sizing)
4. [How It Works — The Four Phases](#4-how-it-works--the-four-phases)
5. [Schematic Entry and Debug History](#5-schematic-entry-and-debug-history)
6. [Pre-Layout Simulations (Sims 1–7)](#6-pre-layout-simulations-sims-17)
7. [Schematic Evolution Before Layout](#7-schematic-evolution-before-layout)
8. [Layout](#8-layout)
9. [Post-Layout Verification and the Energy Fix](#9-post-layout-verification-and-the-energy-fix)
10. [Electromigration Check and Fix](#10-electromigration-check-and-fix)
11. [Dummies and Well-Proximity Effect](#11-dummies-and-well-proximity-effect)
12. [Signoff at VDD = 1.1V](#12-signoff-at-vdd--11v)
13. [Post-Layout Monte Carlo](#13-post-layout-monte-carlo)
14. [Results Summary](#14-results-summary)
15. [Key Engineering Learnings](#15-key-engineering-learnings)
16. [Known Limitations and Future Work](#16-known-limitations-and-future-work)
17. [Environment and 32-bit Workarounds](#17-environment-and-32-bit-workarounds)
---
 
## 1. What Is a StrongARM Latch and Why Build One
 
A StrongARM latch is a **clocked comparator**: on every clock edge it decides whether INP or INN is larger and produces a full rail-to-rail digital output. It is the standard comparator in SAR ADCs, sense amplifiers and high-speed receivers because it has:
 
- **Zero static power** — current flows only while it is deciding.
- **Rail-to-rail outputs** directly, with no extra gain stage.
- **Offset dominated by one differential pair** (MN1/MN2), so matching effort is focused in one place.
The name has nothing to do with strength: it comes from Digital Equipment Corporation's StrongARM processor, where the circuit was used.
 
**Why this project demonstrates depth:** a dynamic comparator has no DC operating point to analyse. Its behaviour is a sequence of phases (integrate, hand off, regenerate), its speed is logarithmic in the input, its offset is a statistical quantity that the PDK's own Monte Carlo could not measure here, and its layout directly sets systematic offset, energy and reliability. All of these were characterized pre- and post-layout, across PVT, with mismatch, and checked for electromigration.
 
---
 
## 2. Design Specifications
 
Final values are **post-layout (`av_extracted3`), VDD = 1.1V, ΔVin = 10mV**, unless noted.
 
| Parameter | Target | Measured | Status |
|---|---|---|---|
| Decision time, TT/27°C | < 500ps | 48.7ps | ✅ PASS (10×) |
| Decision time, worst PVT (SS/125°C) | < 500ps | 94.4ps | ✅ PASS (5.3×) |
| Energy per comparison, TT/27°C | < 100fJ | 82.4fJ | ✅ PASS (18% margin) |
| Energy per comparison, worst PVT (FF/125°C) | < 100fJ | 92.2fJ | ✅ PASS (9/9 corners) |
| Average power at 1GHz | < 100µW | 82.4µW | ✅ PASS |
| Kickback (differential, 1kΩ source) | < 20mV | 9.8mV | ✅ PASS |
| Input-referred offset, 3σ (post-layout MC) | < 10mV | 33.4mV | ❌ FAIL (documented, §16) |
| Systematic offset (layout) | — | 1.03mV | ✅ Recorded |
| Maximum clock frequency (schematic, 1.2V) | ≥ 1GHz | ≈ 5GHz | ✅ PASS |
| Electromigration, tail-source via (RMS) | < 100% | 71% (1.1V) / 77% (1.2V) | ✅ PASS |
| DRC | Clean | 0 violations | ✅ PASS |
| LVS | Clean | Matched (13 devices) | ✅ PASS |
 
---
 
## 3. Topology and Sizing
 
![Topology with final sizing](Images/topology_final_sizing.png)
*Corrected 11-transistor StrongARM (Razavi, IEEE SSC Magazine 2015, Fig. 1(b)) with final sizes. Two dummies (MD1/MD2) were added later for layout matching.*
 
| Instance | Razavi | Type · final size | Role |
|---|---|---|---|
| MT | M7 | NMOS · 4µm, nf=2 | Clocked tail; starts evaluation when CLK rises |
| MN1 / MN2 | M1 / M2 | NMOS · 2µm × m=2 | Input pair; split in halves for ABBA common-centroid |
| MN3 / MN4 | M3 / M4 | NMOS · 2µm, nf=2 | NMOS cross-coupled pair, stacked on P/Q |
| MP1 / MP2 | M5 / M6 | PMOS · 4µm, nf=2 | PMOS cross-coupled pair; restores the winning output to VDD |
| MRN / MRP | S3 / S4 | PMOS · 2µm | Precharge OUTN/OUTP to VDD |
| S1 / S2 | S1 / S2 | PMOS · 1µm | Precharge P/Q to VDD (reduced from 2µm after PEX, §9) |
| MD1 / MD2 | — | NMOS · 2µm | Input-pair dummies: D = TAIL, S = G = B = VSS (§11) |
 
All devices L = 45nm. Nodes: **OUTN/OUTP** (Razavi X/Y) are the outputs; **P/Q** sit between the input pair and the NMOS latch and are the integrating nodes; **TAIL** is the common source of MN1/MN2.
 
---
 
## 4. How It Works — The Four Phases
 
![Four phases](Images/four_phases.png)
*Idealised node voltages through one comparison (INP > INN).*
 
| Phase | CLK | What happens | Ends when |
|---|---|---|---|
| 1 Precharge | 0 | MT off; S1/S2/MRN/MRP hold P, Q, OUTP, OUTN at VDD | CLK rises |
| 2 Integrate | 1 | MN1/MN2 discharge C_P and C_Q at different rates; \|V_P − V_Q\| grows linearly (pre-gain) | P/Q reach VDD − V_THN |
| 3 Hand-off | 1 | MN3/MN4 turn on; OUTP/OUTN start to fall; little regeneration (C_OUT > C_PQ) | Outputs reach VDD − \|V_THP\| |
| 4 Regenerate | 1 | MP1/MP2 turn on: full CMOS latch, exponential split with τ = C_OUT/(g_mn + g_mp) | Decision held until CLK falls |
 
**Decision time:** t_d ≈ t_phase2 + τ · ln((VDD/2) / (A_v · ΔV_in)). Each 10× smaller input adds only 2.3τ; as ΔV_in → 0, t_d → ∞ (metastability).
 
---
 
## 5. Schematic Entry and Debug History
 
### 5.1 The Reference Guide's Topology Flaw
 
![Guide topology flaw](Images/guide_topology_flaw.png)
*Left: the guide's reset contention path. Right: the corrected stack, broken by MT.*
 
The project guide wired MN1/MN2 drains straight to the outputs and MN3/MN4 sources to VSS (no P/Q nodes, no S1/S2). During reset, MRP (gate = CLK = 0) pulls OUTP up while MN4 (gate = OUTN ≈ VDD, source = VSS) pulls it down: **DC current for the whole reset**, with OUTP settling at a ratioed level. **Fix:** MN1/MN2 drains → P/Q; MN3/MN4 sources → P/Q (the latch stacks on the input pair, and MT breaks the path); add S1/S2 to precharge P/Q. Result: Razavi's 11-transistor Fig. 1(b).
 
### 5.2 Schematic
 
![StrongARM schematic](Images/strongarm_latch_schematic.jpg)
*`strongarm_latch` schematic — final sizes, dummies MD1/MD2, all nets named.*
 
### 5.3 Debug History
 
1. **Unnamed internal nets** made traces unreadable → named P, Q, TAIL, OUTP, OUTN.
2. **OUTP/OUTN labels swapped** → output polarity check failed → relabelled (INP > INN must give OUTP = 1).
3. **NMOS bulk tied to source** → all NMOS bulks to VSS.
4. **Decision time read from a rising crossing in reset** (1.618ns) → measure the **falling** OUTN crossing, clipped to the evaluation window.
### 5.4 Testbench
 
![Testbench](Images/strongarm_tb_schematic.jpg)
*`strongarm_tb` — VCM = 0.6V, INP/INN = VCM ± DV/2, CLK 1GHz (490ps high, 10ps edges), 5fF output loads.*
 
| Measurement | ADE expression |
|---|---|
| Decision time | `cross(clip(VT("/OUTN") 1.105n 1.6n) VDD/2 1 "falling") - 1.105n` |
| Energy per cycle | `-VDD * average(clip(IT("/V0/PLUS") 1.1n 11.1n)) * 1n` |
| Clock power | `average(clip(-VT("/CLK") * IT("/V3/PLUS") 1.1n 11.1n))` |
| Reset level | `value(VT("/XDUT/P") 2.099n)` |
| Tail current (EM) | `average` / `rms` / `ymax(abs())` of `clip(IT("/XDUT/MT/S") 1.1n 11.1n)` |
 
---
 
## 6. Pre-Layout Simulations (Sims 1–7)
 
Sims 1–7 used the original schematic (no fingering, S1/S2 = 2µm) at VDD = 1.2V. §7 shows how the numbers moved as the schematic was prepared for layout.
 
### 6.1 Sim 1 — Functionality (ΔVin = 200mV)
 
![Sim 1 functionality](Images/sim1_functionality.jpg)
*CLK, P, Q, OUTP, OUTN over one comparison: P falls first, then OUTN; clean reset.*
 
Correct polarity (OUTP high for INP > INN), clean reset, no static current once decided. Order after the CLK edge: P crosses VDD/2 at 1113.6ps, Q at 1126.5ps, OUTN at 1129.5ps — integration first, then regeneration. t_d = 24.5ps. Internal nodes overshoot to ≈ 1.3V right after CLK edges (clock feedthrough through the precharge switches' C_GD).
 
### 6.2 Sim 2 — Decision Time vs Input, τ and Pre-Gain
 
![td vs input](Images/td_vs_dvin.png)
*Decision time vs ΔV_in (log axis): straight (logarithmic) at small inputs, phase-2 dominated above ~44mV.*
 
| Result | Value |
|---|---|
| t_d at 10mV | 42.5ps (11.7× margin) |
| τ_eff (slope over 1–10mV) | 7.4ps |
| Model check | Predicted t_d(4.54mV) = 48.4ps vs measured 47.6ps |
| Measured pre-gain A_v | 2.95 (not the textbook 4: velocity saturation at 45nm) |
| Split at 10mV | ≈ 20.4ps phase 2 + 22.2ps regeneration |
 
### 6.3 Sim 3 — Input-Referred Offset (Monte Carlo)
 
![Offset ramp](Images/sim3_offset_ramp.jpg)
*Offset testbench: slow ramp on INP; the cycle where OUTP − OUTN changes sign gives the offset.*
 
**The PDK's Monte Carlo could not be used:** the GPDK045 models are plain BSIM cards (not subcircuit-wrapped), so ADE XL applied mismatch as a **global** shift to every device and the offset read ≈ 0. Instead, a script gives each device its own random `delvto` with σ = A_VT / (√2·√(WL)) (A_VT = 4mV·µm assumed; the PDK publishes none), and a slow ramp finds each sample's flip point. Validation: zero-mismatch run → 0.000mV; +5mV on MN1 alone → +5.4mV.
 
![Monte Carlo offset — schematic](Images/mc_offset_schematic.png)
*200 samples: Gaussian; offset tracks MN1−MN2; regression breakdown by device.*
 
| Result | Value |
|---|---|
| σ / 3σ | 10.5mV / 31.5mV (❌ vs 10mV) |
| Contribution MN1/MN2 | 9.8mV (in full) |
| Contribution MN3/MN4 | 2.9mV (÷4.9 — divided by the gain in front of them) |
| Contribution MP1/MP2 | 1.4mV (÷6.9) |
 
### 6.4 Sim 4 — Kickback (1kΩ Source)
 
![Kickback](Images/sim4_kickback.jpg)
*INP relative to its ideal source (INP − INP_S): common-mode dip at CLK rising, spike at CLK falling, small differential part.*
 
| Kick | Cause | Original schematic |
|---|---|---|
| CLK rising, common-mode | TAIL drops → C_GS of MN1/MN2 | −117mV |
| CLK falling, common-mode | P/Q jump to VDD → C_GD | +175mV |
| Differential peak | P and Q move at different rates | 18.5mV ✅ |
| Residue at next decision | Drained by the 1kΩ | ≈ 0 |
 
In a SAR ADC the residue must stay below ½ LSB (≈ 2.35mV at 8 bits, 1.2V full scale) when the next decision starts.
 
### 6.5 Sim 5 — Energy and Supply Current
 
![Supply current](Images/ivdd_one_comparison.png)
*VDD current over one comparison: feedthrough at CLK rising, the PMOS/NMOS fight during regeneration, peak at reset.*
 
E_VDD = 95.2fJ, clock driver 4.2fJ. Charge splits ~50/50 between evaluation (40.8fC) and reset (38.0fC). About half the energy is the **short-circuit fight** during regeneration, not C·V².
 
### 6.6 Sim 6 — PVT Corners (ADE XL, schematic, 1.2V)
 
| t_d (ps) | −40°C | 27°C | 125°C |
|---|---|---|---|
| FF | 26.6 | 31.4 | 42.6 |
| TT | 33.7 | 42.5 | 62.0 |
| SS | 40.8 | 55.3 | 85.0 |
 
| E_VDD (fJ) | −40°C | 27°C | 125°C |
|---|---|---|---|
| SS | 85.5 | 89.4 | 93.7 |
| TT | 90.5 | 95.2 | 101.2 ❌ |
| FF | 93.4 | 98.9 | 105.5 ❌ |
 
Hot is slow (mobility loss outweighs the V_TH drop at V_ov ≈ 0.2V). Fast and hot cost energy (stronger short-circuit fight, more leakage).
 
### 6.7 Sim 7 — Maximum Clock Frequency
 
![fmax sweep](Images/fmax_sweep.png)
*Full-swing decision (left) fails at T = 150ps; reset (right) holds down to ~100–120ps.*
 
f_max ≈ **5GHz** at TT/27°C, limited by the full-swing decision, not the reset. The reset needs only ~50–60ps of the 490ps available at 1GHz: **8× margin**, which later justified shrinking S1/S2.
 
---
 
## 7. Schematic Evolution Before Layout
 
Each layout-driven change was re-simulated (TT/27°C, 10mV, 1.2V) so the post-layout comparison has a valid reference.
 
| Schematic version | t_d | E_VDD | Why it changed |
|---|---|---|---|
| Original (no fingers) | 42.5ps | 95.2fJ | — |
| nf = 2 everywhere | 36.7ps | 83.6fJ | Shared drains: less C on P/Q and outputs |
| (slip) MT at 2µm | 50.8ps | — | Half the tail current |
| MN1/MN2 as 2µm × m=2 | 39.0ps | 88.1fJ | Separate halves for ABBA, each with its own drain |
| + S1/S2 → 1µm | 37.2ps | 84.0fJ | Less C on P/Q |
| + dummies MD1/MD2 (final) | 37.8ps | 86.7fJ | Dummy junction on TAIL (§11) |
 
---
 
## 8. Layout
 
### 8.1 Floorplan
 
![Full layout](Images/strongarm_layout_full.jpg)
*`strongarm_latch` layout, 5 × 10µm (50µm²): four rows mirrored about the vertical centre line; n-well and guard rings visible.*
 
| Row (top → bottom) | Devices | Rule |
|---|---|---|
| PMOS (n-well) | S1 · MRN · MP1 \| MP2 · MRP · S2 | Right side mirrored |
| NMOS latch | MN3 \| MN4 | Under MP1/MP2 (shared output drains) |
| Input pair | MD1 · MN1a · MN2a · MN2b · MN1b · MD2 | ABBA common-centroid + dummies |
| Tail | MT, centred | Short TAIL |
 
The stack order *is* the floorplan: every P/Q/OUTP/OUTN/TAIL connection becomes a short, mirror-identical vertical drop. A two-row alternative (inputs and latch side by side) was rejected: P/Q would become long crossing nets with C_P ≠ C_Q.
 
![Input pair zoom](Images/strongarm_layout_input_pair.jpg)
*Input pair: MD1 · MN1a · MN2a · MN2b · MN1b · MD2. Only TAIL diffusion is shared; P and Q keep separate, identical drains.*
 
### 8.2 Routing Rules
 
- M1 horizontal straps, M2 vertical, M3 horizontal crossings; ≥ 2 vias per layer change on power.
- **CLK routed symmetrically** — it couples into P/Q and the outputs, so any asymmetry becomes systematic offset.
- **OUTP/OUTN cross-coupling crossed on the centre line**, both nets making the same layer jumps.
- INP/INN enter from the bottom, away from CLK and the outputs.
### 8.3 Wells, Guard Rings and DRC Debug History
 
PMOS sit in **one merged n-well** with an N+ ring to VDD. GPDK045 has no p-well layer: NMOS sit in the p-substrate, framed by a **P+ ring to VSS**.
 
| DRC error | Meaning | Fix |
|---|---|---|
| `nwell_conn_StampErrorFloat` | Floating n-well | N+ taps/ring to VDD |
| NW.SP.2 | Separate wells assumed at different potentials | One merged n-well |
| LATCHUP.1 | P+/N+ too far from a tap (PNPN thyristor risk) | Guard rings |
| OXIDE.A.1 / METAL1.A.1 / METAL1.SP.1.1 | Tiny islands, spacing | Clean-up via the error browser |
 
![DRC clean](Images/drc_clean.jpg)
*Assura DRC: 0 violations.*
 
![LVS match](Images/lvs_match.jpg)
*Assura LVS: schematic and layout match (13 devices).*
 
---
 
## 9. Post-Layout Verification and the Energy Fix
 
### 9.1 Method
 
Assura RCX (RC), simulated through a **config view** on each testbench (`strongarm_latch` → extracted view), so the same ADE states run on schematic or layout.
 
![Config view](Images/config_hierarchy_editor.jpg)
*Hierarchy Editor: `strongarm_latch` bound to `av_extracted3`.*
 
### 9.2 First Extraction Failed the Energy Spec — Root Cause and Fix
 
First post-layout run: **52.5ps, 103.7fJ ❌**. The extracted netlist was simulated three ways — devices only, + wire C, + wire R:
 
![PEX penalty breakdown](Images/pex_penalty_breakdown.png)
*Same extracted netlist simulated three ways.*
 
- **Device geometry dominated** (+7.6ps, +9.3fJ). Part of it is an extraction artefact: the shared middle diffusion of each nf=2 device is counted once per finger (output junction area 0.76 → 1.18µm²), so post-layout numbers are a **pessimistic bound**.
- **Wire resistance slowed the latch (+2.2ps) but saved energy (−1.4fJ):** series R limits the short-circuit fight current; capacitor-charging energy is independent of R.
**Fix:** S1/S2 had 8× reset margin (Sim 7), and P/Q count twice in the energy budget. S1/S2 shrunk 2µm → 1µm, layout updated in place (mirror-symmetric), DRC/LVS/PEX repeated: **49.9ps, 98.9fJ ✅**, clock power 5.6 → 4.3µW, reset still reaches VDD.
 
### 9.3 Wire-Capacitance Symmetry
 
| Net pair | Wire C (fF) | Difference |
|---|---|---|
| OUTP / OUTN | 1.501 / 1.472 | 1.9% |
| **P / Q** | 1.454 / 1.443 | **0.8%** |
 
P/Q matching matters most: they act in phase 2 when the signal is still tiny, so their mismatch is input-referred directly. Output mismatch acts after the gain and is divided by it.
 
---
 
## 10. Electromigration Check and Fix
 
No EM tool was available (the Virtuoso Power System IR/EM option needs a separate licence), so EM was checked by hand: measure the branch current in simulation, divide by the GPDK045 limits (**2mA/µm** for metal, **0.1mA per via**). The tail transistor's source carries the latch's **entire** discharge — its average matched the VDD average in both views.
 
| MT-source vias | Average / via | RMS / via | Verdict |
|---|---|---|---|
| 1 (first layout) | 83% | 303% | ❌ |
| 1×2 | 41% | 152% | ❌ on RMS |
| **2×2 (final)** | **21%** | **76%** | ✅ |
 
**RMS sets the via count**, not the average: wear-out follows the real current pulses (2.6mA peaks, 83µA average). The metal strap is a separate decision: 308µA RMS needs ≥ 0.152µm, so the strap is **0.2µm** with a local pad for the 2×2 via array. VSS pin also → 2×2.
 
![MT source via fix](Images/strongarm_layout_mt_vias.jpg)
*Tail-source strap (0.2µm) with the 2×2 via array, and the 2×2 VSS pin.*
 
| Final layout | 1.2V | 1.1V |
|---|---|---|
| I_MT avg / RMS / peak | 83.2µA / 308.5µA / 2.63mA | 74.9µA / 282µA / 2.48mA |
| Per via, RMS (4 vias) | 77µA (77%) ✅ | 71µA (71%) ✅ |
| 0.2µm strap, RMS | 1.54mA/µm (77%) ✅ | 1.41mA/µm ✅ |
 
The via fix made the peak rise 6% (2.48 → 2.63mA): lower resistance in the discharge path gives a sharper spike — the same reason t_d improved by 0.6ps.
 
---
 
## 11. Dummies and Well-Proximity Effect
 
### 11.1 Dummy Devices
 
Outer fingers of a matched row see a different diffusion edge (STI/LOD stress) and poly etch than inner ones; dummies make every real finger an inner finger. Each dummy is **abutted** to the outer MN1 finger, whose outer diffusion is TAIL.
 
| Dummy wiring (schematic, 1.2V) | t_d | E_VDD | ΔE |
|---|---|---|---|
| No dummies | 37.2ps | 84.0fJ | — |
| D = S = TAIL | 38.3ps | 88.9fJ | +4.9fJ |
| **D = TAIL, S = G = B = VSS (final)** | **37.8ps** | **86.7fJ** | **+2.7fJ** |
 
Tying the outer side to VSS (which never swings) halved the cost. Post-layout the real penalty was only **+0.8fJ**, because in layout the inner junction *is* MN1's own TAIL diffusion. The common advice "tie all four dummy terminals to VSS" applies only to a dummy on its own diffusion: for an abutted dummy it would short TAIL to VSS, bypass MT, and fail LVS.
 
### 11.2 Well-Proximity Effect (WPE) — ABBA Is Not a Cure-All
 
The extractor writes `sca` (distance-to-well-edge parameter) for every finger. Input row in `av_extracted3`:
 
| Position | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Device | MD1 | MN1a | MN2a | MN2b | MN1b | MD2 |
| sca | 0.617 | **0.524** | **0.407** | **0.404** | **0.502** | 0.583 |
 
MN1 averages 0.513, MN2 0.405. The profile is **U-shaped**, and ABBA hands both high outer positions to MN1. **ABBA cancels linear gradients, not symmetric ones.** ABAB would cut the difference ~6× but loses linear-gradient immunity and is harder to route.
 
**Decision:** measured post-layout **systematic offset = 1.03mV**, ≪ the 31.5mV random 3σ and inside ½ LSB of the SAR → ABBA kept.
 
---
 
## 12. Signoff at VDD = 1.1V
 
The GPDK045 model report gives **1.1V** as nominal for core devices; all earlier work used 1.2V. After the final layout (EM vias + dummies) was re-extracted as `av_extracted3` (coupled extraction) and re-checked at 1.2V (49.3ps / 99.7fJ), every measurement was repeated at 1.1V.
 
### 12.1 Nominal (TT/27°C)
 
![Post-layout transient](Images/postlayout_transient_1p1V.jpg)
*Post-layout comparison at 1.1V, ΔVin = 10mV.*
 
| TT/27°C | Schematic 1.2V | Schematic 1.1V | Post-layout 1.2V | **Post-layout 1.1V** |
|---|---|---|---|---|
| t_d | 37.8ps | 37.6ps | 49.3ps | **48.7ps** |
| E_VDD | 86.7fJ | 71.7fJ | 99.7fJ | **82.4fJ** |
| Clock power | — | 2.66µW | — | **4.23µW** |
| Reset P / Q | — | 1.0994 / 1.0996V | — | **1.0993 / 1.0994V** |
 
- **Energy ≈ VDD²** (×0.84), slightly better because the PMOS/NMOS fight is weaker at lower supply.
- **t_d did not move:** t ≈ C·ΔV/I, and the swing and the current both fall ~8% (velocity-saturated devices give I ∝ V_ov). This breaks down near the stack headroom (~0.9–1.0V).
- **Clock power is 1.6× higher post-layout:** ΔP = 1.57µW at 1GHz → ≈ 1.3fF of CLK wiring (CLK runs to five gates across the cell).
### 12.2 PVT (ADE XL, post-layout, 1.1V)
 
![ADE XL corners](Images/adexl_pvt_postlayout_1p1V.jpg)
*ADE XL results: 3 process corners × 3 temperatures on `av_extracted3`.*
 
| t_d (ps) | −40°C | 27°C | 125°C |
|---|---|---|---|
| FF | 30.8 | 36.3 | 48.5 |
| TT | 38.9 | **48.7** | 70.0 |
| SS | 46.7 | 62.5 | **94.4** |
 
| E_VDD (fJ) | −40°C | 27°C | 125°C |
|---|---|---|---|
| SS | 74.1 | 77.6 | 81.9 |
| TT | 78.3 | **82.4** | 88.0 |
| FF | 81.1 | 85.9 | **92.2** |
 
**All 9 corners pass both specs** (at 1.2V, energy had failed 3 of 9). Speed and energy have **different** worst corners because V_TH pushes them opposite ways: high V_TH + low mobility (SS, hot) is slowest; low V_TH (FF, hot) widens the PMOS/NMOS conduction overlap and raises leakage, so it costs the most energy.
 
### 12.3 Kickback (1kΩ Source)
 
![Kickback post-layout](Images/kickback_postlayout_1p1V.jpg)
*Post-layout kickback at 1.1V: INP − INP_S.*
 
| | Schematic 1.2V | Schematic 1.1V | Post-layout 1.2V | **Post-layout 1.1V** |
|---|---|---|---|---|
| Common-mode down / up | −115 / +140mV | −111 / +123mV | −108 / +133mV | **−108 / +118mV** |
| Differential peak | 15.3mV | 11.2mV | 13.2mV | **9.8mV** |
| Residue at next decision | 0.65µV | 0.70µV | −2.6µV | **−2.5µV** |
 
Differential kickback fell ~27% for an 8% supply drop: the largest P−Q gap scales with VDD − V_TH (≈ 0.87×), and slower edges give less C·dV/dt while the source has more time to drain the charge (≈ 0.85×).
 
---
 
## 13. Post-Layout Monte Carlo
 
The schematic MC script was rebuilt for the extracted netlist ([`mc_post.py`](mc_post.py)): every finger (MN1, MN1_1__rcx, …, 20 devices including dummies) gets its own `delvto`, with the same σ formula, so the two runs are comparable. Validation: zero test **0.999mV** (reproduces the ADE systematic offset); +5mV on MN1 → **+5.40mV** (schematic: 5.4mV). 17.8s per run.
 
![Monte Carlo offset — post-layout](Images/mc_offset_postlayout.png)
*Post-layout Monte Carlo (200 runs, 1.1V) vs the schematic Monte Carlo.*
 
| | Schematic MC (1.2V) | Post-layout MC (1.1V) | 95% interval |
|---|---|---|---|
| Mean | ≈ 0 | **0.42mV** | −1.1 … +2.0mV |
| σ | 10.5mV | **11.1mV** | 10.1 … 12.3mV |
| 3σ | 31.5mV | **33.4mV** | |
| Inside ±10mV | — | 64.5% | |
 
- **σ is unchanged within statistics:** random offset comes from the devices, which layout does not change.
- **The mean cannot resolve the 1mV systematic offset:** its uncertainty is σ/√200 ≈ 0.79mV. The zero test measures the systematic part; Monte Carlo measures σ.
- **Debug:** the first batch used the testbench's ±10mV ramp — 75/200 runs never flipped, and the survivors gave a truncated σ of 5.7mV. Re-run with ±50mV (≈ 4.5σ): 0 failures.
- **In a SAR ADC**, a fixed offset shifts every threshold equally: an offset error, not DNL/INL or missing codes. It is removed by calibration. Offset that *changes* (with common-mode, or hot-carrier drift on the input pair) is what causes nonlinearity.
---
 
## 14. Results Summary
 
| Metric | Value |
|---|---|
| Topology | 11-transistor StrongARM (Razavi Fig. 1(b)) + 2 dummies |
| Cell area | 5 × 10µm (50µm²) |
| t_d @ 10mV — schematic / post-layout (1.1V, TT/27°C) | 37.6ps / 48.7ps |
| t_d worst PVT (post-layout, SS/125°C) | 94.4ps |
| τ_eff / pre-gain A_v (schematic) | 7.4ps / 2.95 |
| Energy per comparison — schematic / post-layout (1.1V) | 71.7fJ / 82.4fJ |
| Energy worst PVT (post-layout, FF/125°C) | 92.2fJ (9/9 corners pass) |
| Kickback, differential — post-layout 1.1V | 9.8mV |
| Offset — systematic / random 3σ (post-layout MC) | 1.03mV / 33.4mV |
| f_max (schematic, 1.2V) | ≈ 5GHz |
| EM, tail-source via RMS (worst case 1.2V) | 77% |
| DRC / LVS | 0 violations / Matched |
 
---
 
## 15. Key Engineering Learnings
 
### Check the Reference Before Trusting It
 
The project guide's topology drew static current through the whole reset phase. Tracing which devices are on in each phase, before simulating, found it.
 
### A PDK's Monte Carlo Can Silently Measure Nothing
 
With plain BSIM model cards, ADE XL's mismatch shifted every device together, so a comparator offset read ≈ 0. A per-device `delvto` script, validated with a zero test and a single-device shift, measured it properly.
 
### Decompose a Post-Layout Failure Before Fixing It
 
Simulating the same extracted netlist as devices-only, + wire C, + wire R showed that device geometry, not wiring, caused most of the energy failure, and that part of it was an extraction artefact. That pointed straight at the cheapest fix (S1/S2, which had 8× margin).
 
### Electromigration Is Set by RMS, Not Average
 
One via on the tail source looked fine on average (83%) and was 3× over on RMS. Simulation and DRC both pass a layout that will wear out.
 
### Common Centroid Cancels Linear Gradients Only
 
A U-shaped well-proximity profile gave both high positions to one device in ABBA. Measuring the resulting offset (1mV) turned it into an informed decision instead of a guess.
 
### Size the Measurement Window From the Expected Result
 
A ±10mV ramp truncated a σ ≈ 11mV distribution and reported σ = 5.7mV. An identical-to-four-digits re-run after a supply change meant the change never reached the simulation. Both were caught by checking the result against an expectation.
 
### Use the PDK's Nominal Supply
 
Moving from 1.2V to the documented 1.1V fixed the 3 failing energy corners with no circuit change, while decision time stayed the same.
 
---
 
## 16. Known Limitations and Future Work
 
1. **Random offset (3σ = 33.4mV) fails the 10mV target.** Meeting it needs ~10× input-pair area (σ ∝ 1/√WL) or offset calibration; planned as calibration in the SAR ADC, where a fixed offset is only an offset error.
2. **A_VT = 4mV·µm is assumed**; the GPDK045 documentation gives no mismatch coefficient.
3. **The extractor double-counts shared middle diffusion** on nf=2 devices, so post-layout timing and energy are pessimistic bounds.
4. **Not yet run:** VDD ±10% corners (0.99V is near the stack headroom), f_max and Monte Carlo across corners at 1.1V, an alternating-input hysteresis test.
5. **Optional layout polish:** the vertical gaps could shrink the cell to ~5 × 8µm.
---
 
## 17. Environment and 32-bit Workarounds
 
| Issue | Fix |
|---|---|
| Raw 32-bit Spectre binary fails (`libabv.so not found`) | Run Spectre through the wrapper `MMSIM121/tools.lnx86/bin/spectre` |
| VM has Python 2.6 only | Scripts written for 2.6; files created with `cat > file << 'EOF'` heredocs (pasting long lines broke one script) |
| ADE XL Monte Carlo applies mismatch globally | Per-device `delvto` appended to each instance line in the netlist |
| Config view defaults (`myView`, `myLib`) | Recreate with the spectre template and top view `schematic`; launch ADE from the config's schematic |
| Coupled RCX error `cap_ground_layer 'pwell' not defined` | Reuse the LVS run of the working extraction |
| No IR/EM licence | Manual EM check from simulated avg/RMS/peak currents and the DRC manual's limits |
| `VAR("VDD")` returned nil in expressions | Hard-coded 0.55V / 1.1V; check that design variables are defined before using them |
| ADE netlist missing `VCM` value / `tran` line / mixed model sections | Read the netlist before batch runs; fix with `sed` |
| Automatic router added wires for false "opens" on looped nets | Hand-route matched analog cells |
 
---
 
## Supporting Documents
 
| File | Contents |
|---|---|
| [`StrongARM_Concept_Notes.docx`](StrongARM_Concept_Notes.docx) | Concepts from first principles, all simulations, layout, post-layout verification, EM, dummies/WPE, 1.1V signoff, post-layout MC, traps and predictions vs reality |
| [`StrongARM_Offset_Reliability_ESD_QA.docx`](StrongARM_Offset_Reliability_ESD_QA.docx) | Systematic vs random offset, failure mechanisms (EM, antenna, hot carriers, latch-up), ESD, and interview Q&A |
| [`mc_post.py`](mc_post.py) | Per-finger post-layout Monte Carlo script |
| [`../Project_04_6T_SRAM_Bit-Cell_Array_(8x8)/`](../Project_04_6T_SRAM_Bit-Cell_Array_(8x8)/) | 6T SRAM bit-cell, 8×8 array and read path |
 
