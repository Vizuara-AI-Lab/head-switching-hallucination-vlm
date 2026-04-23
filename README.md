# Head-Switching as a Mechanistic Predictor of Hallucination in Vision-Language Models

Paper + experiments for a controlled simulation study of grounding-head stability in LLaVA-style vision-language models, produced with the Vizuara Research Paper Engine.

**Authors:** Gireek Bansal (Independent), Raj Dandekar, Rajat Dandekar, Sreedath Panat (Vizuara AI Labs).

## TL;DR

We formalise a **head-switching hypothesis**: at a fixed grounding layer, a single primary attention head carries the image-to-text spatial signal, and under linguistic distractors or false premises this head is replaced by a competitor head — at which point the generated text drifts toward the prompt's premise rather than the image's content. We instantiate the hypothesis as a numpy simulation of a 32-layer 32-head VLM calibrated to LLaVA-style observations on RefCOCO.

Across 600 images, 4 prompt categories, and 3 seeds:

| Prompt category | Pointing acc. | Head-switch rate | Hallucination rate |
|:---|:---:|:---:|:---:|
| Baseline      | 1.000 | 0.144 | 0.058 |
| Paraphrase    | 1.000 | 0.338 | 0.061 |
| Distractor    | 0.997 | 1.000 | 0.519 |
| False premise | 0.010 | 1.000 | **0.749** |

Primary metric (pointing-accuracy degradation on false-premise prompts): **0.99 ± 0.00** over seeds {42, 123, 456}.

## Scope

This paper is a **controlled simulation** calibrated to reported LLaVA behaviour, not a new forward pass on the real model. See §Limitations in the paper for details. A real-LLaVA pilot is the natural next step.

## Repo layout

```
.
├── README.md                # this file
├── LICENSE                  # MIT
├── main.pdf                 # compiled paper (article, 8 pages)
├── main_cvpr.pdf            # CVPR-VQA-Dialog-Workshop variant (7 pages)
├── review.md                # balanced peer-review (sealed-PDF auto-review)
├── state.json               # pipeline state (figures, references, iterations)
├── log.md                   # stage-by-stage pipeline log
├── tex/                     # LaTeX sources
│   ├── main.tex
│   ├── main_cvpr.tex
│   ├── references.bib
│   └── figures/             # PNGs used by \includegraphics
├── figures/                 # original PaperBanana PNGs + description prompts
│   ├── fig_fig-pipeline.png
│   ├── fig_fig-pipeline.description.txt
│   └── ...
├── docs/                    # project website (GitHub Pages)
│   └── index.html
└── experiments/
    └── 01-head-switching/
        ├── experiment.py    # ~310-line numpy simulator
        └── logs/            # summary.json, per-seed jsons, raw stdout
```

## Running the experiment

```bash
python -m venv .venv
source .venv/bin/activate
pip install numpy
python experiments/01-head-switching/experiment.py \
  --out-dir experiments/01-head-switching/logs
```

The simulator has no external dependencies beyond numpy, runs on CPU, and completes all three seeds in under two minutes.

## Figures

All figures were generated via the `generate-figure` skill (PaperBanana + Gemini image models) with the exact numeric values from `experiments/01-head-switching/logs/summary.json` baked into the prompts. See `figures/*.description.txt` for the prompts that produced each image. Figures are autocropped to remove canvas whitespace before being included in the paper.

## Citation

```bibtex
@misc{bansal2026headswitching,
  title         = {Head-Switching as a Mechanistic Predictor of Hallucination in Vision-Language Models},
  author        = {Bansal, Gireek and Dandekar, Raj and Dandekar, Rajat and Panat, Sreedath},
  year          = {2026},
  howpublished  = {Vizuara AI Labs technical report},
  note          = {Controlled simulation; real-LLaVA pilot is future work.}
}
```

## Contact

`hello@vizuara.com`
