# Mid-level ontologies and the Activity Concept

Status: draft · 30 Dec 2026

Which public ontologies cover what an Activity Concept needs, and where the gap is. Our reading, checked on 30 Dec 2026 against the sources listed at the end.

## Reuse is not the same as foundation

A foundation is the structure a model is built from. Reuse only borrows terms. An Activity Concept can reuse terms from many ontologies (an assay from OBI, a disease name from MONDO). The question here is whether any of them gives the structure: steps, options, timing, inner rules, and the link to what is recorded.

## Three aspects to keep apart

The [Ontology for General Medical Science (OGMS)](https://github.com/OGMS/ogms) was built to separate the observing, the observation result and what is observed, and disease from diagnosis. The figure in [Toward an Ontological Treatment of Disease and Diagnosis](http://ontology.buffalo.edu/medo/Disease_and_Diagnosis.pdf), the paper OGMS is based on, labels them "what we treat", "what we observe" and "what we record".

| Aspect | In this repository | Covered by |
| --- | --- | --- |
| The observing (the act) | the Activity Concept | detailed acts: OBI, MAxO, NCIt, SNOMED CT as terms; steps, options and inner rules: no ontology found |
| The result (the record) | the BCs, and what is recorded | record models, not ontologies: CDISC OC Recording Model (draft), openEHR Entry model, FHIR |
| What is observed (clinical reality) | not modelled here | OGMS, with MONDO and HPO as term sources |

## The ontologies checked

| Ontology | Level | What it gives an Activity Concept | Git activity in 2026 |
| --- | --- | --- | --- |
| [BFO](https://github.com/BFO-ontology/BFO-2020) | upper | process, object, role, part-of | 5 commits, 2 authors |
| [COB](https://github.com/OBOFoundry/COB) | core | shared core that OBI, MAxO and OGMS import | 6 commits, 2 authors |
| [OGMS](https://github.com/OGMS/ogms) | mid-level | disease, disorder, disease course, diagnosis; clinical finding and laboratory finding (as data items); a few acts (clinical history taking, clinical laboratory test) | 20 commits, one main maintainer |
| [OBI](https://github.com/obi-ontology/obi) | domain | assays, specimens, investigation roles; glucose tolerance test (OBI_0000721) | 162 commits, 6 authors |
| [MAxO](https://github.com/monarch-initiative/MAxO) | domain | medical actions; glucose tolerance test (MAXO_0000858), colonoscopy (MAXO_0001184) | 43 commits, 7 authors |
| [SULO](https://github.com/AIDAVA-DEV/sulo) | upper, simplified | 17 classes for health data; process with participant, part, precedes, time; no plan | 24 commits, nearly all one author |

Term spot checks were done on BioPortal by label. The six minute walk test is in neither OBI nor MAxO; it is only in NCIt (C115789, C225098) and SNOMED CT (procedure 252478000). So the act is spread out: some tests are in two ontologies, some in none.

## What OGMS does and does not cover

OGMS is "an ontology of entities involved in a clinical encounter". It is maintained again since mid-2025, after a dormant period, with public [monthly meeting notes](https://docs.google.com/document/d/1dQiudvKkdd7-_dDUqXfjsPubfB1zlWzgCwZ2LHqYPo8/edit). Its 2026 coverage review names medical procedures and medical devices as gaps, but turns down most detailed procedures as "too granular", and leaves assays to OBI. Its new classes in 2026 ("patient-reported outcome", "healthcare outcome report") sit under IAO data item, on the record side.

## Where the gap is

None of the ontologies checked has steps, variants, selection rules, repeats or timing relative to a time-zero step. FHIR PlanDefinition has most of these as structure (sub-actions, selectionBehavior, relatedAction offsets, conditions), but it is an exchange format, not an ontology. This is the layer the Activity Concept describes: the act, between what OGMS says is observed and what the record models say is recorded.

## Communities

- **CTSOC**, the Clinical and Translational Science Ontology Consortium, started in 2025 for the NIH CTSA hubs. It hosts OGMS and OBI work. Its [2026 annual meeting](https://ctsontologyconsortium.org/meetings/2026-annual-meeting.html) had a session on common data elements. One talk found the same item duplicated across instruments in the NIH CDE Repository, because the instrument name is part of the item text ([Diller](https://youtu.be/6kAxZ6PpOug)). This is the sameness problem in [fact-o.md](../examples/fact-o.md).
- **Pistoia Alliance** delivered a [Clinical Operations Ontology](https://pistoiaalliance.org/project/clinical-operations-ontology/) built on USDM 2.0, TransCelerate DDF and SNOMED CT, and has [evaluated BFO](https://ceur-ws.org/Vol-3882/fomi-3.pdf) as a top level for its ontologies (on IDMP-O).

## Not checked

- The latest OBI, MAxO and OGMS releases, and the parents of the spot-check hits.
- OBI's and MAxO's own plans for procedures with steps.

## Sources

- OGMS: [repository](https://github.com/OGMS/ogms) (commit a8fb49f), [paper](http://ontology.buffalo.edu/medo/Disease_and_Diagnosis.pdf), [meeting notes](https://docs.google.com/document/d/1dQiudvKkdd7-_dDUqXfjsPubfB1zlWzgCwZ2LHqYPo8/edit), [Diller, OGMS talk, CTSOC kickoff 2025](https://www.youtube.com/watch?v=xbCa9WBKDYc)
- [SULO paper](https://ceur-ws.org/Vol-4176/foust-7.pdf), JOWO/FOIS 2025
- [FHIR R5 PlanDefinition](https://hl7.org/fhir/R5/plandefinition-definitions.html)
- [BioPortal](https://bioportal.bioontology.org/), searched 30 Dec 2026
- Commit counts: public git repositories, 1 Jan to 30 Dec 2026
