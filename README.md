# Activity Concept

Why a clinical trial Activity needs its own identity and definition, shown through a collection of worked examples.

## The idea

A Schedule of Activities (SoA) row names an Activity: "Vital signs", "12-lead ECG (triplicate)", "PK sample", "ADAS-Cog". In the standards, what is captured is defined as Biomedical Concepts (BCs), each standing alone. What the Activity itself is, is not defined.

The Activity Concept is that unit: what is done with the patient, at the site and by central services, together with the set of BCs it yields. It needs its own identity and definition, so it can be designed, reused and exchanged as one unit.

### Two paths from one Activity

A result from an Activity is used in two ways, and each example follows both:

- **Path 1 – decisions:** the result feeds a rule that decides something about a participant: who may enter, which stratum, when to rescue, when someone has worsened, when to stop. The decision is recorded; the rule and the values behind it often are not.
- **Path 2 – evidence:** the result becomes an endpoint, the evidence the trial is run for.

Both paths start from the same Activity, and both depend on how it was done: the timing, the repeats, the selection rule (best of two, mean of three), the readers. These belong to the Activity, not to the BCs it yields.

This repository does not propose a model. It collects the context and the reasoning for the need, one example at a time.

### How each example is written

Each example follows the same [template](examples/_template.md): what the Activity is, its steps and what it observes, when it is done, what it asks of patient, site and central services, what is captured in CDISC standards and the set of BCs, then Path 1 and Path 2, and what a guideline or common practice fixes and what each study sets. It ends with what the example shows, as its own findings table, and check notes on the sources. [findings.md](findings.md) lists the tables and their rows.

USDM has a Procedure class, but it holds only a name, a type and a code. This is the same for every example, so new examples do not repeat it (the first five still show it as a row).

## The examples

10 to 15 examples, seven so far, of three kinds:

- **Very common**: in almost every protocol (for example blood pressure, weight and height).
- **Basic-looking, but complex**: simple in the SoA, complex when examined (for example the 6-minute walk test, 12-lead ECG in triplicate).
- **Real but rarer**: used in fewer studies, but showing something the common ones do not (for example ADAS-Cog).

See [examples/](examples/) for the list and status, and [findings.md](findings.md) for what the examples show across each other.

## Sources and rules

- Protocol examples come first from [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/). Where none of its protocols has the Activity, the example says "not found" there and uses public protocols read in full, for example from ClinicalTrials.gov.
- CDISC facts come only from [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/) or from CDISC. Where something is not there, the document says "not found".
- Only real, public data. Nothing is simulated or made up.
- Source checks with commits and dates are kept in [sources/](sources/).

## Related work

- [Activity Concept and Analysis Concepts](related/analysis-concepts.md): how this work relates to the CDISC Analysis Concepts (AC/DC) work.
- [Sets of BCs in CDISC 360i and USDM tools](related/bc-groupings.md): what 360i and ClinLine presented at PHUSE EU Connect 2026.
- [Activity Concept and USDM timelines](related/usdm-timelines.md): which parts USDM profile (sub-)timelines cover.
- [Activity Concept and the OpenStudyBuilder Activity Concept](related/openstudybuilder.md): same name, different level; where they meet.
- [Mid-level ontologies and the Activity Concept](related/mid-level-ontologies.md): what OGMS, OBI, MAxO and others cover, and the gap the Activity Concept sits in.
- [soa-tables-collections](https://github.com/kerfors/soa-tables-collections): SoA Activities and their details, from public protocols.
- [cdisc-for-all](https://github.com/kerfors/cdisc-for-all): CDISC and NCIt content as published, linked.

## License

Content: CC-BY-4.0 ([LICENSE-CONTENT](LICENSE-CONTENT)). Code: MIT ([LICENSE](LICENSE)).
