# Activity Concept and Analysis Concepts

Status: draft · 15 Dec 2026 (updated same day: OC facets, PHUSE EU 2026)

CDISC works on Analysis Concepts as part of CDISC 360i. This note says how the Activity Concept work relates to that work. Our view: the two run in parallel and meet at the BCs. Analysis Concepts work downstream, from the data to the results. The Activity Concept works upstream, from the study design to what is done with the patient and the set of BCs it yields.

## What Analysis Concepts are (as published)

From the [Analysis Concepts repository](https://github.com/cdisc-org/analysis-concepts) (README, latest commit 24 Nov 2026):

- "The main purpose of the Analysis Concepts project is to define and model concepts representing the derivation and analysis of data to support end-to-end automation and the CDISC 360i project."
- The AC/DC framework "separates *what* needs to be analyzed from *how* it is computed".
- Three kinds of concept: Observation Concepts ("the atomic unit of clinical data"), Derivation Concepts ("subject-level data transformations") and Analysis Concepts ("aggregated, non-subject-level results").
- Derivation Concept categories include SequenceAggregate: PeakValue, TroughValue, AreaUnderCurve, SequenceAverage ("Aggregations over a sequence of observations").
- USDM is the upstream input. In BC pickers the app shows each BC under the USDM Activity that references it: "study author curates Activities like "ECG", "Hematology", "Chemistry", "ADAS-Cog", "Demographics"".
- BC properties are classified into Observation Concept (OC) facets: "Two files work together to classify USDM Biomedical Concept (BC) properties into OC Instance Model facets" (README, section "BC-to-OC Mapping"). The rules map property codes to facets, for example C70856 Observation Result to `Result.Value`, C62164 Body Position to `BodyPosition`, C70713 Biospecimen Type to `Specimen` (`model/shared/oc_bc_property_mapping.json`).
- At PHUSE EU Connect 2026, USDM is linked to Analysis Concepts at Objective ("answered by" an Analysis) and Endpoint ("defined by" a Derivation) (DS02, slide 7). Use in a study is "not yet modelled": "Analysis Concepts are modelled, but not yet their use in a study, as USDM does for BCs" (DS03, p14).

The model is still in development.

## Where the two meet

**1. The Activity is already used to show sets of BCs.** The Analysis Concepts app shows the BCs under the USDM Activity that references them, and the study author curates the Activity. That is the same set this repository says has no definition of its own. In the app the Activity is a display label only: the facet classification works per BC (`classifyBcProperties()` in `ac-dc-app/js/views/endpoint-spec.js`), and when several Activities reference the same BC, the first one is used (`ac-dc-app/js/utils/bc-domain-grouper.js`). Our reading: Analysis Concepts need the set of BCs an Activity yields as input. The Activity Concept would give that set an identity outside each single study.

**2. A facet says the property exists, not what the protocol fixed.** In the CDISC Pilot cache (`model/shared/bc_to_oc_instance_mapping.json`, 161 BCs) Systolic Blood Pressure appears as three BC instances, each with the same facets, `BodyPosition` included. Supine or standing is carried by the Activity; their own code comment uses SBP in "Vital Signs Supine" and "Vital Signs Standing" as the example. Our reading: when a BC is shown under the first Activity only, that difference is lost. It is part of "how it was done" (point 4).

**3. Membership and derivation are two relations.** From earlier work on instruments ([CDISC Jira BCD-91](https://jira.cdisc.org/browse/BCD-91)):

| | Membership | Derivation |
| --- | --- | --- |
| Question | Which instrument does this item or score belong to? | How is this score computed from the items? |
| Nature | A fact about the BC. Same in every study. | A rule. Scoring, missing items, imputation. Can depend on the analysis. |
| Needed by | SoA, data collection, grouping, endpoints | Analysis datasets, results |
| Natural home | The BC (COSMoS) | Analysis Concepts, possibly partly the instrument's own scoring rules |

Derivation can come with Analysis Concepts. Membership should not wait.

An outside example of the split, from a real protocol: in the argenx USDM proof of concept, STAR and CRESS are "composite scores calculated from other assessments, with no extra assessment to be done by site or patient (calculation done by statistics)" (PHUSE EU Connect 2026, ET02).

**4. The rules of "how it was done" sit between the two.** The examples show rules that are neither a fact about a BC nor only an analysis choice. The protocol fixes them for the Activity at design time, and the derivation later depends on them:

| Example | Rule in the protocol | Derivation Concept it would feed (our reading) |
| --- | --- | --- |
| [FEV1](../examples/fev1.md) | trough as the average of measurements at 23 h 15 min and 23 h 45 min after the dose; best FEV1 from acceptable blows | SequenceAverage, TroughValue |
| [6MWT](../examples/6mwt.md) | two walks, the larger distance used | PeakValue |
| [OGTT](../examples/ogtt.md) | glucose, insulin and C-peptide at 0 to 120 min; fasting and 120-minute values for classification | AreaUnderCurve; Classification |
| [Lower GI endoscopy](../examples/lower-gi-endoscopy.md) | final score over readers ("2 + 1") | not found among the published categories |

The derivation computes the value. The Activity says how many walks, blows, timepoints or readers there are, and why. Without that, the derivation has nothing to work on.

**5. Path 1 and Path 2.** Analysis Concepts focus on Path 2 (evidence: endpoints and results). Path 1 (decisions: eligibility, stratification, rescue, worsening) also uses derived values, but at the site, during the study, and often without keeping the rule with the data. Whether Analysis Concepts cover Path 1 was not found in the published material.

## Sources

- CDISC Analysis Concepts repository: [github.com/cdisc-org/analysis-concepts](https://github.com/cdisc-org/analysis-concepts), README and GETTING_STARTED (commit 5e3c170, 24 Nov 2026)
- PHUSE EU Connect 2026, Glasgow: DS02 (van Stein, Analysis Concepts), DS03 (Langendorf, eSAP), ET02 (Rogiers, argenx USDM PoC). See [sources/phuse-eu-2026.md](../sources/phuse-eu-2026.md)
- CDISC Jira [BCD-91](https://jira.cdisc.org/browse/BCD-91): instrument membership
- The example documents in this repository, for the protocol rules
