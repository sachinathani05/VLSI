# Interface Trap Effects on MOSFET Device Characteristics — COMSOL Multiphysics Simulation Study

**Tool:** COMSOL Multiphysics 6.3 (Build 420) · Semiconductor Module · Electrical Circuit interface
**Devices:** 1D p-type MOSCAP · 2D n-channel MOSFET · hybrid FEM/lumped-pMOS CMOS inverter
**Core parameters (all phases):** Na = 3.8×10¹⁶ cm⁻³ · tox = 3.1 nm · φM = 4.01 V · T = 300 K · L = 2 µm
**Context:** MSc Electronic Engineering dissertation, Newcastle University. Supervisor: Prof. Anthony O'Neill. Awarded 75 overall.

> **Project narrative:** Interface traps (Dit) at the Si/SiO₂ boundary shift the threshold voltage, degrade the subthreshold slope and sit right where surface-roughness scattering limits mobility. This project follows their effect from a single capacitor up to a logic gate. A 1D MOSCAP is rebuilt to match the MOSFET (tox = 3.1 nm) and used to validate Dit with the Nicollian-Goetzberger method, which also showed that the conductance method cannot resolve a Dit of 2×10¹¹ at this oxide thickness. A 2D nMOSFET then quantifies ΔVt, subthreshold slope, Ion/Ioff and field-effect mobility, first with a surface-charge approximation and then with explicit SRH traps, and adds an Arora → Lombardi → Caughey-Thomas mobility chain and constant-field scaling. Finally the nMOSFET is placed in a hybrid FEM/circuit inverter with a lumped pMOS, where at Dit = 1×10¹³ cm⁻²eV⁻¹ the low noise margin goes negative. Several approaches that did not converge are documented in §10.

---

## Table of Contents

1. [Key Results at a Glance](#1-key-results-at-a-glance)
2. [Repository Structure](#2-repository-structure)
3. [Why Interface Traps Matter](#3-why-interface-traps-matter)
4. [Device and Physics Setup](#4-device-and-physics-setup)
5. [Phase 1 — 1D p-type MOSCAP](#5-phase-1--1d-p-type-moscap)
6. [Phase 2 — 2D nMOSFET](#6-phase-2--2d-nmosfet)
7. [Phase 3 — CMOS Inverter](#7-phase-3--cmos-inverter)
8. [Cross-Phase Summary](#8-cross-phase-summary)
9. [Key Engineering Learnings](#9-key-engineering-learnings)
10. [Known Limitations and Failed Approaches](#10-known-limitations-and-failed-approaches)
11. [Corrections Made During the Project](#11-corrections-made-during-the-project)
12. [Environment and How to Reproduce](#12-environment-and-how-to-reproduce)
13. [References](#13-references)

---

## 1. Key Results at a Glance

| Quantity | Result |
|---|---|
| MOSCAP Dit (validated) | 2×10¹¹ cm⁻²eV⁻¹, **1.0%** agreement via Nicollian-Goetzberger (C_LF predicted 122.701 pF vs measured 121.470 pF) |
| MOSCAP VFB / Vt / Cox | −1.145 V / −0.152 V / ~1.3 nF (1262 pF theoretical) |
| Conductance method at Dit = 2×10¹¹ | Not resolvable: Gp,peak/ωCox = 1.15% |
| Trap time constant τ | 147.6 ms (ωτ = 1.980 at fpeak = 2.157 Hz) |
| Quasi-static recovery | 97.0% of Cox,theo at Vg = +2.6 V, f0 = 0.05 Hz |
| nMOSFET baseline | Vt = −0.27 V · S = 63.1 mV/dec · Ion = 18.8 µA · Ion/Ioff = 2.5×10⁷ |
| ΔVt (surface charge) | −1 / −3 / −6 / −29 / −290 mV at Dit = 5×10¹⁰ / 1×10¹¹ / 2×10¹¹ / 1×10¹² / 1×10¹³ |
| S vs Dit (explicit traps) | 63.1 / 63.2 / 63.6 / 66.0 mV/dec at Dit = 0 / 2×10¹¹ / 1×10¹² / 2.4×10¹² |
| Ion/Ioff | 2.5×10⁷ (Dit = 0) → 9.0×10⁶ (1×10¹²) → ≈ 900 (1×10¹³, Ioff = 2.3×10⁻⁸ A) |
| Mobility chain | Ion 18.8 → 3.25 µA (−83%); peak µFE = 581 cm²/V·s |
| Mobility attribution | Lombardi 55.5% · Arora 31.5% · Caughey-Thomas 9.4% |
| Dennard scaling | Vdsat falls from 0.88 V (L = 2 µm) to 0.54 V (L = 1 µm) at Vg = 2 V |
| Inverter Vm | 0.616 / 0.613 / 0.602 / 0.494 V at Dit = 0 / 2×10¹¹ / 1×10¹² / 1×10¹³ |
| NMH | 0.234 / 0.236 / 0.244 / 0.333 V (same Dit cases) |
| NML | 0.221 / 0.215 / 0.197 / **−0.018 V** (same Dit cases) |

![Summary tables](Images/Tables_I_II_Results.png)
*Tables I and II from the dissertation.*

---

## 2. Repository Structure

```
Interface-Trap-MOSFET-COMSOL/
├── README.md
├── Images/                      # all figures used below
├── 01_MOSCAP_1D/
│   ├── models/                  # moscap_ptype_3p1nm.mph
│   └── data/
├── 02_nMOSFET_2D/
│   ├── models/                  # baseline, mobility decomposition, explicit traps, scaling
│   └── data/                    # Dit_Sweep.csv, Slide_14.csv, Id_Vd.csv, Device_B/B1/C.csv, Sol1.csv
├── 03_CMOS_Inverter/
│   ├── models/                  # Phase3_CMOS_Inverter(_v2).mph
│   └── data/
├── scripts/                     # matplotlib plotting code (Arial, 200 dpi)
└── docs/                        # dissertation PDF (only if the university permits)
```

`.mph` files over 100 MB need Git LFS or a GitHub Release attachment.

---

## 3. Why Interface Traps Matter

Interface traps are energy-distributed states at the Si/SiO₂ interface that capture and emit carriers. They matter in four ways:

- **Charge:** occupied traps carry charge, so Vt shifts by ΔVt = −q·Dit·Ew0/Cox (donor-like traps).
- **Capacitance:** traps that follow the gate signal add Cit = q·Dit in parallel with the depletion capacitance Cd, which stretches C–V curves and raises the subthreshold slope: S = 60·(1 + (Cd + Cit)/Cox) mV/dec.
- **Recombination and leakage:** traps act as an SRH recombination/generation channel, which also sets the speed of minority-carrier response.
- **Mobility:** the same interface where traps live is where Coulomb and surface-roughness scattering limit channel mobility.

The questions this project answers: how large is each effect for a realistic 3.1 nm oxide device, which of them can be measured reliably in simulation, and when does the device-level damage become a circuit-level failure?

---

## 4. Device and Physics Setup

| Parameter | Value | Notes |
|---|---|---|
| Substrate | p-type Si, Na = 3.8×10¹⁶ cm⁻³ | Same in all three phases |
| Gate oxide | SiO₂, εr = 3.9, tox = 3.1 nm | Cox ≈ 1.1×10⁻² F/m² (1262 pF on the MOSCAP gate area) |
| Gate work function | φM = 4.01 V | Sets VFB |
| Temperature | 300 K | |
| MOSFET geometry | From COMSOL tutorial *DC Characteristics of a MOS Transistor*, 3 µm × 0.7 µm domain, Gaussian n⁺ source/drain (ND = 1×10²⁰ cm⁻³) | Reproduced the tutorial (Vt ≈ 1.2 V, S ≈ 109 mV/dec) before changing any parameter |
| Channel | L = 2 µm, W ≈ 0.95 µm | |
| MOSCAP gate area | 1.133×10⁻⁷ m² | |

**Matching the three phases.** The MOSCAP, MOSFET and inverter must describe the same MOS system, otherwise their results cannot be compared. The MOSCAP was therefore rebuilt from the 60 nm tutorial device (φM = 4.5 V) to tox = 3.1 nm and φM = 4.01 V. This made Cox 19× larger, which compresses the depletion window from about 2.95 V to about 1.0 V in gate voltage and has consequences described in §5.3.

---

## 5. Phase 1 — 1D p-type MOSCAP

**Goal:** build a trustworthy Dit extraction workflow on the simplest structure before moving to the transistor.

### 5.1 Model and physics

- Built from the COMSOL `moscap_1d_interface_traps` tutorial, saved as `moscap_ptype_3p1nm.mph`.
- Physics is **Poisson-only**. COMSOL's Equation View confirmed that both the Semiconductor Equilibrium and Frequency Domain Perturbation steps solve `div(−ε0εr∇V) = ρ`, with no carrier-continuity equations. This is why deep-inversion recovery in §5.5 comes only from the SRH interface-trap kinetics.
- Interface Trapping boundary condition: Dit = 2×10¹¹ cm⁻²eV⁻¹, Gaussian centred at midgap, Ew0 = 0.2 eV.
- Study 1: Vg sweep with Frequency Domain Perturbation. Study 2: frequency sweep 0.001 Hz–10 kHz (29 log-spaced points) at a fixed bias.

### 5.2 Analytical targets computed before simulating

| Quantity | Analytical | COMSOL | Comment |
|---|---|---|---|
| Cox | 1262 pF | 1232.1 pF (plateau, Vg = −10 V) | Plateau not fully saturated; 1262 pF used as the reference |
| Cmin | 68.9 pF | 64.96 pF | Depletion approximation vs full Fermi-Dirac |
| C_FB | ~385 pF | 384.83 pF | < 0.1% |
| VFB | −1.110 V | −1.145 V | |
| Vt | ≈ −0.25 V | −0.152 V | Boltzmann vs Fermi-Dirac statistics |

Vt is nearly identical to the 60 nm device (−0.15 V) only by coincidence: with the large Cox, Qd,max/Cox ≈ 0.088 V is negligible, so Vt tends to VFB + 2φF.

### 5.3 Conductance method: applied, then shown to be limited

The Nicollian-Goetzberger conductance method looks for the peak of Gp/ω against frequency, which occurs at ωτ = 1.980 (≈ 2.0). At Dit = 2×10¹¹ and the midgap bias of −0.65 V, Gp/ω scaled as ω² across the whole sweep, the signature of numerical noise, and showed no peak.

| Quantity | 3.1 nm device | 60 nm device |
|---|---|---|
| Gp,peak / ωCox at Dit = 2×10¹¹ | **1.15%** (below solver resolution) | 22.2% (easily resolved) |

The cause is physical, not a model error: Cox is 19× larger while the trap conductance is unchanged. To prove it, Dit was raised to 1×10¹³ (50×). A clean peak appeared:

| Quantity | Value |
|---|---|
| fpeak | 2.157 Hz |
| τ = 2.0/(2π·fpeak) | 147.6 ms |
| (Gp/ω)max measured vs N-G prediction | 853.6 pF vs 726.0 pF (17.6% high; expected, since the model uses a Gaussian trap distribution and the N-G formula assumes a uniform one) |
| C_LF predicted vs measured | 760.8 pF vs 750.3 pF (1.4% error) |
| Gp,peak / ωCox | 67.6% |

Because τ is set by capture kinetics and not by trap count, the same τ = 147.6 ms applies at Dit = 2×10¹¹. The method is therefore implemented correctly and fails at low Dit only because of the thin oxide, the same effect as gate leakage masking the trap signal in ultra-thin-oxide experiments. Dit was instead validated with the C_LF/C_HF method below.

An anomalous accumulation Gp was also investigated. Gp at 50 Hz and 0.05 Hz differed by 10⁶, which equals (50/0.05)², so the signal scales as ω². Real gate leakage is a DC mechanism, so this is a numerical artefact of the AC perturbation solver and not tunnelling.

### 5.4 Control experiment (Dit = 0)

A three-way comparison confirms that the capacitance shoulder is a trap effect and that 50 Hz is a valid high-frequency reference:

- With Dit = 0, the 0.05 Hz curve is identical to the Dit = 2×10¹¹ curve at 50 Hz to floating-point precision, so the traps do not respond at 50 Hz (ωτ ≫ 1 with τ = 147.6 ms).
- The shoulder exists only for Dit = 2×10¹¹ at 0.05 Hz. The same control on the 60 nm device reduced the +4.49 pF shoulder to ~10⁻⁷ pF.

### 5.5 Quasi-static C–V and Nicollian-Goetzberger validation

C–V was recomputed at f0 = 0.05 Hz and compared with 50 Hz.

- **Trap shoulder:** in the depletion window (Vg ≈ −0.85 to −0.45 V) the 0.05 Hz curve rises above the 50 Hz curve, peaking at **+29.14 pF at Vg = −0.65 V**.
- **N-G prediction:** C_LF = Cox·(Cs + Cit)/(Cox + Cs + Cit), with Cs backed out from C_HF and Cit = q·Dit·A.

| Quantity | Value |
|---|---|
| C_HF (50 Hz) | 92.327 pF |
| Cs (backed out) | 99.61 pF |
| Cit = q·Dit·A | 36.30 pF |
| C_LF predicted | 122.701 pF |
| C_LF measured | 121.470 pF |
| Agreement | **1.0%** (1.55% at the cross-check point Vg = −0.70 V) |

- **Deep-inversion recovery:** at 0.05 Hz, Cm climbs from 73% of Cox,theo at Vg = 0 V to **97.0% at +2.6 V**, while 50 Hz stays at Cmin. With Dit = 0 it stays at Cmin at every frequency, so SRH interface-trap kinetics supply the minority carriers.
- **Numerical bistability:** near inversion onset the solver occasionally landed on a spurious Cmin branch, identifiable by |Gp| < 10⁻²⁰ S. Three points were excluded (Vg = +0.05, +0.60, +1.60 V). No smoothing was applied.

### 5.6 60 nm vs 3.1 nm comparison

| Quantity | 60 nm | 3.1 nm |
|---|---|---|
| Cox | 65.27 pF | 1262 pF |
| Depletion window | ~2.95 V | ~1.0 V |
| fpeak / τ | 19.95 Hz / 7.98 ms | ~2.16 Hz / 147.6 ms |
| Dit extraction method | Conductance (8.3% error) | N-G C_LF/C_HF (1.0% error) |
| Shoulder | +4.49 pF at −1.30 V | +29.14 pF at −0.65 V |
| Max recovery | 99.2% Cox at +4.6 V | 97.0% Cox at +2.6 V |

---

## 6. Phase 2 — 2D nMOSFET

### 6.1 Model construction and Vt extraction

Starting from the tutorial device (§4), four parameters were changed to match the MOSCAP: Na 1×10¹⁷ → 3.8×10¹⁶ cm⁻³, εins 4.5 → 3.9, tox 30 → 3.1 nm and φM 4.1 → 4.01 V. The oxide is not a separate domain: the **Thin Insulator Gate** boundary condition (Boundary 5) carries both the gate contact and the oxide capacitance.

Vt could not be taken from linear extrapolation of Id–Vg, which overestimated it for this device because the large Cox gives a very sharp turn-on but a wide transition region. Instead a **surface-potential probe** was placed mid-channel and Vt defined as the gate voltage where ψs reaches 2φF = 0.76 V.

### 6.2 Baseline characterisation (Dit = 0)

![Baseline characteristics](Images/Figure_Baseline_IdVg_IdVd.png)
*(a) Id–Vg at Vds = 10 mV. (b) Id–Vd at Vg = 2, 3, 4 V.*

| Quantity | Analytical | Simulated |
|---|---|---|
| Vt | VFB + 2φF + Qd,max/Cox = −1.145 + 0.762 + 0.088 = −0.30 V | −0.27 V (30 mV difference) |
| S | 60·(1 + Cd,min/Cox) = 63 mV/dec | 63.1 mV/dec |
| Ion (Vg = 2 V) | — | 18.8 µA |
| Ioff (Vg = −0.4 V) | — | ≈ 7.5×10⁻¹³ A |
| Ion/Ioff | — | 2.5×10⁷ |

The output curves saturate correctly at Vg = 2 V. At Vg = 3 and 4 V the expected Vdsat lies beyond the 5 V sweep and the current keeps rising, which is a channel-length-modulation artefact of the tutorial geometry and unrelated to traps.

### 6.3 Threshold-voltage shift (surface-charge implementation)

The 2D physics tree does not expose the Interface Trapping condition used in 1D. Trap-Assisted Surface Recombination alone was tested and produced no shift because it does not couple trapped charge into Poisson's equation. Interface traps were therefore first modelled as a **Surface Charge Density** on Boundary 5: Qs = q·Dit·Ew0 (positive, donor-like), for example Qs = 6.4×10⁻⁵ C/m² at Dit = 2×10¹¹.

![ΔVt vs Dit](Images/Figure3_DVt_vs_Dit.png)
*|ΔVt| against Dit on log–log axes. COMSOL points follow ΔVt = q·Dit·Ew0/Cox with slope 1. The shift is negative and the magnitude is plotted.*

| Dit (cm⁻²eV⁻¹) | Vt (V) | ΔVt simulated (mV) | ΔVt analytical (mV) |
|---|---|---|---|
| 0 | −0.27 | — | — |
| 5×10¹⁰ | −0.27 | −1 | −1.4 |
| 1×10¹¹ | −0.27 | −3 | −2.9 |
| 2×10¹¹ | −0.28 | −6 | −5.8 |
| 1×10¹² | −0.30 | −29 | −29 |
| 1×10¹³ | −0.56 | −290 | −290 |

The shift is linear in Dit over five decades. At Dit = 1×10¹³ a design threshold of −0.27 V becomes −0.56 V, a level reported for poorly passivated SiC/SiO₂ devices (Arith et al., 2018).

**Limitation:** fixed charge shifts Vt but adds no Cit, so S stays at 63 mV/dec in this implementation. That motivated the explicit-trap model in §6.4.

### 6.4 Explicit traps: subthreshold-slope degradation

Following supervisor feedback, traps were implemented with **Trap-Assisted Surface Recombination** on Boundary 5 using an *Explicit trap distribution* with a Continuous Energy Level sub-node (Gaussian, σ = 0.1 eV, midgap). Nt = Dit × √(2π) × σ × 10⁴ m⁻². This couples trap occupancy self-consistently into Poisson's equation through SRH kinetics.

- **Domain vs boundary:** the trap condition applied across the whole substrate failed to converge at the first subthreshold step in every configuration, because it adds degrees of freedom at every mesh node. The boundary form (traps only at the interface) is both physically appropriate and tractable.
- **Three-step convergence strategy:** (1) solve trap-free at Vg = −0.5 V; (2) ramp Nt_param (0 → 1×10¹³ → 1×10¹⁴ → target) at that bias; (3) sweep Vg forward from −0.3 V to +2 V using continuation.

![Id–Vg with explicit traps](Images/Figure_IdVg_ExplicitTraps.png)
*Transfer characteristic at Vds = 10 mV for four Dit values using explicit traps.*

| Dit (cm⁻²eV⁻¹) | Nt (m⁻²) | S (mV/dec) | ΔS (mV/dec) | ΔVt (mV) |
|---|---|---|---|---|
| 0 | 0 | 63.1 | — | — |
| 2×10¹¹ | 5.01×10¹⁴ | 63.2 | +0.1 | +3.4 |
| 1×10¹² | 2.51×10¹⁵ | 63.6 | +0.5 | +17 |
| 2.4×10¹² | 6×10¹⁵ | 66.0 | +2.9 | +38 |

S rises monotonically because Cit adds to Cd in the gate stack. The simulated increase is smaller than the analytical 60·Cit/Cox ≈ 21 mV/dec at 2.4×10¹², which is consistent with the narrower σ = 0.1 eV (fewer traps at the Fermi level than the 0.2 eV used in Phase 1). Two further observations:

- **Sign of ΔVt:** the explicit-trap shift is positive, opposite to the surface-charge result. Without an explicit donor/acceptor designation the solver defaults to acceptor-like occupancy here, which adds negative interface charge.
- **Convergence limit:** no solution could be found above Nt = 6×10¹⁵ m⁻² (Dit = 2.4×10¹² cm⁻²eV⁻¹).

### 6.5 On/off current collapse

![Ion/Ioff collapse](Images/Figure_IonIoff_Collapse.png)
*Left: Id–Vg at Dit = 0, 1×10¹² and 1×10¹³. Right: Ion/Ioff against Dit, with the ~10⁴ digital rule of thumb marked.*

| Dit (cm⁻²eV⁻¹) | Ioff (A) | Ion/Ioff |
|---|---|---|
| 0 | 7.5×10⁻¹³ | 2.5×10⁷ |
| 1×10¹² | 2.1×10⁻¹² | 9.0×10⁶ |
| 1×10¹³ | 2.3×10⁻⁸ | ≈ 9.3×10² |

Ion barely changes (the lower Vt gives slightly more overdrive), but the standard off-bias Vg = −0.4 V sits 130 mV below the baseline threshold and ends up *above* the shifted threshold at Dit = 1×10¹³. The device then conducts in its off state, and Ion/Ioff falls below the level a digital switch needs.

### 6.6 Mobility models

All earlier results used a constant mobility. Three scattering mechanisms were added as a linked chain, matching the COMSOL tutorial *MOSFET with Mobility Models*:

| Mechanism | COMSOL model | Dominant regime |
|---|---|---|
| Ionised-impurity (Coulomb) scattering | Arora (LI) | Low gate field |
| Phonon and surface-roughness scattering (transverse field) | Lombardi (S) | High gate field |
| Velocity saturation (lateral field) | Caughey-Thomas (E) | Near drain pinch-off |

Lombardi and Caughey-Thomas are strongly nonlinear, so they were switched on through a continuation parameter `cp` (sweep 0.5 → 1.0 → 1.001; the extra 1.001 step reuses the cp = 1 solution as its start).

![Constant mobility vs full chain](Images/Figure_MobilityChain_IdVg.png)
*Constant mobility against the full chain: Ion 18.8 → 3.25 µA (−83%), S 63.1 → 65.0 mV/dec, Vt shifted by +8.8 mV.*

In the output characteristics, current at Vd = 1 V falls by 82%, 87% and 90% at Vg = 2, 3 and 4 V. The reduction grows with Vg because a stronger transverse field presses carriers harder against the rough interface, and the 3.1 nm oxide produces much higher fields than the 30 nm tutorial device (~68% reduction).

![Perpendicular vs parallel field](Images/Figure_Point3_EperpEpar.png)
*Left: the perpendicular field (Lombardi) controls the Id–Vg shape, giving S = 65.8 mV/dec with Lombardi alone and 65.0 with the full chain. Right: the parallel field (Caughey-Thomas, µ = 1400) produces velocity saturation, visible near Vdsat = 0.88 V; with Lombardi also active the lower mobility suppresses it.*

**Field-effect mobility.** µFE = (L/W)·gm/(Cox·Vds), plotted against the effective field Eeff = q/(ε0εSi)·(Ndepl + η·Ns) with η = 0.5 for electrons on Si(100) (Takagi). With constant mobility µFE is flat at ≈ 1787 cm²/V·s. With the chain it peaks at 581 cm²/V·s near threshold and falls to 86 cm²/V·s at Vg = 2 V.

![Mobility decomposition](Images/Figure_MobilityDecomposition_v2.png)
*Left: µFE against Eeff for six model configurations and the Takagi universal curve. Right: peak µFE, from 1599 (constant) down to 581 cm²/V·s (full chain).*

- The Lombardi surface term dominates the degradation (55.5%), followed by Arora (31.5%) and Caughey-Thomas (9.4%).
- The full chain sits about 13% below the Takagi universal curve, independent of oxide thickness.
- At high field µFE falls below the universal curve, suggesting Lombardi over-corrects for a 3.1 nm oxide, since the model was calibrated on thicker oxides.

![Oxide thickness effect](Images/Figure_ToxEffect_Lombardi.png)
*Peak µFE against oxide thickness: 581 (3.1 nm), 665 (10 nm) and 778 cm²/V·s (30 nm). Thinner oxide gives a higher Eeff (0.334, 0.236 and 0.166 MV/cm) and therefore lower mobility.*

### 6.7 Combined traps and mobility

Running explicit traps and the mobility chain together is the most complete device model but the hardest to converge. The trap occupancy `ft` (bounded 0–1) and the Lombardi field variables differ by many orders of magnitude, so a Fully Coupled Newton solve failed at the first continuation step. COMSOL's auto-generated **Segregated** solver (the one designed for Lombardi) worked once `ft` was bounded to [0, 1] and Nt_param and cp were ramped one at a time.

- It converged up to Nt = 1×10¹² m⁻² (Dit ≈ 4×10¹¹ cm⁻²eV⁻¹). At 1×10¹³ m⁻² the residual stalls at ~7.1×10².
- At that trap density the combined result is identical to mobility-only (S = 65.0 mV/dec, ΔVt = +8.8 mV, Id at 0.2 V = 0.78 µA). Surface-roughness scattering from the 3.1 nm oxide completely dominates over Coulomb scattering by traps at Dit ≲ 4×10¹¹. Any trap-Coulomb contribution at higher Dit could not be reached.

### 6.8 Dennard constant-field scaling

Device A (L = 2 µm, tox = 3.1 nm, Na = 3.8×10¹⁶) was scaled by k = 2 to Device B (L = 1 µm, tox = 1.55 nm, Na = 7.6×10¹⁶).

![Device scaling](Images/Figure_DeviceScaling.png)
*Left: output characteristics at Vg = 2 V. Right: Vdsat from Esat·L·(Vg−Vt)/(Esat·L + Vg−Vt): 0.88 / 0.99 / 1.07 V for Device A and 0.54 / 0.59 / 0.61 V for Device B at Vg = 2 / 3 / 4 V.*

![Scaling justification](Images/Figure_ScalingJustification.png)
*Scaling L, tox and Na together (Device B) keeps Ion and S close to Device A (3.36 vs 3.25 µA, S = 65.0 mV/dec), whereas shrinking L alone (unscaled) gives 4.44 µA and S = 65.4 mV/dec.*

Vdsat halves as L halves, so the Dennard scaling prediction is confirmed, and scaling all three parameters together preserves device behaviour better than shrinking length alone.

---

## 7. Phase 3 — CMOS Inverter

### 7.1 Model

A hybrid finite-element/circuit model was built in COMSOL instead of the originally planned SPICE extraction and LTspice co-simulation, following supervisory guidance that a COMSOL-native approach was simpler and more consistent with Phases 1 and 2.

- **nMOS:** the full 2D device from Phase 2 (Dit = 0 baseline, constant mobility). Its drain and gate boundaries were switched from fixed-voltage conditions to circuit-coupled terminals, connected to the Electrical Circuit interface through *External I vs. U* devices, which enforce Kirchhoff's current law at the shared nodes.
- **pMOS:** a lumped analytical device with parameters derived from the nMOS material rather than assumed:
  - Mobilities from the Phase 2 material: µn = 1450 cm²/V·s, µp = 500 cm²/V·s (ratio 2.9×, which replaced an initial literature-based 2.5× estimate).
  - Cox = εoxε0/tox = 1.114×10⁻² F/m²; KP_NMOS = 1.6×10⁻³ and **KP_PMOS = 5.6×10⁻⁴ A/V²**.
  - VTO = +0.27 V (sign-mirrored nMOS threshold), W = 0.946 µm, L = 2.0 µm.
  - LAMBDA = 0.05 V⁻¹ is a first-pass placeholder that does not affect Vm or the noise margins and was not validated.
- **Why a lumped pMOS:** the investigation targets the nMOS interface-trap and mobility physics. A fully physical pMOS would add convergence cost without adding research content, and the pMOS is unchanged across all cases, so the nMOS-side comparison stays valid.
- **Traps:** Surface Charge Density on the nMOS only, Qs = 0, 6.408×10⁻⁵, 3.204×10⁻⁴ and 3.204×10⁻³ C/m² for the four Dit cases.

### 7.2 VTC extraction

Vdd = 1.2 V, with Vin swept 0 to 1.2 V in 0.02 V steps (61 points). The switching threshold Vm is the Vin at which Vin = Vout, interpolated between points. Noise margins use the unity-gain construction (slope dVout/dVin = −1): NMH = VOH − VIH and NML = VIL − VOL, with about ±5 mV precision from the step size.

**Validation of coupling:** before the sweep, three operating points were checked. Vin = 0 V gave Vout = 1.198 V, Vin = 1.2 V gave 0.018 V, and Vin = 0.6 V gave 0.679 V, so the solver was balancing the two devices at the shared node rather than sitting at a rail.

### 7.3 Results

![Inverter VTC](Images/Phase3_VTC_comparison_4curves.png)
*Voltage-transfer curves for four Dit values. The Dit = 0 and 2×10¹¹ curves nearly coincide; the 1×10¹³ curve moves left and its high-output level falls.*

| Dit (cm⁻²eV⁻¹) | Vm (V) | ΔVm (mV) | NMH (V) | NML (V) |
|---|---|---|---|---|
| 0 | 0.616 | — | 0.234 | 0.221 |
| 2×10¹¹ | 0.613 | −3 | 0.236 | 0.215 |
| 1×10¹² | 0.602 | −14 | 0.244 | 0.197 |
| 1×10¹³ | 0.494 | −122 | 0.333 | **−0.018** |

- **Damped shift:** the circuit-level ΔVm is roughly half the device-level ΔVt (−3 vs −6 mV at 2×10¹¹, and −122 vs −290 mV at 1×10¹³), because only the nMOS half of the inverter is affected.
- **Noise margin failure:** NML turns negative at Dit = 1×10¹³ because VOL rises above VIL, so a logic-low signal can no longer be corrupted by noise and still be read correctly. This is a real failure mode and not an extraction artefact, and it reflects the same loss of sharp nMOS switching that collapsed Ion/Ioff in §6.5.
- **At baseline Dit** (2×10¹¹) the circuit-level consequences are a few millivolts and would not compromise operation.
- A transient analysis for propagation delay was an optional extension and was deliberately left out.

---

## 8. Cross-Phase Summary

| Quantity | Phase 1 MOSCAP | Phase 2 nMOSFET | Phase 3 inverter |
|---|---|---|---|
| Validated Dit | 2×10¹¹ (N-G, 1.0%) | Applied as baseline | Applied as baseline |
| Vt | −0.152 V (analytical ≈ −0.25 V) | −0.27 V (analytical −0.30 V) | Vm = 0.616 V |
| S at Dit = 0 | — | 63.1 mV/dec | — |
| S degradation | Shown via C–V (Cit) | 66.0 mV/dec at 2.4×10¹² | — |
| Effect at 1×10¹³ | Trap-dominated C–V | ΔVt = −290 mV, Ion/Ioff ≈ 900 | ΔVm = −122 mV, NML = −0.018 V |
| Main method limit | Conductance method not resolvable at low Dit | Explicit-trap convergence above 2.4×10¹² | Lumped pMOS |

---

## 9. Key Engineering Learnings

1. **Validate with independent methods.** The N-G C_LF/C_HF result agrees to 1.0%, while the conductance method was shown to fail instead of being assumed to work.
2. **Prove a limitation, don't just report it.** Raising Dit to 1×10¹³ showed that the conductance method works and that low Dit, not a model error, was the cause.
3. **Run controls.** A Dit = 0 run showed the trap shoulder and the deep-inversion recovery vanish without traps, and that 50 Hz is a true high-frequency reference.
4. **Match sig figs to the inputs.** tox = 3.1 nm means Cox ≈ 1.3 nF, not 1262 pF.
5. **Explain why, not only what.** For example, the Ioff rise is traced to the shifted threshold moving past the fixed off-bias point.
6. **Introduce nonlinear physics gradually.** Continuation parameters, three-step ramps and the Segregated solver made hard problems converge; direct solves failed.
7. **Isolate one mechanism at a time.** Splitting the mobility chain into separate configurations let each contribution be quantified.
8. **Keep scope honest.** The lumped pMOS and the omitted transient analysis are stated choices with reasons.

---

## 10. Known Limitations and Failed Approaches

- **Explicit-trap convergence limit:** above Nt = 6×10¹⁵ m⁻² (Dit = 2.4×10¹² cm⁻²eV⁻¹) the Newton solver fails in the Vg sweep.
- **Combined traps + mobility limit:** convergence reaches only Nt = 1×10¹² m⁻² (Dit ≈ 4×10¹¹), so the regime where trap Coulomb scattering would compete with surface roughness is not reached.
- **S at Dit = 5×10¹⁰ and 1×10¹¹:** an attempt to extract S with explicit traps did not converge (Newton non-convergence, missing Continuous Energy Level node), so those cells stay blank in Table I.
- **Domain-level trap condition:** failed in every configuration (see §6.4).
- **Surface-charge approximation:** gives Vt shift but no S degradation.
- **MOSCAP physics:** Poisson-only; quantum confinement is not modelled in the MOSCAP.
- **Numerical artefacts:** Gp noise near strong inversion at 50 Hz, ω²-scaling Gp in accumulation, and a bistable Cmin branch at 0.05 Hz, all identified and excluded as described in §5.
- **Lombardi at 3.1 nm:** calibrated for thicker oxides and probably over-corrects at high field (µFE below the universal curve).
- **pMOS:** lumped and analytical; it carries no traps, mobility degradation or 2D effects.
- **Literature caveats:** Han et al. (2004) used HfO₂/SiON and charge pumping, so it is not a pure Si/SiO₂ benchmark. Vogel (2000) reports experimental gate leakage, whereas this work finds a numerical signal-to-noise limit; the conclusions agree but the mechanisms differ.
- Some development files (`*_error`, `combined_v*`) are failed attempts and are not part of the final results.

---

## 11. Corrections Made During the Project

| Item | Correct value |
|---|---|
| Ion/Ioff at Dit = 1×10¹³ | ≈ 900, with Ioff = 2.3×10⁻⁸ A (an early estimate of ~3×10⁴ was wrong) |
| Interface capacitance | Cit = q·Dit (not q²·Dit) |
| MOSCAP physics | Poisson-only (no density-gradient) |
| Vt overestimate | ~30 mV |
| Recovery percentages | Referenced to Cox,theo, not the measured plateau |
| N-G coefficient | ωτ = 1.980 (≈ 2.0), not 2.5 |
| C–V measurement frequency | 50 Hz (not 1 MHz) |
| Entner trap densities | 1×10¹¹ / 3×10¹¹ cm⁻² |
| DOI, Ishihara 2020 | 10.1063/5.0005813 |

---

## 12. Environment and How to Reproduce

- COMSOL Multiphysics 6.3 with the Semiconductor Module.
- Run the models in order: `01_MOSCAP_1D` → `02_nMOSFET_2D` → `03_CMOS_Inverter`.
- Key boundary conditions: Thin Insulator Gate; Surface Charge Density (Vt shift); Interface Trapping (1D SRH and conductance); Trap-Assisted Surface Recombination (2D explicit traps).
- Key settings: MOSCAP uses the physics-induced default mesh, quadratic finite-element quasi-Fermi-level formulation and solver tolerance 1×10⁻⁶. The 2D explicit-trap work keeps the tutorial's mapped mesh.
- Figures: Python and matplotlib (Arial, 200 dpi) from the CSVs in each `data/` folder.

---

## 13. References

The full list of 30 verified references is in the dissertation. Key sources:

- Nicollian & Goetzberger, *Bell Syst. Tech. J.*, 1967 (conductance method)
- Shockley & Read, 1952 · Hall, 1952 (trap recombination)
- Vogel, 2000 · Ancona, 1989
- Takagi et al., 1994 (universal mobility curve)
- Arith et al., *IEEE Electron Device Lett.*, 2018 · Urresti et al., 2019
- Sze & Ng, *Physics of Semiconductor Devices*
- Ishihara et al., 2020, DOI 10.1063/5.0005813
- Entner, thesis (trap densities 1×10¹¹ / 3×10¹¹ cm⁻²)
- EEE8123 course notes, Parts 1–3

---

*Author: Sachin Balappa Athani · MSc Electronic Engineering, Newcastle University*
