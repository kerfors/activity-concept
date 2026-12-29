# OGTT – what it is and why clinical trials use it

Status: review · 15 Dec 2026 · v3 sections added 29 Dec 2026

## In one minute

An OGTT (oral glucose tolerance test) is a stress test for the body's sugar handling. After an overnight fast the person drinks a fixed dose of glucose, and blood is taken over the next two hours to see how fast the sugar comes down again. In a trial the OGTT is used in two ways. It drives **decisions**: who counts as having diabetes or prediabetes, and so who may enter and in which group they belong. And it is **evidence**: changes in glucose tolerance, and in the insulin and C-peptide response, show whether a treatment improves the body's own sugar control.

**Why this example:** a drink and timed samples, after days of preparation. Since COSMoS package 2026-11-02 the glucose drink has its own AG specialization, but no LB specialization is timed from it: each piece is defined, and nothing defined connects them.

## What an OGTT is

| Step | What is done | Yields |
| --- | --- | --- |
| 1. Preparation | at least 3 days of normal diet (more than 150 g carbohydrate a day) and activity; overnight fast, water allowed | only the flag LBFAST |
| 2. Start gate | not found in the sources read | – |
| 3. Access | venous cannula | none |
| 4. Baseline | fasting blood sample (time 0) | glucose; in SURMOUNT-1 also insulin and C-peptide |
| 5. Challenge | 75 g glucose in 250–300 mL water within 5 minutes; start of drinking is **time zero**; no smoking during the test | Agent Administration (AG_GLUCOSETOLERANCE) |
| 6. Timed samples | at least at 2 hours; SURMOUNT-1: 30, 60, 90, 120 min | the same BCs as step 4 |
| 7. Derivation | 2-hour value read as diagnostic; AUC and indices | none (outside the BC) |

Steps 1 to 3 cost the most and yield nothing but a flag.

The standard OGTT has three parts:

1. **Fasting:** an overnight fast, then a first blood sample. This gives the fasting glucose.
2. **The challenge:** the person drinks 75 g of glucose dissolved in water, within about 5 minutes. The start of drinking is time zero.
3. **Timed samples:** blood is taken at set times after the drink, at least at 2 hours, often every 30 minutes.

In a healthy body, the sugar rise triggers insulin, and glucose is back near its starting level within two hours. In diabetes and prediabetes the body cannot clear it as fast, so the 2-hour value stays high.

**An analogy:** the treadmill test for the heart. A resting measurement may look normal; the problem shows only under load. The glucose drink is the load.

Trials often measure two more things in the same samples:

- **Insulin** – the hormone that lowers blood sugar.
- **C-peptide** – released together with the body's own insulin. Unlike insulin, it is not affected by insulin given as a drug, so it shows how much insulin the pancreas itself still makes.

## How to read the numbers

Glucose is reported in mg/dL in the US and in mmol/L in Sweden, the UK and much of Europe (1 mmol/L is about 18 mg/dL). The thresholds are for glucose in venous plasma:

| What it means (adults, not pregnant) | Fasting glucose | 2-hour glucose after 75 g |
| --- | --- | --- |
| Normal | below 100 mg/dL (5.6 mmol/L) | below 140 mg/dL (7.8 mmol/L) |
| Prediabetes | 100–125 mg/dL (5.6–6.9 mmol/L), "impaired fasting glucose" | 140–199 mg/dL (7.8–11.0 mmol/L), "impaired glucose tolerance" |
| Diabetes | 126 mg/dL (7.0 mmol/L) or higher | 200 mg/dL (11.1 mmol/L) or higher |

Thresholds from the ADA Standards of Care. Without clear symptoms, a diagnosis needs two abnormal results. The 2-hour value finds more people with prediabetes and diabetes than fasting glucose or HbA1c do.

Research uses more of the curve than two points: the area under the glucose curve (AUC), the shape of the curve, and indices that combine glucose with insulin or C-peptide to estimate how well the pancreas responds.

## The activity: what is done, and when

An OGTT is a few hours of one visit, repeated at a few points in the trial. In soa-tables-collections, one protocol has an OGTT row: SURMOUNT-1 (NCT04184622), an obesity trial. Its Schedule of Activities shows:

- **Before randomisation** (week −1): the baseline OGTT, which also classifies each participant's glucose status.
- **End of the main treatment period** (week 72), and at **early discontinuation**.
- **Extension and safety follow-up visits:** further OGTTs later in the study.
- **Within each OGTT:** glucose, insulin and C-peptide at 0, 30, 60, 90 and 120 minutes.

Fasting glucose is measured more often, at most visits, as part of the chemistry panel. Its activity details add one rule that changes the schedule: "2-hour OGTT testing should be omitted at visits following a protocol-defined diabetes diagnosis."

In type 1 diabetes prevention trials, OGTTs are generally done every 6 months.

Variants and rules: only one protocol has an OGTT row, so there is no study table. SURMOUNT-1 has two rules of the Activity: the 2-hour OGTT is omitted at visits after a protocol-defined diabetes diagnosis, and the OGTT may be repeated to confirm a diagnosis. Both change the schedule, not a participant's group or treatment.

## The procedure: what it asks of patient and site

The OGTT asks more of the participant than almost any routine lab test: preparation over days, a morning on site, and several blood draws.

|  | Patient | Site |
| --- | --- | --- |
| Before | At least 3 days of normal diet (more than 150 g carbohydrate a day) and normal activity; overnight fast, water allowed | Book an early morning slot; check the fast was kept |
| The challenge | Drink 75 g glucose in 250–300 mL water within 5 minutes | Prepare the dose; note time zero |
| The samples | No smoking during the test; a cannula in the arm; samples over 2 hours | Place a venous cannula; draw at each timepoint; process and ship the samples |
| After | – | Record anything that may affect the result, such as medicines or an infection |

The main cost is time and effort on both sides: more than 2 hours on site, staff at each timepoint, and a test that fails if the preparation was not kept.

### Procedure in the standards

| Where | What it holds for the OGTT |
| --- | --- |
| USDM Procedure | a placeholder: a name, a type and a code |
| SDTM CT | no term for an oral glucose tolerance test; PHLEBOTOMY (C28221) covers only the blood draws |
| COSMoS | no BC for the OGTT as a whole. Since package 2026-11-02, the glucose drink has a Procedure Agents specialization, AG_GLUCOSETOLERANCE (AGCAT "GLUCOSE TOLERANCE TEST", AGTRT "GLUCOSE"), on the generic BC Agent Administration (C70962). The LB meal tolerance specializations carry a time-zero reference, but for a meal, not a glucose drink |
| Missing | the preparation, the link from the drink (AG) to the timed samples (LB), the cannula, and the sampling plan that ties all samples together |

The standards define what is captured (BCs) and leave the procedure as a placeholder. But designing a study is more than working back from what to analyse to what to capture: patient burden, and the cost and capabilities needed at the site and centrally, are driven by the procedure (here, the fasting, the more than 2 hours on site and the repeated blood samples), not by the glucose BCs, and they add up one participant at a time. An Activity Concept – the procedures at the patient, the site and central services, together with any BCs they yield – needs its own identity and definition, so it can be designed, reused and exchanged as one unit.

## What is captured: OGTT in CDISC standards

There is no OGTT test code. The OGTT is captured as ordinary lab tests in the LB domain – glucose (GLUC, C105585), insulin and C-peptide – one record per sample, with a timepoint and a fasting flag. COSMoS has several Dataset Specializations for glucose, by specimen:

| Specialization | Specimen | LBORRESU | Challenge context |
| --- | --- | --- | --- |
| GLUCBLD | Blood | mg/dL; mmol/L | none |
| GLUCPL | Plasma | mg/dL; g/L; mmol/L | none |
| GLUCSER | Serum | mg/dL; g/L; mmol/L | none |
| GLUCSERPL | Serum or plasma | mg/dL; g/L; mmol/L | none |
| GLUCSERPLMT | Serum or plasma | pmol/L; nmol/L; ng/dL; ug/L | LBSCAT "MEAL TOLERANCE", LBTPTREF "MEAL ADMINISTRATION" |

(Urine glucose specializations left out.) The glucose Biomedical Concept sits under Chemistry Test, with Data Element Concepts for result, unit, specimen, fasting status, method, device and collection time.

What to watch for:

- **No OGTT lab specialization.** Only the meal tolerance test has a challenge context in LB: a subcategory and a time-zero reference ("MEAL ADMINISTRATION"). The glucose drink itself now has an AG specialization (AG_GLUCOSETOLERANCE, package 2026-11-02, with AGDOSE and AGDOSU for the 75 g), but no LB glucose specialization has a time-zero reference to it. So the drink and the timed samples are each defined, and nothing defined connects them. The CDISC Diabetes user guide (TAUG-Diabetes v1.0, provisional, 2014) has the same gap: its OGTT example shows only the glucose drink in AG, with no LB rows and no RELREC, while its MMTT example links the meal to the samples (see [mmtt.md](mmtt.md)).
- **The meal tolerance glucose units look wrong.** GLUCSERPLMT lists pmol/L, nmol/L, ng/dL and ug/L, with pmol/L as standard. These are C-peptide units: CPEPTIDESERPLMT has exactly the same list, while the glucose BC itself gives mg/dL, g/L and mmol/L. INSULINSERPLMT lists pmol/L and mg/dL, which also looks mixed up. (COSMoS package 2026-11-02.)
- **Specimen matters.** The diagnostic thresholds are for venous plasma. Glucose in whole blood reads differently, so GLUCBLD and GLUCPL are not interchangeable.
- **Fasting is a yes/no flag.** LBFAST records whether the person was fasting, not the preparation: the diet, how long the fast was, or whether it was checked.
- **The 2-hour value is just a timepoint.** Nothing marks the 120-minute sample as the diagnostic value, and derived values such as the AUC are outside the BC.
- **Small inconsistency:** the glucose BC types its result as a string; the C-peptide BC types it as decimal.

### The set and its BCs

One OGTT yields a set: glucose, insulin and C-peptide at each timepoint. CDISC has no explicit BC for the OGTT, but searching finds each member as its own BC:

| BC | Code | Where in the BC hierarchy | Dataset Specializations (serum/plasma) |
| --- | --- | --- | --- |
| Glucose Measurement | C105585 | Chemistry Test | GLUCPL, GLUCSER, GLUCSERPL, GLUCSERPLMT (and blood, urine) |
| Insulin Measurement | C74788 | Peptide Hormone Measurement (C75385) | INSULINSERPL, INSULINSERPLMT |
| C-peptide Measurement | C74736 | Protein or Enzyme Type Measurement | CPEPTIDESERPL, CPEPTIDESERPLMT |

| Agent Administration | C70962 | Administration (C25409) | AG_GLUCOSETOLERANCE (the glucose drink, in AG) |

The members sit in different branches, and the drink is in another domain. The only thing tying them together is that the three meal tolerance specializations share the value LBSCAT "MEAL TOLERANCE". That is a label, not an identified set – and it is for the meal tolerance test, not the OGTT.

Source: [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/), which links SDTM CT, NCIt and COSMoS as each source publishes them.

## Path 1 – decisions: who has what, and what happens next

In this path an OGTT result does not end up in the trial's main result. It feeds a rule, and the rule decides something about the participant. The decision is recorded; the rule and the values behind it often are not.

### Eligibility

An obesity trial may need to keep out people who already have diabetes. SURMOUNT-1 excludes anyone with a 2-hour OGTT glucose of 200 mg/dL or more, or HbA1c of 6.5% or more, or fasting glucose of 126 mg/dL or more. Each criterion is a diagnostic threshold from the table above.

### Glucose status at baseline

The baseline OGTT also sorts each participant into a group, such as normal glucose tolerance or prediabetes. In SURMOUNT-1, "for glycemic classification, the values at time = 0 min (FG) and 120 minutes (2-hour OGTT) will be used". The group is a decision in its own right: it decides which later change counts as an improvement or as progression.

### Diagnosis during the trial

When a later OGTT crosses the diabetes threshold, the protocol's diagnosis rule fires. In SURMOUNT-1 the OGTT may be repeated to confirm the diagnosis, and after a protocol-defined diabetes diagnosis the 2-hour OGTT is omitted at later visits. Here a result changes the participant's own schedule.

### Type 1 diabetes prevention

In trials that try to delay type 1 diabetes, OGTT values are used to judge how far along a person is, and have been proposed for stratifying participants.

## Path 2 – evidence: OGTT-based endpoints

Unlike HbA1c, the OGTT is rarely the main endpoint of a diabetes drug trial. It is used where the question is about how the body handles sugar, not about long-term average control:

- **Change in glucose status.** In obesity and prevention trials: how many participants move from prediabetes to normal, or progress to diabetes. Each status is read from the fasting and 2-hour values.
- **Glucose and insulin response.** The area under the glucose curve, and indices combining glucose with insulin or C-peptide, show how well the pancreas responds and how sensitive the body is to insulin.
- **Type 1 diabetes.** OGTT-derived measures, such as dysglycaemia and the C-peptide-based Index60, have been studied as endpoints that come before the clinical diagnosis. For trials that try to preserve the remaining insulin production after diagnosis, the main endpoint is usually C-peptide AUC from a **mixed-meal** tolerance test at 12–24 months, not an OGTT.

In SURMOUNT-1, the change in fasting glucose and fasting insulin are secondary endpoints; the OGTT itself feeds the glucose classification.

## What is fixed, and what each study sets

Our reading:

| | Common to the sources | Set by each study |
| --- | --- | --- |
| Preparation | at least 3 days with 150 g carbohydrate a day; 8-hour fast (ADA 2026) | – |
| Challenge | 75 g glucose (ADA 2026) in 250–300 mL water over 5 minutes, time zero at start of drinking (KDA) | – |
| Samples | fasting and at 2 hours | further times (SURMOUNT-1: every 30 minutes), analytes (glucose, insulin, C-peptide) |
| Thresholds | fasting and 2-hour glucose for prediabetes and diabetes (ADA); a diagnosis needs two abnormal results | how the result is used: eligibility, glucose status at baseline |
| Derivation | – | AUC, indices |
| Rules | – | omit after a diabetes diagnosis; repeat to confirm (SURMOUNT-1) |

The test itself is fixed by the guideline. The study sets the extra samples, the analytes and the rules that change the schedule.

## Other design considerations

- **Preparation decides the result.** A shortened fast or a low-carbohydrate diet in the days before changes the values. Protocols state the preparation, and the data should show whether it was kept, not only a fasting yes/no.
- **High variability.** The OGTT varies more from day to day than fasting glucose, so a diagnosis is often confirmed with a repeat test.
- **Time zero.** Every sample time is measured from the start of the glucose drink. If that time is not recorded, the timepoint labels ("30 min", "120 min") cannot be checked.
- **Sample handling.** Glucose keeps falling in a blood tube unless it is stopped, so collection tubes and processing time matter, especially with several samples in a row.
- **Burden.** Repeated OGTTs are among the heaviest lab procedures for participants, which limits how often they can be scheduled.

## What an OGTT does not tell you

- **It is one artificial meal.** A glucose drink on an empty stomach is not daily life. Continuous glucose monitoring shows how sugar moves through real days.
- **It is not an average.** It shows one morning's response; HbA1c shows the past 2–3 months. The two find partly different people.
- **Glucose alone does not say why.** A high 2-hour value can come from too little insulin or from insulin that does not work well. Telling the two apart needs insulin or C-peptide in the same samples, and a model.
- **It is not for everyone.** An OGTT is not needed when diabetes can already be diagnosed by other criteria, which is why trials omit it after a diagnosis.

## What this example shows

The OGTT is one Activity that yields one set: a glucose drink and glucose, insulin and C-peptide at five timepoints, after days of preparation. The standards define each piece – the drink in AG, each analyte in LB – but no OGTT as a whole, and nothing connects the drink (time zero) to the timed samples. A protocol rule can also change the schedule itself: in SURMOUNT-1 the OGTT is omitted after a diabetes diagnosis. Our reading: the Activity is what ties the drink, the samples and the timepoints together.

| Finding | OGTT |
| --- | --- |
| **The Activity** | |
| In the SoA (45 protocols in soa-tables-collections) | 1 protocol (SURMOUNT-1), one row with glucose, insulin, C-peptide at each timepoint |
| Steps, what they ask and what they yield | 3 days of diet, overnight fast; 75 g glucose drink; cannula and five draws over 2 hours; only the drink and the draws yield BCs, the preparation only the flag LBFAST |
| Procedure in the standards | no CT term; AG_GLUCOSETOLERANCE (C70962) for the drink; nothing links drink to draws |
| Missing in the standards | preparation, link from drink (AG) to samples (LB), cannula, sampling plan |
| Fixed, and set by the study | common (ADA 2026): 75 g glucose after an overnight fast, 2-hour value; set by the study: analytes, sampling times; inner rule: 2-hour OGTT omitted after a diabetes diagnosis (SURMOUNT-1) |
| **What is captured** | |
| Set of BCs | glucose, insulin, C-peptide per timepoint, plus Agent Administration for the drink; three branches |
| Instrument and versions | LB challenge context only for meal tolerance, not for OGTT |
| How it was done: timing and selection | 0 to 120 min are timepoints; nothing marks 120 min as the diagnostic value |
| Across domains | LB and AG, no defined link |
| **The two paths** | |
| Path 1 – decisions | eligibility; glucose status at baseline; diagnosis during the trial, then OGTT omitted |
| Path 2 – evidence | change in glucose status; glucose and insulin response; type 1 diabetes prediagnostic measures |

## Check notes (15 Dec 2026)

- 29 Dec 2026: v3 sections added (Why this example, steps table, variants, What is fixed). They use only facts already in this document; no new sources.

- CDISC facts: checked against cdisc-for-all (SDTM CT 2026-09-25, COSMoS package 2026-11-02). New since the draft: AG_GLUCOSETOLERANCE and AG_MEALTOLERANCE (package 2026-11-02); the procedure and set sections are updated. Insulin BC parent named. Unit and data type findings confirmed.
- soa-tables-collections: SURMOUNT-1 row, visits (week −1, 72, early discontinuation, extension and follow-up), footnote "2-hour OGTT testing should be omitted ...", "For glycemic classification ..." and the 0–120 min sampling text confirmed.
- Removed: "OGTT results are not given to the sites" – not found in soa-tables-collections for SURMOUNT-1; "stay seated" – not in the cited sources.
- Checked TRUE: ADA 2026 section 2 (75 g, 8 h fast, thresholds, 150 g carbohydrate for 3 days, two abnormal results, 2-hour value finds more people); KDA table 3 (250–300 mL over 5 minutes, time zero at start of drinking); Pittsburgh WHO page (no smoking, record influencing factors); Patient.info (morning start, variability, sample handling); type 1 diabetes OGTT every 6 months and 30-minute sampling; MMTT C-peptide AUC as primary endpoint.
- Not rechecked: StatPearls (captcha; source replaced by Patient.info), ADA 2021 abridged and 2024 tables, Index60 (Diabetes Care 2017) and OGTT vs IVGTT stratification papers.

## Sources

- [ADA Standards of Care in Diabetes—2026, section 2: Diagnosis and Classification](https://pmc.ncbi.nlm.nih.gov/articles/PMC12690183) – 75 g OGTT, fasting definition, 2-hour threshold
- [ADA Standards of Care 2021 abridged, table 2.2/2.5](https://pmc.ncbi.nlm.nih.gov/articles/PMC7839613/table/T2) – prediabetes and diabetes ranges in mg/dL and mmol/L
- [ADA Standards of Care 2024, section 2](https://pmc.ncbi.nlm.nih.gov/articles/10725812) – IFG and IGT
- [Korean Diabetes Association, OGTT methods (Diabetes Metab J 2024, table 3)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11307112/table/t3-dmj-2024-0249) – preparation, 75 g in 250–300 mL over 5 minutes, time zero
- [WHO OGTT procedure (University of Pittsburgh lecture page)](https://sites.pitt.edu/~super1/lecture/lec2151/OGTT.htm) – no smoking, record influencing factors
- [Patient.info, Glucose tolerance tests](https://patient.info/doctor/glucose-tolerance-tests) – morning start, variability, sodium fluoride tube and glycolytic inhibitors
- [Type 1 diabetes: OGTT vs CGM for monitoring progression](https://pmc.ncbi.nlm.nih.gov/articles/PMC10735531) – sampling every 30 minutes, OGTTs every 6 months
- [Dysglycemia and Index60 as prediagnostic end points (Diabetes Care 2017)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5652585)
- [OGTT instead of IVGTT for stratification in type 1 diabetes prevention trials](https://pmc.ncbi.nlm.nih.gov/articles/PMC9282258)
- [Stimulated C-peptide in TrialNet recent-onset type 1 diabetes trials](https://pmc.ncbi.nlm.nih.gov/articles/PMC11294635) – mixed-meal C-peptide AUC as the usual primary endpoint
- [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/) – SDTM CT and COSMoS for glucose, insulin and C-peptide, including the meal tolerance specializations
- [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) – SURMOUNT-1 (NCT04184622): OGTT row in the Schedule of Activities and its activity details; fasting glucose and insulin rows in STEP 1, 4 and 5 (NCT03548935, NCT03548987, NCT03693430), which also have an "Attend visit fasting" row
