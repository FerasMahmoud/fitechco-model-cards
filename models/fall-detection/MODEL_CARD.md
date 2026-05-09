# Model Card: `fitech-fall-v2`

Worker fall and slip event detection. Combines pose estimation with temporal motion analysis to flag sudden vertical descents and prolonged ground-level horizontal poses indicative of a fall or unconsciousness.

> **Status:** Production.
> **Released:** 2026-03-15
> **Card version:** 1.0
> **Card last updated:** 2026-05-09

---

## Model details

| Field | Value |
| --- | --- |
| **Model name** | `fitech-fall-v2` |
| **Architecture** | RTMPose-m keypoints + temporal classifier (1D-CNN over 3-second windows) |
| **Parameters** | 27.8M total |
| **Input** | 1280x720 RGB, 15-30 FPS |
| **Output** | Per-track fall event with severity and confidence |
| **Framework** | PyTorch 2.5, ONNX, TensorRT |
| **License (weights)** | Proprietary, evaluation under NDA |
| **License (this card)** | CC-BY-4.0 |
| **Maintainer** | FI Tech Vision Research, `research@fitechco.com` |

---

## Intended uses

- **Lone-worker safety** monitoring in confined spaces, tunnels, scaffolding zones.
- **Post-incident corroboration** to provide objective timeline reconstruction for safety investigators.
- **Real-time supervisor alerting** with configurable dwell threshold (default 4 seconds prone) before paging a supervisor.

---

## Out-of-scope uses

- **Medical event diagnosis** (cardiac, seizure). The model flags a posture pattern, not a clinical event.
- **Healthcare facilities, eldercare.** Trained only on industrial worker populations.
- **Sleeping-on-the-job enforcement.** Out of policy and out of scope.
- **Camera angles outside the trained envelope** (e.g. ceiling-mounted overhead, heavily oblique). Performance is unvalidated.

---

## Training data

- **Volume:** `[VERIFY-SME]` annotated event clips, `[VERIFY-SME]` negative-control hours of footage.
- **Source:** FI Tech Saudi-site deployments + staged falls performed by trained stunt actors with safety mats (clearly logged and excluded from compliance metrics).
- **Time range:** `[VERIFY-SME]`
- **Anonymization:** Face-blur at ingest.
- **Class balance:** Real falls are extremely rare. Training set balanced via heavy upsampling of real and staged events plus motion-augmentation negatives (rapid bending, sitting down, lying for break — labeled negative).

---

## Evaluation

`[VERIFY-SME]` — pending research-team sign-off.

### Event-level metrics

| Metric | Value |
| --- | --- |
| Recall on real-fall test set | `[VERIFY-SME]` |
| False-alarm rate (events / camera / 24h) | `[VERIFY-SME]` |
| Median time-to-alert from fall start (s) | `[VERIFY-SME]` |
| Severity AUC (low/med/high triage) | `[VERIFY-SME]` |

### Inference performance

| Hardware | Precision | FPS | Power (W) |
| --- | --- | --- | --- |
| Jetson Orin NX 16GB | FP16 | `[VERIFY-SME]` | 15 |
| Hailo-8 (pose only, classifier on host CPU) | INT8 / FP32 | `[VERIFY-SME]` | 5 (combined) |
| Xeon Gold 6438Y (OpenVINO) | INT8 | `[VERIFY-SME]` | 165 (TDP) |

---

## Ethical considerations

### Privacy of medical events

Fall events can correlate with private medical conditions. We treat fall-event records as health-adjacent data:

- Access restricted to designated EHS personnel.
- Retention capped at 24 months for confirmed events, 30 days for unconfirmed.
- Worker consent and signage required at deployment time.

### PDPL data path

Same as `fitech-ppe-v3`. Face-blur at ingest, event metadata only, raw frames retained 30 days unless flagged.

### Human-in-the-loop required

A fall alert is **never** an autonomous action trigger. All alerts route to a human supervisor or security operator, who decides whether to dispatch first aid, call emergency services, or dismiss as a false alarm.

### Known failure modes

- High false-positive rate during break-time activities involving prolonged ground sitting on certain camera angles. Mitigated by zone configuration excluding designated rest areas.
- Reduced recall when worker is partially occluded by equipment or scaffolding.

---

## Citation

```bibtex
@misc{fitech_fall_v2_2026,
  title  = {fitech-fall-v2: Worker Fall and Slip Detection},
  author = {{FI Tech Vision Research Team}},
  year   = {2026},
  url    = {https://github.com/fitechco/fitechco-model-cards/tree/main/models/fall-detection},
  note   = {Model card v1.0}
}
```

---

## Changelog

- **2026-05-09** v1.0 — initial public release. Metrics marked `[VERIFY-SME]` pending research-team sign-off.
