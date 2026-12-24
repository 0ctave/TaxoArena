# CROWD-PRIOR-K46: pre-registration (public excerpt)

Registered 2026-12-11, before any code was written or any crowd comparison was computed. The full registration is
part of the project's research record, which is not yet public; it will be published with the outcome. This excerpt is
the public pre-registration of the question, the quantities, the reading rule, the predictions and the falsifiers. Any
difference between it and the full text will be listed in the outcome report.

## Question

A pairwise LLM judge compares two answers to a multiple-choice question that has an answer key. Does it agree with
the key more often than a "popular answer" prior, which picks the side whose answer more of the other contestants gave
on that same item? The question is read with a reference solution (ONE) and without one (NONE), and on the
**crowd-wrong** matches, where the popular answer is the wrong side's.

An earlier test (STRENGTH-PRIOR-K46) compared the same judge with a prior on contestant strength. This one asks
whether the judge's agreement with the key is more than plausibility on the item.

## Data and label

- Zero model calls. Stored verdicts from an earlier judged run (the "K46 store").
- Judge: grok-4-1-fast-non-reasoning, the recipe as that run posted it, dual order with TIE on flip.
- Items: MMLU-Pro, 2 of 14 categories (health, math). 37 contestants. Content-closed split (no evaluation item shares
  content with a training item under the project's content-key check; residual disclosed).
- Population: the key-decidable matches (exactly one side key-correct). ONE: 544 matches in 160 content components.
  NONE: 1,258 in 360.
- Label carried by every number: "one judge recipe as posted, against the leave-pair-out popular-answer prior of the
  other contestants; content-closed split; 2 of 14 categories; 37 contestants; key-decidable subset; reference class
  fixed per item". Never "LLM judges" in general.

## The popular-answer prior

- **Voters** of a match on item i between contestants a and b: the other 35 contestants (leave-pair-out), each through
  its stored answer on the item. A voter whose output is shorter than 40 characters, or whose answer letter does not
  map to one of its options, abstains (counted).
- Answers are compared by **option content**, not by letter, because some items exist in several variants with
  different option orders.
- k = voters who gave the key; w = voters who gave the same option as the key-wrong side. The prior picks the key side
  if k > w, the wrong side if k < w, and scores 0.5 at a tie. A match is **crowd-wrong** if k < w.
- The prior is a comparator only. It is never shown to a judge and never used as a reference.

## Already known before this registration (pre-observed, not evidence of this test)

- The judge's own accuracy on these matches (ties counted wrong): ONE 0.8787, NONE 0.7512.
- The strength-prior comparison (STRENGTH-PRIOR-K46, already run): the strength prior scores 0.8199 (ONE) and 0.8370
  (NONE); with a reference the judge beat it by +0.0588 [+0.0154, +0.0993]; without one it fell below it by
  -0.0859 [-0.1184, -0.0541], a shortfall of abstention. Its measured design effects are used below.
- Not known: any contestant's answer content or vote count on these matches, the popular-answer prior's accuracy, and
  anything about the judge on crowd-wrong matches. No such figure had been computed.

## Quantities and reading rule

- acc_C = the prior's accuracy; D = (judge accuracy) - acc_C, paired per match. M = r - w on the crowd-wrong matches:
  the share on which the judge names the key-correct (unpopular) side minus the share on which it names the popular
  wrong side.
- Intervals: 95% percentile bootstrap over content components (2,000 replicates, seed 42). **The interval decides.**
- Words per class (delta = 0.070 for ONE, 0.055 for NONE, from the Support below):
  - **BEATS-CROWD** iff the lower bound of D > 0;
  - **BELOW-CROWD** iff the lower bound of D <= 0 and the upper bound < delta;
  - **UNDETERMINED** otherwise.
  - Qualifier beside the word, changing none: "(KEY-SIDE WHERE THE CROWD IS WRONG)" iff the lower bound of M > 0;
    "(CROWD-SIDE WHERE THE CROWD IS WRONG)" iff its upper bound < 0.
- C1 (deciding): the ONE word. C2 (scored): the NONE word. Held iff BEATS-CROWD; failed iff BELOW-CROWD.
- C3 (crowd-wrong legs): KEY-SIDE iff the lower bound of M > 0; CROWD-SIDE iff the upper bound < 0. A leg is scored
  only if its crowd-wrong count divided by the transported design effect (2.8458 ONE, 1.3704 NONE) is at least 120,
  i.e. at least 342 (ONE) or 165 (NONE) matches; otherwise it is descriptive only. This rule reads a count, never a
  verdict. A steward's count before registration was not made, because it would have revealed the prior's accuracy
  and so D.

## Support (planning; the realised standard errors are reported)

| | ONE | NONE |
|---|---|---|
| denominator | 544 matches, 160 components | 1,258 matches, 360 components |
| design effect | 1.4729 (measured for the strength-prior difference, transported) | 1.4868 (same) |
| SE of D at acc_C 0.87 | 0.0244 | 0.0188 |
| MDE80 | 0.068 (delta 0.070) | 0.053 (delta 0.055) |
| verdict line | descriptive only at the prediction | scoreable |

Crowd-wrong legs at the planned counts (60 ONE, 138 NONE): effective sizes 21 and 101, MDE80 0.53 and 0.24,
descriptive only unless the NONE count reaches 165.

## Predictions (bands; a prediction holds iff the point is inside)

| | value [band] |
|---|---|
| acc_C, ONE and NONE | 0.87 [0.81, 0.92] each |
| crowd-wrong share, each class | 0.11 [0.06, 0.17]; crowd ties 0.03 [0.01, 0.06] |
| D, ONE | +0.01 [-0.04, +0.07] |
| D, NONE | -0.12 [-0.17, -0.06] |
| M on crowd-wrong, ONE / NONE | +0.35 [0.00, +0.70] / 0.00 [-0.25, +0.25] |
| acc_C - strength prior, ONE / NONE | +0.05 [0.00, +0.10] / +0.03 [-0.02, +0.08] |
| words | C1 BELOW-CROWD (0.50; UNDETERMINED 0.35; BEATS-CROWD 0.15); C2 BELOW-CROWD (0.95); NONE crowd-wrong leg scored 0.30 |

## Falsifiers

- F-0: a validity check fails (pins, reproduction of the judge's and the strength prior's numbers, voter coverage,
  answer-content consistency): no outcome.
- F-1: C1 reads BEATS-CROWD. It overturns the prediction that, with a reference, the judge does not exceed the popular
  answer on these matches.
- F-2: a scored crowd-wrong leg reads CROWD-SIDE. It overturns the description of the judge's no-reference shortfall
  as abstention: where the popular answer is wrong, its committed verdicts would favour that answer.
- Consequence, not a falsifier: C1 BELOW-CROWD would qualify the strength-prior result: with a reference, the judge
  does not beat the popular answer of the other contestants on these matches. That result's own words are unchanged.

## What it does not show

- That the judge checks items: beating a crowd with a reference may be following the reference.
- Anything causal about the reference: ONE and NONE are different items.
- The best possible prior: 35 voters at most, 2024-era contestants; no item-difficulty model.
  - Correction (2026-12-24): "2024-era contestants" is wrong in both directions; read "35 voters at most, the other
    contestants of the 37-model roster (mixed vintage, 2023 generation to the later gemini-3.1-pro_5-shots)". No
    criterion or bar changes.
- Generality: one judge recipe, 2 of 14 categories, 37 contestants, multiple choice, key-decidable matches only.
- Anything about a crowd used as a reference.
- Stability: the verdicts are not re-run.

## Amendment 2026-12-11 (pre-data; no vote counted)

- Building the script found that 2,512 of the 19,088 eligible voter answers (13.2%) carry no extracted answer letter
  (2,501) or a letter outside that answer's own options (11). All of them are scored wrong. As the voter rule above
  states, they abstain (counted by reason); their text is not read to recover them.
- This is not neutral. Abstaining them can only remove votes for wrong options, so it can only make the prior look
  better and the judge's margin over it smaller (towards BELOW-CROWD, never towards BEATS-CROWD).
- The same direction holds on 283 of the 1,802 matches (ONE 97, NONE 186), a count of eligibility, not of votes: there
  the shown key-wrong answer itself carries no answer letter that maps to one of its options, so no voter can match it
  and, by the rule above, w = 0; the prior then picks the key side whenever at least one voter gave the key. The rule
  is unchanged and the count is reported per class. The descriptive bound below is the only readout that moves the
  prior on these matches.
- Added, descriptive only: the same comparison with every one of these voters counted for the shown wrong answer (the
  bound least favourable to the prior). Where a class's word differs under that bound, the word is reported with "not
  robust to the unmapped voters". No word, criterion or prediction changes.
