# 🔌 Two-Stage nMOS Op-Amp Design

A two-stage Miller-compensated operational amplifier designed and simulated in **Cadence Virtuoso**, as an assignment for the **Electronics III** course at Aristotle University of Thessaloniki.

---

## Design Specifications

| Parameter | Specification |
|-----------|--------------|
| DC Gain A₀ | ≥ 30 dB |
| Bandwidth BW | ≥ 500 kHz |
| Phase Margin PM | ≥ 45° |
| Supply Current I_sup | ≤ 50 µA |
| Input Offset Voltage | < 20 mV |
| Slew Rate SR | ≥ 1 V/ms |

---

## Architecture

A two-stage nMOS differential input op-amp with Miller compensation:
- **Stage 1:** nMOS differential pair (M1, M2) with pMOS current mirror load (M3, M4)
- **Stage 2:** Common-source amplifier (M6) with tail current source (M7)
- **Biasing:** Current mirror network (M5, M8) driven by external I_bias = 10 µA
- **Compensation:** Miller capacitor C_c = 2 pF between the two stages

**Supply:** V_dd = 1V, V_ss = 0V, DC input bias = 0.8V

---

## Transistor Sizing (L = 500 nm for all)

| Transistor | Finger Width | Multiplier | W |
|------------|-------------|------------|---|
| M1 | 500 nm | 4 | 2 µm |
| M2 | 500 nm | 4 | 2 µm |
| M3 | 500 nm | 4 | 2 µm |
| M4 | 500 nm | 4 | 2 µm |
| M5 | 500 nm | 4 | 2 µm |
| M6 | 500 nm | 12 | 6 µm |
| M7 | 500 nm | 6 | 3 µm |
| M8 | 500 nm | 4 | 2 µm |

---

## Simulation Results

### PVT Analysis (ss/tt/ff corners, -40°C to 125°C)

| Parameter | Min | Typ | Max | Spec |
|-----------|-----|-----|-----|------|
| A₀ (dB) | 41.87 | 47.59 | 49.74 | > 30 |
| BW (kHz) | 3098 | 4335 | 6072 | > 500 |
| PM (°) | 50.53 | 55.97 | 59.68 | > 45 |
| I_sup (µA) | 34.76 | 35.51 | 36.24 | < 50 |
| V_offset (mV) | 0.889 | 1.157 | 1.825 | < 20 |
| SR (V/ms) | 3431 | 4113 | 4985 | > 1 |

All specifications are met across all PVT corners. ✅

### Monte Carlo Analysis (V_offset)

| Simulation | Mean (mV) | Std Dev (mV) |
|------------|-----------|-------------|
| Process only | 1.152 | 0.028 |
| Process + Mismatch (tt 25°C) | 1.987 | 2.842 |
| Mismatch (tt 25°C) | 1.258 | 2.477 |
| Mismatch (ff 125°C) | 1.477 | 2.234 |
| Mismatch (ss -40°C) | 0.958 | 2.856 |

---

## Design Decisions

**Phase margin correction:** The initial design yielded PM = 38.19°, below the 45° specification. The Miller capacitor was increased from 1 pF to 2 pF, reducing the unity-gain frequency and pushing it further from the second pole.

**Offset correction:** The initial systematic offset was reduced by resizing M7 (multiplier increased to 6) to satisfy the zero-offset condition: S₆/S₄ = 2·S₇/S₅.

---

## Project Structure

```
.
├── README.md
├── docs/
│   └── report.pdf      # Full design report with schematics & simulation results
└── virtuoso/           # Cadence Virtuoso project (opamp cell, testbench, ADE Explorer setup & results)
```

---

## Tools

- **Cadence Virtuoso** — Schematic entry
- **Cadence ADE Explorer** — Simulation environment & PVT/Monte Carlo setup
- **Spectre** — Circuit simulator (STB, DC, Transient, Monte Carlo)
- **PDK:** gpdk045 (45nm)
