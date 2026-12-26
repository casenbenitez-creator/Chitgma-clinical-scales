# ChSMA Open Clinical Scales Registry & Zero-PII Assessment Specification

[![Platform](https://img.shields.io/badge/Live%20Platform-chitgma.org-2e6f5e)](https://chitgma.org/)
[![Catalog EN](https://img.shields.io/badge/Catalog-74%20Tools%20(EN%2FRU)-3a5a40)](https://chitgma.org/en/catalog)
[![License: CC BY 4.0](https://img.shields.io/badge/Metadata%20License-CC--BY--4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Privacy](https://img.shields.io/badge/Privacy-Zero--PII%20%7C%200%20Trackers-1d3557)](METHODOLOGY.md)

> **Open-science metadata registry, bibliographic canon, clinical pathway mappings, and Zero-PII assessment methodology** supporting the non-commercial academic platform **[chitgma.org](https://chitgma.org/)** — developed by the **Department of Medical Physics and Digital Medicine, Chita State Medical Academy (ChSMA)**.

- **Live platform (EN / RU / 11 UI locales):** [https://chitgma.org](https://chitgma.org/)
- **Full clinical catalog (SSR, zero-JS):** [English Catalog](https://chitgma.org/en/catalog) · [Русский каталог](https://chitgma.org/catalog)
- **LLM / AI agent discovery manifest (`llmstxt.org`):** [https://chitgma.org/llms.txt](https://chitgma.org/llms.txt)
- **Clinician portal & methodology:** [For Clinicians (EN)](https://chitgma.org/en/for-doctors) · [Для врачей (RU)](https://chitgma.org/for-doctors)
- **Telegram companion bot:** [@NeuroCompasBot](https://t.me/NeuroCompasBot)

---

## Key Open-Science Principles

1. **Verified Bibliographic Ground Truth:** Every instrument in [`data/canon_index.json`](data/canon_index.json) (58 instruments) and [`data/scales_registry.json`](data/scales_registry.json) (11 specialty scale references) is linked to its primary PubMed PMID and/or Crossref DOI.
2. **Strict License Hygiene:** Public-domain (`public_domain`) and open academic (`open_academic`) instruments are explicitly separated from restricted legacy instruments (`HIT-6`, `HADS`, `ISI`), which are flagged `paid_restricted` and excluded from public item distribution. This repository contains **metadata, citations, scoring bands, cutoffs, and pathway definitions only** — no verbatim third-party copyrighted questionnaire items and no publisher abstracts.
3. **Zero-PII by Design:** Anonymous guest execution by default, pseudonymous 8-character access codes, expiring 10-minute clinician PINs, zero external analytics/trackers/CDNs, and zero ad or paywall monetization.
4. **Interoperable Patient Exports:** Structured printable PDF summaries for in-person clinical appointments and de-identified Bring-Your-Own-AI (BYO-AI) Markdown exports.

---

## 1. Live DOI-Verified Clinical Scale Reference Pages (11 Scales, RU & EN)

Structured dataset: [`data/scales_registry.json`](data/scales_registry.json)

| Scale ID | Instrument | License | Items | Range | Primary DOI | Live Pages |
|---|---|---|---:|---|---|---|
| `apais` | APAIS - Amsterdam Preoperative Anxiety and Information Scale | `open_academic` | 6 | 6–30 | [DOI](https://doi.org/10.1097/00000539-199603000-00002) | [EN](https://chitgma.org/en/scales/apais) · [RU](https://chitgma.org/scales/apais) |
| `bctq` | BCTQ - Boston Carpal Tunnel Questionnaire | `open_academic` | 19 | 1.0–5.0 | [DOI](https://doi.org/10.2106/00004623-199311000-00002) | [EN](https://chitgma.org/en/scales/bctq) · [RU](https://chitgma.org/scales/bctq) |
| `dasi` | DASI - Duke Activity Status Index | `open_academic` | 12 | 0–58.2 | [DOI](https://doi.org/10.1016/0002-9149(89)90496-7) | [EN](https://chitgma.org/en/scales/dasi) · [RU](https://chitgma.org/scales/dasi) |
| `dn4` | DN4 - Neuropathic Pain Questionnaire (patient part) | `open_academic` | 7 | 0–7 | [DOI](https://doi.org/10.1016/j.pain.2004.12.010) | [EN](https://chitgma.org/en/scales/dn4) · [RU](https://chitgma.org/scales/dn4) |
| `epds` | EPDS - Edinburgh Postnatal Depression Scale | `open_academic` | 10 | 0–30 | [DOI](https://doi.org/10.1192/bjp.150.6.782) | [EN](https://chitgma.org/en/scales/epds) · [RU](https://chitgma.org/scales/epds) |
| `findrisc` | FINDRISC - Finnish Diabetes Risk Score | `open_academic` | 8 | 0–26 | [DOI](https://doi.org/10.2337/diacare.26.3.725) | [EN](https://chitgma.org/en/scales/findrisc) · [RU](https://chitgma.org/scales/findrisc) |
| `ipss` | IPSS — International Prostate Symptom Score | `public_domain` | 8 | 0–35 | [DOI](https://doi.org/10.1016/S0022-5347(17)36966-5) | [EN](https://chitgma.org/en/scales/ipss) · [RU](https://chitgma.org/scales/ipss) |
| `nose` | NOSE - Nasal Obstruction Symptom Evaluation | `open_academic` | 5 | 0–100 | [DOI](https://doi.org/10.1016/j.otohns.2003.09.016) | [EN](https://chitgma.org/en/scales/nose) · [RU](https://chitgma.org/scales/nose) |
| `peg3` | PEG-3 — Pain and Interference | `public_domain` | 3 | 0–10 | [DOI](https://doi.org/10.1007/s11606-009-0981-1) | [EN](https://chitgma.org/en/scales/peg3) · [RU](https://chitgma.org/scales/peg3) |
| `qor15` | QoR-15 - Quality of Recovery-15 | `open_academic` | 15 | 0–150 | [DOI](https://doi.org/10.1097/ALN.0b013e318289b84b) | [EN](https://chitgma.org/en/scales/qor15) · [RU](https://chitgma.org/scales/qor15) |
| `who5` | WHO-5 — Well-Being Index | `public_domain` | 5 | 0–100 | [DOI](https://doi.org/10.1159/000376585) | [EN](https://chitgma.org/en/scales/who5) · [RU](https://chitgma.org/scales/who5) |

---

## 2. Multi-Specialty Clinical Pathways & Guideline Overlays (10 Pathways · 7 Diaries · 85 Guidelines)

Structured dataset: [`data/clinical_pathways.json`](data/clinical_pathways.json) — covers clinical guideline references across **5 jurisdictions (`RU`, `EU`, `UK`, `DE`, `US`)** with ICD-10 and ICD-11 codes.

| Pathway ID | Clinical Pathway | Primary Specialty | ICD-10 | Core Scales |
|---|---|---|---|---|
| `carpal_tunnel` | Carpal tunnel syndrome — neuro-orthopaedic pathway | `neurology` | G56.0 | peg3, dn4, bctq |
| `chronic_prostatitis` | Chronic prostatitis and LUTS — urology pathway | `urology` | N41.1, N40 | ipss, peg3 |
| `hypertension` | Arterial hypertension — internal medicine pathway | `therapy` | I10, I11 | who5 |
| `inguinal_hernia` | Inguinal hernia — perioperative surgical pathway | `surgery` | K40 | peg3 |
| `insomnia_chronic` | Chronic insomnia — sleep medicine pathway | `somnology` | G47.0, F51.0 | ais8_rem, sleep_chrono |
| `migraine` | Migraine — base encounter pathway | `neurology` | G43.0, G43.1, G43.9 | red_flags_snnoop10, midas |
| `phlebectomy` | Phlebectomy — perioperative pathway | `surgery_vascular` | I83.9 | peg3 |
| `postpartum_recovery` | Postpartum recovery — obstetric and psychological pathway | `obgyn` | O90, F53.0 | epds, who5 |
| `prediabetes_metabolic` | Prediabetes and metabolic disorders — internal medicine pathway | `therapy` | R73.0, E66 | findrisc, who5 |
| `septoplasty` | Septoplasty — ENT perioperative pathway | `ent` | J34.2 | nose |

---

## 3. Core Interactive & Objective Assessments on `chitgma.org`

- **Headache & Migraine:** [Migraine Screen (EN)](https://chitgma.org/en/migraine-test) · [Тест мигрени (RU)](https://chitgma.org/migraine-test) · [30-Day Headache Diary (EN)](https://chitgma.org/en/headache-diary) · [Дневник головной боли (RU)](https://chitgma.org/headache-diary)
- **Objective Neuro-Cognitive & Motor Tests (millisecond telemetry, Zero-PII):**
  - [Schulte Tables](https://chitgma.org/en/schulte-test) · [Таблицы Шульте](https://chitgma.org/schulte-test)
  - [Stroop Interference Test](https://chitgma.org/stroop-test)
  - [Raven Progressive Matrices](https://chitgma.org/en/raven-test) · [Матрицы Равена](https://chitgma.org/raven-test)
  - [Reaction Time (PVT / Oculomotor SRT / Poffenberger CUD)](https://chitgma.org/en/reaction-test) · [Тест реакции](https://chitgma.org/reaction-test)
  - Finger Tapping Kinematics (`tapping`) & Digital Trail Making Test (`dtmt`)
- **Affective & Attention Screening:** [Anxiety & Depression (PHQ-4/9, GAD-7)](https://chitgma.org/anxiety-depression-test) · [Adult ADHD Screen (ASRS)](https://chitgma.org/adhd-asrs5)

---

## 4. Full Bibliographic Canon (58 Validated Instruments)

Structured dataset: [`data/canon_index.json`](data/canon_index.json)

<details>
<summary>Expand full table of all 58 PubMed/Crossref-verified instruments</summary>

| ID | Instrument | Domain | License | Range | Reference |
|---|---|---|---|---|---|
| `id_migraine` | ID-Migraine | `P` | `open_academic` | `0–3` | [PMID:12913201](https://pubmed.ncbi.nlm.nih.gov/12913201/) · [DOI](https://doi.org/10.1212/01.wnl.0000078940.53438.83) |
| `midas` | MIDAS (Migraine Disability Assessment) | `P` | `open_academic` | `0–450` | [PMID:11294956](https://pubmed.ncbi.nlm.nih.gov/11294956/) · [DOI](https://doi.org/10.1212/wnl.56.suppl_1.s20) |
| `vars` | VARS (Visual Aura Rating Scale) | `P` | `open_academic` | `0–10` | [PMID:16162257](https://pubmed.ncbi.nlm.nih.gov/16162257/) · [DOI](https://doi.org/10.1111/j.1468-2982.2005.00955.x) |
| `phq4` | PHQ-4 (Ultra-Brief Anxiety & Depression Screen: GAD-2 + PHQ-2) | `A` | `public_domain` | `0–12` | [PMID:19996233](https://pubmed.ncbi.nlm.nih.gov/19996233/) · [DOI](https://doi.org/10.1176/appi.psy.50.6.613) |
| `phq9` | PHQ-9 (Patient Health Questionnaire-9) | `A` | `public_domain` | `0–27` | [PMID:11556941](https://pubmed.ncbi.nlm.nih.gov/11556941/) · [DOI](https://doi.org/10.1046/j.1525-1497.2001.016009606.x) |
| `gad7` | GAD-7 (Generalized Anxiety Disorder-7) | `A` | `public_domain` | `0–21` | [PMID:16717171](https://pubmed.ncbi.nlm.nih.gov/16717171/) · [DOI](https://doi.org/10.1001/archinte.166.10.1092) |
| `ais8` | AIS-8 / AIS-3 (Athens Insomnia Scale, ICD-10) | `S` | `open_academic` | `0–24` | [PMID:11033374](https://pubmed.ncbi.nlm.nih.gov/11033374/) · [DOI](https://doi.org/10.1016/s0022-3999(00)00095-7) |
| `rmeq` | rMEQ (Reduced Morningness-Eveningness Questionnaire, Adan & Almirall 1991) | `S` | `open_academic` | `4–25` | [DOI](https://doi.org/10.1016/0191-8869(91)90110-w) |
| `asrs5_attention_screen` | Attention & Mental Fatigue Screen (vs WHO ASRS-5 Ustun et al. 2017) | `C` | `open_academic` | `0–20` | [PMID:28384801](https://pubmed.ncbi.nlm.nih.gov/28384801/) · [DOI](https://doi.org/10.1001/jamapsychiatry.2017.0298) |
| `ucla3` | UCLA-3 (Three-Item Loneliness Scale, Hughes et al. 2004) | `D` | `open_academic` | `3–9` | [PMID:18504506](https://pubmed.ncbi.nlm.nih.gov/18504506/) · [DOI](https://doi.org/10.1177/0164027504268574) |
| `bbgs` | BBGS (Brief Biosocial Gambling Screen — Gambling / Betting / High-Risk Trading) | `R` | `public_domain` | `0–3` | [PMID:20181303](https://pubmed.ncbi.nlm.nih.gov/20181303/) · [DOI](https://doi.org/10.1177/070674371005500204) |
| `audit_c` | AUDIT-C (WHO Alcohol Use Disorders Identification Test — Concise) | `R` | `public_domain` | `0–12` | [PMID:9835306](https://pubmed.ncbi.nlm.nih.gov/9835306/) · [DOI](https://doi.org/10.1111/j.1530-0277.1998.tb03991.x) |
| `hsi` | HSI (Heaviness of Smoking Index — adapted for all nicotine forms) | `R` | `open_academic` | `0–6` | [PMID:2758152](https://pubmed.ncbi.nlm.nih.gov/2758152/) · [DOI](https://doi.org/10.1111/j.1360-0443.1989.tb03059.x) |
| `taps1` | TAPS-1 (NIDA Tobacco, Alcohol, Prescription Medication, and Other Substance Use Tool) | `R` | `public_domain` | `0–4` | [PMID:27595276](https://pubmed.ncbi.nlm.nih.gov/27595276/) · [DOI](https://doi.org/10.7326/M16-0317) |
| `ehi_annett_laterality` | Edinburgh Handedness Inventory (Oldfield 1971) & Annett (1970) Laterality | `N` | `open_academic` | `-100–100` | [PMID:5146491](https://pubmed.ncbi.nlm.nih.gov/5146491/) · [DOI](https://doi.org/10.1016/0028-3932(71)90067-4) |
| `hit6_restricted` | HIT-6 (Headache Impact Test-6) — RESTRICTED / LEGACY READ-ONLY | `P` | `paid_restricted` | `36–78` | [PMID:14651415](https://pubmed.ncbi.nlm.nih.gov/14651415/) · [DOI](https://doi.org/10.1023/a:1026119331193) |
| `hads_restricted` | HADS (Hospital Anxiety and Depression Scale) — RESTRICTED / LEGACY READ-ONLY | `A` | `paid_restricted` | `0–21` | [PMID:6880820](https://pubmed.ncbi.nlm.nih.gov/6880820/) · [DOI](https://doi.org/10.1111/j.1600-0447.1983.tb09716.x) |
| `isi_restricted` | ISI (Insomnia Severity Index) — RESTRICTED / NOT USED IN PUBLIC FUNNEL | `S` | `paid_restricted` | `0–28` | [PMID:11438246](https://pubmed.ncbi.nlm.nih.gov/11438246/) · [DOI](https://doi.org/10.1016/s1389-9457(00)00065-4) |
| `bps` | BPS (Brief Pornography Screen, Kraus et al. 2020) | `R` | `public_domain` | `0–10` | [PMID:32644937](https://pubmed.ncbi.nlm.nih.gov/32644937/) · [DOI](https://doi.org/10.1556/2006.2020.00038) |
| `ppcs6` | PPCS-6 (Problematic Pornography Consumption Scale — Short Version, Bothe et al. 2021) | `R` | `open_academic` | `6–42` | [PMID:31995398](https://pubmed.ncbi.nlm.nih.gov/31995398/) · [DOI](https://doi.org/10.1080/00224499.2020.1716205) |
| `bsas` | BSAS (Bergen Shopping Addiction Scale, Andreassen et al. 2015) | `R` | `open_academic` | `0–28` | [PMID:26441749](https://pubmed.ncbi.nlm.nih.gov/26441749/) · [DOI](https://doi.org/10.3389/fpsyg.2015.01374) |
| `rli` | RLI (Risky Loot-Box Index — Loot Boxes / Gacha / Skins, Brooks & Clark 2019) | `R` | `open_academic` | `5–25` | [PMID:31030176](https://pubmed.ncbi.nlm.nih.gov/31030176/) · [DOI](https://doi.org/10.1016/j.addbeh.2019.04.009) |
| `bsmas` | BSMAS (Bergen Social Media Addiction Scale, Andreassen et al. 2017 / Banyai et al. 2017) | `R` | `open_academic` | `6–30` | [PMID:27072491](https://pubmed.ncbi.nlm.nih.gov/27072491/) · [DOI](https://doi.org/10.1016/j.addbeh.2016.03.006) |
| `durel` | DUREL (Duke University Religion Index, Koenig & Bussing 2010) | `R` | `open_academic` | `5–27` | [DOI](https://doi.org/10.3390/rel1010078) |
| `mds16` | MDS-16 (Maladaptive Daydreaming Scale, Somer et al. 2016 / Soffer-Dudek et al. 2020) | `R` | `open_academic` | `0–100` | [PMID:26707384](https://pubmed.ncbi.nlm.nih.gov/26707384/) · [DOI](https://doi.org/10.1016/j.concog.2015.12.001) |
| `asrs_v11_part_a` | WHO ASRS v1.1 Part A (6-Item Adult ADHD Screener, Kessler et al. 2005) | `C` | `public_domain` | `0–6` | [PMID:15841682](https://pubmed.ncbi.nlm.nih.gov/15841682/) · [DOI](https://doi.org/10.1017/s0033291704002892) |
| `gdt4` | WHO GDT (Gaming Disorder Test — ICD-11, Pontes et al. 2021) | `R` | `open_academic` | `4–20` | [DOI](https://doi.org/10.1007/s11469-019-00088-z) |
| `gats_tobacco` | WHO/CDC GATS (Global Adult Tobacco Survey — Initiation, Pattern, Economics & Quit Module) | `R` | `public_domain` | `0–4` | [PMID:22901888](https://pubmed.ncbi.nlm.nih.gov/22901888/) · [DOI](https://doi.org/10.1016/S0140-6736(12)61085-X) |
| `dfs_flourishing` | DFS (Digital Flourishing Scale, Janicke-Bowles et al. 2023) | `R` | `open_academic` | `1–5` | [DOI](https://doi.org/10.1007/s10902-023-00619-5) |
| `scam_susceptibility_boyle` | Scam Susceptibility / Scam Awareness Scale (James, Boyle & Bennett 2014; Boyle et al. 2019, Rush MAP) | `R` | `open_academic` | `1–7` | [PMID:30986826](https://pubmed.ncbi.nlm.nih.gov/30986826/) · [DOI](https://doi.org/10.7326/M18-2711) |
| `peg3` | PEG-3 (Pain, Enjoyment of Life and General Activity Scale, Krebs et al. 2009) | `P` | `public_domain` | `0–10` | [PMID:19418100](https://pubmed.ncbi.nlm.nih.gov/19418100/) · [DOI](https://doi.org/10.1007/s11606-009-0981-1) |
| `csi9` | CSI-9 (Central Sensitization Inventory — 9-Item Short Form, Nishigami et al. 2018) | `P` | `cc_by_4_0` | `0–36` | [PMID:29975754](https://pubmed.ncbi.nlm.nih.gov/29975754/) · [DOI](https://doi.org/10.1371/journal.pone.0200152) |
| `cmq5` | CMQ-5 (Conspiracy Mentality Questionnaire, Bruder et al. 2013) | `R` | `cc_by` | `0–20` | [PMID:23641227](https://pubmed.ncbi.nlm.nih.gov/23641227/) · [DOI](https://doi.org/10.3389/fpsyg.2013.00225) |
| `medical_conspiracy_oliver` | Medical Conspiracy Theories Framework (Oliver & Wood 2014, JAMA Internal Medicine) | `R` | `open_academic` | `0–3` | [PMID:24638266](https://pubmed.ncbi.nlm.nih.gov/24638266/) · [DOI](https://doi.org/10.1001/jamainternmed.2014.190) |
| `etmcq` | ETMCQ (Epistemic Trust, Mistrust and Credulity Questionnaire, Campbell & Fonagy et al. 2021) | `R` | `cc_by_4_0` | `15–105` | [PMID:33861805](https://pubmed.ncbi.nlm.nih.gov/33861805/) · [DOI](https://doi.org/10.1371/journal.pone.0250264) |
| `css12` | CSS-12 (Cyberchondria Severity Scale — 12-Item Short Form, McElroy et al. 2019) | `A` | `open_academic` | `12–60` | [PMID:31013440](https://pubmed.ncbi.nlm.nih.gov/31013440/) · [DOI](https://doi.org/10.1089/cyber.2018.0624) |
| `eheals` | eHEALS (eHealth Literacy Scale, Norman & Skinner 2006, JMIR) | `R` | `cc_by` | `8–40` | [PMID:17213046](https://pubmed.ncbi.nlm.nih.gov/17213046/) · [DOI](https://doi.org/10.2196/jmir.8.4.e27) |
| `visual_snow_puledda` | Visual Snow Syndrome Diagnostic Criteria (Puledda, Schankin & Goadsby 2020, Neurology; ICHD-3 A1.4.6) | `P` | `open_academic` | `0–3` | [PMID:31941797](https://pubmed.ncbi.nlm.nih.gov/31941797/) · [DOI](https://doi.org/10.1212/WNL.0000000000008909) |
| `aura_occipital_epilepsy_panayiotopoulos` | Migraine Aura vs Occipital / Focal Epilepsy Differential (Panayiotopoulos 1999, JNNP; ILAE 2017) | `P` | `open_academic` | `0–4` | [PMID:10201433](https://pubmed.ncbi.nlm.nih.gov/10201433/) · [DOI](https://doi.org/10.1136/jnnp.66.4.536) |
| `pediatric_anesthesia_mask` | Pediatric Multiple General Anesthesia Neurodevelopment (MASK Study, Warner et al. 2018, Anesthesiology) | `C` | `open_academic` | `0–3` | [PMID:29672337](https://pubmed.ncbi.nlm.nih.gov/29672337/) · [DOI](https://doi.org/10.1097/ALN.0000000000002232) |
| `switched_handedness_siebner` | Forced Handedness Switching & Premotor Reorganization (Siebner et al. 2002, J Neurosci) | `M` | `open_academic` | `0–3` | [PMID:11923446](https://pubmed.ncbi.nlm.nih.gov/11923446/) · [DOI](https://doi.org/10.1523/JNEUROSCI.22-07-02816.2002) |
| `unsecured_debt_richardson` | Unsecured Debt & Mental Health / Suicide Meta-Analysis (Richardson, Elliott & Roberts 2013, 65 studies) | `R` | `open_academic` | `0–3` | [PMID:24121465](https://pubmed.ncbi.nlm.nih.gov/24121465/) · [DOI](https://doi.org/10.1016/j.cpr.2013.08.009) |
| `eai6_exercise_addiction` | Exercise Addiction Inventory (EAI-6) | `R (Exercise Addiction / Compulsive Fitness)` | `open_academic` | `6..30 (Likert 1..5)` | [PMID:15911594](https://pubmed.ncbi.nlm.nih.gov/15911594/) · [DOI](https://doi.org/10.1136/bjsm.2004.017020) |
| `orthosomnia_baron2017` | Orthosomnia (Tracker-Induced Perfectionistic Sleep Anxiety, Baron et al., 2017) | `S / R (Wearable Biohacking & Sleep Confounder)` | `open_academic` | `Behavioral anchor 0..3 inside Chita-OrthoBio-6` | [PMID:27855740](https://pubmed.ncbi.nlm.nih.gov/27855740/) · [DOI](https://doi.org/10.5664/jcsm.6472) |
| `ioc_reds_2023` | IOC Consensus Statement on Relative Energy Deficiency in Sport (RED-S, Mountjoy et al., 2023) | `P / F / R (Energy Deficiency, Overtraining & Migraine A3/A1 Confounder)` | `open_academic` | `Behavioral anchor 0..3 inside Chita-OrthoBio-6` | [PMID:37752011](https://pubmed.ncbi.nlm.nih.gov/37752011/) · [DOI](https://doi.org/10.1136/bjsports-2023-106994) |
| `dcq_dysmorphic_concern` | Dysmorphic Concern Questionnaire (DCQ, Oosthuizen et al., 1998) | `A / R (Appearance & Bodily Vulnerability Distress)` | `open_academic` | `0..21 (adapted appearance/alopecia/height distress anchor 0..3 in Chita-RSD-6)` | [PMID:9565194](https://pubmed.ncbi.nlm.nih.gov/9565194/) · [DOI](https://doi.org/10.3109/00048679809062719) |
| `rsq_rejection_sensitivity` | Rejection Sensitivity Model & Questionnaire (RSQ, Downey & Feldman, 1996) | `A / R (Interpersonal Rejection Sensitivity & Relational Fatalism)` | `open_academic` | `Dimensional expectation x concern (anchored 0..3 in Chita-RSD-6)` | [PMID:8667172](https://pubmed.ncbi.nlm.nih.gov/8667172/) · [DOI](https://doi.org/10.1037//0022-3514.70.6.1327) |
| `snnoop10_red_flags` | SNNOOP10 Red Flags for Secondary Headaches (Do et al., 2019, Neurology) | `P (Secondary Headache Safety / Red Flags + TBI + BP)` | `open_academic` | `Binary/ordinal red-flag screen (any acute SNNOOP10 flag -> urgent in-person neuro evaluation)` | [PMID:30587518](https://pubmed.ncbi.nlm.nih.gov/30587518/) · [DOI](https://doi.org/10.1212/WNL.0000000000006697) |
| `ehf_esc_hormonal_migraine` | EHF/ESC Consensus on Hormonal Contraceptives & Stroke Risk in Migraine (Sacco et al., 2017) | `P / F (Female Hormonal Axis, Menstrual Migraine, COC+Aura Stroke Risk, Pregnancy)` | `open_academic` | `0..3 with not_applicable option for males / non-reproductive users` | [PMID:29086160](https://pubmed.ncbi.nlm.nih.gov/29086160/) · [DOI](https://doi.org/10.1186/s10194-017-0815-1) |
| `stop_bang_osa` | STOP-Bang Obstructive Sleep Apnea Screen (Chung et al., 2008, Anesthesiology) | `S / P / C (OSA, Bruxism/TMJ & Restless Legs Confounders)` | `open_academic` | `STOP-Bang self-report 0..6 (cutoff >=3 or witnessed apnea) + bruxism (0..2) + RLS (0..2)` | [PMID:18431116](https://pubmed.ncbi.nlm.nih.gov/18431116/) · [DOI](https://doi.org/10.1097/ALN.0b013e31816d83e4) |
| `pc_ptsd_5` | Primary Care PTSD Screen for DSM-5 (PC-PTSD-5, Prins et al., 2016, US VA Public Domain) | `A (Trauma & PTSD Screening)` | `open_academic` | `0..5 yes/no past-month items (prefer_not_to_say supported)` | [PMID:27170304](https://pubmed.ncbi.nlm.nih.gov/27170304/) · [DOI](https://doi.org/10.1007/s11606-016-3703-5) |
| `ace_felitti1998` | Adverse Childhood Experiences Framework (ACE Study, Felitti et al., 1998) | `A / P / R (Developmental Adversity Shared Root)` | `open_academic` | `Non-retraumatizing brief 0..3 anchor with prefer_not_to_say opt-out` | [PMID:9635069](https://pubmed.ncbi.nlm.nih.gov/9635069/) · [DOI](https://doi.org/10.1016/s0749-3797(98)00017-8) |
| `brs6_resilience` | Brief Resilience Scale (BRS-6, Smith et al., 2008, Int J Behav Med) | `Protective Factor (Psychological Resilience)` | `open_academic` | `Mean 1.0..5.0 (Likert 1..5; items 2, 4, 6 reverse-scored as 6 - x)` | [PMID:18696313](https://pubmed.ncbi.nlm.nih.gov/18696313/) · [DOI](https://doi.org/10.1080/10705500802222972) |
| `prapare_sdoh` | PRAPARE (Protocol for Responding to and Assessing Patient Assets, Risks, and Experiences) | `S (Social Determinants of Health & Non-PII Structural Context)` | `open_academic` | `Categorical SDoH clusters (education, household, caregiving, housing stability, material security)` | [PMID:39764771](https://pubmed.ncbi.nlm.nih.gov/39764771/) · [DOI](https://doi.org/10.1002/nur.22440) |
| `eu_silc_msd13` | EU-SILC Material and Social Deprivation Indicator (MSD-13, Guio et al., 2017) | `S (Material Deprivation & Household Resilience)` | `open_academic` | `0..10 composite material deprivation index in social_sdoh_ses (appliance replacement, income tier, savings buffer, debt ratio, housing/shocks)` | [DOI](https://doi.org/10.2785/33408) |
| `macarthur_sss` | MacArthur Scale of Subjective Social Status (Adler et al., 2000) | `S (Subjective Socioeconomic Status Ladder)` | `public_domain` | `1..10 ladder rungs (1=lowest, 10=highest) + prefer_not_to_say` | [PMID:11129362](https://pubmed.ncbi.nlm.nih.gov/11129362/) · [DOI](https://doi.org/10.1037/0278-6133.19.6.586) |
| `jis4_job_insecurity` | Job Insecurity Scale (JIS-4, Vander Elst, De Witte & De Cuyper, 2014) | `S (Occupational / Income Precarity)` | `open_academic` | `0..3 single-item occupational precarity anchor in social_sdoh_ses (0=stable .. 3=high risk/anxiety)` | [DOI](https://doi.org/10.1080/1359432X.2012.745989) |
| `rlms_hse_panel` | RLMS-HSE Panel Stratification Anchor (Kozyreva, Kosolapov & Popkin, 2016) | `S (Regional Settlement, Education & Income-Shock Stratification)` | `open_academic` | `Non-PII settlement type, education tier, subjective purchasing power, and 12-month economic shocks` | [PMID:26874929](https://pubmed.ncbi.nlm.nih.gov/26874929/) · [DOI](https://doi.org/10.1093/ije/dyv357) |

</details>

---

## Repository Structure

```text
chitgma-clinical-scales/
├── README.md                    # Bilingual project overview & verified index (EN / RU)
├── METHODOLOGY.md               # Zero-PII architecture, psychometric provenance & BYO-AI spec
├── CITATION.cff                 # Machine-readable academic citation (GitHub & Zenodo)
├── .zenodo.json                 # Automated Zenodo DOI deposit metadata
├── LICENSE                      # CC-BY-4.0 + third-party clinical scale attribution notice
└── data/
    ├── scales_registry.json     # 11 DOI-verified clinical scale metadata & scoring bands
    ├── canon_index.json         # 58 PubMed/Crossref-verified instruments (metadata & cutoffs)
    └── clinical_pathways.json   # 10 pathways, 7 diaries, 85 guidelines (RU/EU/UK/DE/US)
```

---

## Русская версия — Открытый реестр клинических шкал и Zero-PII методология ЧГМА

Репозиторий содержит открытые машиночитаемые метаданные валидированных клинических шкал, библиографический канон (PubMed PMID / Crossref DOI), клинико-маршрутную карту по 10 направлениям и 85 клиническим рекомендациям (`RU`, `EU`, `UK`, `DE`, `US`), а также описание архитектуры **Zero-PII** некоммерческой академической платформы **[chitgma.org](https://chitgma.org/)** (Кафедра медицинской физики и цифровой медицины Читинской государственной медицинской академии, ЧГМА).

- **Живая платформа:** [https://chitgma.org](https://chitgma.org/) · [Каталог 74 инструментов](https://chitgma.org/catalog) · [Для врачей](https://chitgma.org/for-doctors) · [О проекте](https://chitgma.org/about)
- **Приватность Zero-PII:** без сбора ФИО и телефонов, без рекламы, платных расшифровок и сторонних трекеров; доступ врача — только по одноразовому коду/PIN с согласия пациента; экспорт готового PDF к приёму и обезличенного Markdown для анализа с ИИ.
- **Юридическая чистота:** в репозитории публикуются только библиографические метаданные, диапазоны баллов, пороги интерпретации и коды МКБ-10/11 — без текстов платных/проприетарных опросников (`HIT-6`, `HADS`, `ISI` явно помечены как `paid_restricted`).
- **Медицинский дисклеймер:** платформа и справочный реестр предназначены для скрининга, самонаблюдения, подготовки к приёму и академических исследований и не заменяют очную консультацию врача.

---

## How to Cite

Use GitHub's **"Cite this repository"** button (powered by [`CITATION.cff`](CITATION.cff)) or cite the archived Zenodo release once minted.
