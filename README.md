# Evaluating Cross-Lingual Performance and Reliability in Natural Language Inference

**Sri Hari Soundar Jayapal | DATASCI 507 | University of Michigan**

## Overview

This project investigates how input language affects multilingual natural language inference (NLI), whether translation into English improves predictions, how linguistic features relate to errors, and how well model confidence reflects correctness.

## Data and models

- [XNLI](https://huggingface.co/datasets/facebook/xnli): English test set.
- [IndicXNLI](https://huggingface.co/datasets/Divyanshu/indicxnli): Hindi and Tamil test sets.
- Classifiers: `MoritzLaurer/mDeBERTa-v3-base-mnli-xnli` and `MoritzLaurer/xlm-v-base-mnli-xnli`.
- Translation: `ai4bharat/indictrans2-indic-en-dist-200M`.
- Semantic screening: LaBSE similarity and targeted review. Screening is heuristic, not exhaustive human verification.

The full evaluation contains 5,010 aligned positions per language and 50,100 predictions across ten configurations. The sensitivity analysis retains 4,923 positions per language.

## Repository structure

```text
DATASCI507_Project/
├── notebooks/    # Executed research notebooks
├── data/         # Source, prepared, aligned and translated data
├── predictions/  # Direct and translated model predictions
├── results/      # Numerical analyses and tables
├── figures/      # Generated visualizations
├── logs/         # Experimental configuration and run metadata
└── README.md
```

## Inspecting the results

The notebooks contain tables, figures and execution outputs for inspection in GitHub or Jupyter. The CSV and PNG artifacts are also included.

## Reproducing the experiment

1. Copy the repository folder to Google Drive as `MyDrive/DATASCI507_Project`.
2. Open the notebooks in Google Colab. Use a T4 GPU for notebooks 03–06.
3. Obtain authorized access to IndicTrans2 on Hugging Face and add a read token as a Colab secret named `HF_TOKEN`. Enable notebook access to the secret. Never commit tokens.
4. Run the notebooks in numerical order. Use a fresh runtime when switching between the semantic alignment/translation environment (Transformers 4.51.3) and the classification environment (Transformers 5.24.0). Run the relevant installation cells before importing model libraries; restart if Colab requests it. Mount Drive again after restarting.
5. Save the executed notebooks and generated files. For an independent reproduction, back up the supplied results and clear generated data, predictions, figures, results and logs before starting. The manually documented screening decisions are part of the notebook source.

| Notebook | Purpose |
| --- | --- |
| 01 | Environment and project setup |
| 02 | Dataset preparation |
| 03 | Semantic alignment and sensitivity subset |
| 04 | Direct classification |
| 05 | IndicTrans2 translation |
| 06 | Translated classification and combined predictions |
| 07 | RQ1: Cross-lingual performance |
| 08 | RQ2: Translation effects |
| 09 | RQ3: Linguistic associations |
| 10 | RQ4: Confidence calibration |

Original classification used FP32, batch size 32 and maximum sequence length 512. Translation used FP16, batch size 32, beam size 5 and maximum 256 new tokens. Runtime measurements depend on hardware and software.

## Main findings

English accuracy exceeds Hindi and Tamil accuracy for both classifiers. Translation improves Hindi accuracy but yields little change for Tamil. Translation also reduces calibration error for both languages. Linguistic associations are observational rather than causal.

## Acknowledgment

Generative AI assistance was used for code development, debugging, semantic screening and report drafting, as disclosed in the final report. The author is responsible for the analysis and interpretation.
