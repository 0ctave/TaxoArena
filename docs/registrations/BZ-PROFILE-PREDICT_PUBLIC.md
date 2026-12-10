# BZ-PROFILE-PREDICT: pre-registration (public excerpt)

Registered 2026-12-10, before any code was written or any of the contrasts below was computed.
The full registration is part of the project's research record, which is not yet public; it will be published with the
outcome. This excerpt is the public pre-registration of the question, the predictors, the reading rule, the
predictions and the falsifiers. Any difference between it and the full text will be listed in the outcome report.
It is a follow-up test of a local, unreleased project (benchzoom).

## Question

Is a fine sub-domain performance profile, read through text embeddings, more precise than the subject-level score a
benchmark reports today? Here "more precise" means **predictive validity**. Items are held out from every model at
once. Does a model's accuracy in the fine cell of a held-out item predict its correctness on that item better than its
accuracy on the item's declared subject? Three further questions:

- How much of any gain is cell difficulty shared by all models, rather than a model-specific profile?
- Does pooling decide it?
- Do cells built from the response matrix ("skill cells") beat topic cells built from text?

## Data and label

- Zero model calls. Stored 0/1 correctness of 69 models on 2,949 multiple-choice MATH items (MATH-MC), and of 23
  models on 7,197 MMLU-Pro items. These are the 60% working rows of an earlier item-level split; the other 40% is never
  read. The two datasets are never pooled.
- The split is item-level and is not checked for content overlap. Near-duplicate items (cosine >= 0.98) are kept
  together: 2,946 MATH-MC and 7,085 MMLU-Pro item units, each held out and resampled as one unit.
- Label carried by every number: "follow-up on a local project; working rows of an item-level split (not
  content-checked); relative to these 69 / 23 models; items held out from every model by a registered seed; topic maps
  built on item text including held-out items' text, never their responses; zero calls".

## Design

- **Split.** 10 repetitions of 5-fold item cross-validation, stratified by fine cell. Every item is held out once per
  repetition, for all models at once. Every predictor is fitted on the fit-side responses only. A leak canary flips
  every held-out response and requires every fitted quantity to stay bit-identical.
- **Topic cells (text only).** T2 (primary) is benchzoom's bisection map with the separation gate off and a minimum
  child size of 25 items, inside each subject. T1 (secondary) is the default gated map.
- **Predictors**, per (model, held-out item):
  - P0: global accuracy.
  - P1: subject accuracy. **This is the comparator.**
  - P1L: the benchmark's own finer label (MATH subject x level; MMLU-Pro category x source).
  - P1C: subject accuracy plus a cell difficulty shift shared by all models (no profile).
  - P2: fine-cell accuracy, unpooled.
  - P3: fine-cell accuracy partially pooled toward P1C. A beta-binomial prior strength is estimated on the fit side;
    infinity is allowed, and then P3 = P1C. **This is the primary fine predictor.**
  - P4: skill cells. Fit-side items are clustered by their correctness vectors across models, within each subject, at
    the same cell count as T2. A held-out item is assigned by the majority cell of its 40 nearest fit-side items in
    text, then pooled as P3.
  - P5: a 2PL IRT model with a fixed guessing floor. A held-out item's parameters are the mean of its 40 text
    neighbours.
  - All hyperparameters are fixed in advance. There is no tuning on held-out loss.
- **Seeds** (dataset code ds: MATH-MC 0, MMLU-Pro 1; repetition r; fold f). Folds: numpy default_rng([20261230, ds, r]).
  Skill-cell k-means: default_rng([20261231, ds, r, f, s_index]). Bootstrap: default_rng([20261232, ds]). T2: benchzoom
  AtlasConfig seed 0 (its default).
- **S-ROUTE (D9, descriptive).** The topic maps are built on item text that includes the held-out items' text (never
  their responses). To measure what that gives P3, for repetition 0 only, T2 is rebuilt on fit-side text alone and each
  held-out item is routed down by the nearest child mean vector (cosine). G(P3-routed vs P1) is printed beside C1 / C2.
- **Metric.** Held-out log-loss (nats) and Brier, paired per (model, item). The gain G(X vs Y) is the mean of
  loss(Y) − loss(X).
- **Interval.** A two-way cluster bootstrap over models and items, with B = 2,000 and a fixed seed, gives a 95%
  percentile interval [L, U]. One set of bootstrap indices per dataset is shared by every contrast and both metrics.

## Reading rule (the interval decides)

The margin δ is 0.0065 nats per (model, item) on MMLU-Pro and 0.0050 on MATH-MC. It is the planning minimum detectable
effect at 80% power, rounded up.

- **BETTER** iff L > δ.
- **NO BETTER** iff U < δ.
- **UNDETERMINED** otherwise.

Criteria:

- C1 (MMLU-Pro) and C2 (MATH-MC): P3 vs P1.
- C3 (both): P3 vs P1C, the model-specific profile beyond shared cell difficulty.

Skill vs topic (P4 vs P3), pooling (P2 vs P1), IRT, the declared labels and S-ROUTE are descriptive.

Reading sentences (fixed in advance; every reading carries the label):

- C1 or C2 BETTER with C3 BETTER: "on <dataset>, the fine profile predicts new items better than the subject score, and
  part of the gain is model-specific".
- C1 or C2 BETTER with C3 NO BETTER: "on <dataset>, the fine cells predict new items better than the subject score,
  through cell difficulty shared by all models; the model-specific profile adds less than δ".
- C1 or C2 BETTER with C3 UNDETERMINED (sentence added 2026-12-10, before any contrast was computed): "on <dataset>, the
  fine cells predict new items better than the subject score; whether part of the gain is model-specific is not
  determined at this n".
- NO BETTER: "on <dataset>, a fine profile is no more precise for new items than the subject score (by δ)".
- UNDETERMINED: "not determined at this n".

## Support (planning; declared variance components, not measured)

| | SE | DEFF | n_eff | MDE80 | verdict at the prediction |
|---|---|---|---|---|---|
| C1 MMLU-Pro (165,531 pairs) | 0.00220 | 22.2 | 7,446 | 0.00617 | SCOREABLE |
| C2 MATH-MC (203,481 pairs) | 0.00163 | 24.2 | 8,427 | 0.00458 | DESCRIPTIVE-ONLY |
| C3 MMLU-Pro / MATH-MC | 0.00048 / 0.00044 | 42.2 / 43.8 | 3,922 / 4,649 | 0.00134 / 0.00123 | SCOREABLE |

The planning arithmetic uses all 7,197 / 2,949 items. At the 7,085 / 2,946 item units counted before the run, the SE and
MDE80 are unchanged at the digits shown, and the margins and verdict lines are unchanged. The realised bootstrap SE is
reported. A planning SE that is too small can only turn a word into UNDETERMINED.

## Already known before this registration (pre-observed, not evidence of this test)

- Split-half reliability of below-subject model offsets on these rows is low. It is about 0 on MATH-MC and 0.34 on
  MMLU-Pro (raw). Subject-level reliability is about 0.74. This is a reliability proxy, not a prediction of new items.
- A held-out log-loss comparison of finer text cells against subject x level was already printed on these rows, under
  another model and folds. The gain was about +0.12 x 1e-3 nats per (model, item) on MATH and about 0 on MMLU-Pro.
- On other data (18 models), finer profiles predicted held-out correctness better than the benchmark level when item
  difficulty was known from other models.
- No comparison in which items are hidden from every model, no skill clustering of these rows, and no T2 map exists.

## Predictions (a prediction holds iff its point lies inside its closed band; the registration fixes no other tally rule)

- PP1 C1 MMLU-Pro G(P3 vs P1) +0.015 [+0.005, +0.035]; word BETTER (forecast BETTER 0.60, UNDETERMINED 0.30, NO BETTER
  0.10).
- PP2 C2 MATH-MC G(P3 vs P1) +0.008 [+0.003, +0.020]; word UNDETERMINED (forecast UNDETERMINED 0.45, BETTER 0.35,
  NO BETTER 0.20).
- PP3 C3 G(P3 vs P1C): MATH-MC 0.0000 [−0.0010, +0.0010] and MMLU-Pro +0.0005 [−0.0005, +0.0020], word NO BETTER on
  both. Any gain is shared cell difficulty, not a model-specific profile.
- PP4 Pooling strength (P3 on T2, median over the 50 folds): MATH-MC >= 1,024 (infinity included); MMLU-Pro in
  [64, 1,024].
- PP5 Pooling: G(P2 vs P1) MATH-MC −0.008 [−0.025, +0.002] and MMLU-Pro −0.002 [−0.015, +0.008]. Unpooled fine cells
  do not beat the subject score.
- PP6 Skill vs topic: G(P4 vs P3) MATH-MC −0.002 [−0.010, +0.003] and MMLU-Pro −0.004 [−0.015, +0.002], word NO BETTER
  on both; skill cells do not beat topic cells for new items. G(P4 vs P2) MATH-MC +0.008 [0.000, +0.025] and MMLU-Pro
  +0.004 [−0.006, +0.015].
- PP7 Declared labels: G(P1L vs P1) MATH-MC +0.020 [+0.008, +0.045] and MMLU-Pro +0.012 [+0.004, +0.030].
  G(P3 vs P1L) MATH-MC −0.010 [−0.030, +0.002] and MMLU-Pro +0.003 [−0.006, +0.012].
- PP8 IRT: G(P5 vs P1) MATH-MC +0.010 [+0.002, +0.025] and MMLU-Pro +0.005 [−0.005, +0.020]. G(P3 vs P5) MATH-MC
  −0.002 [−0.010, +0.005] and MMLU-Pro +0.008 [−0.002, +0.020].
- PP9 S-ROUTE (D9): G(P3-routed vs P1) − G(P3 vs P1) in [−0.003, +0.001] on both datasets (both terms on repetition 0).

## Falsifiers

- F-1: C1 NO BETTER. On MMLU-Pro these fine cells give no more precise profile than the subject score for new items.
- F-2: C3 BETTER on either dataset. A model-specific below-subject profile carries predictive content on these rows,
  against the low split-half reliability seen before.
- F-3: skill cells BETTER than topic cells on either dataset.

## What it does not show

- Models or datasets beyond these 69 / 23 models; content-checked or fresh items. A scale-up stage on more models
  (BZ-PROFILE-PREDICT-S0: 126 Open LLM Leaderboard models on MMLU-Pro, 125 on BBH) is registered separately, with its
  own excerpt; it changes nothing in this one.
- Novelty. Item response theory and skill or cluster slicing of benchmarks exist in the literature. This registration
  cites none of it from memory, and the write-up must check the related work before any claim.
- A causal or "real skill" reading of a cell. Cells can carry format, length or source.
- Fit-side uncertainty of the predictors (the interval is over evaluation models and items).
- That the fixed sizes (25 items, 40 neighbours) or the IRT specification are optimal.
