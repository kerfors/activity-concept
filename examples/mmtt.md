# Mixed meal tolerance test (MMTT) – what it is and why clinical trials use it

Status: review · 28 Dec 2026

## In one minute

After a fast, the person drinks a standard liquid meal, and blood is taken over two to four hours. The measure that matters is C-peptide, released together with the body's own insulin. In type 1 diabetes trials that try to keep or restore insulin production, C-peptide AUC from the MMTT is the usual primary endpoint (**evidence**). The same result also drives **decisions**: who may enter, the dose for the next cohort, and which version of the test is done later.

**Why this example:** COSMoS package 2026-11-02 is the first with Procedure Agents (AG) specializations, AG_MEALTOLERANCE and AG_GLUCOSETOLERANCE, and the first where any specialization carries planned time-point variables (--TPT, --TPTNUM, --ELTM, --TPTREF, --RFTDTC): only the three meal tolerance lab specializations, out of 1,641 in that package. Our reading: earlier specializations vary a BC by specimen, method, category or unit; these vary it by the Activity it is done in. CDISC has started to build the pieces of an Activity, without the Activity itself.

## What an MMTT is

| Step | What is done | Yields |
| --- | --- | --- |
| 1. Preparation | a fast; in type 1 diabetes short-acting insulin held, basal insulin continued | only the flag LBFAST |
| 2. Start gate | fasting glucose checked; test starts only within a set range | none |
| 3. Access | venous cannula | none |
| 4. Baseline | blood sample just before the meal | glucose, C-peptide (insulin optional) |
| 5. Challenge | the meal; its start is **time zero** | Agent Administration |
| 6. Timed samples | blood at set offsets | the same BCs as step 4 |
| 7. Derivation | AUC over the samples | none (a derivation) |

**What is observed:** the body's own insulin production, seen as C-peptide after a standard meal.

There is no standard test. Paglialunga et al.: "there is no operational standard regarding sampling interval, assay duration, or test meal composition." The OGTT ([ogtt.md](ogtt.md)) has the same shape with 75 g glucose; COSMoS gives it the AG drink (AG_GLUCOSETOLERANCE) but no lab specialization timed from it. Whether the two are one generic oral challenge Activity or two is open.

## The activity: what is done, and when

None of the 45 protocols in [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) has an MMTT. The examples come from public protocols read in full. The two ViaCyte protocols share almost the same MMTT text, so they count as one source for the procedure.

| Study | Population | 4-hour MMTT | 2-hour MMTT | Rule |
| --- | --- | --- | --- | --- |
| NCT03163511 (ViaCyte VC02-101) | adults with type 1 diabetes and hypoglycaemia unawareness | weeks −4, 26, 52, 78, 104 | weeks 8, 12, 16, 20, 39, 65, 91 | fixed |
| NCT02239354 (ViaCyte VC01-101) | adults with type 1 diabetes (Cohort 2) | weeks −3, 26, 52, 104 | weeks 8, 12, 16, 20, 39, 78 | 2-hour "only if the subject's stimulated C-peptide levels is measurable (>0.1 ng/mL) since implant" |
| CLOuD (NCT02871089) | 10–16.9 years, newly diagnosed | – | baseline, 6, 12 and 24 months | fixed |

## The procedure: what it asks of patient and site

From the ViaCyte protocols: fast at least 8 hours (NCT03163511) or overnight (NCT02239354); short-acting insulin "withheld starting four hours prior to starting the test"; fasting glucose "must be within 70-200 mg/dL to begin the MMTT", otherwise recheck or return within the visit window; catheter "at least 30 minutes prior to any blood collections"; the whole drink within 15 minutes; "sit upright during the test". CLOuD gives only "following an overnight fast". Up to 12 MMTTs per participant in NCT03163511, each a morning on site.

### Procedure in the standards

| Where | What it holds |
| --- | --- |
| NCIt | no concept for a meal tolerance test; C45946 "Glucose Tolerance Test" has no oral or IV children and is in no CDISC subset |
| SDTM CT | no term for the test |
| COSMoS | no BC for the test; AG_MEALTOLERANCE (AGTRT "STANDARD MEAL", AGCAT "MEAL TOLERANCE TEST") on Agent Administration (C70962) |
| CDISC user guide | TAUG-Diabetes v1.0 (provisional, 2014): a worked MMTT example, meal in AG, samples in LB, linked by RELREC |
| Public ontologies | OBI: not found; MAxO: not found; SNOMED CT: Mixed meal tolerance test (1285367001), where NCIt has none. BioPortal, by label, 30 Dec 2026 |
| Missing | preparation, start gate, cannula, sampling plan, variants and the rule that chooses them |

## What is captured: MMTT in CDISC standards

**The meal goes in AG, by its role.** SDTM CT defines AG as "agents administered to the subject as part of a procedure or assessment". The Diabetes user guide: "Meals given as part of a meal tolerance test are treated as procedure agents and reported in the AG domain." Food and drink used to treat a hypoglycaemic event go in CM, and meals in the normal course of events, reported in relation to a hypoglycaemic event, in ML. The same food lands in three domains depending on its role.

**The samples go in LB**, with three specializations: GLUCSERPLMT (C105585), INSULINSERPLMT (C74788), CPEPTIDESERPLMT (C74736). Each has six variables more than the ordinary serum or plasma specialization, all about the test and its timing: LBSCAT "MEAL TOLERANCE", LBTPT, LBTPTNUM, LBELTM, LBTPTREF "MEAL ADMINISTRATION" and LBRFTDTC. Five of the six have no linking phrase in COSMoS.

What to watch for:

- **The link from meal to samples is only in the user guide.** Its example links AG/AGSTDTC (one) to LB/LBRFTDTC (many) by RELREC. COSMoS has no such link; AG_MEALTOLERANCE and the LB specializations share only text.
- **Three names for the test:** "MIXED MEAL TOLERANCE TEST" (user guide AGCAT), "MEAL TOLERANCE TEST" (COSMoS AGCAT), "MEAL TOLERANCE" (LBSCAT).
- **Two time zeros.** In the user guide example the meal is timed from the study drug, and the samples from the meal.
- **Fasting is a precondition, recorded as a flag.** LBFAST says yes or no. A meal not given is AGOCCUR N, with the reason in SUPPAG ("Subject was not fasting"). The fast length and the insulin hold have no place.
- **The meal tolerance glucose units look wrong:** GLUCSERPLMT has the C-peptide unit list (see [ogtt.md](ogtt.md)).
- **The ADaM supplement drops the link.** Its MMTT example derives glucose AUC with time from the LBTPT labels, not from LBTPTREF, LBELTM or AG.

### The set and its BCs

Glucose (C105585, Chemistry Test), C-peptide (C74736, Protein or Enzyme Type Measurement), insulin (C74788, Peptide Hormone Measurement) per sample, and Agent Administration (C70962) for the meal. One draw yields several BCs, so the BCs belong to a step, not directly to the Activity. COSMoS offers three analytes; the studies read here pick two (glucose and C-peptide).

## Path 1 – decisions

- **Eligibility:** NCT02239354 excludes a stimulated C-peptide >0.2 ng/mL "at any time-point during the 4-hour screening MMTT".
- **Which variant:** NCT02239354 does the 2-hour MMTT only once C-peptide is measurable (>0.1 ng/mL).
- **Next cohort's dose:** in NCT02239354, Cohort 2's implant units are set by the maximum C-peptide in Cohort 1 "following an MMTT".
- **Randomisation:** CLOuD randomises after the baseline MMTT.

## Path 2 – evidence

| Study | Primary endpoint | AUC convention |
| --- | --- | --- |
| NCT03163511 | change from baseline to week 26 in C-peptide AUC0-4h | ng·h/mL; ANCOVA with baseline AUC |
| NCT02239354 | change from baseline in C-peptide AUC0-4h at week 26 | ng·h/mL; 2-hour AUC "set to 0" while C-peptide is immeasurable |
| CLOuD | mean stimulated C-peptide AUC of the 12-month MMTT | "2-hour AUC-mean", analysed as ln(mean + 1) |
| CDISC ADaM supplement (example) | glucose AUC | trapezoidal, time in hours, from LBTPT labels |

## What is fixed, and what each study sets

Our reading:

| | Common to the sources | Set by each study |
| --- | --- | --- |
| Preparation | a fast before the meal | length; which insulin is held, how long |
| Start | – | glucose range, recheck and rebook rules |
| Challenge | a mixed liquid meal (Boost, 6 mL/kg, max 360 mL); its start is time zero | product, time to drink it |
| Samples | before and after the meal | offsets (CLOuD −10 to 120; ViaCyte 0 or pre-meal to 120 or 240), analytes |
| Derivation | an AUC of C-peptide | total or mean, window, transformation, rule for immeasurable values |

## What this example shows

The MMTT is an Activity with seven steps, of which only the meal and the samples yield BCs. COSMoS now holds the pieces, an agent and samples timed from it, built into three copies of the lab tests, but not the Activity that ties them. A 2014 user guide shows the tie in SDTM data; COSMoS, the BCs and the ADaM example do not carry it. The study picks (meal, offsets, analytes, AUC convention) and an inner rule (the 2-hour variant only when C-peptide is measurable) belong to the Activity. Our reading: here CDISC is closest to an Activity, and the gap is clearest.

| Finding | MMTT |
| --- | --- |
| **The Activity** | |
| In the SoA (45 protocols in soa-tables-collections) | not found; examples from ClinicalTrials.gov (NCT03163511, NCT02239354) and CLOuD (NCT02871089) |
| Steps, what they ask and what they yield | fast and insulin hold; glucose start gate; cannula; meal within 15 min; 2 or 4 hours of samples; only the meal and the samples yield BCs |
| Procedure in the standards | no NCIt concept or CT term; AG_MEALTOLERANCE (C70962); RELREC link only in a user guide example; SNOMED CT has the procedure (1285367001), OBI and MAxO not |
| Missing in the standards | preparation, start gate, sampling plan, variants and the rule that chooses them |
| Fixed, and set by the study | common: a fast, a mixed liquid meal (Boost, 6 mL/kg, max 360 mL), samples before and after, C-peptide AUC; set by the study: fast length, insulin hold, glucose start range, sampling times, analytes, AUC convention; inner rule: 2-hour variant only once C-peptide is measurable (NCT02239354) |
| **What is captured** | |
| Set of BCs | glucose, C-peptide (insulin optional) per sample, plus Agent Administration; studies pick two of three analytes |
| Instrument and versions | no BC for the test; first COSMoS specializations with planned time points (package 2026-11-02), our reading: defined by Activity context; 2-hour and 4-hour variants; three names |
| How it was done: timing and selection | time zero only in the LB specializations, without linking phrase; AUC conventions differ by study |
| Across domains | AG and LB; the same food is AG, CM or ML by its role |
| **The two paths** | |
| Path 1 – decisions | eligibility; variant chosen by C-peptide; dose of the next cohort; randomisation after baseline MMTT |
| Path 2 – evidence | C-peptide AUC0-4h; C-peptide AUC-mean at 12 months |

## Check notes (28 Dec 2026)

- soa-tables-collections (618e4fa): no MMTT in SoA or full text of the 45 protocols.
- Protocols and papers read in full; quotes checked against the text. COSMoS cdisc-org/COSMoS 4cfb8c8, all package exports since 2025-04-01 compared; package 2026-11-02 also added the domains AG, CE, CV, DA, GI, HM, HO, ML and MS. NCIt EVS API 26.11e. SDTM CT via cdisc-for-all.
- CDISC user guides read (member downloads): TAUG-Diabetes v1.0 and its ADaM supplement, TAUG-T1D Exercise and Nutrition v1.0. Not checked: SDTMIG v3.4 text for AG and ML.

## Sources

- [NCT03163511, protocol VC02-101 v8.0](https://cdn.clinicaltrials.gov/large-docs/11/NCT03163511/Prot_000.pdf)
- [NCT02239354, protocol VC01-101 v2.4](https://cdn.clinicaltrials.gov/large-docs/54/NCT02239354/Prot_SAP_000.pdf)
- [CLOuD trial report, chapter 3](https://www.ncbi.nlm.nih.gov/books/NBK603977/)
- [Paglialunga et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC5142406)
- [CDISC TAUG-Diabetes v1.0 and ADaM supplement](https://www.cdisc.org/standards/therapeutic-areas/diabetes); [TAUG-T1D Exercise and Nutrition](https://www.cdisc.org/standards/therapeutic-areas/diabetes-type-1-exercise-and-nutrition)
- [COSMoS](https://github.com/cdisc-org/COSMoS); [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/); [NCI EVS C45946](https://evsexplore.semantics.cancer.gov/evsexplore/concept/ncit/C45946)
- [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/)
