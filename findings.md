# Findings

Each example has its own findings table, at the end of its document under "What this example shows". All tables use the same rows, in the order of the [template](examples/_template.md). How to bring them together across examples is decided later, when there are more examples.

| Example | Findings |
| --- | --- |
| 6MWT | [examples/6mwt.md](examples/6mwt.md#what-this-example-shows) |
| HbA1c | [examples/hba1c.md](examples/hba1c.md#what-this-example-shows) |
| FEV1 | [examples/fev1.md](examples/fev1.md#what-this-example-shows) |
| OGTT | [examples/ogtt.md](examples/ogtt.md#what-this-example-shows) |
| Lower GI endoscopy | [examples/lower-gi-endoscopy.md](examples/lower-gi-endoscopy.md#what-this-example-shows) |
| MMTT | [examples/mmtt.md](examples/mmtt.md#what-this-example-shows) |
| FACT-O | [examples/fact-o.md](examples/fact-o.md#what-this-example-shows) |

## The rows

**The Activity**
- **In the SoA**: whether and how the Activity is printed in the 45 protocols of soa-tables-collections.
- **Steps, what they ask and what they yield**: the steps inside the Activity, what each asks of patient, site and central services, and which steps yield BCs.
- **Procedure in the standards**: what SDTM CT and COSMoS hold for them, and the act in public ontologies (OBI, MAxO, SNOMED CT).
- **Missing in the standards**: what the Activity needs that is not found there.
- **Fixed, and set by the study**: what the sources have in common (a guideline or common practice, with its version), what each study picks, and the inner rules of the Activity, each named by its kind: repeat and select, rule over readers, choice of variant, change to the schedule, or scoring owned by the instrument. Values the study or analysis derives from the results (AUC, responder status) are not inner rules; they go under Path 2. Our reading.

**What is captured**
- **Set of BCs**: the BCs the Activity yields; what ties them in the standards (none, a codelist, a user guide example, or other); and whether Activity context is built into a code or a specialization, or not built in.
- **Instrument and versions**: a BC for the whole instrument or test, how question or score BCs link to it (membership), the same item in other instruments or versions (sameness), and versions. "Not applicable" when the Activity has no instrument or questionnaire, and nothing else in this row.
- **How it was done: timing and selection**: whether timing, repetition or selection is held in the BC or a specialization, or nowhere. The rules themselves (best of two, mean of three, a rule over readers) go under "Fixed, and set by the study".
- **Across domains**: the SDTM domains the Activity's data land in.

**The two paths**
- **Path 1 – decisions**: rules that use the result to decide something about a participant. A change to the schedule triggered by a participant event (for example a test omitted after a diagnosis) goes here; the inner rules point to it.
- **Path 2 – evidence**: the endpoints the result serves, with a derived value named as derived outside the Activity, without how it is derived.
