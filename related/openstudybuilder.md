# Activity Concept and the OpenStudyBuilder Activity Concept

Status: draft · 28 Dec 2026

OpenStudyBuilder (OSB, Novo Nordisk open source) uses the same name, "Activity Concept", for its library of activities. This note compares the two, so a reader can tell them apart and see where they meet.

## What is published

### The 2023 guide

[Biomedical Concepts & OSB Activity Concept](https://www.openstudybuilder.com/guide_activity_concept/) (created 2023-02-17; source [openstudybuilder-description](https://github.com/NovoNordisk-OpenSource/openstudybuilder-description) `docs/guide_activity_concept.md`, commit 5000a3c, 9 Dec 2026), with `docs/guide_beyond_concepts.md` (created 2025-03-05):

- "In OpenStudyBuilder we use the term ActivityConcept for the implementation of a Biomedical Concept."
- Two types: "a sematic logical observation" (data collection) and "a semantic specific activity" (no data collection, e.g. dosing instructions).
- The OSB definition is "closer to the definition by Armando Olivia" (Oliva's Study Activity), broader than Hume and Iberson-Hurst.
- Four levels: Activity Group, Activity Subgroup, Activity, Activity Instance. The Activity is at the level of one observation, e.g. "Systolic blood pressure measured sitting, in unit of mmHg".
- Subgroups are "like CRF form names, questionnaire or clinical procedures" (Vital signs, Lipids, SF36 V2.0 Standard).

### The current user guide

[openstudybuilder-solution](https://github.com/NovoNordisk-OpenSource/openstudybuilder-solution) commit 5a8a803 (17 Dec 2026), `documentation_portal/docs/guides/userguide/`:

- Library (`library/activity_concepts.md`): an Activity "states *what* is performed or observed"; an Activity Instance "stating *exactly* what is measured or recorded". The Activity is used in the protocol SoA and protocol section 8; the Instance in the operational SoA, data collection, SDTM and ADaM. Example: Activity Weight, Instance Body Weight.
- "An Activity Instance is similar to the CDISC BC SDTM specialisation, but is defined semantically to an ADaM PARAM/PARAMCD specialisation." Context and qualifiers are part of the Instance identity ("like fasting plasma glucose").
- Flags on the Instance: **Required for activity** (added to the operational SoA automatically "when the parent activity is added to the detailed SoA") and **Default selected for activity** (added, but can be removed). On the Activity: **Multiple instances allowed**.
- "Support for derived Activity Instances as derivation concepts is planned for a later OSB release."
- Study (`studies/userguide_activities.md`, `studies/data_specifications.md`): three SoA levels. Protocol SoA (section 1.3), Detailed SoA (Activities by visit, section 8), Operational SoA ("Activity Instances (biomedical concepts) scheduled by visit"). "In OpenStudyBuilder, a biomedical concept is an Activity Instance."
- Reminders are their own Activities without data, e.g. "remind subject to fast before visit".
- Complexity score: site and participant burden are set per Activity Subgroup, counted once per visit where the subgroup is scheduled.

### Presentations

From `docs/presentations/` in openstudybuilder-description:

- CDISC EU Interchange 2025 (Traun, De Saint Jorre), "Enhanced Biomedical Concepts", repeated at PHUSE EU 2025 with CDISC (Smiley). Slide "CDISC BCs and Activities in USDM":
  - "CDISC BCs cover the semantic definition and SDTM specialisation", "But do not cover the representation in the protocol nor the Activity in USDM".
  - "Activities in USDM is represented as text with study level relationship to BCs", "i.e. the Activities are not referred to as standard elements".
  - "CDISC BCs are defined very broadly", "But is in reality covering Activities (Clinical Procedures and Assessments)".
- Same deck: "OSB BC := Activity Concepts"; "OSB Activity Concepts is made compatible with COSMoS model"; Activity Concepts "Can be linked to from" Objectives, Endpoints, Criteria, Analysis Concepts.
- CDISC EU Interchange 2023, "All you wanted to know about Blood Pressure" (Marius Conjeaud, Neo4j; Nicolas de Saint Jorre): the blood pressure BC as a graph path Activity Group → Subgroup → Activity → Instance → Item, linked to ODM item groups and items.

### Public library content

`import_sponsor_data/datafiles/sponsor_library/activity/activity_instance.csv` (252 instances):

- HbA1c (LBTESTCD HBA1C, standard unit %) and Fasting Plasma Glucose (LBTESTCD GLUC) are there. For Fasting Plasma Glucose, "fasting" is in the name only. The item class `fasting_status` exists, but this instance has no such item.
- Not found: FEV1 or spirometry, OGTT or meal tolerance test, endoscopy (SES-CD, Mayo), 6MWT. Treadmill Test is there (FT domain, sponsor test codes TM0101 to TM0103), as both Activity and Subgroup.

## How the two relate

Our reading:

| | OSB Activity Concept | Activity Concept (this repository) |
|---|---|---|
| What the name covers | the library of activities, all four levels | one unit: what is done, plus the set of BCs it yields |
| Level of the "Activity" | one observation (Weight, Glucose, HbA1c) | the act that yields observations (6MWT, OGTT, triplicate ECG) |
| Where 6MWT or OGTT would sit | a Subgroup | the Activity Concept itself, with its own definition |
| Activities without data | yes (reminders, triggers) | yes |
| Conditions such as fasting | in the Instance name, or a separate reminder Activity | part of the Activity |
| Repeats, selection rule, timing | not found | part of the Activity |
| The set of BCs | Instances flagged Required or Default selected for an Activity | the set the Activity yields |
| Burden on site and participant | per Subgroup | what the Activity asks of patient, site, central services |
| Study-specific choices | which Instances are selected | the study picks from options the Activity Concept names |

Where they meet:

- The 2025 OSB slides make the same diagnosis this repository starts from: CDISC BCs do not cover the Activity, and USDM Activities are text, not standard elements.
- OSB has a working library linked to protocol, CRF, SDTM and ADaM. That is the part this repository does not try to do.

Where they differ:

- OSB fills the gap by calling the Activity plus its Instances the BC ("OSB BC := Activity Concepts"). Its own documents also say "a biomedical concept is an Activity Instance". The term moves between the two levels.
- The thing a protocol names in an SoA row, such as "6-minute walk test", is at most a Subgroup in OSB. A Subgroup has a name, a definition text, a burden and a place in the hierarchy. It has no conditions, repeats or selection rules, and its link to the observations goes through the grouping.

## Open questions

- Is the OSB Subgroup the place where an Activity Concept would attach, or does it need its own level?
- Do Required and Default selected for activity cover the set of BCs and the study's options, as we describe them?
- The two uses of the same name need to be told apart in anything we publish.
