# TREC 2022 Ground Truth — Patient trec-20226 (Malignant Pleural Mesothelioma)

Official ground-truth relevance judgments from the **TREC 2022 Clinical Trials Track**
for patient `trec-20226`, a 61-year-old male with malignant pleural mesothelioma.

## Source

- **TREC 2022 Clinical Trials Track**: https://www.trec-cds.org/2022.html
- **TrialGPT dataset**: https://github.com/ncbi-nlp/TrialGPT/tree/main/dataset/trec_2022
- **Trial criteria corpus**: `trial_info.json` (448,631 trials from ClinicalTrials.gov)
- **Qrels**: `trec_2022/qrels/test.tsv` — official NIST relevance judgments

## Dataset Files

| File | Format | Size | Description |
|------|--------|------|-------------|
| `patient.jsonl` | JSONL (1 row) | 2.7 KB | Patient EHR text, numbered sentences, structured profile |
| `corpus.jsonl` | JSONL (647 rows) | 1.7 MB | All judged clinical trials with full inclusion/exclusion criteria |
| `qrels.tsv` | TSV | 16 KB | Official TREC relevance judgments: `query-id → corpus-id → score` |
| `expected_outcomes.json` | JSON | 50 KB | Grouped trial lists by label, patient summary, scoring expectations |

## Connection Logic

```
patient.jsonl                    qrels.tsv                      corpus.jsonl
┌──────────────────┐          ┌──────────────────────┐       ┌──────────────────────┐
│_id: "trec-20226" │◄────────►│query-id: trec-20226  │       │_id: "NCT00002622"    │
│text: "A 61-year… │          │corpus-id: NCT00002622│◄─────►│brief_title: "Talc…"  │
│structured_profile│          │score: 2              │       │inclusion_criteria: … │
│  age: 61         │          │                      │       │exclusion_criteria: … │
│  diagnosis: meso…│          │corpus-id: NCT00079235│       │brief_summary: …      │
└──────────────────┘          │score: 1              │       └──────────────────────┘
                              │                      │        (647 trial records)
                              │corpus-id: NCT00000644│
                              │score: 0              │
                              │ …(647 total lines)   │
                              └──────────────────────┘

  expected_outcomes.json
  ┌─────────────────────────────────────────────┐
  │ References patient._id and corpus._id       │
  │ Groups trials into:                         │
  │   eligible_trials[]    → label 2 (118 NCTs) │
  │   partial_trials[]     → label 1  (20 NCTs) │
  │   excluded_trials[]    → label 0 (509 NCTs) │
  └─────────────────────────────────────────────┘
```

### Join Keys

- **Patient → Qrels**: `patient._id == qrels.query-id`
- **Qrels → Corpus**: `qrels.corpus-id == corpus._id`
- **Expected Outcomes → Corpus**: `expected_outcomes.*.nct_id == corpus._id`

## Label Distribution

| Score | Label | Count | Meaning |
|-------|-------|-------|---------|
| **2** | Eligible | 118 | Patient meets trial criteria; disease/condition match confirmed |
| **1** | Partially relevant | 20 | Related disease/procedure but some criteria unmet or unclear |
| **0** | Not relevant / Excluded | 509 | Patient does not match the trial's target population |
| | **Total** | **647** | |

## Patient Summary

| Field | Value |
|-------|-------|
| **ID** | trec-20226 |
| **Age/Sex** | 61-year-old male |
| **Primary Diagnosis** | Malignant pleural mesothelioma (epithelioid type) |
| **Key Biopsy Finding** | Epithelioid-type cells with very long microvilli |
| **Imaging** | CT: left-sided pleural effusion, nodular pleural thickening |
| **Thoracentesis** | Bloody pleural fluid |
| **Smoking** | 2 packs/day × 30 years (60 pack-years, current smoker) |
| **Comorbidities** | Hypertension, hypercholesterolemia, peptic ulcer disease |
| **Vitals** | Normal |

## Trial Categories in Ground Truth

### Label 2 — Eligible (118 trials)

Dominant categories:
- **Mesothelioma treatment trials** — chemotherapy (pemetrexed + cisplatin), immunotherapy, gene therapy
- **Pleural effusion management** — pleurodesis, indwelling pleural catheters, drainage studies
- **Pleural disease diagnostics** — thoracoscopy, biopsy methods, biomarker studies
- **Thoracic oncology** — lung cancer screening, breath tests applicable to this patient

Example eligible trials:
| NCT ID | Trial Name |
|--------|-----------|
| NCT00005636 | Cisplatin ± Pemetrexed in Malignant Mesothelioma |
| NCT01766739 | Intra-pleural GL-ONC1 (Vaccinia Virus) in Lung Cancer |
| NCT03507452 | Thorium-227 in Advanced Malignant Pleural Mesothelioma |
| NCT04322136 | IPC Plus Talc vs VATS for Malignant Pleural Effusion |
| NCT00896285 | First Therapeutic Intervention in Malignant Pleural Effusion |

### Label 1 — Partially Relevant (20 trials)

Trials that address related conditions but have criteria mismatches:
| NCT ID | Trial Name | Why Partial |
|--------|-----------|-------------|
| NCT00079235 | CCI-779 in Stage IIIB/IV NSCLC | Requires confirmed NSCLC (patient has mesothelioma) |
| NCT03550027 | IPC for Trapped Lung | Pleural disease overlap but different mechanism |
| NCT04300244 | Nivolumab + Ipilimumab ± UV1 in Mesothelioma | Second-line (treatment history unclear) |
| NCT03583931 | Fibrinolytic Therapy for Parapneumonic Effusion | Effusion overlap but different etiology |

### Label 0 — Excluded (509 trials)

Trials targeting completely unrelated conditions (HIV, diabetes, pediatric diseases, etc.).

## Usage

```python
import json
from collections import Counter

GT = "trial_matching_agent/data/trec2022_ground_truth"

# Load all files
with open(f"{GT}/patient.jsonl") as f:
    patient = json.loads(f.readline())

trials = {}
with open(f"{GT}/corpus.jsonl") as f:
    for line in f:
        t = json.loads(line)
        trials[t["_id"]] = t

qrels = {}
with open(f"{GT}/qrels.tsv") as f:
    next(f)  # skip header
    for line in f:
        qid, cid, score = line.strip().split("\t")
        qrels.setdefault(qid, {})[cid] = int(score)

with open(f"{GT}/expected_outcomes.json") as f:
    expected = json.load(f)

# Iterate over patient-trial pairs with labels
patient_qrels = qrels[patient["_id"]]
labels = Counter(patient_qrels.values())
print(f"Patient {patient['_id']}: {len(patient_qrels)} trials")
print(f"  Eligible: {labels[2]}, Partial: {labels[1]}, Excluded: {labels[0]}")

for nct_id, score in list(patient_qrels.items())[:5]:
    trial = trials[nct_id]
    label_text = {0: "excluded", 1: "partial", 2: "eligible"}[score]
    print(f"  {nct_id} ({label_text}): {trial['brief_title'][:60]}")
```

## Relationship to Demo Dataset

The files in the **parent directory** (`trec2022_nsclc_*.{jsonl,tsv,json}`) contain a
curated 6-trial subset designed for pipeline demonstration with balanced labels (2/2/2).
This `trec2022_ground_truth/` folder contains the **complete official TREC judgments**
(647 trials) for the same patient.

| Aspect | Demo Dataset (parent dir) | Ground Truth (this dir) |
|--------|--------------------------|------------------------|
| Location | `data/trec2022_nsclc_*` | `data/trec2022_ground_truth/` |
| Patient | trec2022-topic1 (synthetic) | trec-20226 (TREC official) |
| Trials | 6 (curated) | 647 (all judged) |
| Labels | 2/2/2 balanced | 118/20/509 natural |
| Purpose | Pipeline demo & walkthrough | Evaluation & benchmarking |
| Criteria | Hand-written expected matching | Official NIST qrels |
