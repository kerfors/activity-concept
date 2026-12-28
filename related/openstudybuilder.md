# OpenStudyBuilder's Activity Concept

Status: draft · 28 Dec 2026

OpenStudyBuilder (OSB) is Novo Nordisk's open-source study specification tool. It uses the name "Activity Concept" for its library of activities. This note describes OSB's approach as published, and then, briefly, how it relates to this repository.

## Sources

- Guide [Biomedical Concepts & OSB Activity Concept](https://www.openstudybuilder.com/guide_activity_concept/), created 2023-02-17 ([openstudybuilder-description](https://github.com/NovoNordisk-OpenSource/openstudybuilder-description), commit 5000a3c).
- Current user guide, [openstudybuilder-solution](https://github.com/NovoNordisk-OpenSource/openstudybuilder-solution) commit 5a8a803 (17 Dec 2026): `documentation_portal/docs/guides/userguide/library/activity_concepts.md`, `studies/userguide_activities.md`, `studies/data_specifications.md`.
- Public sponsor library in the same commit: `import_sponsor_data/datafiles/sponsor_library/activity/`.
- Slides "Enhanced Biomedical Concepts: A Design Perspective in OpenStudyBuilder Supporting CDISC 360i" (Traun, De Saint Jorre, CDISC EU Interchange, 14 May 2025), in openstudybuilder-description `docs/presentations/`.

## The approach

### Why OSB built it

The 2025 slides give the reason:

- CDISC BCs "cover the semantic definition and SDTM specialisation", "But do not cover the representation in the protocol nor the Activity in USDM".
- "Activities in USDM is represented as text with study level relationship to BCs", "i.e. the Activities are not referred to as standard elements".

OSB's answer is to make the Activity a library element and link it to the data definitions: "OSB BC := Activity Concepts".

### Four levels in the library

| Level | What it is | Example |
|---|---|---|
| Activity Group | heading in the protocol SoA and section 8 | Laboratory Assessments |
| Activity Subgroup | second heading level | Glucose Metabolism |
| Activity | "*what* is performed or observed"; used in the protocol SoA | Glucose |
| Activity Instance | "*exactly* what is measured or recorded"; the data specification | Fasting Plasma Glucose (LBTESTCD GLUC) |

- An Activity has groupings (one or more Group/Subgroup pairs), synonyms, an optional NCI concept, and flags: Data collection, Multiple instances allowed.
- An Activity without data collection is a reminder or a trigger, e.g. "Hand Out ID Card" or "remind subject to fast before visit".
- An Activity Instance has an Activity Instance Class (e.g. NumericFindings), Activity Items (test code, specimen, standard unit, CT terms), a topic code and an ADaM PARAMCD. "An Activity Instance is similar to the CDISC BC SDTM specialisation, but is defined semantically to an ADaM PARAM/PARAMCD specialisation."
- Instance flags: **Required for activity** (added automatically to the operational SoA when the Activity is added to the detailed SoA) and **Default selected for activity** (added, but can be removed).

### Three SoA levels in a study

| SoA | Holds | Used for |
|---|---|---|
| Protocol SoA | chosen Group/Subgroup/Activity rows | protocol section 1.3 |
| Detailed SoA | Activities by visit | protocol section 8 and appendices |
| Operational SoA | Activity Instances by visit | data collection, SDTM, ADaM |

The study first selects Activities, then picks Instances for each. "In OpenStudyBuilder, a biomedical concept is an Activity Instance."

### Other parts that touch the Activity

- Complexity score: site and participant burden are set per Activity Subgroup and counted once per visit where it is scheduled.
- "Support for derived Activity Instances as derivation concepts is planned for a later OSB release."

### What the public library holds

`activity_instance.csv` has 252 instances. Among our examples:

- HbA1c (LBTESTCD HBA1C, unit %) and Fasting Plasma Glucose (LBTESTCD GLUC) are there. "Fasting" is in the instance name. The item class `fasting_status` exists, but this instance has no such item.
- FEV1, OGTT, endoscopy (SES-CD, Mayo) and 6MWT: not found. Treadmill Test is there, as both Activity and Subgroup.

## How it relates to this repository

Our reading:

- **Same starting point.** OSB states the gap this repository is about: the Activity is not a standard element.
- **Different level.** The OSB Activity is one observation (Glucose, Weight). The act that yields several observations, such as an OGTT or a 6MWT, has no level of its own. At most it is a Subgroup, which is a heading with a definition text and a burden.
- **Closest match to the set of BCs:** an Activity with its Required and Default selected Instances.
- **Not found in OSB:** the guideline or practice version, conditions as part of the act, repeats and selection rules, timing inside the act.
- **Same name, different thing.** Anything we publish should keep the two apart.
