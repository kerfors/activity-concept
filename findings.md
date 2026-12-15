# Findings across examples

> Proposal: one row per example, filled in when its document is in review. To be decided.

Columns:

- **Set of BCs**: how many BCs the Activity yields, and whether anything in the standards ties them together.
- **Instrument BC**: whether a BC stands for the whole instrument or test, and how question or score BCs link to it.
- **Versions**: more than one version of the instrument or method, and how the standards tell them apart.
- **Timing in the BC**: timing or repetition built into the BC itself (for example "Aggregate" vs "Single Beat").
- **Links across domains**: the Activity yields data in more than one SDTM domain.
- **Selection rules**: rules such as best of two, mean of three, triplicate average.

| Example | Set of BCs | Instrument BC | Versions | Timing in the BC | Links across domains | Selection rules |
|---|---|---|---|---|---|---|
| [6MWT](examples/6mwt.md) | Six distance BCs (C115800–C115805) plus instrument BC C115789; SpO2, heart rate and Borg outside the instrument; nothing ties them | C115789, no Dataset Specialization; distance BCs under C115409, no link to the instrument (BCD-91) | 2008 MS version (C115789) has test codes; ATS 2002 (C225098) has none | Minute coded in the test code and BC (SIXMW101–106) | FT, VS (OXYSAT, HR), QS (Borg categories) | Two walks, larger used (EMPERIAL); within 15% (STELLAR); not found in CDISC |
| [HbA1c](examples/hba1c.md) | One BC: HBA1CHGB (C111207) for % or mmol/mol; HBA1C (C64849) is the g/dL one the name matches | not applicable | not applicable | none | LB only; the decisions it drives are recorded elsewhere, without the rule | none; rules use the value (entry, stratum, rescue) |
| [FEV1](examples/fev1.md) | FEV1, FVC, FEV1/FVC, FEV1PP, FVCPP, FEV1REV; parent C38081 is a classification, not the session | none for the session; SPIROMETRY (C85397) only as a Method term | reversibility criterion changed (2005 vs 2022) under one code FEV1REV, no unit | none: pre/post bronchodilator and trough/post-dose not in the BC | RE only | best FEV1 from acceptable, repeatable blows; trough as mean of two pre-dose values; not in CDISC |
| [OGTT](examples/ogtt.md) | Glucose, insulin, C-peptide at each timepoint plus Agent Administration (C70962) for the drink; three branches | none for the OGTT | LB challenge context only for meal tolerance | none; nothing marks 120 min as the diagnostic value | LB and AG, no defined link | fasting and 120-min values for classification; OGTT omitted after diabetes diagnosis (SURMOUNT-1) |
| [Endoscopy (Crohn's)](examples/endoscopy-crohns.md) | 20 item scores, subtotals and total per reader, plus biopsy and histology; not found as BCs (only Biopsy Procedure C15189) | none; category term SES-CD V1 (C176060) only | SES-CD vs Mayo endoscopic subscore; colonoscopy vs sigmoidoscopy in one SoA row | none | PR (biopsy), scores, histology | final score over readers ("2 + 1"); response and remission per protocol |
