# Open-Hardware Low-Cost LED-Line Ceptometer (Lightsaber PAR Sensor V1)

[![DOI](https://zenodo.org/badge/github/1491253314.svg)](https://doi.org/10.5281/zenodo.25050837)

## Overview

The **Lightsaber PAR Sensor V1** is an open-hardware, low-cost, linear **Photosynthetically Active Radiation (PAR, 400–700 nm)** line ceptometer designed for continuous, high-spatial-density field measurements in complex cropping systems (e.g., agroforestry, intercropping, and agri-photovoltaics).

Each 1 m sensor bar consists of **19 parallel-connected Gallium Phosphide (GaP) LEDs** (`LTL2P3KGKNN`, 572 nm peak emission, 5 mm water-clear dome, 22° viewing angle) operated in **passive short-circuit photovoltaic mode** across a **36 kΩ (0.1%) burden shunt resistor**. Because the photocurrents of parallel-connected LEDs sum linearly, the sensor bar integrates irradiance across an active optical span of 810 mm (18 intervals of 45 mm). The PCB is housed inside an inexpensive white unplasticized polyvinylchloride (UPVC) mini-trunking cable channel (`15 mm × 15 mm`, whose snap-on lid acts as both weatherproof shield and optical cosine diffuser) and encapsulated in water-clear optical epoxy resin (`W300`).

> **Scope note:** This repository contains **only the passive sensor hardware design** (KiCad 9 schematic/PCB, Gerber fabrication files, and mechanical drawings). Field deployment requires an external high-resolution differential data acquisition system / datalogger (not included in this repository).

---

## Key Performance Highlights

Evaluated in a 31-unit outdoor rooftop cross-calibration against a certified **Campbell Scientific CS310** Quantum Sensor on August 25, 2026 (Justus Liebig University Giessen, Germany; 50°35′N, 8°40′E):

- **Mean linearity:** $R^2 = 0.9988$ across 31 active sensor bars (range: $0.9975\text{–}0.9992$)
- **Daily Light Integral (DLI) agreement:** $+0.07\%$ vs. CS310 ($16.84$ vs. $16.83\text{ mol m}^{-2}\text{ d}^{-1}$; $3.69\text{ MJ m}^{-2}\text{ d}^{-1}$)
- **Photovoltaic regime:** The $36\text{ k}\Omega$ shunt clamps output voltage strictly below $95\text{ mV}$ across full terrestrial solar irradiance ($0\text{–}2,500\text{ }\mu\text{mol m}^{-2}\text{ s}^{-1}$), preventing diode forward-conduction saturation and thermal hysteresis
- **Raw material cost:** **€12.58** per 1 m sensor bar (excluding datalogger)

---

## Repository Structure

```text
.
├── CITATION.cff
├── LICENSE
├── README.md
├── Lightsaber_Sensor_V1_KiCad9X/
│   ├── Lightsaber_Sensor_V1_KiCad9X.kicad_pro
│   ├── Lightsaber_Sensor_V1_KiCad9X.kicad_sch
│   ├── Lightsaber_Sensor_V1_KiCad9X.kicad_pcb
│   ├── Lightsaber_Sensor_V1_KiCad9X.cad
│   ├── Lightsaber_Sensor_V1_Schematic.pdf
│   ├── Lightsaber_Sensor_V1_PCB.pdf
│   └── Gerber_Lightsaber_Sensor_V1/
│       ├── Lightsaber_Sensor_V1_KiCad9X-B_Cu.gbr
│       ├── Lightsaber_Sensor_V1_KiCad9X-B_Mask.gbr
│       ├── Lightsaber_Sensor_V1_KiCad9X-B_Paste.gbr
│       ├── Lightsaber_Sensor_V1_KiCad9X-B_Silkscreen.gbr
│       ├── Lightsaber_Sensor_V1_KiCad9X-Edge_Cuts.gbr
│       ├── Lightsaber_Sensor_V1_KiCad9X-F_Cu.gbr
│       ├── Lightsaber_Sensor_V1_KiCad9X-F_Mask.gbr
│       ├── Lightsaber_Sensor_V1_KiCad9X-F_Paste.gbr
│       ├── Lightsaber_Sensor_V1_KiCad9X-F_Silkscreen.gbr
│       ├── Lightsaber_Sensor_V1_KiCad9X-NPTH.drl
│       ├── Lightsaber_Sensor_V1_KiCad9X-PTH.drl
│       └── Lightsaber_Sensor_V1_KiCad9X-job.gbrjob
└── Technical Drawings/
    ├── Cross-Section Lightsaber Drawing.pdf
    └── Top View Lightsaber Drawing.pdf
```

---

## Bill of Materials (Single 1 m Sensor Bar)

| Component | Specification / Description | Qty | Unit Cost (€) | Total (€) |
| :--- | :--- | :---: | :---: | :---: |
| **Sensor housing** | Cable duct `15 mm × 15 mm`, white UPVC profile & diffuser lid (`1000 mm`; BAHAG AG, Mannheim, Germany) | 1 | 0.65 | 0.65 |
| **Carrier PCB** | `870 mm × 8 mm`, 2-layer FR4, ENIG Gold, white solder mask (PCBWay, Hangzhou, China) | 1 | 4.20 | 4.20 |
| **Sensor LEDs** | `LTL2P3KGKNN` GaP, 572 nm peak, 5 mm clear dome, 22° viewing angle (Lite-On Technology Corp.) | 19 | 0.12 | 2.28 |
| **Potting resin** | ~47 ml `W300` optical water-clear slow-cure epoxy (R&G Faserverbundwerkstoffe GmbH) | 1 | 2.10 | 2.10 |
| **Burden shunt** | `36 kΩ` 0.1% precision metal-film resistor (on-PCB option / DAQ input termination; YAGEO Group) | 1 | 0.15 | 0.15 |
| **Cable & plug** | `2 × 0.75 mm²` UV/oil-resistant rubber cable (Lapp) + IP67 2-pin automotive Superseal connector | 1 | 2.40 | 2.40 |
| **Mechanical parts** | 3D-printed leveling spacers, Kapton tape patches, silicone sealant, hot-melt dams | 1 | 0.80 | 0.80 |
| **Total** | **Raw material cost per sensor bar (excluding external datalogger)** | | | **12.58** |

---

## Replication & Calibration Guidelines

When reproducing or adapting this open-hardware design for local materials or data acquisition systems:

1. **UPVC Lid Transmittance Screening:** Screen candidate local mini-trunking profiles by placing a prototype multi-LED bar beneath the candidate lid under midday sunlight across a test shunt (e.g., $36\text{ k}\Omega$ or $100\text{ k}\Omega$) and comparing signal yield against a reference quantum sensor.
2. **Burden Shunt Sizing:** Dimension $R_{\text{shunt}}$ so that peak output voltage remains strictly $V_{\text{out}} \le 100\text{ mV}$ at maximum terrestrial irradiance ($< 2,500\text{ }\mu\text{mol m}^{-2}\text{ s}^{-1}$) across all operating temperatures, keeping the LED junctions deep inside their linear short-circuit photovoltaic regime.
3. **Synchronous Empirical Cross-Calibration:** Perform side-by-side outdoor calibration against a certified reference quantum sensor (e.g., Campbell Scientific CS310) using synchronous high-speed scanning on a unified sampling clock to avoid phase-lag artifacts during rapid cloud transients ($d\text{PAR}/dt$).

---

## Authors, Funding & Citation

- **Lead Institution:** Institute of Landscape Ecology and Resources Management (ILR), Research Centre for Biosystems, Land Use and Nutrition (iFZ), Justus Liebig University Giessen, Germany (in collaboration with Department of Agronomy and Plant Breeding, Institute of Agronomy and Crop Physiology, ZEU, ZALF, THWS, and Basteley).
- **Funding:** Funded by the Deutsche Forschungsgemeinschaft (DFG) Research Unit FOR 5664 *"Agroforestry for sustainable multifunctional agriculture (FORMULA)"* (project no. `517723694`, subprojects SPZ and SP2), and supported by the EU and State of Hesse via EIP-Agri (*Integration of perennial Miscanthus strips on arable land*, `9100447-Invest-1`).
- **How to Cite:** Please use GitHub's **"Cite this repository"** button (powered by [CITATION.cff](./CITATION.cff)) or the archived Zenodo DOI once published.

## License

This open-hardware design and documentation are licensed under the **Creative Commons Attribution 4.0 International License (CC-BY-4.0)** — see [LICENSE](./LICENSE) for details.
