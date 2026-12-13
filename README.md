# Dual Linear Regulated Power Supply (`±15V` Fixed & `0–18V` Variable)

A complete analog circuit design and simulation project for a **Dual Linear Regulated Power Supply** delivering **fixed `±15V`** rails and a **variable `0–18V`** output using the **LM723C** precision voltage regulator IC. Developed as part of the **PCECT403 – Linear Integrated Circuits** coursework, the design is modeled and verified across both **OrCAD PSpice** and **Proteus 8 Professional**.

---

## Key Specifications & Features

* **Fixed Dual-Rail Output (`±15V`):** Symmetrical `+15V` and `-15V` regulated DC outputs suitable for operational amplifier and dual-supply analog circuits.
* **Variable Output (`0–18V`):** Continuously adjustable positive DC supply regulated by the **LM723C** IC with external series-pass transistor stage and potentiometer feedback control (`POT_SET` from `0` to `1`).
* **Ripple & Load Regulation:** Full-wave bridge rectification paired with capacitive filtering to suppress AC mains ripple prior to linear regulation.
* **Cross-Simulator Verification:** Schematic capture, transient waveform analysis, and parametric potentiometer sweeps verified in **OrCAD Capture / PSpice** and **Proteus**.

---

## System Architecture

```mermaid
flowchart LR
    AC["AC Mains Input"] --> TR["Step-Down<br/>Transformer"]
    TR --> RECT["Bridge Rectifier &<br/>Filter Capacitors"]
    RECT --> POS15["+15V Fixed<br/>Regulator Stage"]
    RECT --> NEG15["-15V Fixed<br/>Regulator Stage"]
    RECT --> VAR["LM723C Variable<br/>Regulator Stage"]
    POT["Potentiometer<br/>(POT_SET: 0 → 1)"] --> VAR
    POS15 --> OUT1["+15V DC Output"]
    NEG15 --> OUT2["-15V DC Output"]
    VAR --> OUT3["0–18V Variable<br/>DC Output"]
```

---

## Repository Structure

```text
├── docs/                                                  # PCECT403 course project report & documentation
├── orcad-pspice/
│   ├── voltage_Regulator.opj                              # OrCAD Capture project file
│   ├── VOLTAGE_REGULATOR.DSN                              # Complete OrCAD schematic design
│   └── simulation-results/
│       ├── Voltage_regulator_1.dat                        # PSpice raw waveform data
│       ├── Voltage_regulator_1.prb                        # PSpice trace & axis display configuration
│       └── Voltage_regulator_1.out                        # SPICE netlist, DC bias points & simulation log
├── proteus/
│   └── Voltage_Regulator.pdsprj                           # Proteus 8 schematic & interactive simulation
├── results/
│   ├── Voltage_circuit(+15&-15)_ouput.pdf                 # Fixed +15V and -15V regulated output waveforms
│   ├── VOLTAGE_WAVEFORM_FULL.pdf                          # Combined transient output waveforms
│   ├── POT_SET=0.pdf                                      # Variable output waveform at POT_SET = 0
│   ├── POT_SET=0.5.pdf                                    # Variable output waveform at POT_SET = 0.5
│   └── POT_SET=1.pdf                                      # Variable output waveform at POT_SET = 1
└── README.md                                              # Project overview & simulation guide
```

---

## Simulation Results & Waveforms (`results/`)

All exported transient simulation plots are stored in the [`results/`](results/) directory for direct viewing without requiring EDA tools:

| Result File | Output Rail Tested | Operating Condition / Description |
| :--- | :--- | :--- |
| [`Voltage_circuit(+15&-15)_ouput.pdf`](results/Voltage_circuit(+15&-15)_ouput.pdf) | Fixed `+15V` & `-15V` | Steady-state dual-polarity regulated DC output traces (`+15V` and `-15V`). |
| [`POT_SET=0.pdf`](results/POT_SET=0.pdf) | Variable (`0–18V`) | Minimum potentiometer setting (`POT_SET = 0`), demonstrating minimum regulated output voltage. |
| [`POT_SET=0.5.pdf`](results/POT_SET=0.5.pdf) | Variable (`0–18V`) | Mid-scale potentiometer setting (`POT_SET = 0.5`), demonstrating intermediate regulated output voltage. |
| [`POT_SET=1.pdf`](results/POT_SET=1.pdf) | Variable (`0–18V`) | Maximum potentiometer setting (`POT_SET = 1`), demonstrating full-scale `~18V` regulated output. |
| [`VOLTAGE_WAVEFORM_FULL.pdf`](results/VOLTAGE_WAVEFORM_FULL.pdf) | All Outputs | Full transient simulation overview across all regulated supply rails. |

---

## How to Run the Simulations

### 1. OrCAD Capture & PSpice
1. Open [`orcad-pspice/voltage_Regulator.opj`](orcad-pspice/voltage_Regulator.opj) in **OrCAD Capture**.
2. Expand the project hierarchy to view [`orcad-pspice/VOLTAGE_REGULATOR.DSN`](orcad-pspice/VOLTAGE_REGULATOR.DSN).
3. To inspect pre-computed waveforms without re-running:
   * Select **PSpice → View Simulation Results**, or open [`orcad-pspice/simulation-results/Voltage_regulator_1.dat`](orcad-pspice/simulation-results/Voltage_regulator_1.dat) directly in **PSpice A/D** (keep `Voltage_regulator_1.prb` in the same folder to preserve trace formatting).
4. To run a fresh transient simulation, select **PSpice → Run** (`F11`).

### 2. Proteus 8 Professional
1. Open [`proteus/Voltage_Regulator.pdsprj`](proteus/Voltage_Regulator.pdsprj) in **Proteus 8 Professional**.
2. Click the **Play** button in the bottom-left simulation bar to observe live DC voltmeter readings across the `+15V`, `-15V`, and `0–18V` output terminals while adjusting the feedback potentiometer.

---

### Hardware Prototypes

<p>
  <img src="hardware/01-variable-psu-0-18v-lm723-raw.png" alt="Variable Linear PSU (0–18 V DC, LM723 + 2N3055HV3)" width="300" />
  <img src="hardware/02-constant-psu-18v-raw.png" alt="Constant Linear PSU (18 V DC)" width="300" />
</p>

---
## Project Scope & Author

* **Course:** PCECT403 – Linear Integrated Circuits (Circuit Design & Simulation Phase)
* **Institution:** Department of Electronics and Communication Engineering, Government Engineering College, Thrissur
* **Author:** Mohammed Safwan M

---
