# <Example> – what it is and why clinical trials <measure / do / use> it

Status: review · <date>

> Template v3 (28 Dec 2026), from the lessons of the MMTT example. Changes against v2: a steps table, variants and the rule that picks them, "What is fixed, and what each study sets", a "Why this example" line, user guides in the standards table, and two findings rows. Update 30 Dec 2026: a "What is observed" line, a Public ontologies row in the standards table, and membership and sameness for instruments. Update 31 Dec 2026, from the review across the first seven examples: inner rules named by kind and kept in one place, what ties the set and whether context is built into a code, and a narrower instrument row. Sections marked optional can be left out. Aim for about 2,000 words. Do not repeat the README's argument (why an Activity needs its own identity) or the Path 1 intro; say only what this example adds. Full check notes go to sources/, with a short note and a link here.

## In one minute

What the Activity is, in plain words, and why trials do it: the decisions it drives and the evidence it gives.

**Why this example:** one or two sentences, leading with the finding.

## What <example> is

| Step | What is done | Yields |
| --- | --- | --- |
| 1. … | | BCs, a flag, or none |

Leave the table out for a single-step Activity. Then short background, enough to follow the rest.

**What is observed:** one sentence on the clinical reality the Activity observes (for example glucose regulation, walking capacity), apart from what it records. This is also what Path 1 and Path 2 use.

## How to read the number

Optional. Units, ranges, what a change means.

## The activity: what is done, and when

How the Activity appears in SoA rows and at which visits. Protocol examples from soa-tables-collections first, with protocol id and the row text as printed. Say "not found" where none of its protocols has the Activity, then use public protocols read in full.

Variants and the rule that picks them: a study table when studies differ (study, variant, when, rule). An inner rule of the Activity goes here, not under Path 1. Name its kind: repeat and select, rule over readers, choice of variant, change to the schedule, or scoring owned by the instrument. A change to the schedule triggered by a participant event (for example a diagnosis) goes under Path 1, with a pointer from here. Inner rules cover only what happens inside the Activity: which variant, which repeat, which reader, and scoring fixed by the instrument owner. A value the study or analysis derives from the results (an AUC, a responder status, a change from baseline) is not an inner rule; name it under Path 2 as derived outside the Activity, without how it is derived.

## The procedure: what it asks of patient and site

What the Activity takes at the patient, the site and central services. When the steps table holds the steps, no Patient / Site table: one or two sentences on burden and cost.

### Procedure in the standards

Table: NCIt, SDTM CT, COSMoS, CDISC user guide, Public ontologies, Missing. Public ontologies: the act as found in OBI, MAxO and SNOMED CT (BioPortal, by label, with the date of the check), or "not found".

## What is captured: <example> in CDISC standards

SDTM CT terms, COSMoS BCs and Dataset Specializations, from cdisc-for-all or CDISC. Say "not found" where something is missing. "What to watch for" as bullets.

### The set and its BCs

Member of the set, in CDISC, where, and which step it comes from.

Then say what ties the set in the standards (none, a codelist, a user guide example, or other), and whether Activity context is built into a code or a specialization (for example the minute in a test code, or a lab specialization made for one test), or not built in.

For an Activity with an instrument or questionnaire, name two relations apart: membership (an item or score BC belongs to the instrument BC) and sameness (the same item in other instruments or versions). Say how CDISC holds each, or "not found".

## Path 1 – decisions

Eligibility, stratification, rescue, worsening, safety stop: where a result decides something about a participant. A change to the schedule triggered by a participant event (for example a test omitted after a diagnosis) goes here too.

## Path 2 – evidence

The Activity as endpoint. Name a derived value (an AUC, a responder status) as derived outside the Activity; how it is derived belongs to the analysis, not here.

## What is fixed, and what each study sets

Our reading. Table: step or aspect | common to the sources (guideline or common practice, with its version) | set by each study.

## Other design considerations

Optional.

## What <example> does not tell you

Optional.

## What this example shows

One short paragraph, then the findings table, with the rows listed in [findings.md](../findings.md): In the SoA; Steps, what they ask and what they yield; Procedure in the standards; Missing in the standards; Fixed, and set by the study; Set of BCs; Instrument and versions; How it was done: timing and selection; Across domains; Path 1 – decisions; Path 2 – evidence. Mark our reading as ours.

## Check notes (<date>)

## Sources
