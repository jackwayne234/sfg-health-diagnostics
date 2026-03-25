# Breath Collection Protocol

## The Challenge

Exhaled breath is a complex mixture:
- First ~150 mL of an exhale is "dead space" air from the mouth, throat, and bronchi — it reflects ambient air, not blood gas exchange
- The remaining volume is "alveolar air" — this is where biomarkers from blood gas exchange appear
- Breath is saturated with water vapor at ~37C — condensation can wash out analytes
- CO2 concentration rises during an exhale as dead space air is replaced by alveolar air

## CO2-Gated Collection

The standard approach to collecting alveolar air:

1. Patient exhales at a steady rate through a collection device
2. A CO2 sensor monitors exhaled CO2 in real time
3. Dead space air: CO2 is low (~0.04%, ambient)
4. As alveolar air arrives: CO2 rises to ~4-5%
5. Collection begins when CO2 reaches a plateau (alveolar plateau) — typically at ~4%
6. This ensures only alveolar air reaches the gas cell

This is the same approach used by NIOX FeNO devices and research-grade breath analyzers.

## Moisture Management

Exhaled breath is ~100% relative humidity at 37C. Water vapor:
- Absorbs mid-IR (interferes with measurements)
- Condenses on cold surfaces (washes out water-soluble analytes like acetone)
- Can fog optical surfaces

**Solutions:**
- Heated sample pathway (keep above 37C to prevent condensation)
- Nafion dryer tube (selectively removes water vapor while preserving most analytes)
- Desiccant cartridge (CaCl2 or silica gel — but may absorb some analytes)
- Short optical path length to minimize water vapor absorption interference

For the SFG device, a heated Nafion tube before the gas cell is the most practical approach.

## Sample Collection Methods

### Direct Breath-Through
Patient exhales directly through the gas cell. Real-time measurement. Requires CO2-gated triggering and fast detector response.

### Bag Collection
Patient exhales into a Tedlar bag (inert polymer, doesn't absorb analytes). Bag contents are then pumped through the gas cell at a controlled rate. Allows multiple measurements from one breath sample.

- Tedlar bags: ~$10-50 each
- Standard in breath research
- Analytes stable for hours to days in Tedlar bags

### Sorbent Tube Collection
Breath passes through a tube packed with adsorbent material (Tenax, Carboxen). Analytes are trapped, then thermally desorbed into the detector. Concentrates trace analytes.

- More complex but enables ppb-level detection
- Standard in VOC breath analysis research
- Not needed for ppm-level biomarkers (acetone, CO)

## For Initial Experiments

Start simple:
1. Generate known acetone vapor concentrations (liquid acetone in heated flask + carrier gas)
2. No breath collection needed for Experiments 1-2
3. For Experiment 3 (real breath): use Tedlar bags, collect from volunteers, analyze bag contents
4. CO2-gated collection is a later optimization for a clinical device
