# FraudGNAM rebuttal evidence package

_Auto-generated_, results dir: `rebuttal_results/`


## §1. Refined-rule impact (R1-W2 / R3 / R4-W3)

New cutoffs added to the adaptive rule:

- (R1) `n_f < 200`     ⇒ `K = 2` (Reddit-style sparse fraud)
- (R2) `h > 0.97 ∧ d ≥ 300` ⇒ `K = 4` (Weibo-style high-d homophilic)
- (R3) `h < 0.70`      ⇒ `T_HP = 0` (tolokers-style extreme heterophily)

| Dataset | Submitted (mean ± std) | Refined (mean ± std) | Δ AUROC |
|---------|-----------------------|----------------------|---------|
| yelp | (pending) | (pending) | — |
| amazon | (pending) | (pending) | — |
| weibo | 0.9794 ± 0.004 | 0.9826 ± 0.003 | +0.32pp |
| tfinance | (pending) | (pending) | — |
| reddit | 0.6536 ± 0.047 | 0.6970 ± 0.044 | +4.33pp |
| tolokers | 0.8000 ± 0.007 | 0.8050 ± 0.008 | +0.50pp |
| questions | (pending) | (pending) | — |

## §2. Real paired statistical tests (R2-W9)

Both methods share the GADBench seed list (`SEED_LIST = [3407+10t for t in 0..9]`) and split protocol, so per-trial values are matched across runs.

Tests applied per (dataset, metric) pair:
- **Nadeau-Bengio corrected paired t-test** (accounts for training-set overlap across CV folds).
- **Wilcoxon signed-rank test** (rank-based, robust to non-normal differences).
- **Sign / exact-binomial test** on per-trial wins.


### Refined FraudGNAM vs SEC-GFD (matched 10 trials)

| Dataset | Metric | Δmean | p_NB | p_Wilcoxon | wins/10 |
|---------|--------|-------|-----:|-----------:|--------:|
| yelp | AUROC | +0.0114 | 0.0630* | 0.0020 | 10/10 |
| yelp | AUPRC | +0.0236 | 0.1282 | 0.0020 | 10/10 |
| yelp | RecK | +0.0255 | 0.0768* | 0.0020 | 10/10 |
| amazon | AUROC | +0.0075 | 0.3530 | 0.0059 | 9/10 |
| amazon | AUPRC | +0.0354 | 0.0508* | 0.0020 | 10/10 |
| amazon | RecK | +0.0304 | 0.1816 | 0.0059 | 9/10 |
| weibo | AUROC | +0.0108 | 0.1843 | 0.0020 | 10/10 |
| weibo | AUPRC | +0.0039 | 0.8007 | 0.5566 | 5/10 |
| weibo | RecK | -0.0032 | 0.9004 | 0.7871 | 5/10 |
| tfinance | AUROC | +0.0203 | 0.6711 | 0.4922 | 5/10 |
| tfinance | AUPRC | +0.1115 | 0.7083 | 0.7695 | 3/10 |
| tfinance | RecK | +0.0879 | 0.7362 | 0.5566 | 3/10 |
| reddit | AUROC | +0.0343 | 0.6426 | 0.1602 | 6/10 |
| reddit | AUPRC | +0.0157 | 0.6080 | 0.1934 | 6/10 |
| reddit | RecK | +0.0109 | 0.7490 | 0.3398 | 6/10 |
| tolokers | AUROC | +0.0033 | 0.4970 | 0.0840 | 7/10 |
| tolokers | AUPRC | +0.0084 | 0.5313 | 0.1055 | 7/10 |
| tolokers | RecK | +0.0042 | 0.7326 | 0.4160 | 5/10 |
| questions | AUROC | +0.0233 | 0.3162 | 0.0098 | 8/10 |
| questions | AUPRC | +0.0165 | 0.2493 | 0.0137 | 9/10 |
| questions | RecK | +0.0038 | 0.7847 | 0.4805 | 5/10 |

**Global**: refined+submitted FraudGNAM wins 21/30 metric-dataset comparisons vs SEC-GFD (binomial p one-sided = 0.0214).

## §3. EFI ablation, all 7 datasets (R3 thoroughness)

| Dataset | full AUROC | no_efi AUROC | Δ AUROC | full AUPRC | no_efi AUPRC | Δ AUPRC |
|---------|-----------:|-------------:|--------:|-----------:|-------------:|--------:|
| yelp | (pending) | (pending) | — | — | — | — |
| amazon | (pending) | (pending) | — | — | — | — |
| weibo | (pending) | (pending) | — | — | — | — |
| reddit | (pending) | (pending) | — | — | — | — |
| tolokers | 0.8007 | 0.8013 | +0.05pp | 0.4908 | 0.4958 | +0.50pp |
| questions | 0.7255 | 0.7235 | -0.20pp | 0.1864 | 0.1872 | +0.08pp |
| tfinance | 0.9593 | 0.9581 | -0.12pp | 0.8476 | 0.8413 | -0.63pp |

## §4. NCE gradient-flow analysis (R4-W1 / R5-W3 / R2-W5)

Reviewer concern: does NCE concentrate predictive mass into a single branch?

**Finding**: NCE *decreases* Gini concentration across components — the opposite of branch collapse.

| Dataset | AUROC w/ NCE | AUROC w/o NCE | Gini w/ NCE | Gini w/o NCE | ΔGini |
|---------|-------------:|--------------:|------------:|-------------:|------:|
| yelp | 0.8768 | 0.8755 | 0.314 | 0.327 | -0.013 |
| tolokers | 0.7981 | 0.7940 | 0.181 | 0.233 | -0.052 |

## §5. Perturbation stability (R4-W2)

Spearman ρ between original and noise-perturbed component contribution vectors `[α_c·ψ_c(v)]_c`. 200 test nodes × 3 noise draws each.

| Dataset | σ=0.01 | σ=0.05 | σ=0.10 |
|---------|-------:|-------:|-------:|
| amazon | ρ̄=0.991 (top-match 98%) | ρ̄=0.964 (top-match 94%) | ρ̄=0.938 (top-match 92%) |
| yelp | ρ̄=0.981 (top-match 93%) | ρ̄=0.896 (top-match 74%) | ρ̄=0.770 (top-match 59%) |
| tolokers | ρ̄=0.986 (top-match 95%) | ρ̄=0.930 (top-match 82%) | ρ̄=0.848 (top-match 70%) |
| reddit | ρ̄=0.973 (top-match 72%) | ρ̄=0.670 (top-match 62%) | ρ̄=0.593 (top-match 58%) |

## §6. Memory profiling per variant (R1-W1)


### yelp

| Variant | Params (k) | Peak GPU memory |
|---------|-----------:|----------------:|
| full | 143.0 | 5561 MB |
| no_highpass | 125.6 | 5121 MB |
| no_nce | 138.8 | 5426 MB |
| no_efi | 112.6 | 4785 MB |
| order2 | 125.6 | 5095 MB |
| order4 | 143.0 | 5558 MB |

### tolokers

| Variant | Params (k) | Peak GPU memory |
|---------|-----------:|----------------:|
| full | 120.9 | 1034 MB |
| no_highpass | 109.1 | 934 MB |
| no_nce | 119.5 | 1021 MB |
| no_efi | 100.3 | 858 MB |
| order2 | 109.1 | 932 MB |
| order4 | 120.9 | 1033 MB |

## §7. Filter response evidence (R4-C4)

Learned spectral coefficients on tolokers, yelp, weibo. See figures `rebuttal_figures/filter_response_<ds>.pdf` for visual.

| Dataset | Bands | HP iters | Trained AUROC |
|---------|------:|---------:|---------------|
| yelp | 5 | 2 | 0.8767 |
| tolokers | 5 | 2 | 0.7993 |
| weibo | 3 | 0 | 0.9853 |

## §8. Round-1 ablations (tolokers / questions / tfinance, completed before refined rule)

Adaptive gating evidence on tfinance (homophilic): all variants converge to identical performance because HP/NCE are auto-disabled by the rule.

| Dataset | full | no_HP | no_NCE | order2 |
|---------|-----:|------:|-------:|-------:|
| tolokers | 0.8007 | 0.8072 (+0.65) | 0.7993 (-0.15) | 0.7933 (-0.74) |
| questions | 0.7255 | 0.7191 (-0.64) | 0.7238 (-0.17) | 0.7120 (-1.35) |
| tfinance | 0.9593 | 0.9593 (-0.00) | 0.9593 (-0.00) | 0.9593 (+0.00) |