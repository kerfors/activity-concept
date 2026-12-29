# Lower GI endoscopy – what it is and why clinical trials use it

Status: review · 15 Dec 2026 · v3 sections added 29 Dec 2026

## In one minute

In inflammatory bowel disease the gut lining becomes inflamed and ulcerated. Lower GI endoscopy – an ileocolonoscopy or a flexible sigmoidoscopy – lets a doctor look at it directly with a camera, and a scoring system turns what is seen into a number. The Activity is the same across diseases; the score is not. Crohn's disease trials use the **SES-CD** (Simple Endoscopic Score for Crohn's Disease); ulcerative colitis trials use the **Mayo endoscopic subscore**. In a trial the score is used in two ways. It drives **decisions**: only people with enough visible inflammation may enter. And it is **evidence**: regulators expect an endoscopic endpoint next to a symptom endpoint, because symptoms alone do not show whether the gut is healing.

The score is not read by one person at the bedside. The procedure is video recorded, and independent readers score it centrally. How their scores are combined is part of the design.

**Why this example:** the same Activity across diseases, with a different score and often a different procedure; the result is made away from the site, by readers, and a rule over readers decides it. No BC was found for the scores or for the endoscopy itself.

## What it is

| Step | What is done | Yields |
| --- | --- | --- |
| 1. Preparation | bowel preparation: a laxative drink, a liquid diet; medicine stability windows before the screening endoscopy | none |
| 2. Procedure | ileocolonoscopy (Crohn's) or flexible sigmoidoscopy (UC), usually with sedation; every segment filmed, including the terminal ileum | none; COLONOSCOPY (C16450) is a CT term, no BC |
| 3. Biopsies | taken at the same endoscopy | Biopsy Procedure BC (C15189) records that a biopsy was done |
| 4. Transfer | identifying details removed; video sent to the reading centre | none |
| 5. Central reading | readers score the video, blinded to treatment | per reader: SES-CD items, segment subtotals, total (31 test codes, no BCs); Mayo endoscopic subscore not found |
| 6. Final score | a rule over readers, for example "2 + 1": two agree, else the median | none (a derivation) |
| 7. Histology | biopsies scored by a blinded central pathologist | histology score: GHAS SCORE and RHI SCORE as test details; Geboes not found |

Only steps 5 and 7 yield results, and both are done away from the site. Step 6 decides which result counts.

An **ileocolonoscopy** passes a flexible camera through the whole large bowel (the colon) and into the last part of the small bowel (the terminal ileum), where Crohn's disease is often found. The bowel must be emptied beforehand with a laxative preparation, so the lining can be seen.

The reader looks at five segments: the **ileum**, the **right colon**, the **transverse colon**, the **left colon** and the **rectum**. In each segment the reader judges four things:

- **Ulcers:** are there any, and how large?
- **Ulcerated surface:** how much of the lining is ulcerated?
- **Affected surface:** how much of the lining shows any disease?
- **Narrowing:** is the bowel narrowed, and can the camera pass?

**An analogy:** a building survey done room by room. Each room gets marks on a few fixed points (cracks, damp, damage), and the survey adds up all the marks. A high total can come from one badly damaged room or from many rooms with small problems.

In ulcerative colitis, a related disease that affects only the colon, trials use a simpler score: the **Mayo endoscopic subscore**, a single 0–3 grade for the worst-looking area. J1P-MC-KFAH notes that "Adequate bowel preparation and an endoscopy with adequate visualization of the mucosa will enable calculation of the Mayo ES." A **flexible sigmoidoscopy**, which looks only at the rectum and the lower colon, is often enough. In J1P-MC-KFAH (NCT04677179, in soa-tables-collections) the SoA footnote on the colon biopsy row says "Flexible sigmoidoscopy is recommended, except for protocol-specified reasons when a colonoscopy should be performed."

## How to read the numbers

### Crohn's disease: SES-CD

Each of the four variables is scored 0–3 in each of the five segments, and the SES-CD is the sum of all of them:

| Variable | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Ulcer size | none | 0.1–0.5 cm | 0.5–2 cm | over 2 cm |
| Ulcerated surface | none | under 10% | 10–30% | over 30% |
| Affected surface | none | under 50% | 50–75% | over 75% |
| Narrowing | none | single, passable | multiple, passable | cannot be passed |

The total ranges from 0 to 56; the narrowing part can add at most 11. Higher means more severe. Commonly used bands are inactive 0–2, mild 3–6, moderate 7–15 and severe above 16 (as published, leaving 16 itself unassigned).

Thresholds used in trials:

| Use | Threshold | Source |
| --- | --- | --- |
| Entry | SES-CD 6 or more (4 or more if only the ileum is affected) | FDA draft guidance, 2022 |
| Endoscopic response | a drop of 50% or more from baseline | common trial definition |
| Endoscopic remission | varies, for example SES-CD 2 or less, or 4 or less with no subscore above 1 | protocol-specific |

The definitions of response and remission are not fully settled. One protocol notes that endoscopic response "has not yet been validated" and may be defined as a 25% to 50% decrease. So every protocol must spell out its own definition, and data from different trials cannot be compared on the label alone.

### Ulcerative colitis: Mayo endoscopic subscore

J1P-MC-KFAH describes it as follows: "The ES is a physician-reported measure that reports the worst appearance of the mucosa on flexible sigmoidoscopy or colonoscopy, on a 4-point scale." It is one part of a composite: "Mayo Score = Stool Frequency + Rectal Bleeding + Endoscopic Subscore + Physician's Global Assessment". So in UC the endoscopy yields one item of a larger instrument; the other items come from a patient diary and the physician.

Thresholds in J1P-MC-KFAH (inclusion criteria, PDF page 58; endpoint table in section 8.1, PDF page 82, printed page 81):

| Use | As printed |
| --- | --- |
| Entry | "endoscopic subscore (ES) ≥2, with endoscopy performed within 14 days before baseline" |
| Endoscopic remission | "Mayo ES = 0 or 1, excluding friability" |
| Endoscopic response | "A decrease in the Mayo ES of ≥1 point compared to baseline" |
| Histologic remission | "Geboes score <2 or Geboes subscores = 0 for Grade 2a, 2b, 3, 4, and 5 (equivalent definitions)" (from biopsies taken at the same endoscopy) |
| Histologic-endoscopic mucosal healing | "Geboes score <2 AND endoscopic remission" |

## The activity: what is done, and when

Endoscopy is a heavy procedure, so it is scheduled only a few times:

- **Screening:** before randomisation, to confirm active disease and give the baseline score. Results must come back from central reading before the participant can be randomised.
- **End of induction:** for example week 12, the first efficacy point.
- **End of maintenance:** for example week 52, or at early discontinuation.
- **Unscheduled:** some protocols allow an extra endoscopy to confirm treatment failure.

One protocol in soa-tables-collections has endoscopy in its Schedule of Activities: an ulcerative colitis trial, J1P-MC-KFAH (NCT04677179). It schedules an endoscopy at screening (within 14 days before randomisation), weeks 12, 26 and 52, and early termination. It is the same kind of activity, scored with the Mayo endoscopic subscore instead of the SES-CD, and often a different procedure: the footnote on its colon biopsy row says "Flexible sigmoidoscopy is recommended, except for protocol-specified reasons when a colonoscopy should be performed." So the one SoA row "Endoscopy" can stand for two procedures.

Variants and the rules that pick them:

| Variant | Options | Rule |
| --- | --- | --- |
| Procedure | ileocolonoscopy or flexible sigmoidoscopy | J1P-MC-KFAH: "Flexible sigmoidoscopy is recommended, except for protocol-specified reasons when a colonoscopy should be performed." |
| Score | SES-CD (Crohn's) or Mayo endoscopic subscore (UC) | by disease |
| Reading | "2 + 1"; two central readers with a consensus step; video or still images | set in the imaging charter before the trial |
| Unscheduled endoscopy | to confirm treatment failure | some protocols |

Rules of the Activity itself: the final score over readers; a segment not reached is not a segment scored 0; the Mayo ES needs adequate bowel preparation and visualisation.

## The procedure: what it asks of patient, site and readers

Endoscopy has three parties, not two. The scoring is done away from the site.

|  | Patient | Site | Central readers |
| --- | --- | --- | --- |
| Before | Bowel preparation: a laxative drink, a liquid diet; often a day of disruption | Book an endoscopy suite and endoscopist; set up video recording | – |
| The procedure | Ileocolonoscopy, usually with sedation; biopsies are often taken | Reach and film every segment, including the terminal ileum; annotate a narrowing the scope cannot pass; take biopsies | – |
| After | Recovery from sedation | Remove identifying details and send the video to the reading centre | Score the video, blinded to treatment and visit |

The central reading exists to reduce bias and variability. As one protocol puts it, blinded central reading is used "to reduce the potential for bias or variability in endoscopy scoring". It only works if the site records the whole bowel: a segment that was not filmed cannot be scored.

In J1P-MC-KFAH "All endoscopic procedures will be video recorded using a storage medium provided by the sponsor or designee. The video images will be sent for independent central reading." The score is "The Mayo ES, as determined by the Image Review charter", and the activity details name the raters as "site reader and blinded central readers".

### Procedure in the standards

| Where | What it holds for the ileocolonoscopy |
| --- | --- |
| USDM Procedure | a placeholder: a name, a type and a code |
| SDTM CT | COLONOSCOPY (C16450) in the Procedure codelist; ENDOSCOPY (C16546) in the Method codelist |
| COSMoS | no BC for colonoscopy; Endoscopic Procedure (C16546) is only a grouping node. Biopsy Procedure (C15189) is a full BC in the PR domain, but records only that a biopsy was done |
| Missing | the bowel preparation, sedation, video recording, the readers and the rule over them, and the link from procedure to the scores it yields |

The standards define what is captured (BCs) and leave the procedure as a placeholder. But designing a study is more than working back from what to analyse to what to capture: patient burden, and the cost and capabilities needed at the site and centrally, are driven by the procedure (here, the bowel preparation, the sedation, the video recording and the central readers), not by the score BCs, and they add up one participant at a time. An Activity Concept – the procedures at the patient, the site and central services, together with any BCs they yield – needs its own identity and definition, so it can be designed, reused and exchanged as one unit.

## What is captured: endoscopy scores in CDISC standards

The SES-CD is not a lab test or a vital sign. In CDISC it is a **clinical classification**, one of the QRS instruments (questionnaires, ratings and scales), with its own category term: SES-CD V1 (C176060, codelist Category of Clinical Classification). CDISC also has a Crohn's Disease Therapeutic Area User Guide (v1.0).

What the sources in cdisc-for-all hold:

| What | Found |
| --- | --- |
| Category term for the instrument | SES-CD V1 (C176060) for Crohn's; for the Mayo endoscopic subscore, not found. RUTGEERTS SCORE (C191039), a Crohn's score after surgery, also has a category term |
| Test codes for the 20 item scores, segment subtotals or total | 31 test codes SES0101–SES0131 in SES-CD V1 Test Code (C176051) and Test Name (C176050): per segment "Explored" and the 4 item scores, 5 segment subtotals, and the total (SES0131) |
| Biomedical Concepts for SES-CD or the Mayo endoscopic subscore | none |
| BC for the procedure | none for ileocolonoscopy or sigmoidoscopy; Endoscopic Procedure (C16546) is only a grouping node (see below). In CT, COLONOSCOPY (C16450) is a Procedure term; a sigmoidoscopy term was not found |
| Histology scores from the biopsies | test detail terms GHAS SCORE (C178033, Crohn's) and RHI SCORE (C178034, UC) in Microscopic Findings Test Details; Geboes score not found |

What to watch for:

- **The score is a set, not a value.** One endoscopy yields 4 variables × 5 segments = 20 item scores, segment subtotals and a total. They belong together because one procedure produced them, not because of a shared category. This is the same membership question as for instruments in [BCD-91](https://jira.cdisc.org/browse/BCD-91): which item and score BCs belong to which instrument, and which one is the score that feeds the endpoint.
- **The reader is part of the result.** Each reader produces a full set of scores for the same video. The final score is then a derivation over readers, and the rule for that derivation (agreement, adjudication, consensus) is not part of the score itself.
- **The procedure leaves no trace in the BC layer.** Bowel preparation, sedation, whether the ileum was reached and whether the video was good enough to read all decide whether a score exists at all, but there is nowhere in the BC to say so.
- **Missing segments change the total.** A segment that could not be reached is not the same as a segment scored 0. The difference must be kept, because the total and the response both depend on it.

### The set and its BCs

One endoscopy yields a set: the SES-CD item scores from each reader, the total, and a histology score from the biopsies. CDISC has no explicit BC for the set, and here searching shows that the members are missing too. What a search around this activity finds:

| BC or term | Code | What it is |
| --- | --- | --- |
| Endoscopic Procedure (BC) | C16546 | a top-level grouping node: no Data Element Concepts, no Dataset Specialization. Its only child BC is Variceal Banding (C126289), an oesophageal procedure |
| COLONOSCOPY (CT term, Procedure codelist) | C16450 | the procedure name exists in CT, but there is no BC for it |
| Biopsy Procedure (BC) | C15189 | a full BC with 11 Data Element Concepts and a PR Dataset Specialization (BIOPSY). It records that a biopsy was done, not its result. Its location value list is LIVER, LUNG, BREAST – colon is not among them |
| HBI item BCs (12) and HBI - Total Score | C191044–C191056 | the Harvey-Bradshaw Index, a Crohn's symptom index often used next to endoscopy |
| Ulcer Indicator (BC) | C154881 | a generic yes/no under Symptom Indicator, not the SES-CD ulcer item |

So the procedures are only partly there (a biopsy BC, but no colonoscopy BC), the endoscopic score is missing, and the clinical index has BCs. In the HBI, the total score sits among the items as a sibling under "Harvey-Bradshaw Index Clinical Classification Question" (C190943), with nothing marking it as the score: the pattern described in BCD-91.

Source: [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/), which links SDTM CT, NCIt and COSMoS as each source publishes them. QRS supplements published elsewhere by CDISC were not checked.

## Path 1 – decisions: who enters, and which score counts

In this path an endoscopy score does not end up in the trial's main result. It feeds a rule, and the rule decides something.

### Eligibility

Only people with enough visible inflammation may enter, so there is room to show healing. The FDA draft guidance (2022) suggests an SES-CD of 6 or more at baseline, or 4 or more with isolated ileal disease, together with a CDAI (Crohn's Disease Activity Index) of at least 220. The decision is usually made on the central reading: in one protocol, investigators decide eligibility "based on the results of central review" during screening. In J1P-MC-KFAH the entry rule is a Mayo endoscopic subscore of 2 or more, with the endoscopy done within 14 days before baseline.

### Which reader's score counts

When more than one reader scores the same video, a rule decides the final score. Current practice uses more than one reader: a site reader plus a central reader, or at least two central readers. One common design, the "2 + 1" paradigm (described for ulcerative colitis):

1. The local endoscopist and a central reader score independently.
2. If they agree, that is the final score.
3. If they disagree, a second central reader, blinded to both, scores the video.
4. "the score with which two readers agree will be reported as the final overall MCS endoscopic subscore." If no two agree, the median of the three reads is used.

Other designs use two central readers with a consensus step, or still images instead of video. The choice matters: one study is titled "Alternative Endoscopy Reading Paradigms Determine Score Reliability and Effect Size in Ulcerative Colitis". So it is a design decision made before the trial starts.

### Treatment failure

Some protocols allow an unscheduled endoscopy to confirm treatment failure. Its score decides whether the participant leaves the treatment, and the reading must then be fast enough to act on.

## Path 2 – evidence: endoscopic response and remission

Symptoms in Crohn's disease do not always follow the state of the gut. So regulators ask for two kinds of evidence at once. The FDA draft guidance (April 2022) recommends **co-primary endpoints**: clinical remission (signs and symptoms) and an endoscopic endpoint (mucosal inflammation). FDA notes that the CDAI "has been shown to be poorly associated with intestinal inflammation". EMA's 2018 guideline takes the same direction.

In practice:

- **Endoscopic response:** a drop in SES-CD of 50% or more from baseline, at the end of induction (for example week 12) and of maintenance (for example week 52).
- **Endoscopic remission:** a low SES-CD, defined per protocol.
- **Histology:** biopsies taken at the same endoscopy are scored by a blinded central pathologist, for histological endpoints. In J1P-MC-KFAH, "Histologic-endoscopic mucosal healing" is "Geboes score <2 AND endoscopic remission".

The endpoint depends on two derivations: first the final score from several readers, then the change from baseline. Both rules must be fixed in advance.

## What is fixed, and what each study sets

Our reading:

| | Common to the sources | Set by each study |
| --- | --- | --- |
| Preparation | bowel preparation | medicine stability windows before the screening endoscopy (J1P-MC-KFAH: 2 weeks to 3 months) |
| Procedure | video recording of every segment | ileocolonoscopy or sigmoidoscopy |
| Score | SES-CD: 4 variables × 5 segments, each 0–3, total 0–56; Mayo ES: 0–3 for the worst appearance | which score, by disease |
| Entry | SES-CD 6 or more, 4 or more if only the ileum (FDA draft 2022) | Mayo ES 2 or more within 14 days before baseline (J1P-MC-KFAH) |
| Response and remission | SES-CD response often a drop of 50% or more; "not fully settled" | the definitions, per protocol |
| Reading | central reading, blinded to treatment, more than one reader | the imaging charter: number of readers, site reader in or out, votes or consensus, video or stills, blinding to visit |
| Histology | biopsies scored by a blinded central pathologist | which histology score (Geboes in J1P-MC-KFAH) |

Here the study sets much of what decides the result: the procedure, the reading design and the definitions of response and remission.

## Other design considerations

- **The reading charter.** How many readers, whether the site reader takes part, independent votes or a consensus panel, video or still images, and how far readers are blinded: these are set in an imaging charter before the trial starts, and they change the result.
- **Blinding of readers.** Central readers are blinded to treatment, and in some designs to whether a video is from baseline or a later visit; the local endoscopist is not blinded.
- **Quality of the recording.** The best reading process cannot make up for a poor endoscopy. The site must reach the ileum and film every segment; a narrowing the scope cannot pass must be noted.
- **Medicine stability before screening.** J1P-MC-KFAH sets many windows for medicines before the screening endoscopy, from 2 weeks to 3 months depending on the medicine (for example "stable for at least 2 weeks before the screening endoscopy", "within 12 weeks prior to screening endoscopy", "at least 3 months prior to screening endoscopy"). The screening endoscopy is the reference point for these rules.
- **Burden.** Bowel preparation, sedation and a hospital procedure make endoscopy one of the heaviest assessments for participants. This limits it to a few visits, and pregnant participants may skip it: in J1P-MC-KFAH "Pregnant patients will not undergo an endoscopy at the ETV."

## What endoscopy scoring does not tell you

- **It is not how the person feels.** Symptoms are measured separately, which is why the endpoint pairs endoscopy with clinical remission.
- **It sees only the surface it reaches.** Crohn's disease can affect the full thickness of the bowel wall and parts of the small bowel a colonoscope cannot reach. Imaging such as MRI is needed for those.
- **It is a judgement, not a measurement.** Two trained readers can score the same video differently, which is why trials use several readers and a rule to combine them.
- **It does not cover complications well.** Fistulas and strictures are only partly captured, and many trials exclude people with those forms of the disease.

## What this example shows

One lower GI endoscopy is the same Activity in Crohn's disease and ulcerative colitis, but the disease decides the procedure (ileocolonoscopy or sigmoidoscopy) and the instrument (SES-CD or Mayo). In Crohn's it yields a large set: 4 variables × 5 segments, segment subtotals and a total, from each reader; in UC one item of the composite Mayo Score. Biopsies add histology in both. Almost none of it is in the standards: a category term for SES-CD V1, histology test detail terms and a biopsy BC, but no item or score BCs, nothing for the Mayo endoscopic subscore, and no BC for colonoscopy. The final score is a derivation over readers, fixed in a reading charter. Our reading: the Activity here spans three parties (patient, site, central readers), and the rule over the readers belongs to it, not to any score.

| Finding | Lower GI endoscopy |
| --- | --- |
| **The Activity** | |
| In the SoA (45 protocols in soa-tables-collections) | 1 protocol (J1P-MC-KFAH, ulcerative colitis); sigmoidoscopy recommended, colonoscopy for protocol reasons |
| Steps, what they ask and what they yield | bowel preparation, sedation, ileocolonoscopy (Crohn's) or flexible sigmoidoscopy (UC) with video and biopsies; central readers off site; the scores come from the readers, not from the procedure |
| Procedure in the standards | COLONOSCOPY (C16450) in CT, no BC; no sigmoidoscopy term found; Endoscopic Procedure (C16546) only a grouping node; Biopsy Procedure (C15189) |
| Missing in the standards | bowel preparation, sedation, video, readers and the rule over them, link to the scores |
| Fixed, and set by the study | common: bowel preparation, video, blinded central reading; set by the study (imaging charter): procedure (colonoscopy or sigmoidoscopy), readers and whether the site reader takes part; inner rules: final score over readers; a segment not reached is not a 0 |
| **What is captured** | |
| Set of BCs | Crohn's: item, subtotal and total scores per reader; UC: one item of the Mayo Score; histology in both; not found as BCs |
| Instrument and versions | instrument depends on the disease: SES-CD V1 (C176060, category term and 31 test codes, no BC); Mayo endoscopic subscore not found; histology GHAS SCORE (C178033) and RHI SCORE (C178034) as test details, Geboes not found |
| How it was done: timing and selection | final score over readers ("2 + 1": two agree, else median) |
| Across domains | PR (biopsy), scores, histology |
| **The two paths** | |
| Path 1 – decisions | eligibility (SES-CD ≥6, or ≥4 ileal; Mayo ES ≥2); which reader's score counts; treatment failure |
| Path 2 – evidence | Crohn's: endoscopic response (≥50% decrease) and remission, co-primary with clinical remission; UC: endoscopic remission (Mayo ES 0 or 1, excluding friability), endoscopic response (decrease ≥1), histologic-endoscopic mucosal healing |

## Check notes (15 Dec 2026)

- 29 Dec 2026: v3 sections added (Why this example, steps table, variants, What is fixed). They use only facts already in this document; no new sources.

- CDISC facts: checked against cdisc-for-all (SDTM CT 2026-09-25, COSMoS package 2026-11-02). All match, including no SES-CD or Mayo endoscopic BCs in package 2026-11-02. Added with the reframe: no CT term for the Mayo endoscopic subscore, sigmoidoscopy or Geboes; RUTGEERTS SCORE (C191039), GHAS SCORE (C178033), RHI SCORE (C178034) found.
- Rechecked 15 Dec 2026 with the cdisc-for-all text search (release ct-2026-09-25_cosmos-r19.4, SDTM CT carried in full): SES-CD V1 has 31 test codes (C176051); before, only the category term was in scope. Still no BC for SES-CD; Mayo endoscopic subscore, sigmoidoscopy, ileocolonoscopy and Geboes still not found. Rutgeerts has a BC (C191153) and an RS Dataset Specialization (RUTG0101).
- Reframe facts double-checked 15 Dec 2026: CT terms and codelists (SES-CD V1 and RUTGEERTS SCORE in Category of Clinical Classification C118971; GHAS SCORE and RHI SCORE in Microscopic Findings Test Details C125922); NCIt definition of RUTGEERTS SCORE ("postoperative disease recurrence in patients that have undergone ileocecal resection"); no Mayo, sigmoidoscopy or Geboes term (Geboes appears only as an author name in citations). J1P-MC-KFAH quotes checked against the page image of section 8.1; "Endoscopic response" and "mucosal healing" labels corrected; the sigmoidoscopy footnote is on the colon biopsy row.
- soa-tables-collections: J1P-MC-KFAH (NCT04677179) schedule (screening ≤14 days before randomisation, weeks 12, 26, 52, ETV), entry rule, video and central reading, pregnancy at ETV and medicine windows confirmed; quotes added. New: sigmoidoscopy recommended over colonoscopy.
- Checked TRUE: FDA Crohn's draft April 2022 (co-primary endpoints, SES-CD ≥6 or ≥4 ileal, CDAI ≥220); SES-CD table PMC10726957 (item definitions, severity bands); 2 + 1 paradigm PMC4760065; reading paradigms PMC10821708 (site plus central or two central readers, effect on reliability and effect size, blinding to visit); PMC7815632 (more than one reader is current practice).
- Corrected: "both discourage the CDAI alone" replaced by FDA's own words; "readers may know which video is from screening" removed (not in the sources).
- ClinicalTrials.gov, checked 15 Dec 2026 (full text on Kerstin's machine), all TRUE: NCT02891226 SAP (sum over segments); NCT03627091 ("range from 0 to 56", unscheduled colonoscopy for treatment failure); NCT03559517 ("stenosis scores cannot exceed a total of 11", central reading); NCT03926130 (≥50% reduction as co-primary; adolescent addendum); NCT05470985 (remission "SES-CD ≤ 2 or SES-CD ≤ 4 points and with no SES-CD subscore > 1 point"); NCT03464097 ("has not yet been validated", 25% to 50%); NCT02240121 (bias or variability quote, in the amendment summary); NCT03733314 (video, eligibility on central review); NCT02394028 ("Both FDA and EMA in its new guideline discouraged the use of CDAI as primary endpoint"). NCT02407236 is an ulcerative colitis study (Mayo subscore), now labelled so.
- Not rechecked: EMA 2018 guideline (download refused, rate limit), the Nat Rev Gastroenterol Hepatol supplement, and the CDISC Crohn's Disease TAUG.

## Sources

- [FDA draft guidance: Crohn's Disease – Developing Drugs for Treatment (April 2022)](https://fda.gov/media/158001/download) and [RAPS summary](https://www.raps.org/resource/fda-offers-guidance-on-drug-development-for-ulcera.html) – co-primary endpoints
- [Regulatory trial populations for CD and UC (Nat Rev Gastroenterol Hepatol 2024, supplementary table 1)](https://media.springernature.com/original/springer-static/esm/art%3A10.1038%2Fs41575-024-00989-y/MediaObjects/41575_2024_989_MOESM1_ESM.pdf) – CDAI ≥220 and SES-CD ≥6 (≥4 isolated ileal)
- [SES-CD table (PMC10726957)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10726957/table/t0002) – components, severity bands
- Protocols on ClinicalTrials.gov: [NCT02891226 SAP](https://cdn.clinicaltrials.gov/large-docs/26/NCT02891226/SAP_001.pdf) (SES-CD algorithm), [NCT03627091](https://cdn.clinicaltrials.gov/large-docs/91/NCT03627091/Prot_000.pdf) (0–56 range, unscheduled endoscopy), [NCT03559517](https://cdn.clinicaltrials.gov/large-docs/17/NCT03559517/Prot_000.pdf) (narrowing cap 11, central reading), [NCT03926130](https://cdn.clinicaltrials.gov/large-docs/30/NCT03926130/Prot_001.pdf) (50% response as co-primary), [NCT05470985](https://cdn.clinicaltrials.gov/large-docs/85/NCT05470985/Prot_SAP_000.pdf) (remission definition), [NCT03464097](https://cdn.clinicaltrials.gov/large-docs/97/NCT03464097/Prot_SAP_000.pdf) (response not validated), [NCT02240121](https://cdn.clinicaltrials.gov/large-docs/21/NCT02240121/Prot_001.pdf) (blinded central reading), [NCT03733314](https://cdn.clinicaltrials.gov/large-docs/14/NCT03733314/Prot_000.pdf) (video, eligibility by central review), [NCT02394028](https://cdn.clinicaltrials.gov/large-docs/28/NCT02394028/Prot_000.pdf) (FDA and EMA on CDAI), [NCT02407236 SAP](https://cdn.clinicaltrials.gov/large-docs/36/NCT02407236/SAP_001.pdf) (ulcerative colitis, Mayo subscore: local + central + adjudicator)
- [Endoscopy and central reading in IBD trials (PMC7815632)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7815632) and [Alternative reading paradigms in UC (PMC10821708)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10821708/) – reader paradigms, effect on reliability
- [The 2 + 1 paradigm for central reading (PMC4760065)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4760065) – consensus and still-image approaches
- [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/) – SES-CD V1 category term, Endoscopic Procedure BC
- [CDISC Jira BCD-91](https://jira.cdisc.org/browse/BCD-91) – instrument membership
- [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) – J1P-MC-KFAH (NCT04677179), ulcerative colitis: endoscopy schedule and activity details
