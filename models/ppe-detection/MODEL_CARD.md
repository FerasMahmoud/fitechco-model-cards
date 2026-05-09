# Model Card: `fitech-ppe-v3`

PPE (Personal Protective Equipment) detection model for construction and industrial sites. Detects hard hat, hi-vis vest, gloves, safety glasses, and full-body harness on workers in real time.

> **Status:** Production. Deployed across multiple Saudi mega-project sites.
> **Released:** 2026-04-12
> **Card version:** 1.0
> **Card last updated:** 2026-05-09

---

## Model details

| Field | Value |
| --- | --- |
| **Model name** | `fitech-ppe-v3` |
| **Architecture** | YOLO26-m, fine-tuned from COCO checkpoint |
| **Parameters** | 21.4M |
| **Input** | 1280x720 RGB, 8-bit |
| **Output** | Bounding boxes + class probabilities for 5 PPE classes |
| **Framework** | PyTorch 2.5, exported to ONNX 1.18, TensorRT 10.8, OpenVINO 2026.0, Hailo HEF (Hailo-8) |
| **License (weights)** | Proprietary, evaluation under NDA |
| **License (this card)** | CC-BY-4.0 |
| **Maintainer** | FI Tech Vision Research, `research@fitechco.com` |

### PPE classes

1. `hard_hat` — any color, any chinstrap state
2. `hi_vis_vest` — Class 2 / Class 3 reflective garments
3. `gloves` — task-appropriate hand protection
4. `safety_glasses` — clear, tinted, prescription-over inserts
5. `harness` — full-body fall-arrest harness with attached lanyard

---

## Intended uses

- **Real-time PPE compliance monitoring** on fixed and PTZ cameras at controlled-access industrial sites.
- **Spot-check audits** by EHS (Environment, Health, Safety) supervisors.
- **Trailing-indicator dashboards** showing site-wide compliance trends across shifts.

The model produces a per-frame detection signal. Compliance decisions (e.g. "worker X is non-compliant") are made by a downstream rule engine that requires sustained detections across multiple frames and incorporates zone context (e.g. harness only required in fall-risk zones).

---

## Out-of-scope uses

This model is **not** intended for and **must not** be used for:

- **Biometric identification** of individuals. The model has no face-recognition or re-identification capability and we do not pair it with one in production.
- **Disciplinary or HR action** against named individuals based on raw detection events. Operators are required to use anonymized aggregated dashboards for trend analysis. Per-incident escalation goes through human EHS review.
- **Law enforcement, surveillance of the public, or border control.** Deployments are restricted to controlled industrial sites with posted signage and contractual data-handling agreements.
- **Medical PPE detection** (N95, surgical gowns, etc.). Train a domain-specific model.
- **Detection on unfamiliar PPE styles** not represented in training data (e.g. specialized hazmat, electrical-arc-rated suits).

---

## Training data

- **Volume:** 2.4M+ labeled frames.
- **Source:** Anonymized footage from FI Tech deployments at Saudi mega-project sites including NEOM, Bechtel, and Webuild contracts, captured between **May 2024 and January 2026**.
- **Labeling:** Two-pass annotation. First pass auto-labeled with Grounded-SAM-2 + Grounding DINO 1.6. Second pass reviewed by trained human annotators. Disagreement resolution by senior annotator with > 95% inter-annotator agreement target.
- **Anonymization:** All faces blurred at ingest using SCRFD before any human reviewer sees frames. Personally identifying features (name badges, license plates) are not retained in the training pipeline.
- **Class balance:** Hard hat and vest dominate (>80% of frames). Gloves, glasses, and harness are upsampled with class-balanced sampling and offline augmentation (Mosaic, MixUp, occlusion synth).
- **Geographic / environmental coverage:** Outdoor desert (high glare, dust storms), tunnel and confined-space, night-shift with flood lighting, dawn/dusk transitions. All footage is from Saudi sites — generalization to non-Saudi environments has not been independently validated.

---

## Evaluation

Evaluated on a held-out test set of 312k frames sampled across 14 sites, balanced by time-of-day and weather.

### Detection accuracy

| Class | mAP@0.5 | mAP@0.5:0.95 | Precision | Recall |
| --- | --- | --- | --- | --- |
| `hard_hat` | **99.4** | 87.2 | 99.1 | 98.8 |
| `hi_vis_vest` | **98.7** | 85.9 | 98.4 | 97.6 |
| `gloves` | **91.2** | 64.3 | 89.7 | 87.4 |
| `safety_glasses` | **89.6** | 61.8 | 88.1 | 84.9 |
| `harness` | **94.1** | 71.5 | 93.3 | 91.0 |

### Inference performance

| Hardware | Precision | FPS @ 1280x720 | Power (W) |
| --- | --- | --- | --- |
| Hailo-8 (M.2) | INT8 | 142 | 2.5 |
| NVIDIA Jetson Orin NX 16GB | FP16 | 89 | 15 |
| Intel Xeon Gold 6438Y (CPU only, OpenVINO) | INT8 | 38 | 165 (TDP) |
| NVIDIA L4 (server, batch 8) | FP16 | 412 | 72 |

### Robustness probes

- **Glare / direct sun:** mAP@0.5 drops by 3.1 pts on the high-glare subset (n=18k frames). Monitored as a known limitation.
- **Heavy dust / sandstorm:** mAP@0.5 drops by 6.8 pts. Operations are typically halted during severe storms, so this is an expected degraded mode.
- **Night-shift flood lighting:** within 1.2 pts of daytime numbers — flood-lit scenes are well-represented in training.
- **Worker pose:** Slight degradation when worker is bent over or lying down; harness recall in particular drops to 86.3 in those poses.

---

## Ethical considerations

### PDPL data path

All deployments operate under the Saudi Personal Data Protection Law (PDPL). The data path is:

1. Camera frames captured on-site, processed locally on Hailo / Jetson edge devices.
2. Faces blurred at the edge before any frame leaves the site network.
3. Only **detection events** (bounding boxes, class, confidence, timestamp, camera ID) leave the site by default. Raw frames are retained on-site for **30 days** then deleted unless an incident is flagged.
4. No frames are uploaded to FI Tech infrastructure for model retraining without an explicit signed data-sharing addendum from the site operator.

### No biometric inference

This model does not perform face recognition, gait analysis, or worker re-identification. We do not bundle it with such capabilities in our standard offering. Customers requesting biometric features are referred to PDPL legal review and our compliance team before any work begins.

### Retention policy

- **Detection events:** retained for 13 months for trend analysis, then aggregated and the per-event records purged.
- **Raw frames:** 30 days unless flagged. Flagged frames retained for the duration of any active incident investigation, capped at 24 months.
- **Audit logs:** model version, deployment site, and config changes retained for 7 years per Saudi labor-safety record-keeping norms.

### Bias and fairness

- The model was trained predominantly on adult male workers, which reflects current Saudi industrial-site demographics. We have not validated performance on female workers or children (children should not be on these sites). If your deployment context differs, request a custom evaluation.
- Skin-tone subgroup analysis on the held-out set shows worst-case mAP@0.5 within 1.5 pts of best-case across Fitzpatrick I-VI. We continue to monitor.

---

## Citation

```bibtex
@misc{fitech_ppe_v3_2026,
  title  = {fitech-ppe-v3: PPE Detection for Saudi Industrial Sites},
  author = {{FI Tech Vision Research Team}},
  year   = {2026},
  month  = {4},
  url    = {https://github.com/fitechco/fitechco-model-cards/tree/main/models/ppe-detection},
  note   = {Model card v1.0}
}
```

---

## Changelog

- **2026-05-09** v1.0 — initial public release of model card.
