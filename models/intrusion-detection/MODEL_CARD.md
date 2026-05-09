# Model Card: `fitech-intrusion-v2`

Perimeter and restricted-zone intrusion detection model. Detects person presence inside operator-defined polygonal zones during operator-defined time windows.

> **Status:** Production.
> **Released:** 2026-02-28
> **Card version:** 1.0
> **Card last updated:** 2026-05-09

---

## Model details

| Field | Value |
| --- | --- |
| **Model name** | `fitech-intrusion-v2` |
| **Architecture** | YOLO26-s person detector + BoT-SORT tracker + zone-engine post-processing |
| **Parameters** | 9.1M (detector only) |
| **Input** | 1920x1080 RGB, 8-bit |
| **Output** | Person tracks with zone-membership flags and dwell-time |
| **Framework** | PyTorch 2.5, ONNX, TensorRT, Hailo HEF |
| **License (weights)** | Proprietary, evaluation under NDA |
| **License (this card)** | CC-BY-4.0 |
| **Maintainer** | FI Tech Vision Research, `research@fitechco.com` |

---

## Intended uses

- **After-hours perimeter monitoring** at construction sites, substations, fuel depots.
- **Restricted-zone enforcement** during active hours (e.g. crane swing radius, blast zones, energized-equipment exclusion).
- **Loitering and tailgating** detection at access-controlled entry points.

The detector outputs raw tracks. The zone engine, configured per camera by the site operator, decides whether a track constitutes an intrusion event.

---

## Out-of-scope uses

- **Identification or attribution** of individual intruders. The model produces no biometric output.
- **Public-space surveillance.** Restricted to private operator-owned premises with posted signage.
- **Crowd counting at scale** — for densities above ~15 persons in frame, accuracy degrades significantly. Use a dedicated crowd model.
- **Animal vs human disambiguation** in pure perimeter mode — by design, the detector targets people only. False alarms from large animals are filtered downstream.

---

## Training data

- **Volume:** `[VERIFY-SME]` frames across `[VERIFY-SME]` sites.
- **Source:** Anonymized footage from FI Tech Saudi-site deployments, plus public benchmark sets (MOT17, MOT20, CrowdHuman) for backbone pre-training.
- **Time range:** `[VERIFY-SME]`
- **Anonymization:** Faces blurred at ingest. No re-ID features retained.
- **Conditions:** Day, night IR/thermal-fusion, fog, rain, dust. Fixed and PTZ cameras at heights 3-12m.

---

## Evaluation

`[VERIFY-SME]` — numbers below are placeholders pending sign-off from the research team. Do not cite externally until verified.

### Detection accuracy

| Subset | mAP@0.5 | mAP@0.5:0.95 | Precision | Recall |
| --- | --- | --- | --- | --- |
| Daytime fixed camera | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` |
| Night IR | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` |
| Adverse weather | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` | `[VERIFY-SME]` |

### Event-level metrics (full pipeline incl. zone engine)

| Metric | Value |
| --- | --- |
| True-positive intrusion-event recall | `[VERIFY-SME]` |
| False-alarm rate (events / camera / 24h) | `[VERIFY-SME]` |
| Median time-to-alert (s) | `[VERIFY-SME]` |

### Inference performance

| Hardware | Precision | FPS | Power (W) |
| --- | --- | --- | --- |
| Hailo-8 | INT8 | `[VERIFY-SME]` | 2.5 |
| Jetson Orin NX 16GB | FP16 | `[VERIFY-SME]` | 15 |
| Xeon Gold 6438Y (OpenVINO) | INT8 | `[VERIFY-SME]` | 165 (TDP) |

---

## Ethical considerations

### PDPL data path

Same as `fitech-ppe-v3`: edge processing, face-blur at ingest, only event metadata leaves site, 30-day raw retention.

### No biometric inference

The detector outputs `person` class only. No facial features, gait, clothing-color re-ID, or other identifying signals are computed or stored.

### Operator responsibilities

Site operators are required to:

1. Post visible signage at all monitored entry points stating that the area is under video monitoring.
2. Define zones and active hours through the FI Tech console with audit logging.
3. Route human-confirmable alerts (e.g. after-hours intrusion) through trained security personnel before any physical response.

### Retention policy

Same as `fitech-ppe-v3`.

---

## Citation

```bibtex
@misc{fitech_intrusion_v2_2026,
  title  = {fitech-intrusion-v2: Perimeter and Restricted-Zone Intrusion Detection},
  author = {{FI Tech Vision Research Team}},
  year   = {2026},
  url    = {https://github.com/fitechco/fitechco-model-cards/tree/main/models/intrusion-detection},
  note   = {Model card v1.0}
}
```

---

## Changelog

- **2026-05-09** v1.0 — initial public release. Metrics marked `[VERIFY-SME]` pending research-team sign-off.
