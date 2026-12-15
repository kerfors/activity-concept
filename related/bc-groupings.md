# Sets of BCs in CDISC 360i and USDM tools

Status: draft · 15 Dec 2026

Others also see the need for sets of BCs. Their word is "groupings"; it is used here only when quoting them. This note collects what was presented at PHUSE EU Connect 2026 (Glasgow, November 2026) and says where it meets the Activity Concept.

## What was presented

**CDISC 360i Phase 2** (DS01, Peter Van Reusel, CDISC):

- From the Phase 1 design work: "Concept groupings needed for usability" (p4).
- Study design workstream (p8): "BC groupings developed and tested" (successes); "Groupings and CRF specializations not yet published in the Library" (challenges); "Terminology and groupings published in the Library" (planning for Phase 3).
- Data Transfer Agreement workstream (p10): "Maturation of BC groupings for labs, oncology imaging and ECG".

**Walking the BC Journey** (DS09, Rhonda Facile and Berber Snoeijer, ClinLine):

- In USDM the chain is Activity → Procedure → BiomedicalConcept Category → BiomedicalConcept (slide 15).
- The study configuration is set on the BC properties: `isEnabled`, `isRequired` and permitted ResponseCode values (slide 7), for example Position = Supine, Specimen = Serum, Fasting = Yes (slide 16).
- The open-source tool [BC2USDM](https://github.com/ClinLine/BC2USDM) takes BCs from the CDISC Library, enables properties and responses, and lets the user "Name the repository subset or BC grouping", exported in USDM format for reuse across studies (slide 11).
- "Each time a Biomedical Concept is instantiated, the assessment needs to be performed according to the prespecified configuration" (slide 13).

**Analysis Concepts app** (code, not a talk): shows the BCs under the USDM Activity that references them. See [analysis-concepts.md](analysis-concepts.md), point 1.

## Where this meets the Activity Concept

Our reading, not their text:

1. **The need is shared.** CDISC 360i found it in practice, and plans to publish the sets of BCs in the Library.
2. **The sets of BCs sit in other places.** In the CDISC Library, in a sponsor's metadata repository (BC2USDM), or in a USDM BC Category inside one study. None of them is a defined Activity with its own identity.
3. **The configuration is per study and per BC.** Supine, fasting and serum are set on BC properties each time. Which of these the protocol fixes for the Activity, and why, is what the examples in this repository show ("how it was done").
4. **The Activity is the link.** DS09 shows the Activity at the top of the chain. The Activity Concept would give that top a definition that holds across studies.

## Sources

- PHUSE EU Connect 2026 papers and slides, see [sources/phuse-eu-2026.md](../sources/phuse-eu-2026.md).
