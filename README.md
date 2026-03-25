# SFG Health Diagnostics — Breath Analysis and Biomarker Detection

Solid-state breath analysis platform using SFG (sum-frequency generation) in PPLN waveguides. Detects acetone (diabetes), CO (smoking/hemolysis), H2S (oral health), and other breath biomarkers simultaneously from a single device with no moving parts.

Part of the **SFG Detection Platform** — same core hardware (PPLN chamber + pump laser + Si detectors), different tuning per application.

| Application | Repo |
|---|---|
| Telecom (fiber monitoring) | [sfg-fiber-monitor](https://github.com/jackwayne234/sfg-fiber-monitor) |
| Energy (gas leak detection) | [sfg-energy-monitor](https://github.com/jackwayne234/sfg-energy-monitor) |
| Environmental (water/air quality) | [sfg-environmental-monitor](https://github.com/jackwayne234/sfg-environmental-monitor) |
| Healthcare (this repo) | [sfg-health-diagnostics](https://github.com/jackwayne234/sfg-health-diagnostics) |
| Market Research | [sfg-market-research](https://github.com/jackwayne234/sfg-market-research) |
| Directional Detection | [directional-gas-detector](https://github.com/jackwayne234/directional-gas-detector) |

## Target Biomarkers

| Biomarker | IR Absorption | Condition | Breath Level |
|-----------|--------------|-----------|--------------|
| Acetone | ~3.3 um | Diabetes/ketoacidosis | 0.3-1250 ppm |
| CO | 4.6 um | Smoking, hemolysis | 0.6-18.7 ppm |
| H2S | 3.85-3.91 um | Oral health | 0-1.3 ppm |
| NO | 5.26 um | Asthma | 10-98 ppb |
| NH3 | ~8 um | Kidney disease (CKD) | 636-12,781 ppb |
| Ethanol | ~3.3-3.5 um | Alcohol | 0.5+ ppm |

## Key Overlap with Other Applications

Acetone (3.3 um), CO (4.6 um), and H2S (3.85 um) all fall in the same 3-5 um window as the gas detection targets in the energy application. The **same PPLN crystals** detect both industrial gas leaks and medical breath biomarkers. Only NO (5.26 um) and NH3 (~8 um) are outside the easy PPLN range.

## How It Works

1. Patient exhales into a collection chamber (alveolar air, CO2-gated)
2. Breath passes through a gas cell in the optical path
3. Biomarker molecules absorb their signature mid-IR wavelengths
4. PPLN waveguide array + pump laser performs SFG upconversion
5. Silicon detectors read which channels attenuated and by how much
6. Output: "Acetone elevated (diabetic range), CO normal, H2S low"

## Documentation

- [Biomarkers](docs/biomarkers.md) — Detailed biomarker properties, clinical significance, breath levels
- [Breath Collection](docs/breath-collection.md) — Alveolar air collection, CO2-gating, moisture management
- [Testing Plan](docs/testing-plan.md) — Experimental path from lab acetone to real breath samples
- [FDA Pathway](docs/fda-pathway.md) — 510(k) strategy and regulatory considerations
- [Competition](docs/competition.md) — Comparison with existing breath analysis technologies

## Market

- Breath analyzers market: $1.5-4.8B (2024), growing 16-35% CAGR
- North America: 43.6% market share
- Fastest growth: Asia Pacific (18.1% CAGR)
- Expanding beyond alcohol detection into disease diagnostics

## Status

- [x] Biomarker wavelengths mapped to PPLN parameters
- [x] Overlap with energy application confirmed (shared PPLN crystals)
- [x] FDA pathway identified (510(k) with FeNO predicate)
- [ ] Breath acetone detection experiment
- [ ] Multi-biomarker discrimination experiment
- [ ] Real breath sample validation
- [ ] NO detection feasibility study

## Author

Christopher Riner | Active Duty U.S. Navy
ORCID: [0009-0008-9448-9033](https://orcid.org/0009-0008-9448-9033) | GitHub: [jackwayne234](https://github.com/jackwayne234)
