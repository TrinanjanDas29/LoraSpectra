# Research plan: Spectral fingerprints of LoRA adapters

## Question

Do the singular-value spectra of LoRA adapters (ΔW = BA) depart from random-matrix noise in a way
that predicts downstream quality, overfitting, or the task the adapter was trained for, without
any evaluation data?

## Hypothesis

Well-trained adapters show a few singular values ("spikes") above the Marchenko–Pastur bulk edge,
which carry the signal. Overfit or broken adapters show either a heavier tail or a collapsed rank.

## Plan

1. **Theory.** Derive the null model: the spectrum of a random rank-r product BA at initialisation
   and under plain noise. Compare it with Marchenko–Pastur and check it by simulation.
2. **Data.** Download about 500 public adapters for one base-model family from the Hugging Face Hub,
   keeping those whose model cards report evaluation scores.
3. **Metrics.** For each layer, compute the power-law exponent α, the number of spikes above the MP
   edge, stable rank, and effective rank. Aggregate them per adapter.
4. **Correlational study.** Correlate the spectral metrics with the reported benchmark scores.
5. **Controlled study.** Fine-tune small adapters on Colab, deliberately overfit some of them, and
   track how their spectra change during training.

## First milestone

One scatter plot of a spectral metric against benchmark score across many adapters.

## Read first

- Martin & Mahoney: heavy-tailed self-regularization (the WeightWatcher work)
- Hu et al. (2021): LoRA: Low-Rank Adaptation of Large Language Models
- Marchenko–Pastur law: any random matrix theory primer

## Target venues

TMLR (free, rolling submissions), NeurIPS/ICML workshops, then JMLR.

## Open checks

- [ ] Two-week literature search (Semantic Scholar, arXiv), especially for spectral analysis of LoRA
      or adapters published since 2023
- [ ] Pick the base-model family with the most adapters that report evaluation scores
