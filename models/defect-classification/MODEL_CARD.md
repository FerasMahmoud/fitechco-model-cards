# Model Card: `fitech-defect-v1`

Visual triage of weld, concrete, and structural defects from inspection photography and drone imagery. The model is a screening tool — not a substitute for certified inspection.

> **Status:** Pilot.
> **Released:** 2026-04-30
> **Card version:** 1.0
> **Card last updated:** 2026-05-09

---

## Model details

| Field | Value |
| --- | --- |
| **Model name** | `fitech-defect-v1` |
| **Architecture** | DINOv3-base feature extractor + multi-head classifier (per defect category) |
| **Parameters** | 86M (backbone) + 12M (heads) |
| **Input** | 1024x1024 RGB, 8-bit |
| **Output** | Multi-label probabilities across 14 defect categories + "no defect detected" |
| **Framework** | PyTorch 2.5, ONNX |
| **License (weights)** | Proprietary, evaluation under NDA |
| **License (this card)** | CC-BY-4.0 |
| **Maintainer** | FI Tech Vision Research, `research@fitechco.com` |

### Defect categories

Welds: porosity, undercut, slag inclusion, lack of fusion, cracking.
Concrete: spalling, honeycombing, exposed rebar, surface cracking, efflorescence.
Structural: corrosion, paint failure, deformation, missing fastener.

---

## Intended uses

- **Triage** of inspection photography to prioritize human inspector attention.
- **Drone-imagery batch analysis** for facade and bridge surveys.
- **Trend tracking** of defect prevalence across asset portfolios.

A "defect detected" output flags an asset for human inspection. A "no defect detected" output does **not** clear an asset for service.

---

## Out-of-scope uses

- **Certification or sign-off** of welds, structures, or assets. Use a certified inspector following AWS, ASME, ACI, or applicable regional codes.
- **Crack-width measurement.** This is a classification model, not a measurement model.
- **Subsurface defects.** Visual only — no NDT replacement (UT, RT, MT, PT).
- **Materials outside the training distribution** (e.g. composite repair, exotic alloys).

---

## Training data

- **Volume:** `[VERIFY-SME]` images, multi-labeled.
- **Source:** Inspection archives from FI Tech Saudi-site partners (anonymized, asset-IDs scrambled), plus public datasets (SDNET2018, METU concrete defect, weld defect public sets).
- **Annotation:** Cross-referenced with original inspection-report verdicts where available. Disagreements between auto-label and report verdict flagged for senior review.
- **Imbalance:** Heavy class imbalance (most images have no defect). Trained with focal loss + class-balanced sampling.

---

## Evaluation

`[VERIFY-SME]` — pilot deployment metrics pending.

### Per-category metrics

| Category | F1 | Precision | Recall |
| --- | --- | --- | --- |
| Weld: porosity | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` |
| Weld: undercut | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` |
| Concrete: spalling | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` |
| Concrete: honeycombing | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` |
| Structural: corrosion | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` |
| ... | | | |

### Triage value

| Metric | Value |
| --- | --- |
| Reduction in inspector image-review time | `[VERIFY-SME]` |
| Recall at the operating point used in pilot | `[VERIFY-SME]` |
| Inter-rater agreement (model vs. senior inspector) | `[VERIFY-SME]` |

### Inference performance

| Hardware | Precision | Throughput (img/s) |
| --- | --- | --- |
| L4 server (batch 16) | FP16 | `[VERIFY-SME]` |
| Jetson Orin NX 16GB | FP16 | `[VERIFY-SME]` |
| Xeon Gold 6438Y (OpenVINO, batch 4) | INT8 | `[VERIFY-SME]` |

---

## Ethical considerations

### Safety-critical context

Defects in welds and concrete have life-safety implications. We document this prominently in product UI:

> "FI Tech defect screening is an AI assist. It is not a replacement for certified inspection. Do not place an asset in service based on a model output alone."

### Liability boundary

Customer contracts include explicit clauses establishing that final defect verdicts and asset-disposition decisions remain with the customer's certified inspection function.

### PDPL applicability

Defect imagery typically contains no personal data. Where inspection photographs incidentally capture workers, face-blur is applied at ingest. Asset and project identifiers are pseudonymized when imagery is used for retraining under data-sharing addenda.

### Bias

Training data is dominated by Saudi industrial environments and lighting. Performance on imagery from other regions, climates, or asset types is unvalidated. Pilot deployments outside this envelope require revalidation.

---

## Citation

```bibtex
@misc{fitech_defect_v1_2026,
  title  = {fitech-defect-v1: Visual Triage of Weld, Concrete, and Structural Defects},
  author = {{FI Tech Vision Research Team}},
  year   = {2026},
  url    = {https://github.com/fitechco/fitechco-model-cards/tree/main/models/defect-classification},
  note   = {Model card v1.0, pilot status}
}
```

---

## Changelog

- **2026-05-09** v1.0 — initial public release, pilot. Metrics `[VERIFY-SME]`.
