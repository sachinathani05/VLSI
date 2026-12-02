# 1.2 GHz Integer-16 Charge-Pump PLL — Full-Custom Layout — GPDK045 45nm

**Tool:** Cadence Virtuoso IC615 · Spectre MMSIM121 · ADE L · Assura DRC / LVS / RCX · SKILL
**PDK:** GPDK045 v5.0 · 45nm
**OS:** CentOS 6 32-bit Linux · VMware Workstation Pro
**Library:** `PLL_TOP` · Top cell: `SA_PLL_TOP` · Blocks: `VCO_merge`, `chargepump`, `pfd_v2`, `Divider`, `loop_filter`

> **Project 5** in a mixed-signal IC design portfolio targeting Analog Layout and Physical Design Engineer roles.

> **Circuit source and credit:** the schematic is a BUET student coursework design — [intmushfiq/Design-of-a-CMOS-Integer-16-Charge-Pump-PLL](https://github.com/intmushfiq/Design-of-a-CMOS-Integer-16-Charge-Pump-PLL) (MIT licence). Only the schematic was reused, with small layout-driven changes (§4). The floorplan, every block layout, the top-level integration, all verification and every number in this README are my own work.

---

> **Project narrative:** A complete charge-pump PLL — tri-state PFD, replica-bias charge pump, 7-stage current-starved ring VCO, TSPC ÷16 divider and a MIM/poly loop filter — laid out by hand from a written floorplan, block by block, and integrated into a 335 × 200 µm top level (≈ 9× smaller than the reference layout). Every layout decision was driven by a noise role: Vc (1 mV ≈ 1 MHz) gets the shortest junction and a coax-style shield, the 1.2 GHz clock is kept outside the VCO ring, UP/DN are routed around the charge pump's bias mirror, and three supply domains return to a single star ground. Via stacks were sized from simulated RMS currents, antenna violations were fixed by layer jumping, and the chip is DRC/LVS clean with two documented waivers. Getting RC extraction to run required finding and fixing two errors in the extraction rule deck. The most significant finding came from post-layout simulation: the loop behaves correctly, but the VCO runs ≈ 2.4× slower than in the schematic and cannot reach 1.2 GHz — root-caused to ≈ 7 fF of wiring capacitance on every ring node, about equal to the devices' own load. The re-size against the extracted parasitics is defined as the next step.

---

## Table of Contents

1. [What Is a Charge-Pump PLL and Why Lay One Out](#1-what-is-a-charge-pump-pll-and-why-lay-one-out)
2. [Design Specifications](#2-design-specifications)
3. [Floorplan](#3-floorplan)
4. [Schematic Changes Made for Layout](#4-schematic-changes-made-for-layout)
5. [VCO Layout](#5-vco-layout)
6. [Charge Pump Layout](#6-charge-pump-layout)
7. [PFD Layout](#7-pfd-layout)
8. [Divider Layout (TSPC ÷16)](#8-divider-layout-tspc-16)
9. [Loop Filter Layout (MIM Array + Poly R)](#9-loop-filter-layout-mim-array--poly-r)
10. [Block-Level EM Check](#10-block-level-em-check)
11. [Top-Level Integration](#11-top-level-integration)
12. [Antenna and Density](#12-antenna-and-density)
13. [Top-Level IR / EM](#13-top-level-ir--em)
14. [RC Extraction](#14-rc-extraction)
15. [Post-Layout Simulation and the VCO Finding](#15-post-layout-simulation-and-the-vco-finding)
16. [Results Summary](#16-results-summary)
17. [Key Engineering Learnings](#17-key-engineering-learnings)
18. [Known Limitations and Future Work](#18-known-limitations-and-future-work)
19. [Environment and Tool Workarounds](#19-environment-and-tool-workarounds)

---

## 1. What Is a Charge-Pump PLL and Why Lay One Out

A charge-pump PLL multiplies a clean reference (75 MHz) up to a high frequency (1.2 GHz = 16 × 75 MHz). The **PFD** compares the reference with the divided VCO output and produces UP/DN pulses whose width difference equals the phase error. The **charge pump** turns those pulses into current, the **loop filter** turns current into the control voltage **Vc**, the **VCO** turns Vc into frequency, and the **divider** closes the loop.

**Why this project demonstrates layout depth:** a PLL mixes every kind of node on one die — a 1.2 GHz full-swing aggressor (VCO output), a high-impedance analog node where 1 mV moves the output by ≈ 1 MHz (Vc), matched current sources whose mismatch becomes a static phase offset (charge pump), dynamic logic (TSPC), and a large capacitor array where ratio matters more than absolute value (loop filter). Floorplanning, isolation, shielding, supply partitioning, EM and post-layout parasitics all matter at once.

---

## 2. Design Specifications

| Parameter | Target | Measured | Status |
|---|---|---|---|
| Reference / output frequency | 75 MHz / 1.2 GHz (N = 16) | 75.0002 MHz / 1.20001 GHz (schematic, locked) | ✅ PASS (schematic) |
| Supply | 1.1V | 1.1V | ✅ |
| Charge-pump current | ≈ 50 µA | 49.07 µA; I_up − I_dn = 0.015% at lock, ≤ 0.78% over 0.45–0.85 V | ✅ PASS |
| Vc at lock / ripple | — | 580.3 mV / 10.32 mV (schematic) | ✅ Recorded |
| KVCO | 750 MHz/V (reference spec) | 1.094 GHz/V (reference design, unchanged) | ⚠️ Inherited from source design |
| Chip area | Minimise | **335 × 200 µm = 0.067 mm²** (reference layout 0.625 mm²) | ✅ |
| DRC (all blocks + top) | Clean | Clean · 2 documented waivers (§12) | ✅ PASS |
| LVS (all blocks + top) | Clean | Matched | ✅ PASS |
| Antenna (routed nets) | Clean | Fixed by layer jumping | ✅ PASS |
| IR drop | < 1% VDD (11 mV) | < 4 mV on every rail (worst GND_VCO 3.9 mV) | ✅ PASS |
| EM | All rails / vias in limit | Pass after fixes (§10, §13) | ✅ PASS |
| Metal / oxide density | 20–65% / 30–80% | Pre-fill (fill planned as final step) | ⚠️ Documented |
| Post-layout lock | 1.2 GHz | VCO reaches only ≈ 0.75 GHz | ❌ FAIL — root-caused (§15) |

---

## 3. Floorplan

The floorplan was written before any layout (Step 2) and revised with the real block sizes before integration.

| Block | Budget (µm) | Real (µm) | Placement |
|---|---|---|---|
| Loop filter | 315 × 90 | 323 × 99 | Bottom, at (6, 6); Vc exits top-centre |
| Charge pump | 160 × 80 | 58.6 × 52.3 | Middle row, left of the Vc junction |
| VCO | 155 × 40 | 155 × 29.8 | Middle row, right of the Vc junction; output at the right edge |
| PFD | 120 × 110 | 33.6 × 4.5 | Top row, left — UP/DN drop beside the CP |
| Divider | 45 × 10 | 20.5 × 4.3 | Top row, right — above the VCO output |

- **Noise roles first:** quiet analog (filter, CP, VCO) at the bottom, digital at the top, 20 µm between the CP and the digital row (15 µm isolation + rings).
- **One Vc junction:** the CP vout, the filter's C1 exit and the VCO Vc input meet within a 12 µm gap.
- **Chip:** 335 × 200 µm — down from 0.107 mm² in the first floorplan once real sizes were known.

![Floorplan](Images/fig_floorplan.jpg)
*SA_PLL_TOP as placed (to scale) — blocks, rings, Vc junction and pins.*

![Full Chip Layout](Images/pll_top_layout.jpg)
*SA_PLL_TOP full layout, all layers.*

![Top-Level Schematic](Images/pll_top_schematic.jpg)
*SA_PLL_TOP schematic — PFD, charge pump, loop filter, VCO, divider, decap and antenna diode.*

---

## 4. Schematic Changes Made for Layout

| Block | Change | Reason | Effect (schematic) |
|---|---|---|---|
| VCO | MN_INV nf 1 → 2; bias mirror split into 12 + 12 identical units (10 µm / 1 µm); edge dummies MP_DUM; buffer tap moved to the node next to the buffer | Layout-friendly fingering, matching, short tap | 1.198 → 1.194 GHz at Vc = 0.575 V |
| Charge pump | Current_Src and cp_opamp split into units + dummies; NM12/NMR 5u nf 4 m 2 | Matching; LOD fix (§6) | ICP 49.07 µA, mismatch 0.015% |
| Loop filter | C1 changed to the same unit as C0 (32 units); dummy capacitor C2 (27 units) added | Ratio set purely by unit count; LVS sees the edge units | C1 1.21 → 1.20 pF (−0.7%) |
| Top level | VDD_D decap (nmoscap 80u/1u, 8 fingers ≈ 1.2 pF); Vc antenna diode (ndio 4 µm²) | Supply bounce; antenna protection | — |
| PFD, Divider | None | — | — |

---

## 5. VCO Layout

| Cell | Size (µm) | DRC | LVS |
|---|---|---|---|
| VCO_stage | 6.4 × 17.5 | Clean (CONT.SP.2 waived) | Clean |
| VCO_bias | 36.0 × 25.6 | Clean (CONT.SP.2 waived) | Clean |
| VCO_buffer | 1.6 × 17.5 | Clean | Clean |
| VCO_merge | 155 × 29.8 | Clean (CONT.SP.2 waived) | Clean |

- **Interleaved ring (1-7-2-6-3-5-4):** a straight row needs one long last-to-first return wire, which loads one stage more than the others. Interleaving keeps every hop ≤ 2 cells.
- **Bias mirror:** 24 identical units in ABBA × 6 common centroid with edge dummies (dummies added to the schematic so LVS matches).
- **Power:** per-stage via stacks from an M9 (3 µm) vdd bus and an M8 (2 µm) gnd bus instead of a single 0.4 µm M1 rail.
- **Vbn/Vbp:** M2 lines each beside its own quiet rail; nearest switching node ≥ 2.5 µm away.
- **Decap:** MOS caps on the fixed supply (≈ 10× denser than MIM).

![VCO Layout](Images/vco_merge_layout.jpg)
*VCO_merge — interleaved ring, bias block, buffer and decaps.*

![VCO Bias Mirror](Images/vco_bias_layout.jpg)
*VCO_bias — ABBA × 6 common-centroid mirror with edge dummies.*

### 5.1 Debug History

1. **Hidden short:** a PCell drain bar overlapped the body tie (Vbn–gnd short) — invisible to DRC, found by dumping the PCell metal.
2. **Auto-router left MN_SRC's source open** (power excluded by default) → hand routing.

---

## 6. Charge Pump Layout

| Cell | Size (µm) | DRC | LVS |
|---|---|---|---|
| Current_Src (beta multiplier) | 18.55 × 25.4 | Clean | Clean |
| cp_opamp | 10.7 × 9.7 | Clean | Clean |
| chargepump | 58.6 × 52.3 | Clean | Clean |

- **Replica-bias CP:** the opamp forces the replica branch to the output voltage so I_up = I_dn at the real Vc — 0.015% mismatch at lock.
- **Common centroid** for the opamp pairs and current sources (mismatch there becomes a DC error the loop cannot remove); mirrored placement only for the switches.

![Charge Pump Layout](Images/chargepump_layout.jpg)
*chargepump — Current_Src, cp_opamp, output stack and switches.*

![Charge Pump Matching](Images/chargepump_cc_zoom.jpg)
*Zoom on the common-centroid current sources / opamp input pairs.*

### 6.1 Debug History — The LOD Effect (Major)

Splitting the 1:1 NMOS mirror into 1-finger units dropped ICP from 50.6 µA to 42.1 µA (−17%) while matching stayed perfect. Cause: **length-of-diffusion (LOD) stress** — 1-finger units put every gate next to STI on both sides, while the reference device (NM4, nf 8) has only 2 of 8 gates at an STI edge. Proved by experiment: nf 2 → 46.9 µA, nf 4 → 49.1 µA, an exact copy of NM4 → 50.58 µA. Frozen at nf 4.

### 6.2 Debug History — DRC Clean but Two Shorts

M1 drops overlapped the PCell's own M1 gate bars. Overlapping shapes on one layer merge, so DRC was clean — only LVS caught the short. **DRC clean ≠ LVS clean.**

---

## 7. PFD Layout

| Cell | Size (µm) | DRC / LVS |
|---|---|---|
| nor_v2 (×8), inv_buf_pfd (×4), inverter_v2 (×2), and_v2 | 1.6–2.6 × 4.2 | Clean / clean |
| DFF_rst_v2 (×2) | 7.6 × 4.2 | Clean / clean |
| pfd_v2 | 33.0 × 4.2 | Clean / clean |

- **Standard-cell frame** (4.2 µm rows, shared rails) for all PFD and divider cells.
- **Reset delay ≈ 231 ps** removes the dead zone; matched set paths and a dummy M3 stub on UP so both edges reach the CP together.
- **DFF feedback on M3** to pass over the NOR's M2 pin tracks.

![PFD Layout](Images/pfd_layout.jpg)
*pfd_v2 — two DFFs, buffers, AND and delay cells.*

---

## 8. Divider Layout (TSPC ÷16)

| Cell | Size (µm) | DRC / LVS |
|---|---|---|
| TSPC (×4) | 4.6 × 4.2 | Clean / clean |
| Divider | 19.6 × 4.2 | Clean / clean |

- **TSPC is dynamic:** Qbar floats for half of every cycle, so its route is kept short and never parallel to clk (right-angle crossings only).
- **First stage is speed-critical** (1.2 GHz, ≈ 417 ps per phase); **last stage is leakage-critical** (holds charge ≈ 3.3 ns).
- **0.4 µm gaps between stages** — abutting would short Qbar to the next stage's D.

![Divider Layout](Images/divider_layout.jpg)
*Divider — four TSPC stages with 0.4 µm gaps.*

![TSPC Cell](Images/tspc_layout.jpg)
*TSPC cell — shared gate columns, clk on M2, short Qbar.*

---

## 9. Loop Filter Layout (MIM Array + Poly R)

| Part | Value | Job |
|---|---|---|
| C0 | 16.71 pF = 445 × 37.5 fF | Integrates the CP charge, holds Vc |
| R3 | 6.82 kΩ (p+ poly 1 × 10.5 µm) | Zero ≈ 1.4 MHz → stability |
| C1 | 1.20 pF = 32 × 37.5 fF | Smooths the I × R3 step on Vc |

- **42 × 12 array, 504 units** (445 C0 + 32 C1 + 27 dummies) at a **7.5 µm pitch** — set by Metal10 density (≤ 65% → 7.44 µm), not by spacing (6.6 µm).
- **Ratio over absolute:** one unit size makes C0/C1 a unit count. A 2% ratio error moves phase margin by only ≈ 0.2°, so **common centroid was deliberately not used** (checked against published data); the effort went to Vc noise instead.
- **C1 at the top edge**, centred under the Vc junction; Vc protected by the grounded M10 plates below, top-metal routing, net5 neighbours and grounded M11 shields on the exit.
- **Bottom plates to gnd on M9** — an M10 strap would push Metal10 density to 65.5%.

![Loop Filter Layout](Images/loop_filter_layout.jpg)
*loop_filter — 42 × 12 MIM array, R3 under the array, Vc exit with shields.*

---

## 10. Block-Level EM Check

GPDK045 gives one limit (2 mA/µm for M1–M9, 0.1 mA per via cut), so currents were measured in the locked PLL and vias sized to the larger of average and RMS — **checked per stack, at the current that stack actually carries**.

| Block | Average | RMS | Result |
|---|---|---|---|
| VCO stage | 82 µA | 240 µA (+824 / −555 µA peaks) | Fixed: 16 single-cut feed stacks → 2×2 |
| VCO bias | 1.42 mA | ≈ DC | Fixed: one 3×3 gnd stack (0.9 mA) → two |
| Charge pump | 159 µA | 160.6 µA | Pass |
| PFD + divider | 4.38 µA | 15.4 µA | Pass |

**Three current types:** DC analog → RMS ≈ average; ring stage → RMS ≈ 3× average (bidirectional); digital → RMS ≫ average (pulses only).

---

## 11. Top-Level Integration

### 11.1 Guard Rings

| Block | Rings |
|---|---|
| VCO | P+ (inner, GND) + N-well (outer, VDD_VCO) |
| PFD, Divider | Separate double rings (P+ GND, N-well VDD_D) |
| Charge pump | P+ ring |
| Loop filter | Own P+ ring |

![Guard Rings](Images/guard_ring_corner.jpg)
*VCO double-ring corner — inner P+ (GND), outer N-well (VDD_VCO).*

The P+ ring goes **inside**: it is the only ring that touches the substrate, so it pins the substrate under the block's NMOS (body effect → current → jitter). The N-well ring outside collects carriers from farther away.

### 11.2 Vc — Coax-Style Shield

Vc leaves the filter on M11, drops through a 2×2 stack to M3, and runs ≈ 13 µm to the CP and VCO inside a grounded tube: **M2 floor, M3 side strips (0.4 µm at 0.2 µm), M4 ceiling, M11 shields**, tied to the filter ground at one point. Cost ≈ 0.5 fF against C1 = 1.2 pF.

![Vc Shield Diagram](Images/fig_vc_shield.jpg)
*Vc route (top view) and the coax-style shield cross-section.*

![Vc Shield Layout](Images/vc_shield.jpg)
*Vc junction in the layout — M2/M3/M4/M11 visible.*

### 11.3 Signal Routes

| Net | Route | Reason |
|---|---|---|
| UP / DN | Around the CP's left side on M6/M5, length-matched (110.7 µm each) | The direct path crossed the CP's current-mirror bias gate → reference spurs |
| DIV_CLK (1.2 GHz) | Right of the VCO ring, up the edge to the divider (M3) | Strongest aggressor — over the VCO it would couple back (injection pulling) |
| DIV_OUT | M4 above the digital row | ≈ 52 µm from the VCO; distance replaces a shield |
| REF_IN | Straight from the top pin | Shortest |

![UP/DN Routing](Images/updn_m7_jumpers.jpg)
*UP/DN around the charge pump — M5/M6 with M7 antenna jumpers and staggered vias.*

### 11.4 Power and Star Ground

| Rail | Layer / width |
|---|---|
| VDD_VCO | M9 3 µm, right edge |
| GND_VCO | M8 2 µm, to the star |
| VDD_A / GND_A | M9 / M8 1.2 µm, left edge |
| VDD_D / GND_D | M9 along the top / M8 under the digital row and down the left edge |

Each domain has its **own ground rail**, and the rails meet only at the **star pad** (the GND pin). Digital ground never runs under the filter. In the schematic all grounds are one net, so LVS sees one GND.

![Power Plan Diagram](Images/fig_power_plan.jpg)
*Power plan — separate rails per domain, grounds joined only at the star.*

![Power Layers](Images/power_m8_m9.jpg)
*Layout with only Metal8 + Metal9 visible.*

![Star Pad](Images/star_pad.jpg)
*Star pad — GND_VCO (96-cut landing), GND_A, GND_D and the filter ground meeting at the GND pin.*

### 11.5 VDD_D Decap

Charge per PFD spike ≈ 244 µA × 20 ps ≈ 5 fC; for < 10 mV bounce C ≥ 0.5 pF → **≈ 1.2 pF** MOS cap beside the PFD, with its own substrate tap (it sits ≈ 21 µm from the nearest ring, over the 20 µm latch-up limit).

### 11.6 Debug History

1. **Wide-metal via rules:** single fence vias on the 1.6 µm shield plates failed VIAk.X.1/X.2 → 2×2.
2. **Min-area in pin stacks:** METAL3/4/5.A.1 at the UP/DN stacks → 0.2 × 0.2 pads.
3. **Stacked single cuts > 4 high** (VIAk.X.3/X.4) after adding antenna jumpers → staggered vias.
4. **Substrate stamp errors** until the star pad joined every ground — expected, then gone.
5. **Decap METAL1.SP.1.2:** a 1.2 µm via pad merged with the PCell's gate strap and became wide metal 0.06 µm from the source bar → 0.28 µm pad.

---

## 12. Antenna and Density

| Rule | Net | Fix |
|---|---|---|
| ANT.4.M3 | CLK_OUT / DIV_CLK | M4 jumper at the divider end |
| ANT.4.M4 | DIV_OUT | M5 jumper at the PFD end |
| ANT.4.M6 ×2 | DN (gates at both ends) | M7 jumpers at both ends — same on UP to keep the pair matched |
| ANT.5.V10 ×966 | Vc / MIM array | **Waived** (below) |

![Antenna Jumper](Images/fig_antenna_jumper.jpg)
*Layer jumping — the long wire floats while its own layer is etched.*

**Layer jumping:** break the long wire near the gate and rejoin it through a short piece of a *higher* layer, so the long piece is not connected to any gate while its own layer is etched. Minimum-size driver drains (< 0.1 µm²) do not count as protection.

**ANT.5.V10 waiver:** the flagged cuts are MIM top-plate Via10s, isolated from every gate during their own etch until M11 joins them. The deck credits a protection diode only on the gate's own M1; the failing gate is the CP buffer input (4 small gates inside a matched array). A 4 µm² diode was added on the Vc route; the deck-clean fix is listed in §18.

![DRC Summary](Images/drc_summary.jpg)
*Top-level DRC — only the waived CONT.SP.2 remains.*

![LVS Report](Images/lvs_match.jpg)
*Top-level LVS — schematic and layout match.*

**Density:** every layer fails the per-window minimum (empty silicon around small blocks). This is fixed by dummy fill at the end, after keep-outs are defined around Vc, R3, C1 and the VCO core — filling now would have to be redone after the VCO re-size.

---

## 13. Top-Level IR / EM

Hand calculation from the drawn rail geometry and the schematic currents (Virtuoso Power System not licensed).

| Rail | Current | IR drop |
|---|---|---|
| VDD_VCO | 1.98 mA | 0.16 mV |
| GND_VCO | 1.98 mA | 3.9 mV (0.35%) |
| VDD_A / GND_A | 0.16 mA | 0.27 mV |
| VDD_D | 4.4 µA avg / 244 µA peak | 0.02 / 1.05 mV |
| GND_D | same | 0.03 / 1.6 mV |

**EM finding:** GND_VCO landed on the star pad through one 2×2 via (4 cuts = 0.4 mA) carrying 1.98 mA — 5× over. Replaced with a 6 × 4 grid of 2×2 vias = **96 cuts (9.6 mA)**.

---

## 14. RC Extraction

Assura RCX (RC with coupling caps, Ref Node GND, merge parallel R) on a flat copy of the top level.

### 14.1 Debug History — RCX Fatal Error (Rule-Deck Fix)

RCX aborted with *"Illegal to create net avS0"* while processing `via10_nocap`. A flat copy gave the same crash (so not hierarchy), and "Ignore Vias" did not help. Reading `extract.rul`: two almost identical derived layers describe Via10 outside the MIM — `via10_nodev` receives nets in the main connectivity, but the connect block RCX reads used `via10_nocap`, which never gets one. **Fix:** line 1226 → `via10_nodev`.

### 14.2 Debug History — MIM Caps Would Be Missing

Line 2143 placed extracted MIM caps using a `g45cmim ivpcell` view that does not exist. **Fix:** point it to `mimcap ivpcell gpdk045`. Both edits were made in a project copy of the rule file (backup kept).

### 14.3 Extracted View Check

| Item | Result |
|---|---|
| MIM caps | 504 ✅ |
| R3 | 1 × 10.5 µm = 6.82 kΩ ✅ |
| Transistors | 291 PMOS + 248 NMOS + 18 LVT ✅ |
| Parasitics | 8,299 R + 10,061 C · 6,323 nets |

![Extracted View](Images/rcx_extracted_view.jpg)
*RCX completed — av_extracted view.*

---

## 15. Post-Layout Simulation and the VCO Finding

### 15.1 Debug History — All Outputs Nil

Three separate causes: the 2 µs run crashed at 1.948 µs because saving every node filled the disk (19 GB), the measurement window was outside the shorter re-run, and internal nets carry layout names after extraction. **Fix:** cleared space, ran 1 µs, moved the windows, confirmed Vc/Vf names.

### 15.2 Result

| Time (µs) | Vc (V) | f_vco (GHz) |
|---|---|---|
| 0.0–0.1 | 0.09 | 0.27 |
| 0.4–0.5 | 0.49 | 0.42 |
| 0.5–0.6 | 0.59 | **0.50** (schematic: 1.2 at 0.58 V) |
| 0.9–1.0 | 0.90 | 0.75 |

The divider output is exactly f_vco/16 throughout, and the PFD/CP/filter slew Vc up as they should — **the loop is healthy; only the VCO range is wrong.** Vc runs out of headroom before the VCO reaches 1.2 GHz, so the PLL does not lock post-layout.

![Schematic Lock](Images/schematic_lock_vc.jpg)
*Schematic PLL — Vc settles and the loop locks at 1.2 GHz.*

![Post-Layout Waveforms](Images/post_layout_vc_clk.jpg)
*Post-layout — Vc keeps ramping, CLK_OUT oscillates below 1.2 GHz.*

![Tuning Curve](Images/fig_post_layout_tuning.jpg)
*From the exported post-layout waveforms: Vc and f_vco vs time, and the extracted tuning curve against the schematic one.*

### 15.3 Root Cause — Ring-Node Wiring Capacitance

Summing the extracted capacitors per net: **≈ 7.2 fF on each of the 7 ring nodes** (and ≈ 7.25 fF on an internal node of every stage). Each ring node only has to drive a few fF of gate and drain capacitance, so the wiring roughly doubles the load and f ∝ I/(C·V) roughly halves — matching the measured ≈ 2.4× shift. The interleaved ring makes each stage-to-stage wire span two stage pitches (≈ 12.8 µm), and neighbouring ring wires switching in opposite directions double their coupling (Miller).

![Parasitic C per Net](Images/fig_vco_parasitic_c.jpg)
*Extracted capacitance per VCO net — ≈ 7 fF on every ring node.*

![Parasitic C Table](Images/vco_parasitic_c_ciw.jpg)
*CIW output — top VCO nets by parasitic C.*

### 15.4 Fix (Defined, Not Yet Applied)

Re-size the stage current ≈ 2.5× with ≈ 7 fF/node included in the schematic, recheck the loop (KVCO changes the phase margin), update the VCO layout and re-extract.

---

## 16. Results Summary

| Metric | Value |
|---|---|
| Chip size | 335 × 200 µm = 0.067 mm² (reference 0.625 mm²) |
| Schematic lock | 1.20001 GHz / 75.0002 MHz · Vc 580.3 mV · ripple 10.32 mV |
| Charge-pump current / mismatch | 49.07 µA / 0.015% at lock |
| Loop filter | C0 16.71 pF (445 u) · C1 1.20 pF (32 u) · R3 6.82 kΩ · 504-unit array |
| DRC | Clean · waivers: CONT.SP.2 (PDK PCell), ANT.5.V10 (MIM Via10) |
| LVS | Matched |
| Antenna | Fixed on every routed net (layer jumping) |
| IR drop (worst) | 3.9 mV (GND_VCO) |
| EM | Pass after stage-stack, bias-stack and star-via fixes |
| Extraction | 8,299 R + 10,061 C · rule-deck fixed |
| Post-layout VCO | ≈ 0.50 GHz at Vc ≈ 0.58 V (2.4× low) · ≈ 7 fF/node wiring · not locked |

---

## 17. Key Engineering Learnings

### Post-Layout Parasitics Can Dominate a Small High-Frequency Circuit

The ring VCO was sized in a schematic with zero wiring capacitance. In a ring this small, ≈ 7 fF of wire per node is as large as the devices' own load — enough to halve the frequency. A high-frequency VCO must be designed with an estimate of its wiring C, or re-sized after the first extraction.

### Read the Waveform, Not Only the Summary Numbers

The summary outputs (no frequency, zero ripple) first suggested the VCO was not oscillating. The exported waveform showed a full-swing oscillation at the wrong frequency — a completely different problem.

### EM Is Checked per Stack, at the Current It Really Carries

Current splits by path resistance, not by cut count — a 2×2 next to a 3×3 carries about half the current, not 4/13 of it. Return paths fail as easily as supply paths (the VCO bias had two vdd stacks but one gnd stack), and top-level landings need the same check as block stacks (the star via was 5× over).

### Route Over Your Own Load or a Quiet Node, Never Over a Bias

UP/DN straight over the charge pump would have crossed the current-mirror gate — a 75 MHz edge modulating Icp every cycle. Going around passes only the 16.7 pF C0 node, which absorbs the coupling.

### DRC Clean ≠ LVS Clean, and Tools Can Be Wrong

Merged same-layer shapes hid two shorts from DRC. The extraction rule deck itself had two errors that only showed up with a MIM on Metal10/11 — reading the rule file, not just the log, found them.

### Ratio Before Absolute, Quantified Before Matched

The filter's C0/C1 ratio was protected by using one unit size; common centroid was skipped because a 2% ratio error moves phase margin by only ≈ 0.2°. "Not needed" always needs a number behind it.

---

## 18. Known Limitations and Future Work

1. **The PLL does not lock post-layout** — VCO range ≈ 2.4× low (§15). Fix defined: re-size the VCO against the extracted parasitics, then re-extract and re-simulate.
2. **ANT.5.V10 is waived** — the deck-clean fix needs a diode on each input gate's M1 inside the charge-pump opamp's matched array.
3. **Dummy fill** with keep-outs around Vc, R3, C1 and the VCO core, then a final extraction.
4. **Corners, temperature and mismatch** were not run on the full PLL (typical corner only).
5. **Lock time** was not measured.

---

## 19. Environment and Tool Workarounds

| Issue | Fix |
|---|---|
| Fluid guard-ring PCell aborts Assura LVS (older reader cannot evaluate it) | Flatten the ring (identical geometry) before verification |
| RCX fatal on `via10_nocap`; MIM extraction view missing | Two-line fix in a project copy of `extract.rul` (§14) |
| Virtuoso Power System (IR/EM) not licensed | Hand IR/EM from rail geometry, simulated currents and PDK limits |
| Extracted simulation filled the disk (all nodes saved) | Save only the needed signals; run shorter; check `df` |
| Internal net names change after extraction | Use top-level pins; label important internal nets in the layout |
| PCell parameters ignored when set with `dbCreateParamInst` | Set them through the CDF (callbacks run) |
| SKILL `rexMatchp` has no `\|` alternation; long `foreach` output truncates the CIW | `member(lowerCase …)`; wrap scripts in `let(… nil)` or write to a file |
| Generate-From-Source would not place a new device | Place by script, then verify with LVS |

---

## Supporting Documents

| File | Contents |
|---|---|
| [`PLL_Layout_Record.docx`](PLL_Layout_Record.docx) | Full step-by-step record (Parts A–H): floorplan, every block, top-level integration, EM/IR, antenna, extraction and the post-layout finding — every decision, error, fix and interview Q&A |
| [`PLL_Floorplan_Record_Step2.docx`](PLL_Floorplan_Record_Step2.docx) | Original floorplan: budgets, noise roles, isolation and supply plan |
| [`../Project_04_6T_SRAM_Bit-Cell_Array_(8x8)/`](../Project_04_6T_SRAM_Bit-Cell_Array_(8x8)/) | 6T SRAM bit-cell, 8×8 array and read path |

> PDK files and GDS are not included (GPDK045 is Cadence-licensed).
