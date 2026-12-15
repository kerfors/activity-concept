# Candidate examples: check against sources (15 Dec 2026)

Sources, as cloned today:
- soa-tables-collections @ 2849594 (2026-12-11): 45 protocols, 4 collections, 1684 consolidated Activities (`soa-tables/consolidated/*_consolidated.json`), details in `aspects/rdf/*.trig`.
- cdisc-for-all @ 4bd42e4 (2026-12-13): COSMoS export (latest package 2026-11-02), files `base/cosmos/*.xlsx`.

Method: text match on Activity names (SoA rows) and on aspects TriG text; BC short name / category and Dataset Specialization (DS) rows in COSMoS. Counts are from text match, so read them as "at least found", not as complete.

| Candidate | SoA rows (protocols) | Detail text in aspects | COSMoS BCs | COSMoS DSs |
|---|---|---|---|---|
| Blood pressure | 54 rows / 44 protocols (mostly inside "Vital signs") | e.g. "2 sitting BP and PR measurements" (NCT05051579), "3 sitting BP and HR" (NCT04184622); separate SBP/DBP rows in NCT03548935, NCT03548987, NCT03693430 | C54706 Blood Pressure; C25298 SBP, C25299 DBP (parent C54706); C49679 MAP; C100945 Pulse Pressure; percentile BCs | SYSBP, DIABP (+ _EXT), MAP, PULSEPR (VS). VSPOS value list on SYSBP/DIABP |
| 12-lead ECG (triplicate) | 47 rows / 42 protocols | "triplicate" in 8 protocols. NCT03421379 has two rows: "Single 12-lead ECG (Local)" and "Triplicate 12-lead ECG (Central)". NCT01847274 "Triplicate ECGs (selected sites only)" | 35 BCs with ECG category. Pairs "Aggregate" vs "Single Beat" (e.g. C117783 Aggregate QT Interval, C117788 Single Beat QT Interval) | 33 EG DSs (QTAG/QTSB, QTCFAG/QTCFSB ...). No EGREPNUM in EG DS variables |
| PK sampling | 46 rows / 32 protocols; NCT03283098 has 6 rows, one per timepoint "PK (SDA + 10 min)" ... | yes | not found (no BC with PK / pharmacokinetic) | not found (no PC or PP DS) |
| Weight and height | 47 rows / 28 protocols; often combined rows ("Height and Weight", "Vital signs, height, weight", "Height (at baseline only) /Weight/ ECOG ...") | yes | C81328 Body Weight (parent C25208 Weight); C164634 Body Height (parent C25347 Height); C16358 BMI; percentile BCs | WEIGHT, HEIGHT, BMI (VS) |
| Urinalysis, dipstick vs lab | 67 rows / 34 protocols match "urin" (incl. pregnancy, drug screen). "Urinalysis (dipstick)" NCT02291289; "Urinalysis (at baseline and if required) /urine dipstick" NCT03637764 | "dipstick" in 9 protocols | C17241 Urinalysis; C147905 Urine Dipstick Test (parent C17241); NEW_1 Urine Glucose Test Strip Measurement [RETIRED] | 40 LB DSs with LBSPEC=URINE; 3 with LBMETHOD dipstick/test strip: RBCURINDIP, WBCURINDIP (DIPSTICK MEASUREMENT METHOD), GLUCUA (TEST STRIP); plus HGBBLDDIP |
| RECIST tumour imaging | "Tumor Assessment (RECIST)" NCT01847274; "Radiologic imaging according to RECIST" NCT02107703; imaging rows in ~10 oncology protocols | "RECIST" in 8 protocols | 15 BCs with category RECIST 1.1 (e.g. C94523 Tumor Identification, C96684 Longest Diameter, C94536 Best Overall Response) | TU 11, TR 9, RS 157 DSs (RS includes RECIST, Lugano, RANO variants) |
| ADAS-Cog | 1 row / 1 protocol: CDISC_Pilot "ADAS-Cog" | CDISC_Pilot only: instrument detail "ADAS-Cog (14) (the 11-item ADAS-Cog (11) plus delayed word recall ...)" | C100762 instrument BC (parent C222259); 111 question/score BCs under C100106 | 17 FT DSs (ADCCMD ... ADCTS) |

Notes for selection (reading of the counts above, not source content):
- Common and well covered both sides: blood pressure, weight/height, ECG, urinalysis.
- Look basic but carry complexity: ECG triplicate (Aggregate vs Single Beat BCs; replicate count not in DS), blood pressure (position and number of readings in the SoA row text), ECG triplicate also has "The average of the triplicate ECG readings ..." in protocol text, urinalysis dipstick vs lab (same analyte, method in the DS).
- PK sampling: common in protocols, not found in COSMoS. A real gap example.
- ADAS-Cog: rare in this protocol set (1 protocol), rich in COSMoS. Fits the "rarer" kind and Jira BCD-91.
- RECIST: oncology only, multi-domain (TU/TR/RS) chain.
