# 6MWT – what it is and why clinical trials measure it

Status: review · 15 Dec 2026 · v3 sections added 29 Dec 2026

## In one minute

The six-minute walk test (6MWT) measures how far a person can walk at their own pace on a flat 30 m course in six minutes. The result is the six-minute walk distance (6MWD), in metres. It is a test of everyday functional capacity, not of maximal exercise. In a trial it is used in two ways. It drives **decisions**: who may enter, and when a participant has worsened. And it is **evidence**: change in 6MWD is the primary endpoint in trials in pulmonary arterial hypertension (PAH), heart failure and Duchenne muscular dystrophy (examples below), and ATS 2002 lists COPD, heart failure and pulmonary hypertension among its uses.

The 6MWT is a harder case than a single lab test. One walk yields one distance, but CDISC models it as an instrument with six per-minute distances, and SDTM CT names two versions of which only one has test codes, and the test is surrounded by other measures (Borg ratings, SpO2, heart rate, oxygen flow, stops) that are not part of it in the standard. This is where "one BC observed six times" and "six BCs" meet.

**Why this example:** a test that looks like one SoA cell and one number, but is often two walks with a selection rule that differs between protocols, under two guideline versions (ATS 2002 and ERS/ATS 2014), while the version most trials cite has no test codes in SDTM CT.

The document follows four layers: the activity (what is done, and when), the procedure (what it asks of patient and site), what is captured in CDISC standards, and the study frame (the decisions and the evidence the result feeds).

## What the 6MWT is

| Step | What is done | Yields |
| --- | --- | --- |
| 1. Preparation | usual medicines, walking aid, comfortable shoes; no vigorous exercise within 2 hours; rest seated at least 10 minutes | none |
| 2. Start gate | contraindications checked (unstable angina or MI in the last month; resting heart rate above 120 and blood pressure above 180/100 are relative) | none |
| 3. Before the walk | heart rate and blood pressure; Borg dyspnoea and fatigue at rest | heart rate (VS); Borg: no BC found |
| 4. The walk | 6 minutes at own pace on a course of 30 m or more; standard phrases once a minute; SpO2 monitored (ERS/ATS 2014); stopped for the stop criteria | distance at minutes 1–6 (SIXMW101–106); SpO2 (VS); stops and stop reason: not found |
| 5. After the walk | Borg again; what stopped them walking further; laps plus partial lap, lowest SpO2, end heart rate | 6MWD (SIXMW106); heart rate, SpO2 (VS); Borg: no BC found |
| 6. Second walk | often a second walk, after rest | the same BCs again |
| 7. Selection | which walk counts: larger, mean, or two that must agree | none (a derivation); not found in the standards |

Only steps 3 to 6 yield BCs, and only the walk yields BCs in FT. Steps 6 and 7 are what turn one walk into the result a protocol uses.

The person walks back and forth between two cones on a flat, indoor 30 m course, for six minutes, as far as they can at their own pace. They may slow down, stop and rest, but the clock keeps running. Running is not allowed, and the technician does not walk with them. One walk gives one main number:

- **6MWD** – the total distance walked in six minutes, in metres, counted as 60 m laps plus the last partial lap.

Around it, the ATS 2002 guideline asks for more: Borg dyspnoea and fatigue before and after, heart rate and blood pressure, optionally pulse oximetry, the number and reason of stops, and the oxygen used. The ERS/ATS 2014 standard makes continuous SpO2 monitoring part of the test, because the lowest SpO2 often does not come at the end.

**An analogy:** not a sprint, but how far you get on an ordinary walk in a fixed time, when you set the pace yourself. That is why it reflects daily life better than a maximal treadmill test, and also why it depends on motivation and on how the test is run.

### Related walk tests

The 6MWT is one of a family. They answer different questions and are not interchangeable:

| Test | How it works | Main result | Source |
| --- | --- | --- | --- |
| 6MWT | self-paced, 30 m course, 6 minutes | distance (m) | ATS 2002, ERS/ATS 2014 |
| Incremental shuttle walk test (ISWT) | 10 m course, paced by beeps, speed rises every minute until the person cannot keep up | distance (m), in 10 m steps, max 1020 m | ERS/ATS 2014 |
| Endurance shuttle walk test (ESWT) | 10 m course, constant speed set from the ISWT peak, after a warm-up | time (s), with the speed | ERS/ATS 2014 |
| Treadmill walk | externally paced | distance, 13–20% lower than in a corridor | ERS/ATS 2014: externally paced treadmill testing not recommended |

SDTM CT has other walk-related functional tests in the same Category of Functional Test codelist: Timed 25-Foot Walk (T25FW, C115794), 10-Meter Walk/Run (C141686), Rockport One Mile Walk Test V1.0 (C166279), Timed Up and Go (C115795) and the Short Physical Performance Battery (C170646). No ISWT or ESWT was found in SDTM CT.

## How to read the number

A distance on its own says little, because age, height, weight and sex all affect how far a healthy person walks. So 6MWD is read in several forms:

| Form | What it is | Unit |
| --- | --- | --- |
| Absolute | total distance walked in 6 minutes | m |
| Change | difference from the participant's own baseline; ATS 2002 asks to report it as an absolute value ("walked 50 m farther") | m |
| % change | change relative to baseline, used in some worsening rules | % |
| % predicted | measured distance divided by the distance predicted for a healthy person of the same age, sex, height and weight | % |

ATS 2002 said optimal reference equations from healthy population samples were "not yet available". As with spirometry, the equation changes % predicted for the same person, so a protocol must name it.

How big a change matters:

| Population | Smallest meaningful change | Source |
| --- | --- | --- |
| COPD | 54 m on average (95% CI 37–71 m); more than 70 m for one person to be 95% sure the change is real | ATS 2002 |
| Heart failure | 43 m on average | ATS 2002 |
| Chronic respiratory disease | median 30 m, "confident that the MID lies between 25 and 33 m" | ERS/ATS 2014 |
| PAH (one trial) | increase of at least 30 m, as one part of a multicomponent improvement endpoint | STELLAR protocol (NCT04576988) |

The two standards differ by almost a factor of two for COPD. The 2014 figure is built on more studies, but a protocol should state which threshold it uses.

## The activity: what is done, and when

The 6MWT sits at fixed visits in the Schedule of Activities, and is often done twice at the same visit, because the second walk is usually longer:

- **Screening:** checks eligibility against a distance range, and often repeats the walk to show the value is stable. In STELLAR (PAH, NCT04576988) two walks at least 4 hours and at most 1 week apart must both be 150–500 m and within 15% of each other.
- **Baseline:** the starting value. In EMPERIAL-Preserved (heart failure, NCT03448406) two walks at least 1 hour apart are done at baseline and again at week 12, and the larger distance is used.
- **On treatment:** at the endpoint visit (week 12 in EMPERIAL, week 24 in STELLAR) and visits in between. STELLAR requires the walk before study drug administration, on the visit day or within 10 days before it.
- **Worsening check:** an unscheduled pair of walks to confirm a fall in distance (see Path 1).

The reason for the repeat is a learning effect. ERS/ATS 2014 reports a pooled 26.3 m longer distance on the second walk in COPD, and recommends two walks when change over time is measured. ATS 2002 says a practice walk "should be considered", at least 1 hour before the real one, with the higher distance as baseline. Both standards ask for the same time of day at each visit.

So one SoA cell "6MWT" may stand for one walk or for two walks with a selection rule, and the rule differs between protocols. None of the 45 protocols in [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) has a 6MWT row, so the examples here come from public protocols on ClinicalTrials.gov.

Variants and the rules that pick them:

| Study | Walks | When | Rule |
| --- | --- | --- | --- |
| STELLAR (NCT04576988) | two | screening; again to confirm worsening | 4 hours to 1 week apart; both 150–500 m and within 15% of each other |
| EMPERIAL-Preserved (NCT03448406) | one at screening; two at baseline and week 12 | screening, baseline, week 12 | at least 1 hour apart; larger distance kept |
| ACT DMD | two | baseline | valid walks on separate days; second within 20% of the first; mean of the two |

The number of walks and the selection rule are rules of the Activity: they decide what the result is before any rule about the participant uses it. The safety stop (see Path 1) is also a rule of the walk itself.

## The procedure: what it asks of patient and site

The 6MWT looks simple, but the result depends on the course, the words the technician says, the oxygen and the patient's effort. ATS 2002 and ERS/ATS 2014 fix most of this:

|  | Patient | Site |
| --- | --- | --- |
| Before | Usual medicines, walking aid, comfortable shoes; no vigorous exercise within 2 hours; rest seated at least 10 minutes | Check contraindications (unstable angina or MI in the last month; resting heart rate above 120, blood pressure above 180/100 are relative); measure heart rate and blood pressure; Borg dyspnoea and fatigue at rest |
| Course | – | Flat indoor corridor, 30 m or more, marked every 3 m, cones at the turns; ERS/ATS 2014 reports about 50 m more on a 30 m course than on a 10 m course |
| The walk | Walk as far as possible in 6 minutes at own pace; may slow, stop or lean, clock keeps running | Say only the standard phrases, once a minute ("You are doing well. You have 5 minutes to go" and so on); every 30 s while the patient is stopped; count laps |
| Safety | – | Monitor SpO2 continuously (ERS/ATS 2014); stop for chest pain, intolerable dyspnoea, leg cramps, staggering, or SpO2 below 80% |
| Oxygen | Same device and flow at every walk | Record device and flow; do not titrate oxygen during a distance test |
| After | Rate Borg dyspnoea and fatigue again; say what stopped them walking further | Record laps plus partial lap, stops and stopped time, lowest SpO2, end heart rate |
| Across visits | Same time of day | Same course, same phrases, where possible same staff |

The instructions to the patient are part of the procedure. ATS 2002 warns against "walk as fast as possible" phrasing, and any other encouragement changes the distance. This is why protocols ask for qualified, experienced staff, where possible the same person at each visit (EMPERIAL).

### Procedure in the standards

| Where | What it holds for the 6MWT |
| --- | --- |
| USDM Procedure | a placeholder: a name, a type and a code |
| SDTM CT | SIX MINUTE WALK (C115789) and SIX MINUTE WALK 2002 (C225098), as values of Category of Functional Test (FTCAT); no procedure term found |
| COSMoS | an instrument BC for C115789 with Category, Test Occurrence, Not-Done Reason, Collection Date Time and Assistive Device; no SDTM Dataset Specialization for it, but a draft CDASH CRF specialization (SIXMW10, COSMoS draft of 31 Jul 2026) asks "Was the Six Minute Walk Test performed?", the date and the assistive device |
| Missing | the course length, the encouragement script, the practice walk and selection rule, oxygen device and flow, SpO2 monitoring and stop criteria |

The instrument BC is the closest CDISC comes to the walk itself: it says the walk was or was not done, when, why not, and with which walking aid. It does not say how it was run. As for other assessments, the burden on patient and site comes from the procedure (two walks, rest, course, trained staff, oxygen), not from the BCs. The Activity Concept – the procedures at the patient, the site and any central service, together with the set of BCs they yield – is the unit that would carry this.

## What is captured: the 6MWT in CDISC standards

The 6MWT is not a vital sign or a lab test. In SDTM it is a functional test, in the **FT** domain, and it is published as a QRS instrument. FTCAT names the instrument, and its own codelist, 6 Minute Walk Functional Test Test Code (C115388), holds six test codes: the distance at the end of each minute. There is no separate code for the total; SIXMW106 is the 6MWD.

| FTTESTCD | NCI code | FTTEST | LOINC |
| --- | --- | --- | --- |
| SIXMW101 | C115800 | SIXMW1-Distance at 1 Minute | – |
| SIXMW102 | C115801 | SIXMW1-Distance at 2 Minutes | – |
| SIXMW103 | C115802 | SIXMW1-Distance at 3 Minutes | – |
| SIXMW104 | C115803 | SIXMW1-Distance at 4 Minutes | – |
| SIXMW105 | C115804 | SIXMW1-Distance at 5 Minutes | – |
| SIXMW106 | C115805 | SIXMW1-Distance at 6 Minutes | 64098-7 |

Each test code is its own BC with its own Dataset Specialization (SIXMW101 to SIXMW106). All six BCs carry the same five Data Element Concepts: Category (SIX MINUTE WALK), Clinical or Research Assessment Answer (integer), Unit of Length (FTORRESU/FTSTRESU = m), Collection Date Time and Assistive Device (example "cane"). Assistive Device maps to FTASTDEV, flagged as a non-standard variable, so it goes to SUPPFT. The test code codelist is not extensible.

### Two versions of the instrument

| FTCAT | NCI code | Synonym | Cited source | Test codes |
| --- | --- | --- | --- | --- |
| SIX MINUTE WALK | C115789 | SIXMW1, Six Minute Walk 2008 | Goldman, Marrie, Cohen: six-minute walk in multiple sclerosis, Mult Scler 2008 | SIXMW101–106 |
| SIX MINUTE WALK 2002 | C225098 | SIXMW2 | ATS statement: guidelines for the six-minute walk test, 2002 | none found |

The per-minute distances come from the 2008 multiple sclerosis version; NCIt describes it as a test that "contains 6 items". NCIt describes the 2002 version as a "one-item measure" of the total distance. The 2002 ATS version, which PAH, COPD and heart failure trials cite, has a category term but no test codes in SDTM CT, and no BC or Dataset Specialization in COSMoS. So a trial that follows ATS 2002 has a name for its instrument but no CDISC BC for its result.

### The set and its BCs

One walk yields a set. CDISC covers part of it; the rest sits in other domains or nowhere:

| Member of the set | In CDISC | Where |
| --- | --- | --- |
| The walk was done, when, why not, walking aid | instrument BC 6 Minute Walk Functional Test 2008 Version (C115789) | no Dataset Specialization |
| Distance at minutes 1–5 | BCs C115800–C115804 | FT, SIXMW101–105 |
| Total distance (6MWD) | BC C115805 | FT, SIXMW106 |
| SpO2 before, during (lowest), after | BC Oxygen Saturation Measurement (C60832) | VS, OXYSAT; nothing says it belongs to this walk |
| Heart rate before and after | BC Heart Rate (C49677) | VS, HR; same |
| Borg dyspnoea and fatigue, before and after | BORG CR10 (C113872) and BORG RPE SCALE (C122957) exist as CDISC questionnaire categories. NCIt links two CR10 questions to them (Dyspnea Right Now C122943, Leg Fatigue Right Now C122942) and score scales, but from NCI and caDSR, not CDISC: BORG CR10 has one SDTM test code, BCR10101 "BCR101-Rating" (C113888, codelists C113846/C113845); BORG RPE SCALE has none; no BCs found for either | QS |
| Oxygen device and flow | not found | – |
| Number of stops, time stopped, reason for stopping early | not found | – |
| Second walk and which one is kept | not found | – |
| Course length | not found | – |

The hierarchy does not join them either. The six distance BCs sit under 6MWT Functional Test Question (C115409), which has no Data Element Concepts, under CDISC QRS Instruments Questions (C211913). The instrument BC sits elsewhere, under Clinical or Research Functional Assessment Tool (C222260). No link in the BCs goes from a distance to the instrument it belongs to; only the shared FTCAT value and the label prefix "SIXMW1" tie them. This is the gap raised in CDISC Jira issue BCD-91 (instrument BC C115789 and its question BCs).

### One BC observed six times, or six BCs?

Tamer Chowdhury's LinkedIn post (Dec 2026) asks the question, crediting Dave Iberson-Hurst: are the per-minute distances really six concepts, when the collection date/time could tell which minute it was? What the standard shows:

- **Today, minute is in the concept.** The minute is coded into the test code and the BC (SIXMW101 to SIXMW106). None of the six BCs has a Data Element Concept for elapsed time or timepoint; they differ only in name.
- **The six values come from one walk.** They share one start, one course, one set of instructions, one oxygen setting. Sorting by collection date/time only works if each minute gets its own timestamp. The work sheets found record laps at elapsed minutes (for example the NIEHS sheet: laps at 2 and 6 minutes), not clock times.
- **The same pattern exists elsewhere.** In spirometry, FEV1 before and after a bronchodilator is one BC, and the difference is carried as a timing label. Here the timing went into the BC instead.
- **Our reading: the two answers model different things.** "Six BCs" is the instrument view: six fixed items on a form. "One BC six times" is the observation view: one quantity, distance walked, sampled at elapsed times within one walk. Either way, what holds the six values together is the walk itself, which is the Activity Concept, not a BC.

Source: [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/), which links SDTM CT, NCIt and COSMoS as each source publishes them. Checked against CDISC's own sources on 15 Dec 2026: the \[COSMoS repository\](https://github.com/cdisc-org/COSMoS) exports (release of 2 Nov 2026, and the CRF draft of 31 Jul 2026) and \[NCI EVS Explore\](https://evsexplore.semantics.cancer.gov/evsexplore/subset/ncit/C115388) (NCIt 26.11E, 30 Nov 2026). Rechecked the same day with the cdisc-for-all text search (release ct-2026-09-25_cosmos-r19.4, SDTM CT carried in full): Borg CR10 now shows a test code; the other "not found" rows hold.

## Path 1 – decisions: who enters, and when someone has worsened

In this path a 6MWD does not end up in the trial's main result. It feeds a rule, and the rule decides something about the participant. The decision is recorded; the rule, and which of two walks it used, often are not.

### Eligibility

Each disease sets its own window, and each protocol its own repeat rule:

| Trial | Window | Repeat rule |
| --- | --- | --- |
| STELLAR, PAH (NCT04576988) | 150–500 m | two walks 4 h to 1 week apart, within 15% of each other (from the highest) |
| EMPERIAL-Preserved, heart failure (NCT03448406) | at most 350 m at screening and baseline; under 100 m at baseline is a screen failure | one walk at screening; two walks at least 1 h apart at baseline and at week 12, largest kept |
| ACT DMD, Duchenne (ataluren) | at least 150 m and at most 80% of predicted for age and height | two valid walks on separate days, second within 20% of the first; mean of the two as baseline |

Our reading: the upper limit keeps out people with little room to improve; the lower limit keeps out people too ill to walk safely. The repeat rule exists because of the learning effect and day-to-day variation.

### Worsening

In PAH a fall in 6MWD is part of the definition of clinical worsening. In STELLAR, deterioration needs a worse WHO functional class plus a fall in 6MWD of at least 15% from baseline, confirmed by two walks at least 4 hours and at most 1 week apart. So a worsening event triggers an unscheduled pair of walks, and the event is an analysis endpoint in its own right.

### Safety stop

The walk itself is stopped for chest pain, intolerable dyspnoea, leg cramps, staggering, diaphoresis, pallor, or SpO2 below 80% (ATS 2002, ERS/ATS 2014; EMPERIAL lists a similar set and refers to ATS 2002). A stopped walk still gives a distance, with the time and reason of the stop. It is a result, not a missing value, but it means something different from a full walk.

### Cannot walk

When a participant can no longer walk, the distance is not missing in the usual sense. ACT DMD used "a value of zero" if the test could not be done because of disease progression. That is an analysis choice made in advance, not a value measured at the visit.

## Path 2 – evidence: 6MWD as the endpoint

6MWD reflects how well heart, lungs, muscles and circulation work together in a task close to daily life. It is the primary endpoint in several disease areas:

| Trial | Disease | Primary endpoint | Result |
| --- | --- | --- | --- |
| STELLAR, sotatercept (NCT04576988) | PAH | change in 6MWD at week 24 versus baseline, stratified Wilcoxon test, Hodges-Lehmann estimate | FDA snapshot for Winrevair: placebo-adjusted median increase 41 m (95% CI 28–54) |
| EMPERIAL-Preserved, empagliflozin (NCT03448406) | heart failure (HFpEF) | change from baseline to week 12 in 6MWD, Wilcoxon rank test | not checked here |
| ACT DMD, ataluren | Duchenne muscular dystrophy | change in 6MWD from baseline to week 48 | 13.0 m least-squares mean difference, p=0.213, not significant; in the prespecified 300–400 m subgroup 42.9 m, p=0.007 |

Some patterns:

- **Non-parametric analysis.** Both the PAH and the heart failure protocol use rank tests, not a mean difference. The reason is not stated in the parts read.
- **Short duration.** 12 to 24 weeks in PAH and heart failure; 48 weeks in DMD, where the endpoint is slower decline, not improvement. In the placebo arm of an earlier phase 2b ataluren trial, analysed as natural history, boys lost 44.1 m on average over 48 weeks, and a baseline below 350 m was linked to faster decline.
- **Part of a composite.** STELLAR's multicomponent improvement needs all three: an increase of at least 30 m, a fall in NT-proBNP of at least 30% or a level below 300 ng/L, and an improved or maintained WHO functional class II. Here the 6MWD is a member of a responder rule, not a value in its own right.
- **Companion endpoints.** EMPERIAL adds the change in Borg dyspnoea and fatigue, rated as part of the 6MWT, as a further endpoint. The ratings come from the same walk, but in CDISC they would land in another domain with no link back.

As with FEV1, the endpoint is a derived value: baseline is the best or the mean of two walks, depending on the protocol, and the change is taken at a set week.

## What is fixed, and what each study sets

Our reading:

| | Common to the sources (ATS 2002, ERS/ATS 2014) | Set by each study |
| --- | --- | --- |
| Preparation | usual medicines; no vigorous exercise within 2 hours; rest at least 10 minutes | – |
| Course | flat indoor course, 30 m or more, marked every 3 m | the same course length at every site |
| Script | standard phrases only, once a minute | staff: qualified, where possible the same person at each visit (EMPERIAL) |
| Oxygen | same device and flow at every walk, not titrated during the walk | – |
| Safety | stop criteria, including SpO2 below 80%; continuous SpO2 is part of the test in ERS/ATS 2014 | – |
| Repeat | ATS 2002: a practice walk "should be considered", at least 1 hour before, higher distance as baseline; ERS/ATS 2014: two walks when change over time is measured | number of walks, interval, which one counts |
| Timing | same time of day at each visit | visits; before study drug (STELLAR) |
| Version | SDTM CT: SIX MINUTE WALK (2008 MS version, SIXMW1) or SIX MINUTE WALK 2002 (ATS, SIXMW2) | which version; predicted values for age and height (ACT DMD) |

Most of how the walk is done is fixed by the two guidelines. What differs is the repeat and the selection rule, and there the two guideline versions differ too: ATS 2002 says "should be considered", ERS/ATS 2014 recommends two walks.

## Other design considerations and variants

The 6MWT is not one fixed thing. A protocol has to choose, and the data has to keep, each of these:

- **Which version.** SDTM CT has two: the 2008 multiple sclerosis version with per-minute distances (SIXMW1) and the ATS 2002 version (SIXMW2). In ACT DMD the distance is also read against predicted values for age and height.
- **Which walk counts.** Best of two (EMPERIAL, ATS 2002 practice walk), mean of two (ACT DMD), or two that must agree within a margin (STELLAR 15%, ACT DMD 20%). The same two walks give different baselines under different rules.
- **Per-minute or total.** The per-minute distances show pacing and fatigue during the walk; most endpoints use only the total. A 2-minute walk can be read from the same walk: the NIEHS instruction sheet covers both tests and records laps at 2 and 6 minutes.
- **Oxygen.** Same device and flow at every walk, not titrated during a distance test. A participant who starts oxygen during the trial changes the conditions of the measurement.
- **Walking aids.** Allowed, and recorded: the CDISC BCs carry Assistive Device. A change of aid between visits can change the distance.
- **Course.** At least 30 m; a shorter course or a treadmill lowers the distance. Multicentre trials need the same course length at every site.
- **Staff and script.** Standard phrases only, every minute; trained staff, ideally the same person at each visit (EMPERIAL).
- **Safety monitoring.** Continuous SpO2 adds the lowest SpO2 as a result and a stop rule (below 80%).
- **Related tests.** ERS/ATS 2014 covers the incremental and endurance shuttle walk tests in the same standard; they are externally paced and give other results (distance to the limit, endurance time). Neither is in SDTM CT.

## What the 6MWT does not tell you

- **It depends on effort and words.** Motivation, the encouragement script and the learning effect (about 26 m on the second walk in COPD) all move the distance without any change in the disease.
- **It is not maximal exercise.** It is self-paced. It does not give peak oxygen uptake, and it cannot say whether heart, lungs or muscles limited the walk.
- **It does not say why the person stopped.** That comes from the stop reason, the Borg ratings and the SpO2, which in CDISC sit apart from the distance.
- **It does not travel across conditions.** Distances from a 10 m course, a treadmill or a different oxygen setting are not comparable with a standard 30 m walk.
- **It does not separate the disease from the body.** Age, height, weight, sex, leg pain and walking aids all change the distance, which is why % predicted exists, and why the reference equation must be named.

## What this example shows

The 6MWT looks like one SoA cell and one number. Examined, it is one walk, often done twice with a selection rule, that yields a set of BCs across three domains, and the standards hold no link from those BCs to the walk or to each other. Our reading: what holds the set together is the Activity, not any BC.

| Finding | 6MWT |
| --- | --- |
| **The Activity** | |
| In the SoA (45 protocols in soa-tables-collections) | not found; examples from ClinicalTrials.gov |
| Steps, what they ask and what they yield | often two walks with rest; 30 m course, standard phrases, SpO2 monitoring, oxygen kept the same; trained staff; the walk yields the distance BCs; rest and after yield SpO2, heart rate, Borg |
| Procedure in the standards | FTCAT values only; no procedure term found; instrument BC C115789 without Dataset Specialization |
| Missing in the standards | course length, script, practice walk and selection rule, oxygen, SpO2, stop criteria |
| Fixed, and set by the study | common (ATS 2002, ERS/ATS 2014): course of 30 m or more, standard phrases, same oxygen, same time of day; set by the study: version (SIXMW1 or SIXMW2), which walk counts (best of two, mean of two, within 15% or 20%), timing to study drug; inner rules: second walk and selection rule; stop criteria |
| **What is captured** | |
| Set of BCs | six distance BCs (C115800–C115805) plus instrument BC; SpO2, heart rate, Borg outside the instrument; nothing ties them |
| Instrument and versions | C115789 (2008 MS version) has test codes; ATS 2002 (C225098) has none; distance BCs not linked to the instrument (BCD-91) |
| How it was done: timing and selection | minute coded in the BC (SIXMW101–106); two walks, larger kept or within 15% |
| Across domains | FT, VS, QS |
| **The two paths** | |
| Path 1 – decisions | eligibility range and stable repeat; worsening (fall of at least 15%, confirmed by two walks); safety stop; cannot walk |
| Path 2 – evidence | change in 6MWD (PAH, heart failure, DMD); member of composite responder rules |

## Check notes (29 Dec 2026)

- v3 sections added (Why this example, steps table, variants, What is fixed). They use only facts already in this document; no new sources.

## Sources

- [ATS statement: guidelines for the six-minute walk test (2002)](https://thoracic.org/statements/resources/pfet/sixminute.pdf) – course, encouragement script, practice walk, stop criteria, oxygen, reporting, meaningful change
- [ERS/ATS technical standard: field walking tests in chronic respiratory disease (2014)](https://documentserver.uhasselt.be/bitstream/1942/17964/1/1428.full.pdf) – two walks, learning effect, course length, continuous SpO2, MCID 25–33 m, ISWT and ESWT
- [NIEHS 2 Minute and 6 Minute Walk Test Instructions (2025)](https://www.niehs.nih.gov/sites/default/files/2025-08/2mwt_6mwt_instructions_508.pdf) – laps at 2 and 6 minutes, Borg before, after and at recovery
- [STELLAR protocol and SAP, sotatercept in PAH (NCT04576988)](https://cdn.clinicaltrials.gov/large-docs/88/NCT04576988/Prot_SAP_000.pdf) – eligibility window and repeat rule, primary endpoint, clinical worsening, multicomponent improvement
- [FDA Drug Trials Snapshots: Winrevair](https://www.fda.gov/drugs/drug-approvals-and-databases/drug-trials-snapshots-winrevair) – 6MWD result at week 24
- [EMPERIAL-Preserved protocol, empagliflozin in HFpEF (NCT03448406)](https://cdn.clinicaltrials.gov/large-docs/06/NCT03448406/Prot_001.pdf) – eligibility, two walks with largest kept, Borg endpoint, stop criteria
- [McDonald et al., Results of the phase 3 ACT DMD trial of ataluren (author manuscript)](https://discovery-pp.ucl.ac.uk/id/eprint/10067956/3/McDonald_1.%20Manuscript%20file_ACT%20DMD_tracked_9March17.pdf) – eligibility, mean of two walks, zero for cannot walk, results
- [McDonald et al., The 6-minute walk test and other endpoints in DMD: 48-week natural history (Muscle & Nerve 2013)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3824082) – 44.1 m decline, 350 m and 325 m thresholds
- Tamer Chowdhury, LinkedIn post on the 6MWT and BCs (Dec 2026), crediting Dave Iberson-Hurst – one BC observed six times or six BCs
- CDISC Jira BCD-91 (18 Nov 2026) – link from question BCs to instrument BC (6MWT C115789)
- [cdisc-for-all](https://kerfors.github.io/cdisc-for-all/) – SDTM CT, NCIt and COSMoS for C115789, C225098, SIXMW101–106, C115409, C222260, OXYSAT, HR, Borg categories
- [soa-tables-collections](https://kerfors.github.io/soa-tables-collections/) – none of the 45 protocols has a 6MWT row in its Schedule of Activities
