# Activity Concept and USDM timelines

Status: draft · 15 Dec 2026

USDM can launch a secondary timeline from an activity on the main timeline. Dave Iberson-Hurst (data4knowledge) has argued for using these timelines for timing that a plain activity × timepoint grid cannot hold. This note says which parts of the Activity Concept that covers.

## What is published

From [data4knowledge/protocol_phase_0](https://github.com/data4knowledge/protocol_phase_0) (commit dd29951, 30 Nov 2026), `docs/phase0_definition_and_terms.md`:

- A dosing **profile** is "a secondary timeline launched from an activity on the main timeline, running in parallel with it" (issue 1). Running hours from the dose are the profile's timings (issue 2).
- "P" (predose) "is the profile's first timepoint"; it can be "a small profile of its own" (NCT02759107: predose ECGs "in triplicates every 15 minutes for 1 hour") (issue 3).
- Ordering of co-timed activities (ECG, then vital signs, then blood samples) is "logic within a timeline — a single visit becomes several timepoints, and the timepoints order the activities" (issue 4).
- Continuous series that start before the dose are "a parallel profile running in combination with the main timeline; the issue is synchronisation" (issue 5).

From `docs/lessons_learned.md`: "triplicate = a mini profile per main-timeline timepoint".

The tooling is in [data4knowledge/usdm4](https://github.com/data4knowledge/usdm4) (`docs/spec/timeline_assembler.md`: "Sub-timelines are timed from the calling instance") and examples in [data4knowledge/usdm4_python](https://github.com/data4knowledge/usdm4_python).

## Which parts this covers

Our reading, set against the examples in this repository:

| From the examples | Covered by a profile timeline? |
|---|---|
| OGTT samples at 0 to 120 min after the glucose load | yes, timing from the load |
| FEV1 trough at 23 h 15 min and 23 h 45 min after the dose | yes, timing from the dose |
| Triplicate ECG, predose window, ordering of ECG, vitals and PK | yes (issues 3, 4; triplicate as mini profile) |
| 6MWT: two walks, at least 1 hour apart | the timing yes; which walk is used, not found |
| FEV1 "best of acceptable blows"; 6MWT "the larger distance is used" | not found: a selection rule, not timing |
| Endoscopy final score over readers ("2 + 1") | not found |
| Which set of BCs the Activity yields, and its identity across studies | not found: timelines are per study |

So additional timelines give the Activity its inner timing, in USDM, per study. The Activity Concept still asks for what is not timing: the selection rules, the readers, and a definition of the Activity and its set of BCs that holds across studies. The two fit: a profile timeline could be how an Activity Concept's timing is instantiated in a study.

## Sources

- data4knowledge repositories as listed above, read 15 Dec 2026.
