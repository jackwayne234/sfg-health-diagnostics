# Experimental Validation — Healthcare Application

All healthcare experiments share equipment with the energy application. If energy experiments are done first, incremental costs are minimal.

## Experiment 1: Breath Acetone Detection
**Cost: $8-15K standalone, minimal if energy equipment exists | Time: 2-3 weeks**

Detect acetone at 3.3 um — same PPLN crystal as CH4 detection.

**Setup:**
- Same PPLN crystal, pump laser, and detector from energy experiments
- Generate known acetone vapor concentrations: liquid acetone in a heated flask with dry nitrogen carrier gas
- No calibration gas purchase needed — acetone is cheap and easy to vaporize
- Gas cell with optical windows

**Procedure:**
1. Establish baseline SFG signal with clean nitrogen
2. Introduce acetone vapor at known concentrations (start at 1000 ppm)
3. Measure SFG signal attenuation
4. Progressive dilution down to 1 ppm
5. Record detection limit (signal-to-noise ratio > 3)

**Go/No-Go:** If the device detects acetone at 1 ppm, it covers the entire diabetic range. If sub-ppm, it can detect the healthy-to-diabetic transition.

## Experiment 2: Multi-Biomarker Discrimination
**Incremental cost: $5-10K | Time: 2-3 weeks**

- Add CO detection (4.6 um PPLN crystal — same as energy CO detection)
- Add H2S detection (3.85 um — close to energy H2S crystal)
- Demonstrate 3-biomarker panel from a single gas sample: acetone + CO + H2S
- Show each channel responds independently (no cross-talk)

This is a basic metabolic breath panel.

## Experiment 3: Real Breath Samples
**Incremental cost: $3-5K | Time: 2-4 weeks**

The proof that it works on real human breath, not just calibration gas.

**Setup:**
- Tedlar breath collection bags (~$10-50 each, buy 20-50)
- No FDA clearance needed for research-only testing
- Collect breath from volunteers (yourself and willing participants)

**Protocol:**
1. Morning fasting breath sample (elevated acetone from overnight fast)
2. Post-meal breath sample 2 hours after eating (lower acetone)
3. Compare acetone readings between conditions (should see 2-3x difference)
4. If smokers available: compare CO levels between smoker and non-smoker
5. Record all raw data for publication

**What this proves:** The SFG device detects real physiological differences in human breath, not just artificial gas mixtures.

## Experiment 4: NO Detection
**Incremental cost: $10-20K | Time: 3-4 weeks**

**Challenge:** NO at 5.26 um is at the edge of PPLN transparency. May need alternative crystal.

**Setup:**
- NO calibration gas at clinical levels (25-100 ppb)
- Either: extended PPLN design optimized for 5.26 um, or alternative nonlinear crystal
- Very sensitive detection needed (ppb levels)

**If this works:** You have a FeNO competitor that also detects acetone and CO simultaneously. 510(k) pathway: cite NIOX (Circassia) as predicate device.

## Total Cost

| Path | Cost | What You Validate |
|------|------|-------------------|
| Exp 1 (acetone) | $8-15K (standalone), minimal (incremental) | Breath biomarker detection works |
| + Exp 2 (multi-bio) | +$5-10K | Multi-biomarker panel proven |
| + Exp 3 (real breath) | +$3-5K | Real physiological detection confirmed |
| + Exp 4 (NO) | +$10-20K | FeNO competitor, FDA pathway opened |
| **Total** | **$26-50K** | **Full healthcare application validated** |
