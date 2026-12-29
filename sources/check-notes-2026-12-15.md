# Check notes of 15 Dec 2026

The full check notes for the first examples, moved here from each example on 29 Dec 2026 when the examples were shortened. Each example keeps a short check note and a link to its section here.

## HbA1c

- CDISC facts: checked against cdisc-for-all (SDTM CT 2026-09-25, COSMoS package 2026-11-02). All match.
- Checked TRUE: ADA 2026 section 2 (thresholds, confirmatory testing) and section 6 (A1C below 7%, time in range above 70% with CGM); FDA draft May 2023 (6 months, 0.3% margin, central NGSP-certified lab, 12 weeks stable dosing, 12-month descriptive value, responders not primary, TIR not primary); RACGP (120 days, 50% in last 30 days); NIDDK (variants, liver failure); EMA covariates guideline (stratification factors in the model).
- Corrected: "liver disease" to "liver failure"; ICH E9 replaced by the EMA guideline for the stratification point.
- Removed: the fictional study example (made-up data).
- Not rechecked: ADA 2021 abridged table; the general design reasoning (regression to the mean, rescue as intercurrent event) is not tied to one source.

## OGTT

- CDISC facts: checked against cdisc-for-all (SDTM CT 2026-09-25, COSMoS package 2026-11-02). New since the draft: AG_GLUCOSETOLERANCE and AG_MEALTOLERANCE (package 2026-11-02); the procedure and set sections are updated. Insulin BC parent named. Unit and data type findings confirmed.
- soa-tables-collections: SURMOUNT-1 row, visits (week −1, 72, early discontinuation, extension and follow-up), footnote "2-hour OGTT testing should be omitted ...", "For glycemic classification ..." and the 0–120 min sampling text confirmed.
- Removed: "OGTT results are not given to the sites" – not found in soa-tables-collections for SURMOUNT-1; "stay seated" – not in the cited sources.
- Checked TRUE: ADA 2026 section 2 (75 g, 8 h fast, thresholds, 150 g carbohydrate for 3 days, two abnormal results, 2-hour value finds more people); KDA table 3 (250–300 mL over 5 minutes, time zero at start of drinking); Pittsburgh WHO page (no smoking, record influencing factors); Patient.info (morning start, variability, sample handling); type 1 diabetes OGTT every 6 months and 30-minute sampling; MMTT C-peptide AUC as primary endpoint.
- Not rechecked: StatPearls (captcha; source replaced by Patient.info), ADA 2021 abridged and 2024 tables, Index60 (Diabetes Care 2017) and OGTT vs IVGTT stratification papers.

## FEV1

- CDISC facts: checked against cdisc-for-all (SDTM CT 2026-09-25, COSMoS package 2026-11-02). All match; one BC name corrected (C111359). New: Agent Administration BC C70962 (package 2026-11-02) names "Bronchodilator" as an example agent; no AG specialization for it.
- Checked TRUE: ATS/ERS 2019 (3 acceptable blows, 150 mL repeatability, ±2.5%, largest FEV1 and FVC may come from different blows); ERS/ATS 2022 (GLI, >10% of predicted, 0.70 discouraged); FDA COPD draft 2007 (post-dose vs pre-dose FEV1, 3 and 6 months, surrogate quote, reversibility, slopes); Beasley (2005 and 2021 criteria); CPT 2019 table 3 (EMA co-primary).
- Corrected: "4 × 100 µg salbutamol, wait about 15 minutes" – not found in any cited source; replaced by NCT02555683 ("400µg", "approximately 10 to 15 minutes").
- ClinicalTrials.gov, checked 15 Dec 2026 (full text on Kerstin's machine): NCT00929110 trough at "23 hours 15 minutes and 23 hours 45 minutes post-dose"; NCT01604278 covariates and carry-forward (smoking and ICS are fixed effects, corrected); NCT03022097 SAP trough FEV1 at week 24 is one of three primary variables, screening pre-bronchodilator value as baseline when both baseline values are missing; NCT02184611 ≥100 mL and rescue-free days, puffs/day ("other" endpoints, wording corrected); NCT02555683 "at least 12% (and 200 ml)"; NCT02563067 150 mL repeatability, one retest or rescreen, withheld medicines (PDF cover prints NCT03215758, protocol number CQAW039A2314 matches NCT02563067); NCT05046795 central over-read, "up to 8 attempts"; NCT05165485 80 mL response, secondary.
- GOLD 2025: checked TRUE in the open-access copy (PMC11799884): post-bronchodilator FEV1/FVC <0.7, volume responders.
- Not rechecked: the 2016 Federal Register notice.

## Lower GI endoscopy

- CDISC facts: checked against cdisc-for-all (SDTM CT 2026-09-25, COSMoS package 2026-11-02). All match, including no SES-CD or Mayo endoscopic BCs in package 2026-11-02. Added with the reframe: no CT term for the Mayo endoscopic subscore, sigmoidoscopy or Geboes; RUTGEERTS SCORE (C191039), GHAS SCORE (C178033), RHI SCORE (C178034) found.
- Rechecked 15 Dec 2026 with the cdisc-for-all text search (release ct-2026-09-25_cosmos-r19.4, SDTM CT carried in full): SES-CD V1 has 31 test codes (C176051); before, only the category term was in scope. Still no BC for SES-CD; Mayo endoscopic subscore, sigmoidoscopy, ileocolonoscopy and Geboes still not found. Rutgeerts has a BC (C191153) and an RS Dataset Specialization (RUTG0101).
- Reframe facts double-checked 15 Dec 2026: CT terms and codelists (SES-CD V1 and RUTGEERTS SCORE in Category of Clinical Classification C118971; GHAS SCORE and RHI SCORE in Microscopic Findings Test Details C125922); NCIt definition of RUTGEERTS SCORE ("postoperative disease recurrence in patients that have undergone ileocecal resection"); no Mayo, sigmoidoscopy or Geboes term (Geboes appears only as an author name in citations). J1P-MC-KFAH quotes checked against the page image of section 8.1; "Endoscopic response" and "mucosal healing" labels corrected; the sigmoidoscopy footnote is on the colon biopsy row.
- soa-tables-collections: J1P-MC-KFAH (NCT04677179) schedule (screening ≤14 days before randomisation, weeks 12, 26, 52, ETV), entry rule, video and central reading, pregnancy at ETV and medicine windows confirmed; quotes added. New: sigmoidoscopy recommended over colonoscopy.
- Checked TRUE: FDA Crohn's draft April 2022 (co-primary endpoints, SES-CD ≥6 or ≥4 ileal, CDAI ≥220); SES-CD table PMC10726957 (item definitions, severity bands); 2 + 1 paradigm PMC4760065; reading paradigms PMC10821708 (site plus central or two central readers, effect on reliability and effect size, blinding to visit); PMC7815632 (more than one reader is current practice).
- Corrected: "both discourage the CDAI alone" replaced by FDA's own words; "readers may know which video is from screening" removed (not in the sources).
- ClinicalTrials.gov, checked 15 Dec 2026 (full text on Kerstin's machine), all TRUE: NCT02891226 SAP (sum over segments); NCT03627091 ("range from 0 to 56", unscheduled colonoscopy for treatment failure); NCT03559517 ("stenosis scores cannot exceed a total of 11", central reading); NCT03926130 (≥50% reduction as co-primary; adolescent addendum); NCT05470985 (remission "SES-CD ≤ 2 or SES-CD ≤ 4 points and with no SES-CD subscore > 1 point"); NCT03464097 ("has not yet been validated", 25% to 50%); NCT02240121 (bias or variability quote, in the amendment summary); NCT03733314 (video, eligibility on central review); NCT02394028 ("Both FDA and EMA in its new guideline discouraged the use of CDAI as primary endpoint"). NCT02407236 is an ulcerative colitis study (Mayo subscore), now labelled so.
- Not rechecked: EMA 2018 guideline (download refused, rate limit), the Nat Rev Gastroenterol Hepatol supplement, and the CDISC Crohn's Disease TAUG.
