# Activity Concept and the OpenStudyBuilder Activity Concept

Status: draft · 28 Dec 2026

OpenStudyBuilder (OSB, Novo Nordisk open source) uses the same name, "Activity Concept", for its library of activities. This note compares the two, so a reader can tell them apart and see where they meet.

## What is published

From the guide [Biomedical Concepts & OSB Activity Concept](https://www.openstudybuilder.com/guide_activity_concept/) (created 2023-02-17; source [openstudybuilder-description](https://github.com/NovoNordisk-OpenSource/openstudybuilder-description), `docs/guide_activity_concept.md`, commit 5000a3c, 9 Dec 2026) and its follow-up `docs/guide_beyond_concepts.md` (created 2025-03-05):

- "In OpenStudyBuilder we use the term ActivityConcept for the implementation of a Biomedical Concept."
- Two types: "a sematic logical observation" (data collection) and "a semantic specific activity" (no data collection, e.g. dosing instructions). The Activity attribute `is_data_collected` tells them apart.
- The OSB definition is "closer to the definition by Armando Olivia" (Oliva's Study Activity), broader than Hume and Iberson-Hurst.
- Four levels: Activity Group, Activity Subgroup, Activity, Activity Instance. The Activity is at the level of one observation, e.g. "Systolic blood pressure measured sitting, in unit of mmHg". The Activity Instance is the data specification (specimen, CT terms, SDTM and ADaM PARAMCD links).
- Subgroups are groupings "as the clinical term relevant for representation in the protocol", "like CRF form names, questionnaire or clinical procedures" (examples: Vital signs, Lipids, SF36 V2.0 Standard).
- The protocol SoA uses the Activity; the Activity Instance can be chosen later, "once the details of the activity have been clarified".
- Planned in 2023: study-level configuration that disables parts of a definition (an unused unit, a qualifier such as position).

From the OSB code and public library, [openstudybuilder-solution](https://github.com/NovoNordisk-OpenSource/openstudybuilder-solution) commit 5a8a803 (17 Dec 2026):

- The Activity model now also has `is_multiple_selection_allowed`, `nci_concept_id`, `synonyms`; the Activity Instance has `is_required_for_activity`, `is_default_selected_for_activity`, `is_derived`, `derived_from_activity_instance_uids`, `derivation_specification` (`api/clinical_mdr_api/models/concepts/activities/`).
- The public sponsor library (`import_sponsor_data/datafiles/sponsor_library/activity/activity_instance.csv`, 252 instances) holds HbA1c (LBTESTCD HBA1C, standard unit %, subgroup Glucose Metabolism) and Fasting Plasma Glucose (LBTESTCD GLUC). The fasting condition is in the instance name; the item class `fasting_status` exists, but the Fasting Plasma Glucose instance has no such item.
- Not found in that library: FEV1 or spirometry, OGTT or meal tolerance test, endoscopy (SES-CD, Mayo), 6MWT. Treadmill Test is there (FT domain, sponsor test codes TM0101 to TM0103), as both Activity and Subgroup.

## How the two relate

Our reading:

| | OSB Activity Concept | Activity Concept (this repository) |
|---|---|---|
| What the name covers | the library of activities, all four levels | one unit: what is done, plus the set of BCs it yields |
| Level of the "Activity" | one observation (BC level) | the act that yields observations (6MWT, OGTT, triplicate ECG) |
| Where 6MWT or OGTT would sit | a Subgroup (a grouping for display) | the Activity Concept itself, with its own definition |
| Activities without data | yes (`is_data_collected` = false) | yes |
| Conditions, repeats, selection rule, timing | not found as part of a definition | belong to the Activity |
| Study-specific choices | at the Instance (data specification) | the study picks from options the Activity Concept names |
| Protocol first, detail later | Activity first, Instance later | same idea, decisions held over time |

Where they meet: both start from Oliva's Study Activity, both include activities without data, and both separate what the protocol names from the detail chosen later. OSB has done what this repository does not try to do: a working library linked to CRF, SDTM and ADaM.

Where they differ: the OSB Activity is at the level of one observation. The thing a protocol names in an SoA row, such as "6-minute walk test", is at most a Subgroup, which has a name and a place in a hierarchy, but no definition of how it is done. That is the gap this repository is about.

## Open questions

- Is the OSB Subgroup the place where an Activity Concept would attach, or does it need its own level?
- Do `is_required_for_activity` and `is_default_selected_for_activity` express the "set of BCs" an Activity yields, and which options a study may pick?
- The two uses of the same name need to be told apart in anything we publish.
