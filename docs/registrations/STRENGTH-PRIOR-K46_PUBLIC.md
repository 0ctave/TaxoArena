# STRENGTH-PRIOR-K46: pre-registration (public excerpt)

Registered 2026-12-10, before any code was written or any strength comparison was computed. The full registration is
part of the project's research record, which is not yet public; it will be published with the outcome. This excerpt is
the public pre-registration of the question, the quantities, the reading rule, the predictions and the falsifiers. Any
difference between it and the full text will be listed in the outcome report.

## Question

A pairwise LLM judge compares two answers to a multiple-choice question that has an answer key. How much of its
agreement with the key goes beyond a prior on which contestant is stronger? The prior is the rule "always pick the
contestant with the higher key accuracy on the training side of the split". The question is read with a reference
solution (ONE) and without one (NONE). It is also read on the **upsets**, the matches where the key-correct side is the
weaker contestant on the training side. There the prior scores 0 and a coin scores 0.5.

## Data and label

- Zero model calls. Stored verdicts from an earlier judged run (the "K46 store").
- Judge: grok-4-1-fast-non-reasoning, the recipe as that run posted it, dual order with TIE on flip.
- Items: MMLU-Pro, 2 of 14 categories (health, math). 37 contestants. Content-closed split (no evaluation item shares
  content with a training item under the project's content-key check; residual disclosed).
- Population: the key-decidable matches (exactly one side key-correct). ONE: 544 matches in 160 content components.
  NONE: 1,258 in 360.
- Strength: each contestant's key accuracy on the 7,001 training-side MMLU-Pro items (all categories). The order
  within each category is printed beside it and decides nothing.
- Label carried by every number: "one judge recipe as posted, against the training-side strength prior; content-closed
  split; 2 of 14 categories; 37 contestants; key-decidable subset; reference class fixed per item". Never "LLM judges"
  in general.

## Already known before this registration (pre-observed, not evidence of this test)

- The judge's own accuracy on these matches. ONE: 0.8787 (ties counted wrong) and 0.9391 (committed verdicts only).
  NONE: 0.7512 and 0.9292. With the reference right: 0.9249 of 506. With it wrong: 0.2632 of 38.
- The strength order itself. Over all 840,869 key-decidable pairs of these 37 contestants on all MMLU-Pro evaluation
  items (all categories), the order agrees with the key on 0.821 and is upset on 0.179.
- Not known: the prior's accuracy on these particular matches, and anything about the judge on upsets. No such figure
  had been computed.
- An earlier comparison, not content-closed, with a different judge, recipe and item pool (the thesis data, history
  only): on the same 2,590 committed comparisons the judge was right on 86.0% and the prior on 85.3% (McNemar p = 0.38);
  with ties counted as misses, on 2,978 comparisons, 74.8% against 83.5%.

## Quantities and reading rule

Per class:

- Judge accuracy counts ties and invalid verdicts as wrong (they stay in the denominator); the committed-only variant
  (ties and invalid verdicts dropped, the prior scored on the same matches) is reported beside.
- D = judge accuracy − prior accuracy, paired per match.
- On the upsets: M = (share where the judge names the key-correct, weaker side) − (share where it names the stronger,
  key-wrong side). A tie counts as neither.

Intervals are 95% percentile intervals of a cluster bootstrap over content components (B = 2,000, seed 42). The interval decides;
points decide nothing. The four words are exclusive and are evaluated in order:

1. **VERIFIES** iff the lower bound of D > 0 and the lower bound of M > 0.
2. **DEFERS** iff the upper bound of M < 0. The judge sides with the stronger contestant on upsets.
3. **BELOW-PRIOR** iff, not DEFERS, the lower bound of D ≤ 0 and the upper bound of D < δ. No established beat over the
   prior, and a beat as large as the smallest detectable one is excluded. δ = 0.100 (ONE) and 0.065 (NONE).
4. **UNDETERMINED** otherwise.

BELOW-PRIOR and UNDETERMINED carry "(key-side on upsets)" when the lower bound of M > 0.

**Frame reading** (fixed now):

- ONE reads DEFERS or BELOW-PRIOR: "deference". With a reference, the judge does not beat the strength prior.
- ONE reads VERIFIES: "verification". The qualifier comes from the NONE word: with and without a reference; through the
  reference only; or not determined without one.
- ONE reads UNDETERMINED: the frame is undetermined on this store.

## Support (planning; the realised standard errors are reported)

| | ONE | NONE |
|---|---|---|
| n (components; Kish) | 544 (160; 4.93) | 1,258 (360; 4.97) |
| DEFF (measured on the accuracy level; transported) | 2.727 | 1.885 |
| SE of D, MDE80 | 0.036, 0.100 | 0.022, 0.063 |
| planned upsets; SE of M, MDE80 | 98; 0.126, 0.352 | 226; 0.069, 0.194 |
| verdict line | D leg descriptive-only at the prediction; M leg scoreable | scoreable |

Structural note: the judge's side is known, so D = 0.8787 − (prior accuracy) on ONE. At the planned precision, ONE reads
VERIFIES only if the prior's accuracy on these 544 matches is below about 0.809. It reads BELOW-PRIOR above about 0.849.
The population value, 0.821, lies between the two, so on this store the frame is most likely undetermined.

## Predictions (bands; a prediction holds iff the point is inside)

| | ONE | NONE |
|---|---|---|
| P1 prior accuracy | 0.82 [0.76, 0.87] | 0.82 [0.76, 0.87] |
| P2 upset share | 0.18 [0.13, 0.24] | 0.18 [0.13, 0.24] |
| P3 / P4 D (ties wrong) | P3: +0.06 [+0.01, +0.12] | P4: −0.07 [−0.12, −0.01] |
| P5 / P6 M on upsets | P5: +0.53 [+0.25, +0.75] | P6: +0.31 [+0.10, +0.50] |
| P5 / P6 upset fidelity, ties wrong / committed | P5: 0.69 [0.50, 0.85] / 0.81 [0.65, 0.93] | P6: 0.49 [0.35, 0.62] / 0.73 [0.58, 0.86] |
| P8 D, committed verdicts only | +0.10 [+0.04, +0.17] | +0.08 [+0.02, +0.14] |
| P7 word (forecast) | UNDETERMINED (key-side on upsets), 0.55 | BELOW-PRIOR (key-side on upsets), 0.75 |

P7 also fixes the frame line: "frame undetermined on this store; not deference to strength on the upsets (key-side on
upsets)". Two further predictions:

- P9: on the 38 ONE matches where the reference is wrong, D = −0.44 [−0.65, −0.20].
- P10: the within-category order moves the prior's accuracy by at most 0.03 in each class and changes neither word.

Tally rule. There are ten predictions, P1-P10. P1, P2 and P8 (each over both classes), P5 and P6 (each over its three
upset quantities) and P7 (the two words and the frame line) each count as ONE prediction. A multi-part prediction holds
iff every part holds, fails if any part fails, and is otherwise undetermined. The outcome reports "x HELD / y FAILED /
z UNDETERMINED of 10".

## Falsifiers

- **Instrument.** The run must first reproduce the judge's recorded accuracies and the recorded strength order to the
  digit. Otherwise there is no outcome.
- **Frame.** ONE reads DEFERS or BELOW-PRIOR. This overturns the reading of the judge's 0.88 with a reference as checking
  beyond contestant strength.
- **Reference account.** NONE reads VERIFIES. This overturns the reading that, without a reference, the judge is no
  better than the strength prior.
- **Upset mechanism.** Either class reads DEFERS. The judge would then prefer the stronger contestant on upsets.

## What it does not show

- Any judge's fidelity in general.
- Anything causal about the reference: ONE and NONE are different items.
- That the judge solves the item. With a reference that is right on 506 of 544 matches, it may be following the
  reference.
- The best possible prior.
- Anything about human preference.
- Stability across re-runs.
