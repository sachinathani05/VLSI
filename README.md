# VLSI Portfolio — Sachin Balappa Athani

MSc Microelectronics · Newcastle University (2025–2026)  
Analog/IC Layout · Physical Design · Mixed-Signal

---

## Repository Structure

```
VLSI/
├── Cadence Virtuoso/
│   ├── 90nm (GPDK090)/
│   │   ├── CMOS Inverter/          ← Schematic · Layout · DRC/LVS · Parametric sweep · LTSpice cross-check
│   │   └── Ring Oscillator/        ← 1.45 GHz · W-L parametric sweep · freq/power CSV + plots
│   ├── 65nm (UMC)/
│   │   └── Standard Cell Design (EEE8127)/  ← Inverter · Tri-State Inv · DFF · Fanout · Wire delay · Energy-VDD
│   └── 45nm/
│       ├── Project_01_Two_Stage_OTA_45nm/   ← ✅ AC · DC · Transient · Noise · CMRR · PSRR · Corner sweep · DRC/LVS/PEX
│       ├── Project_02_OTA_LDO_Error_Amplifier/ ← ✅ 79.1dB · 46.87MHz GBW · 77.5° PM · DRC/LVS clean
│       ├── Project_03_LDO_Voltage_Regulator/   ← ✅ 1.2V/50mA · 9 PVT corners · DRC/LVS/PEX · post-layout verified
│       ├── Project_04_6T_SRAM_Bit-Cell_Array_(8x8)/  ← ✅ CR=2.5 · Read SNM 140.0mV · MC yield 98.5% · 8×8 array · full read-path integration
│       ├── Project_05_StrongARM_Latch/         ← ✅ 48.7ps decision · 82.4fJ · ABBA layout · 9 PVT corners post-layout
│       └── Project_06_PLL_1p2GHz_Integer16_CP/ ← 🟡 Full-custom layout · 0.067mm² · DRC/LVS clean · post-layout VCO re-size pending
├── Device_Simulation/
│   └── Interface-Trap-MOSFET-COMSOL/       ← COMSOL: MOSCAP 1D · nMOSFET 2D · CMOS inverter (MSc dissertation study)
├── RTL_to_GDSII_Projects/
│   ├── P1_SPI_Master_RTL_Directed_Verification/  ← SPI Mode 0 FSM · 6/6 directed tests passing
│   └── P3_RTL_to_GDSII_OpenLane_SKY130/          ← UART RTL-to-GDSII complete — 0 STA violations, GDS exported + 3 depth exercises
├── Verilog/
│   ├── Vivado/
│   │   ├── ALU_4Bit/               ← 5-op ALU · carry + zero flags · synthesis report
│   │   ├── UART Transmitter FSM/   ← Baud gen + 4-state FSM · waveform
│   │   ├── Traffic Light Controller/   ← Moore FSM · FPGA constraints (.xdc)
│   │   └── 4-Bit Counter/          ← Synchronous counter · testbench
│   └── iverilog/
│       ├── Sequence Detector FSM (Moore)/  ← 101-pattern · two-process FSM · waveform
│       ├── 1 Bit Full Adder/
│       ├── 4-Bit Synchronous Counter/
│       ├── 8 Bit Register/
│       ├── ALU 4/
│       ├── Baud Rate Generator/
│       ├── Comparator/
│       ├── D Flip Flop/
│       └── Mux 4x1/
├── Fundamentals/
│   └── Sequential Logic/           ← D/SR/JK latches & flip-flops · counters · shift registers
└── RTOS/
    └── RTOS in M68K Assembly/      ← Round-robin · mutex · context switching · 6 system calls
```

---

## Highlights

### Cadence Virtuoso — Analog IC Design

**90nm GPDK090**

| Project | Key Results |
|---------|-------------|
| [CMOS Inverter](Cadence%20Virtuoso/90nm%20(GPDK090)/CMOS%20Inverter/) | Schematic · Layout · DRC/LVS · DC/transient simulation · VM parametric sweep · LTSpice cross-validation |
| [Ring Oscillator](Cadence%20Virtuoso/90nm%20(GPDK090)/Ring%20Oscillator/) | **f = 1.45 GHz** (tp = 115 ps/stage) · W-L parametric sweep · freq/power CSV + plots |

**65nm UMC — [Standard Cell Design (EEE8127, Newcastle University)](Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/)**

Full report: [Standard Cell Design README](Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/)

| Part | Link | Key Result |
|------|------|------------|
| A — Inverter | [Part_A/Inverter](Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_A/Inverter/) | Full DRC/LVS/PEX · post-PEX tpHL +12.3%, energy/cycle +42.6% vs schematic |
| A — Tri-State Inverter | [Part_A/Tristate_Inverter](Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_A/Tristate_Inverter/) | Sizing · layout · pre/post-layout waveforms |
| A — D Flip-Flop | [Part_A/D_Flip_Flop](Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_A/D_Flip_Flop/) | Master-slave · hierarchical abutment layout · pre/post-layout |
| B — Exp 1: Fanout (FO0–FO4) | [Part_B/Experiment_1_Fanout](Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_B/Experiment_1_Fanout/) | Cin extracted = 1.078 fF vs schematic 0.703 fF (+53%) · LE overestimates delay by 60% at FO4 |
| B — Exp 2: Wire delay (Elmore RC) | [Part_B/Experiment_2_Wire_Delay](Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_B/Experiment_2_Wire_Delay/) | Crossover at ~55 µm · 0.113 fF/µm (matches PDK) |
| B — Exp 3: Energy–VDD (48-stage chain) | [Part_B/Experiment_3_Energy_VDD](Cadence%20Virtuoso/65nm%20(UMC)/Standard%20Cell%20Design%20(EEE8127)/Part_B/Experiment_3_Energy_VDD/) | MEP at 0.8 V (+25.5% energy saving) · EDP minimum at 1.2–1.4 V |

**45nm GPDK045 — Analog IC Design Series**

| Project | Key Results | Status |
|---------|-------------|--------|
| [P01 — Two-Stage Miller OTA](Cadence%20Virtuoso/45nm/Project_01_Two_Stage_OTA_45nm/) | Gain 75.6 dB · GBW 57.5 MHz · PM 60.9° · CMRR 76.4 dB · PSRR 164.4 dB · 9-corner sweep · DRC/LVS/PEX | ✅ Complete |
| [P02 — OTA_LDO Error Amplifier](Cadence%20Virtuoso/45nm/Project_02_OTA_LDO_Error_Amplifier/) | Gain 79.1 dB · GBW 46.87 MHz · PM 77.5° · DRC/LVS clean · M6/M7 parallel strapping fix | ✅ Complete |
| [P03 — 1.2V LDO Voltage Regulator](Cadence%20Virtuoso/45nm/Project_03_LDO_Voltage_Regulator/) | PM 46.57°–74.99° (schematic) · Post-layout 43.1°–73.8° · 9 PVT corners · DRC/LVS · C-only PEX | ✅ Complete |
| [P04 — 6T SRAM 8×8 Array](Cadence%20Virtuoso/45nm/Project_04_6T_SRAM_Bit-Cell_Array_(8x8)/) | Read SNM 140.0 mV · Hold SNM 303 mV · WM 0.703 V · MC yield 98.5% · full read-path integration | ✅ Complete |
| [P05 — StrongARM Latch](Cadence%20Virtuoso/45nm/Project_05_StrongARM_Latch/) | 48.7 ps decision · 82.4 fJ/comparison · 9.8 mV kickback · ABBA layout · EM fix · 9-corner post-layout signoff | ✅ Complete |
| [P06 — 1.2 GHz Integer-16 CP-PLL](Cadence%20Virtuoso/45nm/Project_06_PLL_1p2GHz_Integer16_CP/) | Full-custom layout 335×200 µm · DRC/LVS/antenna/IR/EM clean · VCO parasitic finding (≈7 fF/node) | 🟡 Layout done, re-size pending |

---

### Device Simulation — [Interface Traps in MOSFETs (COMSOL)](Device_Simulation/Interface-Trap-MOSFET-COMSOL/)
MOSCAP 1D → nMOSFET 2D (Dit sweep, mobility decomposition, device scaling) → CMOS inverter. MSc dissertation study.

---

### RTL-to-GDSII Projects

**SPI Master — RTL Design & Directed Verification **

- SystemVerilog 5-state Moore FSM, Mode 0 · 6/6 directed tests passing · 6 RTL bugs found and fixed

**UART — Full RTL-to-GDSII Flow (OpenLane/SKY130) ✅**

- **Synthesis:** 267 cells · 60 flip-flops · 3034.16 µm² · 0 CHECK problems
- **STA:** 0 setup/hold violations across all 9 PVT corners · worst setup 10.55 ns · worst hold 0.144 ns
- **Routing:** 0 congestion overflow · 0 antenna violations · 0 DRC violations
- **Sign-off:** DRC clean (Magic + KLayout cross-check) · LVS matched uniquely (Netgen) · 3 GDSII files exported
- **Exercises:** [Timing stress-test & ECO ceiling](RTL_to_GDSII_Projects/P3_RTL_to_GDSII_OpenLane_SKY130/Exercise1_Timing/) · [Congestion boundary hunt](RTL_to_GDSII_Projects/P3_RTL_to_GDSII_OpenLane_SKY130/Exercise2_Congestion/) · [Manual OpenROAD Tcl driving](RTL_to_GDSII_Projects/P3_RTL_to_GDSII_OpenLane_SKY130/Exercise3_ManualPD/)

---

### RTOS in M68K Assembly (EEE8087 — Newcastle University)
Built from scratch on EASy68K. Round-robin scheduler · 16-register context switching · mutex · 6 system calls via `trap #0`.

---

## In Progress

| Project | Track | Tools |
|---------|-------|-------|
| PLL post-layout VCO re-size | Analog | Cadence Virtuoso 45nm |
| Switched-Capacitor Integrator | Analog | Cadence Virtuoso 45nm |

---

## Contact

📧 sachinathani05@gmail.com  
🔗 [linkedin.com/in/sachin-athani](https://www.linkedin.com/in/sachin-athani)  
📍 Newcastle, UK · Graduate Route Visa
