# CROWD-PRIOR-K46: outcome (public excerpt)

**Status:** run on 2026-12-11 with zero model calls; outcome valid. An independent post-run review reproduced every
deciding number to the digit (the per-match codes file with 0 mismatches); its reading conditions change no word. The
pre-registration, with its amendment, was published before the run: `docs/registrations/CROWD-PRIOR-K46_PUBLIC.md`. The
full registration, the outcome section and the review are part of the project's research record, which is not yet
public. This excerpt gives the outcome as recorded.

## Run

- Zero model calls: the script reads stored verdicts of an earlier judged run (the "K46 store") and the stored answers
  of the other contestants on each item.
- Judge: grok-4-1-fast-non-reasoning, the recipe as the earlier run posted it, dual order with TIE on flip.
- Comparator: a leave-pair-out popular-answer prior of the other contestants of the 37-contestant roster (answers
  compared by option content; voter outputs of 40 characters or more).
- Population: the key-decidable matches on a content-closed split (pool `pv2_41dbd3dbcd399df0`; residual disclosed);
  MMLU-Pro, 2 of 14 categories (health, math); 37 contestants.
- Intervals: 95% percentile intervals of a cluster bootstrap over content components, B = 2,000, seed 42.
- Convention A (decides): a TIE or an invalid verdict counts as a miss for the judge.
- Outcome file pinned by the SHA-256 of its bytes:
  `99b5ea539afe6fa80e073c96b4fe9db39d366c4c9af2371a6ba3bf3230b11141` (published with the research record).

## Outcome line of record

C1 FAILED (BELOW-CROWD (ties counted as misses) (KEY-SIDE WHERE THE CROWD IS WRONG) (NOT ROBUST TO THE UNMAPPED VOTERS:
THE BOUND READS BEATS-CROWD)): with a reference the judge's agreement with the answer key is indistinguishable from the
popular-answer prior's, D -0.0092 [-0.0791, +0.0633] on 544 key-decidable matches (160 components), under the 0.070 bar
by 0.0067. C2 FAILED (BELOW-CROWD (ties counted as misses) (KEY-SIDE WHERE THE CROWD IS WRONG)): without a reference D
-0.1606 [-0.2002, -0.1193] on 1,258 (360), a deficit of abstention (D on committed verdicts +0.0015). C3 DESCRIPTIVE-ONLY
in both classes (KEY-SIDE; 58 / 106 crowd-wrong matches). Predictions 5 HELD / 2 FAILED / 0 UNDETERMINED of 7.

## Criteria

| criterion | result | value | denominator |
|---|---|---|---|
| C0 validity | HELD | every validity item holds; the answer-identity guard holds; the three database pins are equal before and after | the K46 store; the voters' stored answers |
| C1 (deciding; with a reference) | FAILED: BELOW-CROWD (ties counted as misses) (key-side where the crowd is wrong) (not robust to the unmapped voters: the bound reads BEATS-CROWD) | D -0.0092, 95% [-0.0791, +0.0633] (upper bound under the 0.070 bar by 0.0067); acc_J 0.8787 vs acc_C 0.8879; McNemar 47:55, p 0.4884; measured DEFF of D 3.8253, MDE80 0.1025 (planned 1.4729 / 0.0683). Indistinguishable from 0, not "the crowd beats the judge" | 544 key-decidable matches with a reference (160 content components), convention A |
| C2 (without a reference) | FAILED: BELOW-CROWD (ties counted as misses) (key-side where the crowd is wrong) | D -0.1606 [-0.2002, -0.1193]; acc_J 0.7512 vs acc_C 0.9118; McNemar 56:258, p 3.899e-32; measured DEFF 2.3705, MDE80 0.0578; robust to the bound. The deficit is abstention (committed verdicts: D +0.0015 [-0.0291, +0.0365] on 1,017) | 1,258 key-decidable matches without a reference (360 content components), convention A |
| C3 (crowd-wrong matches; scored only if the effective n reaches 120) | DESCRIPTIVE-ONLY in both classes | with a reference: 58 in 20 components, effective n 20.38, M +0.7069 [+0.3548, +0.9375], right:wrong 47:6 (key-side, descriptive); without: 106 in 44, effective n 77.35, M +0.3962 [+0.1717, +0.6000], 56:14 (key-side, descriptive) | crowd-wrong matches per class (planned 60 / 138) |

## Predictions (5 HELD / 2 FAILED / 0 UNDETERMINED of 7)

| | prediction | result | value |
|---|---|---|---|
| P1 | crowd prior accuracy 0.87 [0.81, 0.92] in each class | HELD | 0.8879 / 0.9118 |
| P2 | crowd-wrong share 0.11 [0.06, 0.17] in each class; crowd TIE share 0.03 [0.01, 0.06] in each class | FAILED | the TIE share without a reference is 0.0079 (10 of 1,258), short of the band by 0.0021; the other parts held (crowd-wrong share 0.1066 / 0.0843; TIE share with a reference 0.0110) |
| P3 | D with a reference +0.01 [-0.04, +0.07] | HELD | -0.0092 |
| P4 | D without a reference -0.12 [-0.17, -0.06] | HELD | -0.1606 |
| P5 | M on the crowd-wrong matches: +0.35 [0.00, +0.70] with a reference; 0.00 [-0.25, +0.25] without | FAILED | +0.7069 (over by 0.0069); +0.3962 |
| P6 | crowd prior minus strength prior accuracy: +0.05 [0.00, +0.10] with a reference; +0.03 [-0.02, +0.08] without | HELD | +0.0680; +0.0747 |
| P7 | words: C1 BELOW-CROWD, C2 BELOW-CROWD; the C3 leg without a reference scored with probability 0.30 | HELD | C1 BELOW-CROWD, C2 BELOW-CROWD (words without qualifiers); the C3 leg not scored |

## Falsifiers

None fired. Instrument: not fired (C0 holds). F-1 (C1 reads BEATS-CROWD): not fired. F-2 (a scored C3 leg reads
CROWD-SIDE): not fired in either class; C3 is key-side and descriptive only, so this is the absence of an unscored
firing, not evidence against plausibility-tracking.

## Numbers of record

- D with a reference: -0.0092, 95% [-0.0791, +0.0633] (544 matches, 160 components; convention A, ties counted as
  misses); acc_J 0.8787 [0.8293, 0.9176] vs acc_C 0.8879 [0.8281, 0.9398]; McNemar 47:55, p 0.4884.
- D without a reference: -0.1606 [-0.2002, -0.1193] (1,258 matches, 360 components; convention A); acc_J 0.7512 vs
  acc_C 0.9118 [0.8793, 0.9396]; McNemar 56:258, p 3.899e-32.
- M on the crowd-wrong matches (descriptive only): +0.7069 [+0.3548, +0.9375] with a reference (58 in 20 components;
  right:wrong 47:6); +0.3962 [+0.1717, +0.6000] without (106 in 44; 56:14).
- The bound with every unmapped voter counted for the shown wrong answer (descriptive): with a reference D +0.1296
  [+0.0506, +0.2053], BEATS-CROWD (544; 131 crowd-wrong); without D -0.0413 [-0.0869, +0.0082], BELOW-CROWD (1,258).
- Matches where the shown key-wrong answer itself carries no mappable answer letter, so that w = 0 by the registered
  rule: 283 of 1,802 (97 of 544 with a reference, 186 of 1,258 without). Without the 97 (descriptive, post hoc, decides
  nothing): D with a reference +0.0313 [-0.0478, +0.1150]; without a reference, excluding the 186, -0.1604 [-0.2055,
  -0.1125].
- Committed verdicts only (convention B): D +0.0491 [-0.0184, +0.1201] (509) with a reference; +0.0015 [-0.0291,
  +0.0365] (1,017) without.
- Support as measured: DEFF of D 3.8253 / 2.3705 (transported at registration 1.4729 / 1.4868); effective n 142.2 /
  530.7; SE of D 0.0366 / 0.0206; MDE80 of D 0.1025 / 0.0578; DEFF of M 3.2020 / 2.4701 (with / without a reference).

## Sentence of record

Quoted from the record; internal identifiers are replaced as listed below the quote, nothing else is changed.

> CROWD-PRIOR-K46 (zero calls; the recipe as posted by ARCH-V2-PILOT-K46 (verbatim, as read from the K46 store) against
> the leave-pair-out popular-answer prior of the other contestants of the 37-contestant roster (option content; voter
> outputs of 40 characters or more); content-closed v2 split (pv2_41dbd3dbcd399df0, the project's content-key check,
> residual disclosed); 2 of 14 anchors (health, math); k 37; the key-decidable subset; reference class fixed per item):
> - C1 FAILED (BELOW-CROWD (ties counted as misses) (KEY-SIDE WHERE THE CROWD IS WRONG) (NOT ROBUST TO THE UNMAPPED
> VOTERS: THE BOUND READS BEATS-CROWD)). With a reference, on 544 matches in 160 components, ties and invalid verdicts
> counted as misses, the judge's agreement with the key was indistinguishable from the popular-answer prior's: acc_J
> 0.8787 vs acc_C 0.8879, D_ONE -0.0092 [-0.0791, +0.0633], McNemar 47:55, p 0.49; the registered BELOW-CROWD bar (U_D <
> 0.070) was met by 0.0067. - C2 FAILED (BELOW-CROWD (ties counted as misses) (KEY-SIDE WHERE THE CROWD IS WRONG)).
> Without a reference, on 1,258 in 360, ties and invalid verdicts counted as misses: acc_J 0.7512 vs acc_C 0.9118,
> D_NONE -0.1606 [-0.2002, -0.1193]. - C3 DESCRIPTIVE-ONLY in both classes: on the matches where the crowd is wrong the
> judge named the key side more often than the crowd's side (ONE r:w 47:6, M +0.7069 on 58 in 20 components; NONE
> 56:14, M +0.3962 on 106 in 44), below the registered support (n_eff 20.4 / 77.4 < 120). Predictions: 5 HELD / 2
> FAILED (P2, P5) / 0 UNDETERMINED of 7. No falsifier fired. 95% component percentile intervals, B 2,000, seed 42.
> Measured DEFF of D 3.83 / 2.37 (transported at registration 1.47 / 1.49). [OF RECORD ONLY WITH (the post-run review's
> reading conditions): C1 does not say that the crowd beats the judge with a reference: D_ONE is indistinguishable from
> 0 (McNemar p 0.49), and the word rests on two registered conventions that pull opposite ways: (a) the bound (the
> unmapped voters counted for the shown key-wrong answer) reads BEATS-CROWD, D+ +0.1296 [+0.0506, +0.2053]; (b) the w =
> 0 rule for an unmappable shown key-wrong answer decides 97 of the 544 ONE matches (acc_C 1.000 there by construction
> against acc_J 0.8041), and without them D_ONE is +0.0313 [-0.0478, +0.1150] (descriptive, post hoc, decides nothing);
> C2's deficit is abstention, not wrong commitment (convention B D_B +0.0015 [-0.0291, +0.0365] on 1,017 committed
> matches; C2 robust to the bound and to (b)); the KEY-SIDE qualifiers are DESCRIPTIVE and are not evidence about
> plausibility-tracking; the transported DEFF did not carry (measured MDE80 of D_ONE 0.1025 > delta_ONE 0.070)]

Replaced identifiers: the name of the earlier readout of the K46 store and its wiring item; the roster's internal name;
the name of the content-key check; the internal name of the bound (here "the bound") and of the unmapped voters (the
record calls them by the extracted-answer field); the review's condition numbers and commit. ONE = with a reference,
NONE = without.

## What the run does not show

- That the judge checks items: beating a crowd with a reference may be following the reference (the item-checking
  criterion is scored in JUDGE-KEY-DOSE).
- Anything causal about the reference: the matches with and without a reference are different items.
- The best prior: at most 35 voters, 2024-era contestants, no item-difficulty model.
  - Correction (2026-12-24): "2024-era contestants" is wrong in both directions; read "at most 35 voters, the other
    contestants of the 37-model roster (mixed vintage, 2023 generation to the later gemini-3.1-pro_5-shots)". No number
    or verdict changes.
- That the crowd prior out-predicts the judge with a reference: the point is -0.009 and the interval contains 0. Nor
  that the judge without a reference picks wrong answers the crowd gets right: the deficit is abstention.
- That the judge resists plausibility (both key-side qualifiers are descriptive), or that the crowd measures
  plausibility in general (it wins mechanically on the 97 / 186 matches where w = 0 by rule). What the 2,512 unmapped
  voter answers (13.2% of eligible voter rows) would have voted: they abstain, which favours the crowd; the bound
  bounds it.
- Generality beyond one judge recipe, 2 of 14 categories, 37 contestants, multiple choice and the key-decidable subset;
  anything about a crowd used as a reference; stability (the verdicts are not re-run).

## Differences from the public pre-registration

The record lists none that changes a quantity, a word rule, a prediction or a falsifier. The tally scored P7's words
without their qualifiers and counted a multi-part prediction as held only if every part held, as ruled before the run.
