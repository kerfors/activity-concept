# Activity Concept and Analysis Concepts

Status: draft · 15 Dec 2026

CDISC works on Analysis Concepts as part of CDISC 360i. This note says how the Activity Concept work relates to that work. Our view: the two run in parallel and meet at the BCs. Analysis Concepts work downstream, from the data to the results. The Activity Concept works upstream, from the study design to what is done with the patient and the set of BCs it yields.

## What Analysis Concepts are (as published)

From the [Analysis Concepts repository](https://github.com/cdisc-org/analysis-concepts) (README, latest commit 24 Nov 2026):

- "The main purpose of the Analysis Concepts project is to define and model concepts representing the derivation and analysis of data to support end-to-end automation and the CDISC 360i project."
- The AC/DC framework "separates *what* needs to be analyzed from *how* it is computed".
- Three kinds of concept: Observation Concepts ("the atomic unit of clinical data"), Derivation Concepts ("subject-level data transformations") and Analysis Concepts ("aggregated, non-subject-level results").
- Derivation Concept categories include SequenceAggregate: PeakValue, TroughValue, AreaUnderCurve, SequenceAverage ("Aggregations over a sequence of observations").
- USDM is the upstream input. For BC pickers the app groups BCs by USDM Activity: "study author curates Activities like "ECG", "Hematology", "Chemistry", "ADAS-Cog", "Demographics"".

The model is still in development.

## Where the two meet

**1. The Activity is already used to group BCs.** The Analysis Concepts app takes the set of BCs from a USDM Activity, and the study author curates it. That is the same set this repository says has no definition of its own. Our reading: Analysis Concepts need the set of BCs an Activity yields as input. The Activity Concept would give that set an identity outside each single study.

**2. Membership and derivation are two relations.** From earlier work on instruments ([CDISC Jira BCD-91](https://jira.cdisc.org/browse/BCD-91)):

| | Membership | Derivation |
| --- | --- | --- |
| Question | Which instrument does this item or score belong to? | How is this score computed from the items? |
| Nature | A fact about the BC. Same in every study. | A rule. Scoring, missing items, imputation. Can depend on the analysis. |
| Needed by | SoA, data collection, grouping, endpoints | Analysis datasets, results |
| Natural home | The BC (COSMoS) | Analysis Concepts, possibly partly the instrument's own scoring rules |

Derivation can come with Analysis Concepts. Membership should not wait.

**3. The rules of "how it was done" sit between the two.** The examples show rules that are neither a fact about a BC nor only an analysis choice. The protocol fixes them for the Activity at design time, and the derivation later depends on them:

| Example | Rule in the protocol | Derivation Concept it would feed (our reading) |
| --- | --- | --- |
| [FEV1](../examples/fev1.md) | trough as the average of measurements at 23 h 15 min and 23 h 45 min after the dose; best FEV1 from acceptable blows | SequenceAverage, TroughValue |
| [6MWT](../examples/6mwt.md) | two walks, the larger distance used | PeakValue |
| [OGTT](../examples/ogtt.md) | glucose, insulin and C-peptide at 0 to 120 min; fasting and 120-minute values for classification | AreaUnderCurve; Classification |
| [Lower GI endoscopy](../examples/lower-gi-endoscopy.md) | final score over readers ("2 + 1") | not found among the published categories |

The derivation computes the value. The Activity says how many walks, blows, timepoints or readers there are, and why. Without that, the derivation has nothing to work on.

**4. Path 1 and Path 2.** Analysis Concepts focus on Path 2 (evidence: endpoints and results). Path 1 (decisions: eligibility, stratification, rescue, worsening) also uses derived values, but at the site, during the study, and often without keeping the rule with the data. Whether Analysis Concepts cover Path 1 was not found in the published material.

## Sources

- CDISC Analysis Concepts repository: [github.com/cdisc-org/analysis-concepts](https://github.com/cdisc-org/analysis-concepts), README and GETTING_STARTED (commit 5e3c170, 24 Nov 2026)
- CDISC Jira [BCD-91](https://jira.cdisc.org/browse/BCD-91): instrument membership
- The example documents in this repository, for the protocol rules
