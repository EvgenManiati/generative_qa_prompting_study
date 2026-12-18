# Generative Question Answering with T5

**A comparative study of zero-shot, one-shot and few-shot prompting strategies**

Academic project completed as part of the MSc in Language Technology at the National and Kapodistrian University of Athens.

## Overview

This project investigates how different prompting configurations affect context-based generative Question Answering (QA). It compares three prompting strategies using pretrained T5-small against a simple extractive baseline, without task-specific fine-tuning during the experiments.

The focus is on a reproducible comparative evaluation, including custom evaluation metrics, controlled generation settings, development-set configuration selection and qualitative error analysis.

## Experimental setup

| Component | Configuration |
| --- | --- |
| Dataset | [SQuAD v1.1](https://huggingface.co/datasets/rajpurkar/squad) |
| Generative model | [T5-small](https://huggingface.co/t5-small) |
| Training split | 87,599 examples; used for demonstration sampling and configuration selection |
| Development subset | 300 examples sampled from the training split for few-shot K selection |
| Evaluation split | All 10,570 official validation examples |
| Candidate few-shot settings | K = 2 and K = 4; select using development F1 |
| Decoding | Greedy decoding; no sampling; maximum 30 new tokens |
| Input limit | 512 tokens, with truncation |
| Random seed | 0 |
| Original inference device | CPU |

### Compared systems

1. **Extractive baseline:** returns the first sentence of the context.
2. **Zero-shot:** provides task instructions, the question and its context without demonstrations.
3. **One-shot:** adds one demonstration sampled from the training split.
4. **Few-shot:** adds multiple training-set demonstrations; K is selected using a separate development subset drawn from the training split.

For few-shot selection, the development subset and the 5,000-example demonstration pool are disjoint. The same sampled demonstrations are reused across evaluation questions within each configuration.

### Evaluation

Predictions and references are normalized by removing punctuation, English articles and extra whitespace, and converting to lowercase.

- **Exact Match (EM):** measures exact agreement between normalized predictions and reference answers.
- **Token-level F1:** measures token overlap using precision and recall.

For each metric, the maximum score over the available reference answers is retained. The final score is the mean across evaluation examples.

## Results

The following values come from the original assignment's saved output on the full SQuAD validation split. All metrics are shown as percentages (higher is better).

| Prompting strategy | Exact Match | Token-level F1 |
| --- | ---: | ---: |
| First-sentence baseline | 0.03% | 9.75% |
| **Zero-shot** | **73.25%** | **81.91%** |
| One-shot | 58.86% | 64.93% |
| Few-shot (K = 2) | 15.17% | 17.71% |

![Grouped bar chart comparing Exact Match and token-level F1 across the four evaluated systems](figures/prompting_comparison.png)

Zero-shot prompting achieved the highest EM and F1 in this experimental configuration. Adding demonstrations reduced performance under the selected prompt templates, sampling method and input length constraint. The result should not be interpreted as a general ranking of prompting strategies.

The original recorded aggregate scores, with the precision available in the notebook's displayed table, are provided in [evaluation_results.csv](results/evaluation_results.csv).

### Qualitative error analysis

The original study also inspected incorrect predictions using seeded samples of up to 20 cases per generative system. It examined span boundary errors, incomplete answers, entity confusion, unsupported predictions and reasoning failures. The few-shot output exhibited repeated unsupported predictions in the inspected sample. The notebook includes code to export error samples and their contexts for manual review.

## Repository structure

```text
generative-qa-prompting-study/
├── notebooks/
│   └── generative_qa.ipynb
├── results/
│   └── evaluation_results.csv
├── figures/
│   └── prompting_comparison.png
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting started

Install Python 3 (Python 3.10 or later is recommended) and create an isolated environment from the repository root:

```bash
python -m venv .venv
```

Activate it:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the dependencies and start JupyterLab:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open [notebooks/generative_qa.ipynb](notebooks/generative_qa.ipynb) and run its cells in order. The model weights and dataset are downloaded on first use; internet access and sufficient disk space are required.

- The default configuration evaluates the first 200 validation examples, after development-set selection of K.
- Set `RUN_FULL_BENCHMARK = True` in the setup cell and rerun from the start to evaluate all 10,570 validation examples. Full CPU inference can take several hours.
- CPU is the original device setting. To use a compatible CUDA installation, change `device` in the setup cell to `"cuda"`.

New predictions, aggregates, figures and error samples are written to `runs/sample/` or `runs/full/`. They are excluded from Git so they cannot accidentally replace the historical results. Periodic CSV writes preserve partial output, but there is no automatic resume functionality.

## Limitations and reproducibility

- Demonstrations and target context share a 512-token input budget. Longer prompts may truncate the target context; truncation rates were not measured in the original comparison.
- A fixed seed and fixed demonstration sets control some variance, but the experiment does not compare multiple seeds or optimized demonstration selection.
- The model was not fine-tuned during this experiment. Potential exposure to SQuAD content during pretraining has not been investigated.
- Exact dependency versions and model/dataset revisions for the original run were not fully recorded. The requirements file specifies suggested compatible package ranges rather than a verified original lockfile.
- The notebook has been cleaned for presentation and reproducibility, and its old outputs removed. The included historical aggregate table is not a new experimental run. Exact reproduction of the original scores has not been verified.
- Qualitative findings are exploratory. The original manual category tallies were not consistently reconciled with the sampled cases, so those counts are not presented as validated statistics.

## Technologies

Python · PyTorch · Hugging Face Transformers · Hugging Face Datasets · T5 · NumPy · Pandas · Matplotlib · Jupyter

## References

- Raffel et al., *Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer* ([paper](https://arxiv.org/abs/1910.10683)).
- Rajpurkar et al., *SQuAD: 100,000+ Questions for Machine Comprehension of Text* ([paper](https://arxiv.org/abs/1606.05250)).
