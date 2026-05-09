# fitechco-model-cards

Model cards for FI Tech computer-vision models — PPE, intrusion, fall detection, defect classification — trained on Saudi industrial sites.

## Purpose

This repository documents the production computer-vision models deployed by FI Tech across Saudi mega-project sites (NEOM, Bechtel, Webuild and others). Each model ships with a standardized model card following the [Hugging Face](https://huggingface.co/docs/hub/model-cards) and [Google Model Cards](https://modelcards.withgoogle.com/about) format.

We publish these cards in the open because:

1. **Customer due-diligence** — procurement, safety, and compliance teams can audit our models before deployment.
2. **PDPL alignment** — Saudi Personal Data Protection Law requires transparency around automated decision-making affecting individuals.
3. **Research reproducibility** — academic and industry partners can cite specific model versions when collaborating.

## Models

| Model | Task | Status |
| --- | --- | --- |
| [`ppe-detection`](./models/ppe-detection/MODEL_CARD.md) | Hard hat, vest, gloves, glasses, harness detection | Production |
| [`intrusion-detection`](./models/intrusion-detection/MODEL_CARD.md) | Restricted-zone perimeter intrusion | Production |
| [`fall-detection`](./models/fall-detection/MODEL_CARD.md) | Worker fall and slip events | Production |
| [`defect-classification`](./models/defect-classification/MODEL_CARD.md) | Weld, concrete, and structural defect triage | Pilot |

## Repository structure

```
.
├── README.md
├── LICENSE
├── CITATION.cff
├── CONTRIBUTING.md
├── models/
│   ├── ppe-detection/MODEL_CARD.md
│   ├── intrusion-detection/MODEL_CARD.md
│   ├── fall-detection/MODEL_CARD.md
│   └── defect-classification/MODEL_CARD.md
└── .github/
    └── ISSUE_TEMPLATE/
        └── model_card_question.md
```

## Licensing

Documentation in this repository is released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC-BY-4.0). The `LICENSE` file uses MIT for any sample code or schemas. Model weights themselves are **not** distributed here — contact `models@fitechco.com` for evaluation access under NDA.

## Citing

If you reference these model cards in academic or technical work, see [`CITATION.cff`](./CITATION.cff).

## Questions

Open an issue using the [model card question](./.github/ISSUE_TEMPLATE/model_card_question.md) template, or email `research@fitechco.com`.
