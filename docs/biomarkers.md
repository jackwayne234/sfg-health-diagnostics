# Breath Biomarkers — Clinical Significance and Detection

## Acetone — Diabetes and Ketoacidosis

**Absorption:** ~3.3 um (C-H stretch and C=O stretch)

**Clinical significance:**
- Normal breath acetone: 0.3-0.9 ppm
- Type 1 diabetes: 1.5-10+ ppm
- Diabetic ketoacidosis (DKA): 10-1250+ ppm
- Also elevated during fasting, low-carb diets, and intense exercise

**Why it matters:** DKA kills people every year because they don't know their blood sugar is dangerously high. A bedside device that passively monitors breath acetone overnight and alerts when levels spike could prevent DKA episodes.

**Detection challenge:** Moderate — ppm levels are within reach of SFG upconversion. Sub-ppm detection would allow tracking the healthy-to-diabetic transition.

**PPLN crystal:** Same as methane (CH4) detection — 3.27 um region. One crystal, two markets.

## Carbon Monoxide (CO) — Smoking, Hemolysis, Carbon Monoxide Poisoning

**Absorption:** 4.6 um (fundamental vibration-rotation band)

**Clinical significance:**
- Non-smoker: 0.6-4.5 ppm
- Smoker: 6-18.7 ppm
- CO poisoning: elevated exhaled CO before blood COHb can be measured

**Why it matters:** Objective smoking status verification (smoking cessation programs, insurance, pre-surgical assessment). Early CO poisoning detection.

**PPLN crystal:** Same as CO gas leak detection in energy application.

## Hydrogen Sulfide (H2S) — Oral Health

**Absorption:** 3.85-3.91 um

**Clinical significance:**
- Normal: trace amounts
- Halitosis (bad breath): 0.1-1.3 ppm
- Correlated with periodontal disease severity

**Why it matters:** Objective measurement for dental diagnostics. Currently assessed subjectively (dentist smells the patient's breath) or with Halimeter ($1,500-5,000).

**PPLN crystal:** Same as H2S sour gas detection in energy application.

## Nitric Oxide (NO) — Asthma

**Absorption:** 5.26 um

**Clinical significance:**
- Normal: 5-25 ppb (FeNO, fractional exhaled NO)
- Mild asthma: 25-50 ppb
- Moderate-severe asthma: 50-98+ ppb
- Used to titrate inhaled corticosteroid dosing

**Why it matters:** FeNO testing is FDA-cleared and clinically validated. NIOX devices (Circassia) dominate this market at ~$10-14/test. A device that measures FeNO AND acetone AND CO simultaneously would be a significant upgrade.

**Detection challenge:** High — ppb levels are much harder than ppm. NO at 5.26 um is at the edge of PPLN transparency. May require alternative nonlinear crystal.

## Ammonia (NH3) — Kidney Disease

**Absorption:** ~8 um region

**Clinical significance:**
- Normal: <1000 ppb
- Chronic kidney disease (CKD): 636-12,781 ppb
- Correlates with blood urea nitrogen (BUN) levels
- End-stage renal disease: very high breath ammonia

**Why it matters:** Non-invasive kidney function monitoring. Currently requires blood draws (BUN, creatinine). Breath ammonia could replace routine blood tests for CKD patients.

**Detection challenge:** NH3 at ~8 um is outside PPLN range. Requires alternative crystal.

## Ethanol — Alcohol

**Absorption:** ~3.3-3.5 um (overlaps with acetone, C-H stretch)

**Clinical significance:**
- Legal intoxication: >0.5 ppm breath ethanol (varies by jurisdiction)
- Well-established breath alcohol testing (fuel cell and IR-based breathalyzers)

**Detection challenge:** Low — ppm levels, strong absorption, proven market. But existing fuel cell breathalyzers are cheap and effective. SFG adds value only if combined with other biomarkers.

## Biomarker Priority

| Priority | Biomarker | Reason |
|----------|-----------|--------|
| 1 | Acetone | High clinical value, ppm levels, reuses CH4 crystal |
| 2 | CO | Objective smoking status, reuses energy CO crystal |
| 3 | H2S | Oral health niche, reuses energy H2S crystal |
| 4 | NO | Highest clinical validation (FDA-cleared FeNO), but ppb detection and edge of PPLN range |
| 5 | NH3 | Kidney monitoring value, but outside PPLN range |
