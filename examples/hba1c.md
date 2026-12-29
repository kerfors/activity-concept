# HbA1c – what it is and why clinical trials measure it

Status: review · 15 Dec 2026 · v3 sections added 28 Dec 2026

## In one minute

HbA1c is a blood test that shows a person's average blood sugar over the last two to three months. One number replaces hundreds of finger-prick readings. In a trial the same result is used in two ways. It drives **decisions** about each participant: who may enter, which stratum they are randomised in, and when they need rescue medication. And it is **evidence**: the change in HbA1c is the standard way to judge whether a diabetes treatment works. That is why it appears in almost every diabetes trial, and in many obesity, heart and kidney trials too.

**Why this example:** it is the simple case, one blood draw, one result and one BC. Even so, the right BC is not the one the name matches (HBA1CHGB, not HBA1C), and the Activity carries more than the BC: the central laboratory, and the wait for the result before randomisation.

## What HbA1c is

| Step | What is done | Yields |
| --- | --- | --- |
| 1. Preparation | none; no fasting needed | none |
| 2. Draw | one venous blood sample | the sample |
| 3. Central laboratory | sample shipped and analysed, with a certified method | HbA1c as % or mmol/mol: HBA1CHGB (C111207) |
| 4. Result to site | back before randomisation, and checked against the rescue threshold on treatment | none |

Only step 3 yields a BC. Steps 3 and 4 set the time and cost: shipping, lab turnaround and the wait before randomisation.

Red blood cells carry a protein called haemoglobin, which transports oxygen. Sugar (glucose) in the blood slowly and permanently sticks to haemoglobin. The more sugar in the blood, the more haemoglobin gets "sugar-coated". HbA1c is the share of haemoglobin that carries this sugar coating.

A red blood cell lives about 120 days. So the test reflects blood sugar over roughly the past 2–3 months, with the most recent weeks counting most. About half of the value reflects the last 30 days.

**An analogy:** a single blood sugar reading is like checking the weather today. HbA1c is like the climate for the season. A big meal or a stressful day barely moves it. This stability is exactly what makes it useful.

The test needs no fasting and is a normal blood sample. You will also see it called A1C or glycated haemoglobin.

## How to read the number

HbA1c is reported in two units. The US and many trials use percent (%). Sweden, the UK and much of Europe use mmol/mol (the international IFCC unit). They describe the same thing.

| What it means (adults, not pregnant) | % | mmol/mol |
| --- | --- | --- |
| Normal | below 5.7 | below 39 |
| Prediabetes (raised risk) | 5.7–6.4 | 39–47 |
| Diabetes (diagnosis) | 6.5 or higher | 48 or higher |
| Common treatment goal for people with diabetes | below 7 | below 53 |

Thresholds from the American Diabetes Association (ADA) Standards of Care. A diagnosis normally needs a confirming second test. Treatment goals are set per person: stricter for healthy people with low risk, looser for frail or older people.

## The activity: what is done, and when

HbA1c is measured at a few fixed points, set in the Schedule of Activities:

- **Screening:** to check who may enter, and to place each person in a stratum. The result must be back before randomisation.
- **Baseline:** the starting value that later changes are measured from.
- **On treatment:** about every 12 weeks, because HbA1c needs about 3 months to reflect a change. The value at about 6 months is usually the main result.
- **Rescue checks:** each value on treatment is compared with the protocol's rescue threshold.

Because it is measured repeatedly, it also shows how the effect develops over time.

In [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/), 21 of the 45 protocols have an HbA1c row, printed as "HbA1c", "Hemoglobin A1c", "Hemoglobin A1c (HbA1c)" or "Hemoglobin A1C". Most sit under a laboratory heading ("Clinical Laboratory Tests and Sample Collection"); in NCT03548935, NCT03548987 and NCT03693430 the row is under "EFFICACY". Where the protocol text is linked to the row, HbA1c is used in eligibility criteria and in endpoints, for example:

| Protocol | Use | As printed |
| --- | --- | --- |
| NCT03548935 | eligibility | "HbA1C ≥ 48 mmol/mol (6.5%) as measured by the central laboratory at screening" (p. 8) |
| NCT05051579 | eligibility (inclusion) | "Have an HbA1c <6.5%" (p. 33) |
| NCT04184622 | eligibility (one of three criteria with OGTT and fasting glucose) | "HbA1c ≥6.5% (≥48 mmol/mol)" (p. 51) |
| NCT04184622 | endpoint | "mean change in HbA1c (%, mmol/mol) from randomization" (p. 14) |
| NCT03548987 | endpoint | "Haemoglobin A1c (HbA1c) (%, mmol/mol)" (p. 20) |

The protocols name both units in the endpoint, and one protocol (NCT03548935) names the central laboratory in the criterion.

No variants of the Activity, and no inner rule, were found. The entry range, the stratification cut-off and the rescue threshold are set by each study, but they are rules about the participant (Path 1), not rules of the Activity.

## The procedure: what it asks of patient and site

The procedure is simple, which is part of why HbA1c is used so widely.

|  | Patient | Site |
| --- | --- | --- |
| How it is done | One venous blood draw; no fasting, no preparation | Draw, label and ship the sample to the central laboratory |
| How often and when | A few draws over the trial, at visits that happen anyway | Wait for the result before randomisation; check each result against the rescue rule |

The main cost is time, not effort: the window between screening and randomisation must allow for shipping and lab turnaround.

### Procedure in the standards

| Where | What it holds for the HbA1c blood draw |
| --- | --- |
| USDM Procedure | a placeholder: a name, a type and a code |
| SDTM CT | PHLEBOTOMY (C28221) in the Procedure codelist |
| COSMoS | no BC for the blood draw |
| Missing | the sample handling, shipping and the wait for the result before randomisation |

The standards define what is captured (BCs) and leave the procedure as a placeholder. But designing a study is more than working back from what to analyse to what to capture: patient burden, and the cost and capabilities needed at the site and centrally, are driven by the procedure (here, the sample shipped to a central laboratory and the wait for the result before randomisation), not by the BC, and they add up one participant at a time. An Activity Concept – the procedures at the patient, the site and central services, together with any BCs they yield – needs its own identity and definition, so it can be designed, reused and exchanged as one unit.

## What is captured: HbA1c in CDISC standards

The % and mmol/mol values above are a ratio: HbA1c as a share of all haemoglobin. In CDISC Controlled Terminology that is test **HBA1CHGB**, not the test called HBA1C. HBA1C is specialised as a mass concentration in g/dL.

|  | HBA1C (C64849) | HBA1CHGB (C111207) |
| --- | --- | --- |
| LBTEST | Hemoglobin A1C | Hemoglobin A1C/Hemoglobin |
| NCI preferred term | Hemoglobin A1C Measurement | Hemoglobin A1C to Hemoglobin Ratio Measurement |
| COSMoS Dataset Specialization | HBA1CBLD – Hemoglobin A1C Concentration in Blood | HBA1CHGBBLD – Hemoglobin A1C to Hemoglobin Ratio Measurement |
| LBORRESU | g/dL | %; mmol/mol |
| LBSTRESU | g/dL | mmol/mol |
| LBSPEC / LBCAT | BLOOD / HEMATOLOGY | BLOOD / HEMATOLOGY |
| LBFAST | N; Y | N; Y |

What to watch for:

- **Names point the wrong way.** "HbA1c" is a CDISC synonym of HBA1C (C64849); HBA1CHGB has "HbA1c/Hemoglobin". A protocol's "HbA1c" row almost always means the % or mmol/mol value, so an exact name match lands on HBA1C. The HBA1C definition itself is neutral ("a measurement of the glycated hemoglobin A1C"); it is COSMoS that specialises it as g/dL. HBA1CHGB is defined as "a relative measurement (ratio or percentage)".
- **Biomedical Concept.** The COSMoS BC C64849 sits under Hematology Test → Hemoglobin Measurement. Its five Data Element Concepts are Observation Result (decimal), Unit of Mass Concentration (example g/dL), Biospecimen Type (Blood), Collection Date Time and Fasting Status Indicator.
- **Fasting.** Both specializations allow LBFAST Y/N, although the test itself needs no fasting.
- **No LOINC.** Neither specialization carries an LBLOINC value.

### The set and its BCs

CDISC has no explicit notion of the set of BCs an activity yields: each BC stands alone. HbA1c is the simple case, one blood draw and one result, so the work is in finding the right individual BC:

| BC | Code | Dataset Specialization | Note |
| --- | --- | --- | --- |
| Hemoglobin A1C to Hemoglobin Ratio Measurement | C111207 | HBA1CHGBBLD | the % or mmol/mol value protocols mean |
| Hemoglobin A1C Measurement | C64849 | HBA1CBLD | g/dL; the one the name "HbA1c" matches |

Both sit under Hemoglobin Measurement (C64848). The parent is a classification of haemoglobin tests, not a set an activity yields.

Source: [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/), which links SDTM CT, NCIt and COSMoS as each source publishes them. Test page: [HBA1C](https://kerfors.github.io/cdisc-for-all/examples/pages/test_concept_C64849.html).

## Path 1 – decisions: who enters, which stratum, when to rescue

In this path an HbA1c result does not end up in the trial's main result. It feeds a rule, and the rule decides something about the participant. The decision is recorded (entry, a stratum, a rescue medication), but the rule behind it is often not kept with the data.

### Eligibility

The protocol sets an HbA1c range for entry. Too low, and there is no room to show improvement. Too high, and it may be unsafe to stay on placebo, or on a study drug that may not work. A screened person outside the range is a screen failure.

### Stratification by HbA1c

Stratification (stratified randomisation) means participants are first split into subgroups (strata) by a factor that can affect the result. The random allocation to treatment is then done separately within each stratum. Each treatment group then gets a similar mix of participants.

HbA1c at start is a typical factor. A person who starts high usually has more room to go down. If chance puts more of them in one group, that group can look better without the drug being better.

How it shapes the study design:

1. **Protocol:** the factor and its cut-off are fixed in advance.
2. **Schedule of Activities:** HbA1c must be measured and the lab result back *before* randomisation. So it sits at the screening visit, ahead of the randomisation visit.
3. **Randomisation system:** one randomisation list per stratum. The site enters the stratum when it randomises the participant.
4. **Number of factors:** each extra factor multiplies the strata (2 × 2 × 3 = 12). Too many strata give thin groups, so studies usually keep to two or three factors.
5. **Analysis:** the stratification factors normally go into the statistical model (EMA guideline on adjustment for baseline covariates: "The factors that are the basis of stratification should normally be included as covariates in the primary model"). A wrong stratum at randomisation is a protocol deviation.
6. **Data:** the stratum is kept twice: as entered at randomisation, and as derived from the actual lab value. The two can differ.

### Rescue

If a participant's sugar control gets worse than a threshold set in the protocol, they get extra glucose-lowering treatment: rescue medication. The rescue is recorded as a medication. The rule that triggered it, and the value that crossed the threshold, are usually not kept with it.

Rescue also lowers HbA1c, so it disturbs the main result. The protocol must state in advance how values after rescue are counted: as measured, or as "what would have happened without rescue". In ICH E9(R1) terms, rescue is an intercurrent event, and the estimand says how it is handled.

## Path 2 – evidence: HbA1c as the endpoint

What patients and doctors really care about are the long-term damages of high blood sugar: to eyes, kidneys, nerves and heart. These take many years to develop. A trial cannot wait 10–20 years to see if a new drug prevents them.

HbA1c solves this. Lowering HbA1c is proven to lower the risk of damage to small blood vessels (eyes, kidneys, nerves). So regulators accept it as a **surrogate endpoint**: a measurement that can stand in for the real outcome. A drug that lowers HbA1c, consistently and with acceptable side effects, can be approved on that basis.

The US FDA (draft guidance, May 2023) describes the typical set-up:

- **Main result (primary endpoint):** change in HbA1c from the start of the trial (baseline) to 6 months.
- **Comparison:** the new drug must beat placebo, or be at least as good as an existing drug. "At least as good" commonly uses a margin of 0.3 percentage points (FDA: "the commonly used margin of 0.3 percent").
- **Measurement:** in one central laboratory, with a certified method, after at least 12 weeks on a stable dose.
- **Durability:** a 12-month value is added as a descriptive assessment, to show the effect lasts.

So a trial result is usually reported as the difference between the groups in how much HbA1c changed, in percentage points (or mmol/mol).

Outside diabetes drug trials, HbA1c is evidence in a smaller role: a secondary endpoint in obesity and prediabetes trials, and a background measure in heart and kidney outcome trials, to show that sugar control was comparable between the groups.

## What is fixed, and what each study sets

Our reading:

| | Common to the sources | Set by each study |
| --- | --- | --- |
| Sample | venous blood, no fasting | – |
| Laboratory | central laboratory, certified method (FDA draft, May 2023) | which laboratory |
| Unit | % and mmol/mol (IFCC) describe the same thing | which units are reported; the protocols name both in the endpoint |
| Timing | value that counts after at least 12 weeks of stable dosing; primary endpoint at 6 months (FDA draft, May 2023) | visits, often about 12 weeks apart; result back before randomisation |
| Thresholds | diagnosis at 6.5% (48 mmol/mol) or higher (ADA 2026) | entry range, stratification cut-off, rescue threshold |

Almost everything about how HbA1c is done is common. What each study sets is when it is done and the thresholds that use the result.

## Other design considerations

Because HbA1c is slow, stable and easy to push down, a trial built on it needs a few extra rules.

- **Entry range and "regression to the mean".** Trials only admit people within an HbA1c range. People screened at a high value tend to measure lower next time anyway, so the placebo group also "improves". This is why a control group is needed, and why the effect is the difference between groups.
- **Stable background treatment and visit spacing.** Other diabetes medication must stay unchanged, and the HbA1c value that counts is taken after at least 12 weeks of stable dosing. The same 3-month memory explains the 6-month primary endpoint and why HbA1c visits are often about 12 weeks apart.
- **Low blood sugar as the counterweight.** Any drug can lower HbA1c by pushing blood sugar down hard, but this raises the risk of hypoglycaemia. So trials measure hypoglycaemia alongside HbA1c. In "treat-to-target" trials, both groups are adjusted towards the same HbA1c target, and the question becomes who gets there with fewer low-sugar episodes.
- **Share reaching a target.** "Percentage of participants reaching HbA1c below 7%" is easy to understand, but FDA does not recommend it as the main analysis. It is usually a secondary result.

## What HbA1c does not tell you

- **Highs and lows are hidden.** An average can look fine while blood sugar swings between dangerous lows and high peaks. Low blood sugar (hypoglycaemia) is therefore measured separately in trials.
- **Some conditions distort it.** Anything that changes how long red blood cells live can give a falsely high or low value: anaemia, blood loss or transfusion, kidney disease, liver failure, pregnancy, and inherited haemoglobin variants such as sickle cell trait. Some lab methods are also affected by these variants.
- **It is slow.** It needs about 3 months to show the full effect of a change.
- **Newer measures complement it.** Continuous glucose monitors (CGM, a small sensor on the skin) record sugar every few minutes. From them comes "time in range": the share of the day blood sugar stays in a target zone (ADA goal: more than 70% for many adults using CGM). FDA does not yet accept time in range as the main endpoint for approval, but it may be reported in the drug label as supporting data.

## What this example shows

HbA1c is the simple case: one blood draw, one result, one BC. Even so, the Activity carries more than the BC: the central laboratory, the wait for the result before randomisation, and the rules that use the value (eligibility, stratification, rescue). And the right BC is not the one the name matches. Our reading: the Activity is where the rule and the timing live; the BC only defines the value.

| Finding | HbA1c |
| --- | --- |
| **The Activity** | |
| In the SoA (45 protocols in soa-tables-collections) | 21 protocols ("HbA1c", "Hemoglobin A1c") |
| Steps, what they ask and what they yield | one blood draw; shipping to central lab; result back before randomisation; only the laboratory analysis yields a BC |
| Procedure in the standards | PHLEBOTOMY (C28221); no BC for the draw |
| Missing in the standards | sample handling, shipping, wait before randomisation |
| Fixed, and set by the study | common: one venous draw, no fasting, central laboratory with a certified method; set by the study: which laboratory, visits (often about 12 weeks apart), entry range, stratification cut-off, rescue threshold; inner rule: none found |
| **What is captured** | |
| Set of BCs | one BC: HBA1CHGB (C111207) for % or mmol/mol; HBA1C (C64849) is the g/dL one the name matches |
| Instrument and versions | not applicable |
| How it was done: timing and selection | none |
| Across domains | LB only |
| **The two paths** | |
| Path 1 – decisions | eligibility; stratum; rescue |
| Path 2 – evidence | change in HbA1c at 6 months (FDA); secondary in obesity trials |

## Check notes (15 Dec 2026)

- 28 Dec 2026: v3 sections added (Why this example, steps table, variants, What is fixed). They use only facts already in this document; no new sources.

- CDISC facts: checked against cdisc-for-all (SDTM CT 2026-09-25, COSMoS package 2026-11-02). All match.
- Checked TRUE: ADA 2026 section 2 (thresholds, confirmatory testing) and section 6 (A1C below 7%, time in range above 70% with CGM); FDA draft May 2023 (6 months, 0.3% margin, central NGSP-certified lab, 12 weeks stable dosing, 12-month descriptive value, responders not primary, TIR not primary); RACGP (120 days, 50% in last 30 days); NIDDK (variants, liver failure); EMA covariates guideline (stratification factors in the model).
- Corrected: "liver disease" to "liver failure"; ICH E9 replaced by the EMA guideline for the stratification point.
- Removed: the fictional study example (made-up data).
- Not rechecked: ADA 2021 abridged table; the general design reasoning (regression to the mean, rescue as intercurrent event) is not tied to one source.

## Sources

- [ADA Standards of Care in Diabetes—2026, section 6: Glycemic Goals](https://pmc.ncbi.nlm.nih.gov/articles/PMC12690178) – A1C goal below 7%, time in range above 70% with CGM
- [ADA Standards of Care in Diabetes—2026, section 2: Diagnosis and Classification](https://pmc.ncbi.nlm.nih.gov/articles/PMC12690183) – diagnostic thresholds
- [ADA Standards of Care 2021 abridged, table 2.2/2.5](https://pmc.ncbi.nlm.nih.gov/articles/PMC7839613/table/T2) – prediabetes range in % and mmol/mol
- [FDA draft guidance: Diabetes Mellitus – Efficacy Endpoints for Clinical Trials Investigating Antidiabetic Drugs and Biological Products (May 2023)](https://fda.gov/media/168475/download) – 6-month primary endpoint, 0.3% margin, central lab, time in range
- [RACGP, HbA1c – more than just a number (2021)](https://www1.racgp.org.au/ajgp/2021/september/more-than-just-a-number) – time weighting, conditions that distort HbA1c
- [NIDDK, Interpreting A1C: hemoglobin variants](https://www.niddk.nih.gov/health-information/professionals/diabetes-discoveries-practice/interpreting-a1c-diabetes-and-hemoglobin-variants) – variants and assay effects
- [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/) – SDTM CT, NCIt and COSMoS for HBA1C (BC package 2025-07-01) and HBA1CHGB (BC package 2026-05-26)
- [EMA Guideline on adjustment for baseline covariates (draft, 2013)](https://ema.europa.eu/en/documents/scientific-guideline/draft-guideline-adjustment-baseline-covariates_en.pdf) – stratification factors in the primary model
- [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) – HbA1c rows and quotes (commit 2849594)
