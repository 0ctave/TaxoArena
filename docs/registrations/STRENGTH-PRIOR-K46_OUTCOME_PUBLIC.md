# STRENGTH-PRIOR-K46: outcome (public excerpt)

**Status:** run on 2026-12-10 with zero model calls; outcome valid. An independent post-run review recomputed every
deciding number, word, prediction and falsifier read-only and confirmed each to the digit. The pre-registration was
published before the run: `docs/registrations/STRENGTH-PRIOR-K46_PUBLIC.md`. The full registration, the outcome section
and the review are part of the project's research record, which is not yet public. This excerpt gives the outcome as
recorded: the words, the numbers of record with their denominators, the sentence of record with every qualifier, and
what the run does not show.

## Run

- Zero model calls: the script reads stored verdicts of an earlier judged run (the "K46 store") and the training-side
  strength order.
- Judge: grok-4-1-fast-non-reasoning, the recipe as the earlier run posted it, dual order with TIE on flip.
- Population: the key-decidable matches (exactly one side key-correct) on a content-closed split (pool
  `pv2_41dbd3dbcd399df0`; residual disclosed); MMLU-Pro, 2 of 14 categories (health, math); 37 contestants.
- Intervals: 95% percentile intervals of a cluster bootstrap over content components, B = 2,000, seed 42.
- Convention A (decides): a TIE or an invalid verdict counts as a miss for the judge.
- Outcome file pinned by the SHA-256 of its bytes:
  `12eab5a6364f576df4a1fb95fad90ce1119de6861c9dafbb4af74e5be659dcbd` (published with the research record).

## Outcome line of record

C1 HELD (VERIFIES), established by a small margin: with a reference the judge agrees with the answer key more often than
the training-side strength prior, D +0.0588 [+0.0154, +0.0993] on 544 key-decidable matches (160 components). C2 FAILED
(BELOW-PRIOR, KEY-SIDE ON UPSETS) with ties counted as misses, a shortfall of abstention (241 of 1,258), not deference.
Registered frame reading: VERIFICATION THROUGH THE REFERENCE (agreement with the key, not item-checking). The author's
frame: "Reference-carried". Predictions 9 HELD / 1 FAILED / 0 UNDETERMINED of 10.

## Criteria

| criterion | result | value | denominator |
|---|---|---|---|
| C0 validity | HELD | every validity item holds; the three database pins are equal before and after; the judge's recorded accuracies (with a reference 0.8787 / 544; without 0.7512 / 1,258; reference right 0.9249 / 506, wrong 0.2632 / 38) and the training-side order are reproduced to the digit | the K46 store and the training-side order |
| C1 (deciding; with a reference) | HELD: VERIFIES, established by a small margin | acc_J 0.8787 vs acc_P 0.8199 [0.7765, 0.8607]; D +0.0588 [+0.0154, +0.0993]; McNemar 62:30, p 0.001111; upsets: 98 in 59 components, right:wrong 62:20, M +0.4286 [+0.1524, +0.6765]; measured DEFF of D 1.4729 (of M 2.8458); MDE80 of D 0.0594; at the planning DEFF 2.727 the interval would read UNDETERMINED | 544 key-decidable matches with a reference (160 content components), convention A |
| C2 (without a reference) | FAILED: BELOW-PRIOR (KEY-SIDE ON UPSETS) | acc_J 0.7512 vs acc_P 0.8370 [0.8115, 0.8609]; D -0.0859 [-0.1184, -0.0541] (upper bound below the 0.065 bar); McNemar 96:204, p 4.25e-10; upsets: 205 in 132 components, right:wrong 96:40, M +0.2732 [+0.1527, +0.3962]; measured DEFF of D 1.4868 (of M 1.3704); MDE80 of D 0.0463; never "defers" | 1,258 key-decidable matches without a reference (360 content components), convention A |

## Predictions (9 HELD / 1 FAILED / 0 UNDETERMINED of 10)

| | prediction | result | value |
|---|---|---|---|
| P1 | prior accuracy 0.82 [0.76, 0.87] in each class | HELD | 0.8199 (544) / 0.8370 (1,258) |
| P2 | upset share 0.18 [0.13, 0.24] in each class | HELD | 0.1801 (98 of 544) / 0.1630 (205 of 1,258) |
| P3 | D with a reference +0.06 [+0.01, +0.12] | HELD | +0.0588 |
| P4 | D without a reference -0.07 [-0.12, -0.01] | HELD | -0.0859 |
| P5 | upsets with a reference: M +0.53 [+0.25, +0.75]; fidelity, ties wrong 0.69 [0.50, 0.85], committed 0.81 [0.65, 0.93] | HELD | M +0.4286; 0.6327; 0.7561 |
| P6 | upsets without: M +0.31 [+0.10, +0.50]; 0.49 [0.35, 0.62]; 0.73 [0.58, 0.86] | HELD | M +0.2732; 0.4683; 0.7059 |
| P7 | words: C1 UNDETERMINED (key-side on upsets), C2 BELOW-PRIOR (key-side on upsets), frame undetermined | FAILED | C1 read VERIFIES (forecast 0.25 for that word) and the frame read "verification through the reference"; the C2 part held |
| P8 | D on committed verdicts only: +0.10 [+0.04, +0.17] / +0.08 [+0.02, +0.14] | HELD | +0.1002 (509 committed) / +0.0629 (1,017 committed) |
| P9 | D on the 38 reference-wrong matches -0.44 [-0.65, -0.20] | HELD | -0.2895 (interval [-0.6251, +0.0526], printed) |
| P10 | the within-category order moves prior accuracy by at most 0.03 and changes neither word | HELD | 0.0110 / 0.0016; both words unchanged |

## Falsifiers

None fired. Instrument: not fired (C0 holds). Frame: not fired (C1 reads VERIFIES). Reference account: not fired (C2
reads BELOW-PRIOR). Upset mechanism: not fired (the upper bounds of M are +0.6765 and +0.3962, both above 0).

## Numbers of record

- D with a reference: +0.0588, 95% [+0.0154, +0.0993] (544 matches, 160 components; convention A); acc_J 0.8787 vs
  acc_P 0.8199 [0.7765, 0.8607]; McNemar 62:30, p 0.001111.
- M on the upsets with a reference: +0.4286 [+0.1524, +0.6765] (98 upsets in 59 components; right:wrong 62:20).
- D without a reference: -0.0859 [-0.1184, -0.0541] (1,258 matches, 360 components; convention A, ties and invalid
  verdicts counted as misses); acc_J 0.7512 vs acc_P 0.8370 [0.8115, 0.8609]; McNemar 96:204, p 4.25e-10.
- M on the upsets without a reference: +0.2732 [+0.1527, +0.3962] (205 upsets in 132 components; right:wrong 96:40).
- Abstention without a reference: TIE or invalid on 241 of 1,258 (upsets 69, non-upsets 172); committed-wrong 72.
- Committed verdicts only (judge-selected subset, decides nothing): D +0.1002 [+0.0647, +0.1355] (509) with a
  reference; +0.0629 [+0.0368, +0.0882] (1,017) without.
- A TIE counted as half a win (descriptive): D +0.0910 [+0.0526, +0.1275] with a reference; +0.0087 [-0.0181, +0.0349]
  without.
- By reference class, with a reference: reference right (506) D +0.0850 [+0.0492, +0.1183]; reference wrong (38) D
  -0.2895 [-0.6251, +0.0526].
- Excluding pairs whose strengths are within 5 points (descriptive, a post-hoc restriction that changes no word): with a
  reference, n 477, D +0.0314 [-0.0130, +0.0736] (would read BELOW-PRIOR, key-side on upsets), M +0.391 [+0.082, +0.695].
- Support as measured: DEFF of D 1.4729 / 1.4868, of M 2.8458 / 1.3704 (with / without a reference); effective n of D
  369.3 / 846.1; SE of D 0.0212 / 0.0165; MDE80 of D 0.0594 / 0.0463 (planned DEFF 2.727 / 1.885, transported).

## Sentence of record

Quoted from the record; internal identifiers are replaced as listed below the quote, nothing else is changed.

> STRENGTH-PRIOR-K46 (zero calls; the recipe as posted by ARCH-V2-PILOT-K46 (verbatim, as read from the K46 store)
> against the TRAIN-strength prior (the census's 37-contestant TRAIN key-accuracy order); content-closed v2 split
> (pv2_41dbd3dbcd399df0, the project's content-key check, residual disclosed); 2 of 14 anchors (health, math); k 37; the
> key-decidable subset; reference class fixed per item): - C1 HELD (VERIFIES). With a reference, on 544 matches in 160
> components, the judge agreed with the key more often than the prior: acc_J 0.8787 vs acc_P 0.8199, D +0.0588
> [+0.0154, +0.0993], McNemar 62:30, p 0.0011. On the 98 upsets (59 components) it named the key-correct, TRAIN-weaker
> contestant more often than the stronger one: r:w 62:20, M +0.4286 [+0.1524, +0.6765]. - C2 FAILED (BELOW-PRIOR,
> KEY-SIDE ON UPSETS). Without a reference, on 1,258 in 360, ties and invalid verdicts counted as misses: acc_J 0.7512
> vs acc_P 0.8370, D -0.0859 [-0.1184, -0.0541]. On 205 upsets: r:w 96:40, M +0.2732 [+0.1527, +0.3962]. - Registered
> frame reading: VERIFICATION THROUGH THE REFERENCE. Predictions: 9 HELD / 1 FAILED (P7) / 0 UNDETERMINED of 10. No
> falsifier fired. 95% component percentile intervals, B 2,000, seed 42. Measured DEFF of D: 1.47 / 1.49. [OF RECORD
> ONLY WITH (the post-run review's recording conditions; the author's decision): C2's shortfall is under convention A
> (ties counted as misses; its committed verdicts favour the key on upsets 96:40, and its shortfall is abstention, 241
> of 1,258); "VERIFICATION THROUGH THE REFERENCE" is agreement with the key through a reference key-correct on 506 of
> 544, not item checking; C1 is established by a small margin (L_D +0.0154; the point at the measured MDE80 0.0594;
> UNDETERMINED at the planning DEFF 2.727; descriptively not robust to excluding pairs within 5 pp); the paper's frame
> is the author's: "Reference-carried"]

Replaced identifiers: the name of the earlier readout of the K46 store and its wiring item; the commit of the census
draw; the name of the content-key check (here "the project's content-key check"); the review's condition numbers and
the decision number.

## The author's sentence (no numbers)

"On a content-closed split covering two MMLU-Pro categories and 37 contestant models, and only on items whose answer key
separates the two responses, one LLM-judge recipe beat a pure contestant-strength prior when it had a reference answer,
including on upsets where the weaker model was right. Without a reference it fell below the prior once its abstentions
count as misses. On this evidence the margin over the prior is carried by the reference; whether the judge checks items
itself is not established."

## What the run does not show

- That the judge checks items: it follows the reference (reference-wrong, with a reference, D -0.29; upsets r:w 3:11).
- Any causal effect of the reference: the matches with and without a reference are different items, although their
  prior accuracy and pair mix are close.
- A wide margin: the lower bound +0.0154 is at the measured MDE.
- That without a reference the judge loses on committed verdicts: D on committed verdicts is +0.063, on a
  judge-selected subset.
- Generality beyond one judge recipe, 2 of 14 categories, 37 contestants, multiple choice and the key-decidable subset.
- Stability: the run was not re-run.

## Differences from the public pre-registration

The record lists none that changes a quantity, a word rule, a prediction, a falsifier or the tally rule. The realised
upset count without a reference is 205 (planned 226, inside the predicted band).
