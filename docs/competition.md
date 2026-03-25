# Competitive Analysis — Breath Diagnostics

## Existing Technologies

### FeNO Analyzers (NIOX)
- **How it works:** Electrochemical NO sensor with controlled breath flow
- **Cost:** ~$3,500 device + $10-14/test (disposable sensor)
- **Detection limit:** 5 ppb NO
- **Pros:** FDA-cleared, clinically validated, established reimbursement codes, portable
- **Cons:** Single analyte (NO only), consumable sensor per test, measures nothing else
- **Market position:** Standard of care for asthma management

### Gas Chromatography-Mass Spectrometry (GC-MS)
- **How it works:** Separate gas mixture by boiling point → identify each component by mass
- **Cost:** $30,000-300,000
- **Detection limit:** parts per trillion
- **Pros:** Gold standard, identifies hundreds of compounds, research-grade sensitivity
- **Cons:** Lab-only, requires trained technician, 15-30 min per sample, not point-of-care

### SIFT-MS (Selected Ion Flow Tube Mass Spectrometry)
- **How it works:** Soft chemical ionization + mass spectrometry
- **Cost:** Contact manufacturer (Syft Technologies)
- **Detection limit:** pptv (parts per trillion by volume)
- **Pros:** Real-time analysis, no sample preparation, multi-compound, quantitative
- **Cons:** Extremely expensive, large instrument, research/specialized use only

### PTR-MS (Proton Transfer Reaction Mass Spectrometry)
- **How it works:** Proton transfer ionization + mass spectrometry
- **Cost:** Contact manufacturer (Ionicon)
- **Detection limit:** ppb to ppt
- **Pros:** Real-time, high sensitivity, wide compound range
- **Cons:** Expensive, large, research-only

### Electronic Nose (E-Nose)
- **How it works:** Array of metal oxide or polymer sensors that respond to VOC mixtures. Pattern recognition (not specific identification).
- **Cost:** Low-medium
- **Detection accuracy:** ~85% for trained patterns
- **Pros:** Cheap, portable, fast response
- **Cons:** Not specific — recognizes patterns, not individual compounds. Drift. Humidity-sensitive. High false positive rate.

### SFG Breath Analyzer (This Device)
- **Cost:** ~$16,000-30,000 (estimated)
- **Detection limit:** TBD (target: low ppm for acetone/CO/H2S)
- **Pros:** Multi-biomarker simultaneous, specific (not pattern-matching), portable (smaller than mass spec), no consumables per test, solid-state
- **Cons:** Higher cost than e-nose, less sensitive than mass spec, limited to pre-tuned biomarkers, unproven clinical correlation

## Positioning

The SFG breath analyzer fills a gap:
- More specific than e-nose (physics-based wavelength selectivity, not pattern matching)
- More portable than mass spectrometry (no vacuum pump, no gas supply)
- Multi-biomarker unlike NIOX (acetone + CO + H2S + potentially NO from one breath)
- Cheaper than SIFT-MS/PTR-MS

**Target customer:** Clinical research labs validating breath biomarkers, eventually point-of-care clinics wanting multi-biomarker breath panels.
