# Task 2: Medical Coding and Narrative Quality

Training exercise using fictional cases. Source: Edvyro `pv-case-intake-sample.csv`.

## 1. Coding conventions

- Product is recorded as reported: **Velunex** (fictional, so there is no dictionary code).
- Events are mapped to MedDRA Preferred Terms (PT). These are proposed terms: check terms and codes in the MedDRA version available to you before relying on them.
- Dose, route and indication are not in the source, so each is recorded as "Not reported".
- Severity and seriousness are recorded separately from the coded term.

## 2. Coding worksheet

| Case | Verbatim event | Proposed PT (code) | System Organ Class | Product | Dose / route / indication | Coding note |
|---|---|---|---|---|---|---|
| PV-101 | Nausea | Nausea (10028813) | Gastrointestinal disorders | Velunex | Not reported | Direct match |
| PV-102 | Loss of consciousness | Loss of consciousness (10024855) | Nervous system disorders | Velunex | Not reported | Direct match. No cause or syncope diagnosis assumed |
| PV-103 | Mild rash | Rash (10037844) | Skin and subcutaneous tissue disorders | Velunex | Not reported | "Mild" is severity, not part of the term. No rash subtype assumed |
| PV-104 | Appendicitis | Appendicitis (10003011) | Infections and infestations | Velunex | Not reported | Direct match. No complication or surgery assumed |

## 3. Case narratives

**PV-101.** This case was reported from India and concerns a 34-year-old female patient. She experienced nausea 3 hours after use of Velunex. The outcome was reported as recovered. The source records the case as not serious. No concomitant information was reported. Dose, route, indication, therapy dates and medical history were not provided.

**PV-102.** This case was reported from India and concerns a 61-year-old male patient. He experienced loss of consciousness 2 days after use of Velunex and had an emergency hospital admission. The outcome was reported as recovering. The case is classed as serious (hospitalisation). Concomitant information is unknown. Dose, route, indication, therapy dates, medical history and investigation results were not provided.

**PV-103.** This case was reported from Great Britain and concerns a 27-year-old female patient. She experienced a mild rash 4 days after use of Velunex. The outcome was reported as recovered. The source records the case as not serious and notes "No rechallenge". Dose, route, indication, therapy dates and medical history were not provided.

**PV-104.** This case was reported from India and concerns a patient of unknown age and sex. The patient experienced appendicitis 3 weeks after use of Velunex. The outcome was reported as recovered. The case is classed as serious (hospitalisation). Medical history is incomplete. Dose, route, indication and therapy dates were not provided.

## 4. Follow-up queries

| Case | Information to request |
|---|---|
| All | Reporter identity and qualification, date first received, dose, route, indication, therapy start and stop dates, event onset date, action taken with Velunex |
| PV-101 | Medical history |
| PV-102 | Admission and discharge dates, diagnosis, investigations, concomitant medicines |
| PV-103 | Rash description, treatment, dechallenge information |
| PV-104 | Patient identifiers (age, sex or initials), medical history, diagnostic findings, treatment |

**Validity flag:** PV-104 has no age or sex, and the source shows no other patient identifier. Confirm an identifiable patient before treating it as a valid case. Reporter identifiability should also be confirmed for all four cases, since only the country is supplied.

## 5. Quality-control checklist

- [ ] Each event term matches the verbatim report without adding a diagnosis
- [ ] PTs and codes verified in MedDRA (version: ______)
- [ ] Product name spelled consistently
- [ ] Missing data shown as not reported or unknown
- [ ] Narratives follow one order: patient, product and event timing, outcome, seriousness, other information
- [ ] Ages, sexes, latencies and outcomes match the CSV
- [ ] No causality opinion in any narrative
- [ ] PV-104 validity flag followed up
- [ ] Reviewer and date: ______
