# Open-Science Methodology & Zero-PII Architecture

**Platform:** [https://chitgma.org](https://chitgma.org/)
**Institution:** Department of Medical Physics and Digital Medicine, Chita State Medical Academy (ChSMA)

---

## 1. Psychometric & Bibliographic Provenance

1. **Primary-Source Verification:** Every clinical scale registered in [`data/canon_index.json`](data/canon_index.json) (58 instruments) and [`data/scales_registry.json`](data/scales_registry.json) (11 live reference packs) is anchored to its original peer-reviewed publication via NCBI PubMed (`PMID`) and/or Crossref (`DOI`).
2. **License & Copyright Segregation:**
   - `public_domain`: unrestricted public-domain clinical instruments (e.g., `PHQ-4`, `PHQ-9`, `GAD-7`, `IPSS`, `PEG-3`, `WHO-5`, `ASRS v1.1 Part A`, `AUDIT-C`, `TAPS-1`, `BPS`).
   - `open_academic` / `cc_by_4_0`: validated clinical instruments published for non-commercial clinical and academic use (e.g., `MIDAS`, `ID-Migraine`, `VARS`, `AIS-8`, `rMEQ`, `FINDRISC`, `EPDS`, `DN4`, `BCTQ`, `DASI`, `QoR-15`, `APAIS`, `NOSE`).
   - `paid_restricted`: commercial/restricted legacy instruments (`HIT-6`, `HADS`, `ISI`) are segregated from public funnels and excluded from open item distribution.
3. **Guideline Overlays & Coding Standards:** [`data/clinical_pathways.json`](data/clinical_pathways.json) links 10 multi-specialty clinical pathways and 7 longitudinal symptom diaries to 85 clinical guidelines across 5 jurisdictions (`RU`, `EU`, `UK`, `DE`, `US`) with explicit `ICD-10` and `ICD-11` mappings.

---

## 2. Zero-PII Privacy Architecture

The platform is engineered around data minimization so patients can complete validated screening instruments and prepare structured appointment summaries without exposing personally identifiable information (PII):

- **Anonymous by Default:** Cold entry on `https://chitgma.org` requires no name, phone number, email, or account registration.
- **Pseudonymous Access Code:** Returning sessions use a locally stored pseudonymous 8-character identifier; clinician review requires explicit patient consent and an expiring 10-minute PIN.
- **Zero Third-Party Trackers:** No advertising scripts, no behavioral session-recording tools, no third-party analytics beacons, and no external JavaScript CDNs.
- **Cohort Isolation:** Demonstration / clinician-preview sessions (`tester` mode) are strictly isolated from patient records and excluded from public statistics.
- **Non-Alarming Patient Feedback ("Zero-Anxiety Boundary"):** Raw psychiatric diagnostic labels and clinical red-flag triage alerts are surfaced exclusively in the clinician view rather than alarming patients on unsupervised self-screening screens.

---

## 3. Objective Digital Biomarkers (Millisecond Telemetry)

Alongside declarative patient-reported outcome measures (PROMs), `https://chitgma.org` provides browser-based objective neuro-cognitive and motor tasks requiring zero specialized hardware:

1. **Schulte Tables** — visual search speed, work efficiency, psychological stability, and warm-up index across 5×5 matrices.
2. **Stroop Color-Word Interference** — congruent vs. incongruent reaction time interference and error rate.
3. **Raven Progressive Matrices** — non-verbal fluid reasoning accuracy and per-item response latency.
4. **Psychomotor Vigilance Task (PVT)** — sustained attention reaction-time distribution, median RT, and attentional lapses (`>= 500 ms`).
5. **Digital Trail Making Test (dTMT A/B)** — visual-motor scanning and executive task-switching ratio (`B/A`).
6. **Finger Tapping Kinematics** — bilateral tapping frequency, inter-tap interval variability, fatigue slope, and laterality asymmetry.
7. **Miles Oculomotor Simple Reaction Time (SRT)** — binocular vs. dominant-eye vs. non-dominant-eye visual reaction latency.
8. **Poffenberger Crossed-Uncrossed Difference (CUD)** — interhemispheric transfer time estimation using lateralized visual stimuli and left/right hand responses.

---

## 4. Interoperability & Bring-Your-Own-AI (BYO-AI)

Patients retain full ownership of their screening outputs:

- **Printable EHR Summary (PDF):** Concise single-page appointment summary showing 30-day diary metrics, scale totals, severity bands, and medication frequency.
- **De-Identified Markdown Export:** Structured plain-text clinical brief designed to be safely pasted into any clinician workflow or user-chosen LLM without transmitting personal identifiers.
- **Machine Discovery (`/llms.txt` & JSON-LD):** `https://chitgma.org/llms.txt` provides a Zero-PII directory following `llmstxt.org`, while SSR scale pages expose `MedicalWebPage` (with `citation` DOI), `BreadcrumbList`, and `FAQPage` JSON-LD.

---

## 5. Clinical Disclaimer (RU / EN)

- **EN:** All scales, scoring bands, diaries, and cognitive tests on `https://chitgma.org` are intended for clinical screening, symptom self-monitoring, appointment preparation, and academic research. They do not establish a medical diagnosis and do not replace in-person medical consultation or emergency care.
- **RU:** Все шкалы, таблицы расшифровки, дневники и когнитивные тесты на `https://chitgma.org` предназначены для скрининга, самонаблюдения, подготовки к приёму и академических исследований, не устанавливают медицинский диагноз и не заменяют очную консультацию врача.
