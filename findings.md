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
- **Fixed, and set by the study**: what the sources have in common (a guideline or common practice, with its version), what each study picks, and the inner rules of the Activity, such as which variant is done. Our reading.

**What is captured**
- **Set of BCs**: the BCs the Activity yields, and whether anything in the standards ties them together.
- **Instrument and versions**: a BC for the whole instrument or test, how question or score BCs link to it (membership), the same item in other instruments or versions (sameness), and versions.
- **How it was done: timing and selection**: timing or repetition built into the BC, and rules such as best of two, mean of three, or a rule over readers.
- **Across domains**: the SDTM domains the Activity's data land in.

**The two paths**
- **Path 1 – decisions**: rules that use the result to decide something about a participant.
- **Path 2 – evidence**: the endpoints the result serves.
