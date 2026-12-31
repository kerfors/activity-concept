# FACT-O – what it is and why clinical trials use it

Status: review · 29 Dec 2026

## In one minute

FACT-O (Functional Assessment of Cancer Therapy – Ovarian) is a patient questionnaire on health-related quality of life (HRQoL) in ovarian cancer. The patient answers each item for the past 7 days on a 0 to 4 scale. The answers are scored into subscales, a total and a Trial Outcome Index (TOI). In NCT03402841 the TOI is a secondary endpoint (**evidence**). No result drives a **decision** about a participant.

**Why this example:** the FACT-O item "I have a lack of energy" already has 31 different test codes and NCIt codes in SDTM CT, one per FACIT instrument, with nothing that links them. FACT-O itself has none: NCIt has the instrument (C64712, since 2007), but SDTM CT 2026-09-25 has no FACT-O codelist and COSMoS Package 20 has no FACIT BC. LOINC has one code for the same question (70405-6, FACIT item GP1). In the same SoA row, EQ-5D-5L has a codelist, BCs and Dataset Specializations. Our reading: for questionnaires, CDISC builds the instrument into the identity of each item, so the same question gets a new code in every instrument, and an instrument that is not yet coded has nothing at all.

## What FACT-O is

FACIT: version 4, 39 items, past 7 days, five subscales (Physical, Social/Family, Emotional and Functional Well-Being, and an Ovarian Cancer subscale). The first four are the FACT-G subscales (SDTM CT has the same four subscale scores for FACT-G V4). NCT03402841 scores it as below.

| Step | What is done | Yields |
| --- | --- | --- |
| 1. Timing | "prior to dosing at baseline", then at clinic visits | none |
| 2. Self-report | patient completes it; "No proxy reporting will be permitted"; 7-day recall | an answer per item |
| 3. Missing | "The reason for any missing assessment will be collected in the CRF." | a reason |
| 4. Reverse items | negatively stated items reversed ("subtracting the response from '4'") | none (a derivation) |
| 5. Subscales | sum per subscale; prorated when less than 50% of items are missing, else missing | five subscale scores |
| 6. TOI and total | TOI = physical (7 items) + functional (7) + ovarian subscale (11), 0–100; FACT-O 0–152 | TOI, total |
| 7. Change | change from baseline in TOI per visit; 10-point deterioration | responder flags |

**What is observed:** the patient's own view of health-related quality of life in ovarian cancer over the past 7 days.

Steps 4 to 7 are derivations, but they come from the instrument's own scoring rules ("FACIT Administration and Scoring Guidelines", "FACT-O Scoring Manual"), not from the study.

The protocol's list of reversed items is "GP1-7, GE1, GE3-6, O1-3, C2, and B5". These are FACIT's own item codes. Our reading: GP and GE are FACT-G items, O are ovarian items, and C2 and B5 carry the prefixes of FACT-C (colorectal) and FACT-B (breast), so the ovarian subscale reuses items from other FACIT instruments, under their FACIT codes. The R package FACTscorer (third-party, not FACIT) lists the 11 ovarian subscale items as O1, C2, C3, O2, B5, C6, C7, BMT5, B9, O3, BL4.

## The activity: what is done, and when

In [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/), FACT-O is in one of the 45 protocols, NCT03402841 (AstraZeneca D0816C00020, OPINION, olaparib maintenance in platinum-sensitive relapsed ovarian cancer, protocol v3.0, 26 Oct 2018). One other FACIT instrument is there: FOSI in NCT01847274 (TESARO PR-30-5011-C v8). EQ-5D is in the SoA rows of seven protocols.

NCT03402841, Table 2, one row as printed: **"FACT-O and EQ-5D-5L questionnaires"**, X at Visit 2 (Day 1), Visit 3 (Day 29), Visit 4 and subsequent tumour assessment visits, study treatment discontinued, and follow up 30 days after last dose. Not at the safety-only visits and not in long-term follow up. Section 5.3.1: "The timing of assessments coincide with other clinical assessments (when the patient will be attending clinic) in order to minimise patient burden". Section 5.3.2: "The EQ-5D-5L questionnaire will be administered at the same time points as the FACT-O".

**One row, two Activities.** The row holds two instruments with different recall (FACT-O 7 days, EQ-5D-5L "today"), different scoring and different endpoints. They share a schedule, not a definition. The same bundling is in NCT01847274 ("FOSI, EQ-5D-5L, neuropathy questionnaire") and NCT02107703 ("BPI, EORTC QLQ-C30, EORTC BR23, EQ-5D 5L").

| Study | Instrument | When | Rule |
| --- | --- | --- | --- |
| NCT03402841 | FACT-O v4 + EQ-5D-5L | Day 1 before dosing, Day 29, every tumour assessment visit until progression, discontinuation, 30-day follow-up | no proxy; reason for missing collected |
| NCT01847274 | FOSI (8 items) + EQ-5D-5L + neuropathy questionnaire | "every 8 weeks through the first year, then every 12 weeks thereafter" | "PROs may be completed remotely" |

## The procedure: what it asks of patient and site

The patient fills in the questionnaire at the visit, before dosing on Day 1. The site gives it, checks it is done, and records a reason when it is not. Mode (paper or electronic) is not stated in the NCT03402841 protocol.

### Procedure in the standards

| Where | What it holds |
| --- | --- |
| NCIt | C64712 "FACT-O Questionnaire" (parent C91105, Clinical or Research Assessment Questionnaire), defined as "A subscale complement to the FACT-G"; no version; in no CDISC subset |
| SDTM CT | no FACT-O codelist and no FACT-O QSCAT term; FACT-G V4 (C127369) and FOSI (C129109) exist |
| COSMoS | no FACIT BC of any kind; EQ-5D-5L has an instrument BC (C102117) and six item BCs |
| CDISC user guide | not checked |
| Public ontologies | OBI: not found; MAxO: not found; SNOMED CT: not found by label (FACT-Br exists as assessment scale, 868183002). BioPortal, by label, 30 Dec 2026 |
| Missing | the instrument, its version, recall period, scoring rules, TOI |

## What is captured: FACT-O in CDISC standards

**FACT-G, the core, has a codelist.** C127354 (FACT-G Version 4 Test Code) has 32 terms: 27 items (FAC00101 to FAC00127), four subscale scores and a total score (FAC00128 to FAC00132). Seven other FACT instruments have a TOI score term (FACT-B, FACT-C, FACT-HEP, FACT-BL, FACT-M, FACIT-F, FAACT). FACT-O does not.

**The ovarian subscale has nothing.** Our reading: a sponsor could record the 27 core items under FACT-G codes, but the 11 ovarian items, the ovarian subscale score and the TOI have no CDISC term.

**The same question, 31 codes.** SPARQL on cdisc-for-all (SDTM CT 2026-09-25): 31 QS test-code codelists each hold "I have a lack of energy" under their own code and NCIt concept, for example FAC00101/C127421 (FACT-G), FAC00501/C129188 (FACT-B), FAC04901/C129225 (FOSI), FAC07101/C129111 (FACIT-F), FSIL0358/C183975 (FACIT Searchable Item Library). No synonym carries the FACIT code GP1. FACT-O includes this question (GP1, reversed in the protocol's list); a FACT-O codelist made the same way would add a 32nd code. One FACIT item, GP5, even has a codelist of its own (C199493).

**LOINC keeps one identity.** LOINC 70405-6 "I have a lack of energy in the past 7 days [FACIT]", survey question ID GP1, answer list LL5215-0 (Not at all 0 to Very much 4), member of six FACIT panels. The 7-day recall is part of the LOINC code (time 7D); the CDISC definitions do not carry it (FAC00101: "Functional Assessment of Cancer Therapy-General Version 4 - Physical Well-Being: I have a lack of energy.").

**EQ-5D-5L, same row, fully built.** Codelist C101817 (six terms: five dimensions and EQ VAS), item BCs C102067 to C102072 under C101875, instrument BC C102117, and six QS Dataset Specializations (EQ5D0201 to EQ5D0206, package 2026-05-26) with QSCAT "EQ-5D-5L" and QSEVINTX "TODAY". The EQ-5D index score, used for the endpoint, has no term: it comes from a value set ("the base case will be the UK valuation set", with a crosswalk to EQ-5D-3L where no 5L set exists).

What to watch for:

- **NCIt has an instrument-free question, CDISC does not use it.** C119698 "Have Swelling in Stomach Area Question" (caDSR synonym from FACT-O) is in the C64712 subset. The CDISC FOSI item for the same text, C129229 (FAC04905), has the parent C129103 FOSI Questionnaire Question and no link to C119698.
- **NCIt and FACIT describe FACT-O differently:** NCIt as "a subscale complement to the FACT-G", FACIT as 39 items with five subscales.
- **The protocol's total.** Page 70 gives the total FACT-O as "the sum of the individual subscale scores: physical well-being (PWB), social well-being (SWB), emotional well being (EWB) and functional well-being (FWB)", without the ovarian subscale, but gives the range 0–152. FACTscorer's total is PWB+SWB+EWB+FWB+OCS.
- **A slip in another protocol.** NCT01847274 says the EQ-5D-5L domains are "scored on a Likert-type scale with scores ranging from 1 to 3"; COSMoS EQ5D0201 has 1 to 5.

### The set and its BCs

For FACT-O: not found; no BC exists. For EQ-5D-5L: six item BCs under C101875, and C102117 for the instrument. In the hierarchy the item BCs sit under C101875, not under the instrument BC C102117; the instrument is named in their bc_categories and as the QSCAT value (C102117) of the specializations (see BCD-91). Our reading: a FACT-O set would need item BCs, five subscale scores, total and TOI, and the knowledge that some of its items are the same questions as in FACT-G, FACT-B, FACT-C and others.

Membership: in CDISC, each FACIT item code is coded inside its instrument's codelist. Sameness: the same item ("I have a lack of energy", FACIT GP1) has 31 CDISC codes and one LOINC code (70405-6); nothing in CDISC links them.

## Path 1 – decisions

Not found in NCT03402841. No eligibility, stratification or stopping rule uses FACT-O or EQ-5D-5L.

## Path 2 – evidence

| Study | Endpoint | Rule |
| --- | --- | --- |
| NCT03402841 | secondary: "Proportion of patients with any improvement from baseline in TOI score at any point during the treatment period" | exact 95% CI |
| NCT03402841 | secondary: "Proportion of patients with a 10 point deterioration from baseline in TOI score at any point during the treatment period" | "the 10-point minimum clinically important difference will be applied only to deterioration" (added in v3.0) |
| NCT03402841 | exploratory: other FACT-O subscales | – |
| NCT03402841 | exploratory: "EQ-5D index score and the EQ-VAS score including the change from baseline for both scores" | UK value set; 5L to 3L crosswalk |
| NCT01847274 | secondary: "Observed changes from baseline" in FOSI and EQ-5D-5L | – |

The PRO analysis set is "patients with at least a baseline and one other post-baseline assessment (excluding end of treatment and 30-day follow up assessments)".

## What is fixed, and what each study sets

Our reading:

| | Common to the sources (FACIT, FACT-O v4) | Set by each study |
| --- | --- | --- |
| Instrument | 39 items, five subscales, item codes such as GP1 | which instrument: FACT-O, FOSI or another; which version |
| Answering | past 7 days, five-point scale | proxy allowed or not; site or remote; mode |
| Scoring | reversed items, proration below 50% missing, subscales, total, TOI | – |
| Timing | – | visits; before dosing; with which other instruments |
| Endpoint | – | which score (TOI); responder definitions; MID (10 points, only for deterioration); analysis set |

## What this example shows

FACT-O is an Activity whose definition sits with its owner, FACIT: items, recall, scale, scoring and the TOI are fixed by the instrument; the study picks the instrument, the visits, proxy rules and the responder definition. CDISC has none of it for FACT-O, while the co-scheduled EQ-5D-5L has a codelist, BCs and specializations. Our reading: where CDISC does code a FACIT instrument, it codes membership into each item's identity, so sameness of a question across instruments is lost (31 codes for GP1). FACIT and LOINC keep one item identity and list its instruments. An Activity Concept for a questionnaire needs both relations: the item belongs to this instrument, and it is the same item as in the others.

| Finding | FACT-O |
| --- | --- |
| **The Activity** | |
| In the SoA (45 protocols in soa-tables-collections) | one protocol (NCT03402841), in a combined row "FACT-O and EQ-5D-5L questionnaires"; FOSI in NCT01847274, also combined |
| Steps, what they ask and what they yield | self-report before dosing, 7-day recall, no proxy, reason if missing; reversal, proration, subscales, TOI, change; only the items yield data, the rest is the instrument's own scoring |
| Procedure in the standards | NCIt C64712 only, no version, no CDISC subset; no SDTM CT codelist; no COSMoS BC; not found in OBI, MAxO or SNOMED CT |
| Missing in the standards | the whole instrument: items, ovarian subscale, TOI, recall, scoring rules |
| Fixed, and set by the study | fixed by FACIT v4: items, 7-day recall, scale, scoring, TOI; set by the study: instrument, visits, no proxy, missing reason, responder definitions, MID only for deterioration |
| **What is captured** | |
| Set of BCs | not found for FACT-O; EQ-5D-5L has six item BCs and an instrument BC in the same SoA row |
| Instrument and versions | NCIt has no FACT-O version; FACIT item codes (GP1, C2, B5) show items reused across instruments; CDISC gives "lack of energy" 31 codes, LOINC one (70405-6) |
| How it was done: timing and selection | recall in LOINC code (7D) and in EQ-5D-5L specializations (QSEVINTX "TODAY"); no FACT-O equivalent; proration rule in the protocol |
| Across domains | QS (the FACIT codelists and EQ-5D-5L specializations are QS) |
| **The two paths** | |
| Path 1 – decisions | not found |
| Path 2 – evidence | TOI responder proportions (improvement, 10-point deterioration); EQ-5D index and VAS exploratory |

## Check notes (29 Dec 2026)

- soa-tables-collections 618e4fa: SoA rows of the 45 protocols searched for FACT, FACIT, FOSI, EQ-5D and PRO names; activity details searched for FACT and FOSI.
- NCT03402841 protocol v3.0 read in full (112-page PDF, sha256 9154b30f…, same file as the collection); quotes checked against the text, SoA against the page image (p42). SAP not read. NCT01847274: quotes from the collection's activity details only, protocol not read in full.
- SDTM CT 2026-09-25 and COSMoS Package 20 via cdisc-for-all 27fd0f1 (MCP and xlsx); the 18 Dec facts, checked then on Package 19, rechecked: 31 codes hold, still no FACIT BC.
- NCIt 26.11e via the EVS REST API (C64712, C119698, C129229). LOINC 70405-6 read on loinc.org; LOINC search for a FACT-O panel needs a login, not checked. FACIT FACT-O page read. FACTscorer is third-party code.

## Sources

- [NCT03402841 on ClinicalTrials.gov](https://clinicaltrials.gov/study/NCT03402841); protocol in [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/)
- [NCT01847274 on ClinicalTrials.gov](https://clinicaltrials.gov/study/NCT01847274)
- [FACIT: FACT-O](https://www.facit.org/measures/FACT-O)
- [FACTscorer, scoreFACT_O](https://rdrr.io/github/raybaser/FACTscorer/src/R/ca-scoreFACT_O.R) (third-party)
- [LOINC 70405-6](https://loinc.org/70405-6)
- [NCI EVS C64712](https://evsexplore.semantics.cancer.gov/evsexplore/concept/ncit/C64712)
- [COSMoS](https://github.com/cdisc-org/COSMoS); [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/); [BCD-91](https://jira.cdisc.org/browse/BCD-91)
