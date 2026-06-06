# Endocrinology & Diabetes Clinical Tool Issues — Thematic Summary

> **Generated:** 2026-06-06 18:46 UTC  
> **Issues sampled:** 7 open issues from 4 repositories  
> **Repositories:** LoopKit/Loop, nightscout/AndroidAPS, nightscout/Trio, GlycemicGPT/GlycemicGPT  

---

## Theme Distribution

| # | Theme | Count | % of Sample |
|---|-------|-------|-------------|
| 1 | Dosing Calculation Error | 3 | 43% |
| 2 | Device Integration | 1 | 14% |
| 3 | Safety / Silent Failure | 1 | 14% |
| 4 | Data Integration Failure | 1 | 14% |
| 5 | UI/UX Misleading Feedback | 1 | 14% |

---

## 🏷️ Data Integration Failure

### [GlycemicGPT/GlycemicGPT #519](https://github.com/GlycemicGPT/GlycemicGPT/issues/519)
**[Bug]: Default research seed URLs (INSULIN_SOURCES / PUMP_SOURCES / CGM_SOURCES) are stale or anti-bot blocked**  
Hardcoded seed URLs for insulin/pump/CGM data sources return 403, 404, or NXDOMAIN, breaking the research pipeline for fresh installs.  

---

## 🏷️ Device Integration

### [nightscout/AndroidAPS #4563](https://github.com/nightscout/AndroidAPS/issues/4563)
**YpsoPump integration done**  
Community-contributed integration for the myLife YpsoPump insulin pump — highlights ongoing demand for broader device compatibility in closed-loop systems.  

---

## 🏷️ Dosing Calculation Error

### [LoopKit/Loop #2307](https://github.com/LoopKit/Loop/issues/2307)
**Bug: Carbohydrate Entries typed starting with decimal points are misinterpreted**  
Entering a leading decimal point (e.g. .05 g carbs) discards the dot, turning .05 into 5 — a 100× dosing error vector.  

### [LoopKit/Loop #2385](https://github.com/LoopKit/Loop/issues/2385)
**Loop reporting 0 IOB following bolus**  
After delivering a bolus, Loop shows 0 Insulin-on-Board, causing the algorithm to underestimate active insulin and potentially over-dose.  

### [nightscout/Trio #1139](https://github.com/nightscout/Trio/issues/1139)
**Bolus calculator in open loop used zero values for target and ISF**  
When the loop is open (e.g. dead sensor), the bolus calculator displays zero for target glucose and ISF, risking a divide-by-zero or incorrect dose recommendation.  

---

## 🏷️ Safety / Silent Failure

### [nightscout/AndroidAPS #4333](https://github.com/nightscout/AndroidAPS/issues/4333)
**⚠️ Safety Concern: Medtrum A8 Pod potential silent failure (no alarm, complete shutdown)**  
Medtrum A8 patch pump can silently shut down (no alarm, no Bluetooth) due to single battery failure, risking DKA during sleep. AAPS only detects via timeout hours later.  

---

## 🏷️ UI/UX Misleading Feedback

### [nightscout/Trio #1150](https://github.com/nightscout/Trio/issues/1150)
**Bolus error messages during CGM warm-up**  
During CGM sensor warm-up, a successful manual bolus triggers a 'Bolus failed' error notification because the post-bolus algorithm refresh throws on missing glucose data.  

---

## Key Take-aways

1. **Dosing calculation errors are the most common theme** (3/7 issues). These are high-severity because incorrect insulin dose recommendations can directly endanger patients.
2. **Device and data integration gaps remain persistent** — whether it is adding support for a new pump or keeping external data-source URLs alive, integration work is never 'done'.
3. **Silent failures are especially dangerous in insulin delivery** — the Medtrum A8 case shows that hardware-level failures can go undetected by software for hours, a worst-case scenario for overnight use.
4. **Misleading UI feedback erodes clinical trust** — false 'Bolus failed' messages may cause clinicians or patients to re-dose, risking hypoglycaemia.

---

*This summary was auto-generated from live GitHub issue data and thematic grouping.*