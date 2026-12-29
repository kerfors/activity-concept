# FEV1 – what it is and why clinical trials measure it

Status: review · 15 Dec 2026 · v3 sections added 29 Dec 2026

## In one minute

FEV1 is the amount of air a person can blow out in the first second of a hard, fast breath out, after filling the lungs completely. It is measured with a spirometer and reported in litres. Narrowed airways, as in asthma and COPD, lower it. In a trial FEV1 is used in two ways. It drives **decisions**: who may enter, and whether a person's airways respond to a bronchodilator. And it is **evidence**: the change in FEV1 is the long-standing main endpoint for inhaled asthma and COPD drugs.

**Why this example:** one session of several blows, often before and after a bronchodilator, with a quality rule that picks the result (the highest FEV1 from acceptable blows). Neither the pre/post design nor the rule is in the BC, and the reversibility criterion changed in 2022 under the same code.

## What FEV1 is

| Step | What is done | Yields |
| --- | --- | --- |
| 1. Preparation | listed inhaled medicines withheld (washout); spirometer calibrated | none |
| 2. Start gate | site checks that the withholding was kept | none |
| 3. Blows | sit upright; deep breath in, maximal blast out until empty; coached; at least 3 acceptable blows, up to 8 | FEV1, FVC, FEV1/FVC, % predicted (RE) |
| 4. Bronchodilator | for example "400µg" salbutamol, spirometry "approximately 10 to 15 minutes" later (NCT02555683) | not checked in this document |
| 5. Repeat blows | the same blows and criteria | the same BCs again; FEV1 reversibility |
| 6. Selection | highest FEV1 from acceptable blows, which may come from a different blow than the highest FVC | none; the rule is not in the BC |
| 7. Central over-read | central vendor reviews each blow's quality | none; a session that fails review is a reason for a missing value |

Steps 3 and 5 yield the BCs. Steps 6 and 7 decide which value becomes the result.

In spirometry the person breathes in as deeply as possible, then blows out as hard and fast as possible until no more air comes out. The spirometer records the volume over time. Three numbers come out of one blow:

- **FEV1** – forced expiratory volume in 1 second: how much air comes out in the first second.
- **FVC** – forced vital capacity: how much comes out in total.
- **FEV1/FVC** – the share that comes out in the first second.

When the airways are narrowed, air comes out more slowly. FEV1 drops more than FVC, and the ratio falls. That is airflow obstruction, the hallmark of asthma and COPD.

**An analogy:** a bottle of water turned upside down. FVC is how much water is in the bottle; FEV1 is how much pours out in the first second. A wide neck empties fast; a narrow neck holds the water back.

A **bronchodilator** is a fast-acting inhaled drug that opens the airways, for example salbutamol. Measuring before and after it shows how much of the narrowing can be reversed.

## How to read the number

A litre value says little on its own, because a normal FEV1 depends on age, sex and height. So FEV1 is reported in several forms:

| Form | What it is | Unit |
| --- | --- | --- |
| Absolute | the measured volume | L (or mL) |
| % predicted | measured value divided by the value predicted for a healthy person of the same age, sex and height | % |
| z-score | how far from the predicted value, in standard deviations | none |
| FEV1/FVC | the share blown out in the first second | ratio (0.70) or % (70%) |

Predicted values come from reference equations. The ERS/ATS 2022 standard recommends the GLI (Global Lung Function Initiative) equations. Changing the equation changes % predicted for the same person, so a protocol must name the one it uses.

Common thresholds:

| Use | Threshold | Source |
| --- | --- | --- |
| COPD diagnosis | post-bronchodilator FEV1/FVC below 0.7 | GOLD |
| Bronchodilator response (from 2021/2022) | change in FEV1 or FVC above 10% of the predicted value | ERS/ATS 2022 |
| Bronchodilator response (before) | change in FEV1 or FVC of at least 12% and 200 mL | ERS/ATS 2005 |

The two standards disagree on the ratio: ERS/ATS 2022 does not recommend the fixed 0.7 and uses the lower limit of normal instead, while GOLD keeps 0.7.

## The activity: what is done, and when

Spirometry sits at fixed visits in the Schedule of Activities, and often several times on one visit day:

- **Screening:** confirms the diagnosis and checks eligibility, usually with a measurement before and after a bronchodilator.
- **Baseline:** the starting value, before the first dose.
- **On treatment**, at fixed times relative to the study drug:
  - **Trough (pre-dose):** just before the next dose, at the end of the dosing interval. It shows the effect that lasts a full interval. One protocol defines it as the average of measurements at 23 h 15 min and 23 h 45 min after the dose.
  - **Serial (post-dose):** at set times over the hours after a dose. It shows how fast and how strongly the drug works.

Protocols ask for spirometry at about the same time of day at each visit, and before the study drug.

Variants and the rules that pick them:

| Variant | When | What it adds | Rule |
| --- | --- | --- | --- |
| Pre and post bronchodilator | screening | bronchodilator, wait, second set of blows | reversibility criterion: "12% and 200 mL" (ERS/ATS 2005) or "more than 10% of predicted" (ERS/ATS 2022) |
| Trough (pre-dose) | on treatment, end of the dosing interval | – | one protocol: average of 23 h 15 min and 23 h 45 min after the dose |
| Serial (post-dose) | on treatment, hours after a dose | repeated sessions | set times after the dose |
| Retest | screening, when criteria are not met | a new session | one retest or a rescreen, as the protocol allows |

Rules of the Activity itself: at least 3 acceptable blows, up to 8; the two largest FEV1 within 150 mL; the highest FEV1 kept.

## The procedure: what it asks of patient and site

Unlike a blood draw, spirometry depends on the person's effort. The result is only as good as the blow and the coaching.

|  | Patient | Site |
| --- | --- | --- |
| Before | Withhold listed inhaled medicines (washout) | Check the withholding was kept; calibrate the spirometer |
| The blows | Sit upright, deep breath in, maximal blast out until empty; at least 3 acceptable blows, up to 8 | Coach each blow; check acceptability and repeatability: the two largest FEV1 within 150 mL |
| Bronchodilator | Inhale it (for example "400µg" salbutamol, spirometry "approximately 10 to 15 minutes" later, NCT02555683), blow again | Give the dose, time the wait, repeat the session |
| Result | – | Record the highest FEV1 from acceptable blows; it may come from a different blow than the highest FVC |
| Across visits | Same time of day, same position | Same spirometer and, where possible, same operator |

Trials usually use a central spirometry vendor: standard equipment at every site, and a central review of each blow's quality. Spirometers must meet the ATS/ERS 2019 standard (ISO 26782, accuracy within ±2.5%).

### Procedure in the standards

| Where | What it holds for spirometry |
| --- | --- |
| USDM Procedure | a placeholder: a name, a type and a code |
| SDTM CT | SPIROMETRY (C85397), but only in the Method codelist, as how a result was obtained |
| COSMoS | Pulmonary Function Test (C38081) is a grouping node with no Data Element Concepts; no BC for the session. The generic BC Agent Administration (C70962, package 2026-11-02) lists "Bronchodilator" as an example agent, but the only AG specializations are for glucose and meal tolerance |
| Missing | the washout, the bronchodilator and its wait, the number of blows, the quality criteria, and which blow is kept |

The standards define what is captured (BCs) and leave the procedure as a placeholder. But designing a study is more than working back from what to analyse to what to capture: patient burden, and the cost and capabilities needed at the site and centrally, are driven by the procedure (here, the medication washout, the bronchodilator with its wait, and the repeated maximal blows), not by the BCs, and they add up one participant at a time. An Activity Concept – the procedures at the patient, the site and central services, together with any BCs they yield – needs its own identity and definition, so it can be designed, reused and exchanged as one unit.

## What is captured: FEV1 in CDISC standards

FEV1 is not a lab test. In SDTM it belongs to the **RE** (Respiratory System Findings) domain, with its own codelist, Respiratory Test Code (C111106). Each form of FEV1 has its own test code and its own Biomedical Concept, all under Pulmonary Function Test (C38081):

|  | FEV1 (C38084) | FEV1PP (C112376) | FEV1FVC (C111359) | FEV1REV (C112285) |
| --- | --- | --- | --- | --- |
| RETEST | Forced Expiratory Volume in 1 Second | Percent Predicted FEV1 | FEV1/FVC | FEV1 Reversibility |
| Dataset Specialization | FEV1\_RE | FEV1PP\_RE | FEV1FVC\_RE | FEV1REV\_RE |
| REORRESU | L; mL | % | RATIO; % | none |
| BC Data Element Concepts | Observation Result, Unit of Volume, Collection Date Time | Observation Result, Percent Unit, Collection Date Time | Observation Result, Percent Unit, Collection Date Time | Observation Result, Collection Date Time |

What to watch for:

- **No naming trap like HbA1c.** Absolute FEV1, % predicted and the ratio each have their own code, so the names do not collide.
- **Before or after bronchodilator is not in the test or the BC.** No test code, CT term or Data Element Concept says pre- or post-bronchodilator. The same FEV1 test holds both, so the difference must be carried elsewhere, for example as a timepoint label. Trough versus post-dose is the same: a timing, not a test.
- **Reversibility has no unit.** FEV1REV is defined as "the change in FEV1 following administration of a bronchodilator relative to the pre-treatment FEV1 value", but its specialization and BC carry no unit. In practice reversibility is reported in mL, as % of the pre-bronchodilator value (the 2005 criterion), or as % of predicted (the 2022 criterion): three different numbers under one code.
- **FEV1/FVC as ratio or percent.** 0.70 and 70% are the same value; the unit must travel with it.
- **The best blow is not represented.** The BC captures one result. The rule "highest FEV1 from acceptable, repeatable blows", and the quality grade of the session, are not part of it.
- **No LOINC.** None of the four specializations carries a LOINC code.

### The set and its BCs

One spirometry session yields a set: FEV1, FVC, their ratio, % predicted values and reversibility, before and after the bronchodilator. CDISC has no explicit BC for the session, but searching finds each member as its own BC, all with an RE Dataset Specialization:

| BC | Code | Dataset Specialization |
| --- | --- | --- |
| Forced Expiratory Volume in 1 Second | C38084 | FEV1\_RE |
| Forced Vital Capacity | C111361 | FVC\_RE |
| Forced Expiratory Volume in 1 Second to Forced Vital Capacity Ratio Measurement | C111359 | FEV1FVC\_RE |
| Percent Predicted FEV1 | C112376 | FEV1PP\_RE |
| Percent Predicted FVC | C112381 | FVCPP\_RE |
| FEV1 Reversibility | C112285 | FEV1REV\_RE |

All sit under Pulmonary Function Test (C38081), together with many other spirometry measures (flows, volumes at 0.5, 3 and 6 seconds and more). That parent is a classification, not the session: it does not say which of them a protocol's spirometry yields, or that the pre- and post-bronchodilator values come from the same session.

Source: [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/), which links SDTM CT, NCIt and COSMoS as each source publishes them.

## Path 1 – decisions: who enters, and on what grounds

In this path an FEV1 result does not end up in the trial's main result. It feeds a rule, and the rule decides something about the participant. The decision is recorded; the rule and the values behind it often are not.

### Eligibility

In COPD trials the diagnosis is confirmed by spirometry: a post-bronchodilator FEV1/FVC below 0.7 (GOLD). Trials often also set a range for FEV1 % predicted, to enrol people of a chosen severity. Both depend on choices the protocol must state: the reference equation, and the fixed ratio or the lower limit of normal.

### Reversibility

Measuring before and after a bronchodilator shows whether the narrowing can be reversed. Asthma trials often require it; one protocol considers a participant reversible "if an increase of at least 12% (and 200 ml)" is shown after salbutamol. The 2007 FDA COPD draft guidance asks for reversibility to be determined, but not necessarily as a strict entry criterion, and uses a predefined reversibility criterion to exclude people with asthma.

The criterion itself changed in 2021/2022, from "12% and 200 mL" to "more than 10% of predicted". A protocol must name which one it applies, and the data should keep which one was used.

### Retest

If a person does not meet the acceptability or repeatability criteria at screening, protocols may allow one retest or a rescreen. A session that fails quality review is a reason for a missing value, not a result.

### Rescue

In asthma and COPD trials, rescue is a short-acting bronchodilator inhaler taken for symptoms. Its use is counted (for example rescue-free days and puffs per day) and is often a secondary endpoint. Because it also raises FEV1, protocols list the medicines to withhold before each spirometry session.

## Path 2 – evidence: FEV1 as the endpoint

FEV1 reflects how far the airways are obstructed. For inhaled asthma and COPD drugs it has long been the main efficacy measure.

The FDA's draft guidance on COPD drugs (2007, revised 2016 to add the SGRQ questionnaire, still a draft) describes the set-up:

- **Which FEV1:** for bronchodilators, the change in post-dose FEV1; for other drugs, the change in pre-dose FEV1.
- **Time profile:** serial post-dose FEV1 to show how fast the effect starts and how long it lasts.
- **Duration:** at least 3 months for a bronchodilator, at least 6 months for other drugs.
- **Surrogate:** for drugs that are not bronchodilators, lung function "has become validated as a surrogate endpoint through years of clinical and regulatory experience".

In practice the primary endpoint is usually the **change from baseline in trough FEV1** at a set week, for example week 12 or week 24, often as the average of two pre-dose measurements. FEV1 AUC (the area under the FEV1-over-time curve) can complement it. The result is the difference between the groups in mL.

EMA asks for more: FEV1 alone is not enough; the EMA comment in the 2019 overview reads "a coprimary end point, which should either be a symptom‐based or patient‐related end point".

For disease progression, FDA prefers repeated FEV1 over time, with slopes that diverge in favour of the treatment.

## What is fixed, and what each study sets

Our reading:

| | Common to the sources | Set by each study |
| --- | --- | --- |
| Equipment | spirometers to ATS/ERS 2019 (ISO 26782, accuracy within ±2.5%) | central spirometry vendor |
| Blows | at least 3 acceptable, up to 8; two largest FEV1 within 150 mL; highest FEV1 kept | – |
| Preparation | washout of inhaled medicines | which medicines are withheld |
| Bronchodilator | – | drug, dose and wait |
| Bronchodilator response | ERS/ATS 2022: more than 10% of predicted; ERS/ATS 2005: at least 12% and 200 mL | which criterion |
| Reference equation | ERS/ATS 2022 recommends GLI | which equation |
| Obstruction threshold | GOLD: post-bronchodilator FEV1/FVC below 0.7; ERS/ATS 2022: lower limit of normal | fixed ratio or lower limit of normal |
| Timing | same time of day; before the study drug | trough and serial times |

Here the sources do not agree with each other: GOLD and ERS/ATS 2022 differ on the ratio, and ERS/ATS 2005 and 2022 on reversibility. So "what is fixed" needs the source and its version, and the study's pick needs to be kept.

## Other design considerations

- **Timing against the dose.** Trough and post-dose FEV1 measure different things. The protocol must fix the times, and the data must keep the actual time against the dose, not only a nominal label.
- **Missing values.** Protocols set rules in advance: for example, carry forward the latest earlier trough value, or use the screening pre-bronchodilator value as baseline when the baseline is missing. These are estimand choices, not data cleaning.
- **Covariates.** The analysis often adjusts for baseline FEV1 and FEV1 before and after the short-acting bronchodilator, with smoking status and use of inhaled corticosteroids as fixed effects (NCT01604278). So these pre-treatment values are needed again at analysis.
- **Responders.** A threshold on trough FEV1 is easy to read: "Proportion of subjects achieving an increase in FEV1 of ≥100mL above baseline in trough FEV1" (NCT02184611, an "other" endpoint), or an "80 mL response, defined as at least an 80 mL improvement in trough FEV1 on Day 85" (NCT05165485, a secondary endpoint).
- **Consistency.** Same spirometer, same position, same reference equation, and where possible the same operator through the trial. A change in any of them moves the numbers.

## What FEV1 does not tell you

- **It depends on effort.** A tired, coughing or poorly coached participant gives a low value that is not lower lung function.
- **It is not how the person feels.** Symptoms, exacerbations and quality of life are measured separately, for example with the SGRQ questionnaire and the exacerbation rate, which are endpoints in their own right.
- **It can miss trapped air.** In some people with COPD, a bronchodilator raises FVC more than FEV1 (a "volume response"), so the ratio can move the opposite way to what one expects.
- **It moves with time and medicine.** Time of day and inhalers taken shortly before the test change the value, which is why timing and withholding rules matter.

## What this example shows

One spirometry session yields a set of BCs (FEV1, FVC, the ratio, % predicted, reversibility), before and after a bronchodilator. Each BC is defined; the session is not. Pre- or post-bronchodilator, trough or post-dose, and "the best blow" are not in any test code or BC, so they must travel as labels or derivations outside the BC. Our reading: these belong to the Activity – the session, its bronchodilator step and its selection rule – not to the BCs.

| Finding | FEV1 |
| --- | --- |
| **The Activity** | |
| In the SoA (45 protocols in soa-tables-collections) | not found; examples from ClinicalTrials.gov |
| Steps, what they ask and what they yield | washout; at least 3 acceptable blows (up to 8); bronchodilator and wait; repeat blows; central over-read; only the blows yield BCs, washout and wait none |
| Procedure in the standards | SPIROMETRY (C85397) only as Method; no BC for the session; Agent Administration (C70962) names "Bronchodilator" as example, no AG specialization |
| Missing in the standards | washout, bronchodilator and wait, number of blows, quality criteria, which blow is kept |
| Fixed, and set by the study | common: at least 3 acceptable blows, two largest FEV1 within 150 mL, highest FEV1 kept, spirometer to ATS/ERS 2019; set by the study: washout, bronchodilator dose and wait, trough and serial times (trough as mean of two); inner rules: at least 3 acceptable blows, up to 8; highest FEV1 kept; one retest |
| **What is captured** | |
| Set of BCs | FEV1, FVC, FEV1/FVC, FEV1PP, FVCPP, FEV1REV; parent C38081 is a classification, not the session |
| Instrument and versions | reversibility criterion changed (2005 vs 2022) under one code FEV1REV, no unit |
| How it was done: timing and selection | pre/post bronchodilator and trough/post-dose not in the BC; best FEV1 from acceptable blows; trough as mean of two |
| Across domains | RE only |
| **The two paths** | |
| Path 1 – decisions | eligibility (FEV1/FVC, % predicted); reversibility; retest; rescue medication |
| Path 2 – evidence | change in trough or post-dose FEV1; responders (≥100 mL, 80 mL) |

## Check notes (15 Dec 2026)

- 29 Dec 2026: v3 sections added (Why this example, steps table, variants, What is fixed). They use only facts already in this document; no new sources.

- CDISC facts: checked against cdisc-for-all (SDTM CT 2026-09-25, COSMoS package 2026-11-02). All match; one BC name corrected (C111359). New: Agent Administration BC C70962 (package 2026-11-02) names "Bronchodilator" as an example agent; no AG specialization for it.
- Checked TRUE: ATS/ERS 2019 (3 acceptable blows, 150 mL repeatability, ±2.5%, largest FEV1 and FVC may come from different blows); ERS/ATS 2022 (GLI, >10% of predicted, 0.70 discouraged); FDA COPD draft 2007 (post-dose vs pre-dose FEV1, 3 and 6 months, surrogate quote, reversibility, slopes); Beasley (2005 and 2021 criteria); CPT 2019 table 3 (EMA co-primary).
- Corrected: "4 × 100 µg salbutamol, wait about 15 minutes" – not found in any cited source; replaced by NCT02555683 ("400µg", "approximately 10 to 15 minutes").
- ClinicalTrials.gov, checked 15 Dec 2026 (full text on Kerstin's machine): NCT00929110 trough at "23 hours 15 minutes and 23 hours 45 minutes post-dose"; NCT01604278 covariates and carry-forward (smoking and ICS are fixed effects, corrected); NCT03022097 SAP trough FEV1 at week 24 is one of three primary variables, screening pre-bronchodilator value as baseline when both baseline values are missing; NCT02184611 ≥100 mL and rescue-free days, puffs/day ("other" endpoints, wording corrected); NCT02555683 "at least 12% (and 200 ml)"; NCT02563067 150 mL repeatability, one retest or rescreen, withheld medicines (PDF cover prints NCT03215758, protocol number CQAW039A2314 matches NCT02563067); NCT05046795 central over-read, "up to 8 attempts"; NCT05165485 80 mL response, secondary.
- GOLD 2025: checked TRUE in the open-access copy (PMC11799884): post-bronchodilator FEV1/FVC <0.7, volume responders.
- Not rechecked: the 2016 Federal Register notice.

## Sources

- [ATS/ERS Standardization of Spirometry, 2019 update](https://pmc.ncbi.nlm.nih.gov/articles/PMC6794117) – equipment, manoeuvres, bronchodilator testing
- [ERS/ATS technical standard on interpretive strategies for routine lung function tests (2022)](https://publications.ersnet.org/content/erj/60/1/2101499) – GLI equations, fixed ratio not recommended, bronchodilator response >10% of predicted
- [Beasley et al., Prevalence, diagnostic utility and characteristics of bronchodilator responsiveness](https://pmc.ncbi.nlm.nih.gov/articles/PMC10878375) – the 2005 and 2021 response criteria side by side; bronchodilator spirometry repeated 15 to 30 minutes after the dose
- [GOLD Science Committee: pre- and post-bronchodilator spirometry for the diagnosis of COPD (2025)](https://publications.ersnet.org/content/erj/65/2/2401603) – post-bronchodilator FEV1/FVC <0.7, volume responders
- [FDA draft guidance: COPD – Developing Drugs for Treatment (2007)](https://qibawiki.rsna.org/images/4/41/FDA-COPDGuidance-20100201.pdf) and [2016 revision notice](https://www.govinfo.gov/content/pkg/FR-2016-05-20/pdf/2016-11854.pdf) – FEV1 endpoints, durations, reversibility
- [COPD trial outcome measures and FDA/EMA comments (Clin Pharmacol Ther 2019, table 3)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6896238/table/cpt1540-tbl-0003) – change from baseline FEV1, EMA co-primary requirement
- Protocol and results examples on ClinicalTrials.gov: [NCT00929110](https://clinicaltrials.gov/study/NCT00929110) (trough definition), [NCT01604278](https://clinicaltrials.gov/study/NCT01604278) (covariates, carry-forward), [NCT03022097 SAP](https://cdn.clinicaltrials.gov/large-docs/97/NCT03022097/SAP_001.pdf) (week 24, baseline rule), [NCT02184611](https://cdn.clinicaltrials.gov/large-docs/11/NCT02184611/Prot_000.pdf) (100 mL responders, rescue), [NCT02555683](https://cdn.clinicaltrials.gov/large-docs/83/NCT02555683/Prot_001.pdf) (12% and 200 mL), [NCT02563067](https://cdn.clinicaltrials.gov/large-docs/67/NCT02563067/Prot_000.pdf) (repeatability, retest, withholding), [NCT05046795](https://cdn.clinicaltrials.gov/large-docs/95/NCT05046795/Prot_000.pdf) (central spirometry, up to 8 blows)
- Also on ClinicalTrials.gov: [NCT05165485](https://cdn.clinicaltrials.gov/large-docs/85/NCT05165485/Prot_000.pdf) – 80 mL responders as a secondary endpoint
- [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/) – SDTM CT, NCIt and COSMoS for FEV1, FEV1PP, FEV1FVC and FEV1REV
- [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) – none of the 45 protocols has a spirometry row in its Schedule of Activities; one (NCT01797120) mentions pulmonary function testing only as medically indicated
