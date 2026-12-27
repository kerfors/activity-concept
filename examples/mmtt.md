# Mixed meal tolerance test (MMTT) – what it is and why clinical trials use it

Status: review · 27 Dec 2026

## In one minute

A mixed meal tolerance test (MMTT) shows how much insulin the body still makes itself. After a fast, the person drinks a standard liquid meal, and blood is taken over the next two to four hours. The measure that matters is C-peptide, which the pancreas releases together with its own insulin. In type 1 diabetes trials that try to keep or restore the body's own insulin production, the C-peptide response to the MMTT is the usual main endpoint (**evidence**). The same result also drives **decisions**: who may enter, how many units to implant, and which version of the test is done at a later visit.

## What an MMTT is

The three trial protocols read for this example use the same dose rule for the meal: a Boost nutrition drink, 6 mL per kg body weight up to 360 mL (Boost Hi-Protein in the two ViaCyte protocols). The test has these steps:

1. **Preparation:** a fast (overnight, or at least 8 hours). In type 1 diabetes, short-acting insulin is held before the test; basal insulin continues.
2. **Access:** a venous cannula, placed before the first sample.
3. **Baseline:** a blood sample just before the meal.
4. **The challenge:** the person drinks the meal. The start of the meal is time zero.
5. **Timed samples:** blood at set times after the meal, for two or four hours.
6. **Derivation:** the area under the C-peptide curve (AUC), and sometimes other values.

The analytes are glucose and C-peptide. The CDISC Diabetes user guide says: "Measurement of glucose is standard and measurement of insulin and C-peptide are optional and would be defined in the protocol." None of the three trial protocols read for this example measures insulin in the MMTT. Our reading: insulin says little when the person also gets insulin as treatment.

### Related tests

- **OGTT** ([ogtt.md](ogtt.md)): the same steps with 75 g glucose instead of a meal. The two differ in more than the drink: the OGTT asks for 3 days of normal diet and a drink within 5 minutes; the MMTT asks for an insulin hold and allows 15 minutes for the drink. Our reading: both could be variants of one oral challenge test. Whether that generic Activity is useful, or only the two specific ones, is open.
- **Simplified oral glucose challenge test (SOGCT):** in the two ViaCyte protocols, a shorter test with the same drink, used to find out whether C-peptide is measurable at all.

### No standard test

Paglialunga et al. say that "there is no operational standard regarding sampling interval, assay duration, or test meal composition." Their own test is in healthy and overweight men, with a different meal (one Boost drink and one PowerBar, after a 12-hour fast) and samples up to 240 minutes, performed as in the FNIH Biomarkers Consortium study (Shankar et al.), which they name as a move to standardise the method. The sources read here confirm the variation:

| Source | Meal | Samples (min from meal start) | Analytes |
| --- | --- | --- | --- |
| CLOuD (NCT02871089) | Boost, 6 mL/kg, max 360 mL | −10, 0, 15, 30, 60, 90, 120 | C-peptide, glucose |
| NCT03163511, 2-hour | Boost Hi-Protein, 6 mL/kg, max 360 mL, within 15 min | 0, 30, 60, 90, 120 | C-peptide, glucose |
| NCT03163511, 4-hour | the same | the same, plus 180 and 240 | C-peptide, glucose |
| NCT02239354, 2-hour | the same | a baseline about 5 minutes before the meal, then 30, 60, 90, 120 | C-peptide, glucose |
| NCT02239354, 4-hour | the same | a baseline before the meal, then 30, 60, 90, 120, 180, 240 | C-peptide, glucose |
| CDISC ADaM supplement, worked example | not stated | 0, 30, 60, 120, 180 | glucose |

In NCT03163511 the sample at 0 is taken "within approximately five minutes prior to the start of the meal test", so "0" is a label for the baseline, not the moment of the meal.

## How to read the number

The result is a curve, and studies reduce it to one number in different ways:

| Source | Number | Unit or scale |
| --- | --- | --- |
| NCT03163511, NCT02239354 | C-peptide AUC0-4h, and AUC0-2h | ng·h/mL |
| CLOuD | "2-hour AUC-mean", analysed as "ln(mean C-peptide + 1)" | log scale |
| CDISC ADaM supplement | total and incremental glucose AUC, trapezoidal rule, time in hours | no unit given (implied mmol/L × h) |

AUC-mean is the AUC divided by the duration; the ADaM supplement's AUC is not divided. In NCT02239354, AUC0-2h is an endpoint at weeks 26, 52 and 104 too, where the 4-hour test is done; how it is taken from that test is not stated.

## The activity: what is done, and when

None of the 45 protocols in [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) has an MMTT, neither in the SoA nor in the full text. The examples here come from public protocols read in full: two ViaCyte stem-cell implant studies in type 1 diabetes, and the CLOuD trial in newly diagnosed children. The two ViaCyte protocols share almost the same MMTT text, so they count as one source for the procedure.

**NCT03163511** (VC02-101, version 8, 18 May 2020), Schedule of Assessments:

- "4-hr MMTT/C-peptide & Glucose" at Visit 2 (week −4), 11 (week 26), 13 (week 52), 15 (week 78) and 17 (week 104 or early termination).
- "2-hr MMTT/C-peptide & Glucose" at Visit 7, 8, 9, 10 (weeks 8 to 20), 12 (week 39), 14 (week 65) and 16 (week 91).
- "Ultrasensitive C-peptide", collected with the MMTT at time 0 and at 90 minutes.

The two versions are never done at the same visit.

**NCT02239354** (VC01-101, version 2.4, 1 Mar 2016), Tables 1 and 2:

- "4-hr MMTT/C-peptide & Glucose" at Visit 2 (week −3), 12 (week 26), 14 (week 52) and 18 (week 104).
- "2-hr MMTT/C-peptide & Glucose" at weeks 8, 12, 16, 20, 39 and 78, with footnote g: "The 2-hour MMTT should be performed only if the subject's stimulated C-peptide levels is measurable (>0.1 ng/mL) since implant."

So here a rule chooses whether the variant is done at all.

**CLOuD** (NCT02871089), visit tables: an MMTT at baseline (7–21 days after diagnosis), at 6, 12 and 24 months, each visit 3–4 hours (4–5 hours at 24 months), together with HbA1c, CGM and other assessments.

## The procedure: what it asks of patient and site

From the two ViaCyte protocols (CLOuD gives only "following an overnight fast"):

|  | Patient | Site |
| --- | --- | --- |
| Before | Fast at least 8 hours (NCT03163511) or overnight (NCT02239354); keep basal insulin, hold short-acting insulin "starting four hours prior to starting the test" | Check fasting glucose: it "must be within 70-200 mg/dL to begin the MMTT"; if not, recheck, or the subject returns within the visit window. Start before 10 AM (NCT02239354) |
| Access | – | Place the catheter "at least 30 minutes prior to any blood collections" |
| The challenge | Drink the whole meal within 15 minutes | Prepare the dose by body weight; note the start of the meal |
| The samples | "sit upright during the test. Slow walking is permitted, but vigorous exercise should be avoided." Two or four hours on site | Draw at each timepoint; process and ship |
| Planning | – | When a visit has both an MMTT and an explant, the MMTT may be done "up to 5 days prior to the explant procedure" |

The main cost is a morning on site per test, after a fast with changed insulin, at many visits: up to 12 MMTTs per participant in NCT03163511.

### Procedure in the standards

| Where | What it holds for the MMTT |
| --- | --- |
| USDM Procedure | a placeholder: a name, a type and a code |
| NCIt | no concept for a meal tolerance test. C45946 "Glucose Tolerance Test" exists, with no synonyms, no oral or IV children, and in no CDISC subset. "Boost" is only a brand synonym on C74452 Nutritional Supplement Drink |
| SDTM CT | no term for the test |
| COSMoS | no BC for the MMTT as a whole. The meal has a Procedure Agents specialization, AG_MEALTOLERANCE (AGTRT "STANDARD MEAL", AGCAT "MEAL TOLERANCE TEST"), on the generic BC Agent Administration (C70962) |
| CDISC user guide | TAUG-Diabetes v1.0 (provisional, 2014) describes the test and has a worked MMTT example, with the meal in AG and the samples in LB, linked by RELREC (see below) |
| Missing | the preparation (fast length, insulin hold), the start gate, the cannula, the sampling plan, and which variant is done when |

## What is captured: MMTT in CDISC standards

**The meal goes in AG.** SDTM CT defines AG as "agents administered to the subject as part of a procedure or assessment", and ML as "a subject's food product consumption". The Diabetes user guide is explicit: "Meals given as part of a meal tolerance test are treated as procedure agents and reported in the AG domain." ML is used there for meals in the normal course of events, such as the last meal before a hypoglycaemic event.

**The samples go in LB**, as ordinary tests with a time-zero reference. COSMoS has three specializations for them:

| Specialization | BC | Challenge context |
| --- | --- | --- |
| GLUCSERPLMT | Glucose Measurement (C105585) | LBSCAT "MEAL TOLERANCE", LBTPTREF "MEAL ADMINISTRATION" |
| INSULINSERPLMT | Insulin Measurement (C74788) | the same |
| CPEPTIDESERPLMT | C-peptide Measurement (C74736) | the same |

Each has 18 variables, six more than the ordinary serum or plasma specialization: LBSCAT, LBTPT, LBTPTNUM, LBELTM, LBTPTREF and LBRFTDTC. All six are about the test and its timing, not about the analyte. LBTPTREF, LBRFTDTC and LBELTM occur in COSMoS only in these three specializations. Five of the six (all except LBSCAT) have no linking phrase in COSMoS, so COSMoS does not say how a sample relates to time zero.

What to watch for:

- **The link from meal to samples is shown in a user guide, not in COSMoS.** The Diabetes user guide example links them by RELREC, AG/AGSTDTC (one) to LB/LBRFTDTC (many): "the meal data in AG and laboratory data in LB can be linked by the variables shown in IDVAR." COSMoS and the BCs hold no such link; AG_MEALTOLERANCE and the LB specializations share only text.
- **Three names for the test.** "MIXED MEAL TOLERANCE TEST" (AGCAT in the user guide), "MEAL TOLERANCE TEST" (AGCAT in COSMoS), "MEAL TOLERANCE" (LBSCAT in COSMoS and the user guide).
- **Two time zeros.** In the user guide example the meal itself is timed from the study drug (AGTPTREF "STUDY DRUG ADMINISTRATION"), and the samples are timed from the meal.
- **The meal dose is text.** AG_MEALTOLERANCE has AGDOSTXT, used in the user guide for the portion eaten ("100% of meal consumed"). The glucose drink, AG_GLUCOSETOLERANCE, has AGDOSE and AGDOSU. The meal's content goes in a sponsor-defined trial summary parameter (SDMLDESC); the guide notes that CT "does not currently include a parameter for this information".
- **The meal tolerance glucose units look wrong.** GLUCSERPLMT lists pmol/L, nmol/L, ng/dL and ug/L, the same list as CPEPTIDESERPLMT. See [ogtt.md](ogtt.md).
- **Fasting is a yes/no flag.** LBFAST records whether the person was fasting; the length of the fast and the insulin hold are not captured. A meal not given is AGOCCUR N; in the user guide example the reason is a supplemental qualifier (SUPPAG AGREASOC "Subject was not fasting").
- **The derivation does not use the time-zero context.** The ADaM supplement to the Diabetes user guide (2015) defines glucose AUC, incremental AUC and excursions, with time from the LBTPT labels. It does not use LBTPTREF, LBELTM, LBRFTDTC or AG. For C-peptide it only says the same "could" be derived.

### The set and its BCs

| Step | Yields | BC | Where in the BC hierarchy |
| --- | --- | --- | --- |
| Preparation | only the flag LBFAST on the samples | – | – |
| Access | none | – | – |
| Baseline sample | glucose, C-peptide (insulin optional) | C105585, C74736, C74788 | Chemistry Test; Protein or Enzyme Type Measurement; Peptide Hormone Measurement |
| Challenge | the meal | Agent Administration, C70962 | Administration (C25409) |
| Timed samples | the same BCs as the baseline, at each offset | | |
| Derivation | AUC | – (a derivation, not a BC) | – |

One draw yields several BCs, so the BCs belong to the draw, not directly to the Activity. COSMoS offers three analytes; the studies read here pick two. The members sit in three branches and two domains, held together in COSMoS only by the shared text LBSCAT "MEAL TOLERANCE".

Source: [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/) and [COSMoS](https://github.com/cdisc-org/COSMoS).

## Path 1 – decisions

The MMTT C-peptide result decides several things in the ViaCyte protocols:

- **Eligibility.** NCT02239354 excludes "a detectable stimulated serum C-peptide from either the Visit 1 lab evaluations or at any time-point during the 4-hour screening MMTT", defined as >0.2 ng/mL. NCT03163511 has the same exclusion, but uses the SOGCT for it.
- **Which variant is done.** In NCT02239354 the 2-hour MMTT is done "only after a subject has a measurable C-peptide result (>0.1 ng/mL)" from the SOGCT; until then the SOGCT is repeated instead.
- **The dose for the next cohort.** In NCT02239354 the number of units implanted in Cohort 2 "will be determined by the maximum C-peptide response … observed only in subjects in Cohort 1 with T1DM following an MMTT".
- **Before randomisation.** In CLOuD, participants "were randomised after baseline mixed-meal tolerance test (MMTT)"; the stratification is by site and age, not by C-peptide.

## Path 2 – evidence

The MMTT is the primary endpoint in all three studies:

- NCT03163511, Cohort 2: "Change from baseline to Week 26 in C-peptide AUC0-4h following an MMTT", analysed by ANCOVA with baseline AUC0-4h as covariate. Secondary: AUC0-2h or AUC0-4h at later weeks, time to onset of a C-peptide response, and the percentage with stimulated C-peptide >0.2 ng/mL.
- NCT02239354, Cohort 2: "Change from baseline in C-peptide AUC0-4h following an MMTT at Week 26." Secondary: AUC0-4h at weeks 52 and 104, and AUC0-2h at weeks 8 to 104. For participants whose C-peptide stays immeasurable, "the AUC of the respective 2-hour MMTT will be set to 0."
- CLOuD: "the between-group difference in mean stimulated C-peptide AUC of the 12-month MMTT."

This matches the wider finding in [ogtt.md](ogtt.md): for type 1 diabetes trials that try to preserve insulin production, the usual primary endpoint is C-peptide AUC from an MMTT, not an OGTT.

## Other design considerations

- **Variants and rules.** One SoA can hold two versions of the test (2-hour and 4-hour) at different visits, and in NCT02239354 a rule decides whether the 2-hour version is done.
- **What is fixed, and what each study sets.** Our reading, from the sources above:

| | Common to the sources | Set by each study |
| --- | --- | --- |
| Preparation | a fast before the meal | length; which insulin is held, and how long |
| Start | – | glucose range to start, recheck and rebook rules |
| Challenge | a mixed liquid meal; its start is time zero | product, dose, maximum, time to drink it |
| Samples | before and after the meal | offsets, duration, which analytes |
| Derivation | an AUC of C-peptide | total or mean, time window, transformation, rule for immeasurable values |

- **Sample "0".** It may be a pre-meal sample with a label of 0, or a sample at the start of the meal. Without the time of the meal and the sample, the label cannot be checked.
- **Burden.** Many visits with a fast and a changed insulin regimen; in CLOuD, in children, one of the withdrawal reasons was "Participant did not wish to be cannulated during MMTTs".

## What an MMTT does not tell you

- **It is one standard meal.** It is not daily life; continuous glucose monitoring shows glucose over real days.
- **It does not say why C-peptide is low.** It shows how much the pancreas responds, not the cause.
- **The numbers are not comparable across studies by default.** Different meals, offsets, durations and AUC conventions give different numbers for the same body.

## What this example shows

The MMTT is one Activity with six steps, of which only the samples and the meal yield BCs. The standards define each piece, and a CDISC user guide shows how the meal and the samples can be linked in SDTM data, but COSMoS, the BCs and the ADaM example do not carry that link, and nothing holds the preparation, the start gate or the variant rule. The same Activity appears in two versions in one study, and a result of the Activity itself decides which version is done. Our reading: the Activity is what ties the steps, the time zero, the sampling plan and the derivation together, and the study's choices (meal, offsets, analytes, AUC convention) are picks within it.

| Finding | MMTT |
| --- | --- |
| **The Activity** | |
| In the SoA (45 protocols in soa-tables-collections) | not found; examples from ClinicalTrials.gov (NCT03163511, NCT02239354) and CLOuD (NCT02871089) |
| Procedures and what they ask | fast and insulin hold; glucose start gate; cannula; meal within 15 min; 2 or 4 hours of samples, sitting upright |
| Procedure in the standards | no NCIt concept or CT term for the test; AG_MEALTOLERANCE (C70962) for the meal; RELREC link AG to LB only in a user guide example |
| Missing in the standards | preparation, start gate, sampling plan, variants and the rule that chooses them |
| **What is captured** | |
| Set of BCs | glucose, C-peptide (insulin optional) per sample, plus Agent Administration for the meal; three branches, two domains; studies pick two of three analytes |
| Instrument and versions | no BC for the test; 2-hour and 4-hour variants in one study; three names for the test |
| How it was done: timing and selection | time zero only in the LB specializations (LBTPTREF, with no linking phrase); "0" can be a pre-meal sample; AUC conventions differ by study |
| Across domains | AG (meal) and LB (samples); ML not used for the meal; linked by RELREC only in a user guide example |
| **The two paths** | |
| Path 1 – decisions | eligibility (stimulated C-peptide >0.2 ng/mL); variant chosen by C-peptide >0.1 ng/mL; dose of the next cohort; randomisation after baseline MMTT |
| Path 2 – evidence | C-peptide AUC0-4h or AUC0-2h; C-peptide AUC-mean at 12 months |

## Check notes (27 Dec 2026)

- soa-tables-collections (commit 618e4fa): searched all protocol folders, SoA and full text, for MMTT, mixed meal, meal tolerance, meal test, standard meal, test meal, liquid meal, Boost, Ensure Plus, Sustacal. Not found. Rows with "meal" in other roles: NCT03421379 (meal after PK sampling), NCT01847274 and NCT05324124 (high-fat meal with the dose), NCT04573309 (controlled meals).
- Protocols read in full: NCT03163511 (92 pages), NCT02239354 (101 pages; the file "Prot_SAP" holds only the protocol), CLOuD report chapters (NIHR Bookshelf archive), Paglialunga et al. (E-utilities full text). Quotes checked against the extracted text.
- NCT02239354 has a slip: the 4-hour MMTT is once listed at "Weeks -2", elsewhere at week −3.
- NCIt (EVS REST API, version 26.11e): C45946 read in full; phrase searches for "meal tolerance", "mixed meal", "mixed-meal tolerance test", "standard meal", "meal challenge", "meal administration" gave no concept.
- CDISC facts: SDTM CT domain definitions from cdisc-for-all; COSMoS from cdisc-org/COSMoS main at 4cfb8c8 (22 Dec 2026, package 2026-12-16). AG_MEALTOLERANCE is dated 2026-12-16 in that export, with content unchanged from 2026-11-02.
- CDISC user guides (member downloads, read in full): TAUG-Diabetes v1.0 (provisional, 2014), its ADaM supplement v1.0 (provisional, 2015), TAUG-T1D Exercise and Nutrition v1.0 (2021). TAUG-T1D Screening, Staging and Monitoring v1.0, TAUG-T1D Pediatrics and Devices v2.0 and Nutrition TAUG v1.0: no MMTT content.
- Not checked: SDTMIG v3.4 text for AG and ML (CDISC Library), and the FNIH MMTT protocol named by Paglialunga.

## Sources

- [NCT03163511, protocol VC02-101 v8.0](https://cdn.clinicaltrials.gov/large-docs/11/NCT03163511/Prot_000.pdf) – ViaCyte, VC-02 in type 1 diabetes with hypoglycaemia unawareness: MMTT procedure, Schedule of Assessments, endpoints
- [NCT02239354, protocol VC01-101 v2.4](https://cdn.clinicaltrials.gov/large-docs/54/NCT02239354/Prot_SAP_000.pdf) – ViaCyte, VC-01 in type 1 diabetes: MMTT procedure, variant rule, eligibility, cohort dose rule
- [CLOuD trial report, chapter 3: Trial design](https://www.ncbi.nlm.nih.gov/books/NBK603977/) – NCT02871089, closed-loop insulin in youth with newly diagnosed type 1 diabetes: MMTT method, visits, primary endpoint
- [Paglialunga et al., mixed-meal tolerance test](https://pmc.ncbi.nlm.nih.gov/articles/PMC5142406) – no operational standard for sampling, duration or meal
- [CDISC TAUG-Diabetes v1.0 and its ADaM supplement](https://www.cdisc.org/standards/therapeutic-areas/diabetes) – meal in AG, worked MMTT example with RELREC, ADMMTT AUC derivation
- [CDISC TAUG-T1D Exercise and Nutrition v1.0](https://www.cdisc.org/standards/therapeutic-areas/diabetes-type-1-exercise-and-nutrition) – ML scope, glucose for a tolerance test in AG
- [COSMoS](https://github.com/cdisc-org/COSMoS) – AG_MEALTOLERANCE, GLUCSERPLMT, INSULINSERPLMT, CPEPTIDESERPLMT
- [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/) – SDTM CT (AG and ML domain definitions) and COSMoS
- [NCI EVS](https://evsexplore.semantics.cancer.gov/evsexplore/concept/ncit/C45946) – C45946 Glucose Tolerance Test, C74452 Nutritional Supplement Drink
- [Stimulated C-peptide in TrialNet recent-onset type 1 diabetes trials](https://pmc.ncbi.nlm.nih.gov/articles/PMC11294635) – mixed-meal C-peptide AUC as the usual primary endpoint (cited in ogtt.md)
- [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) – none of the 45 protocols has an MMTT
