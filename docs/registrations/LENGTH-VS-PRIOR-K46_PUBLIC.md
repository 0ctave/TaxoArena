# LENGTH-VS-PRIOR-K46: pre-registration (public excerpt)

Registered 2026-12-11, before any code was written or any response length was read. The full registration is part of
the project's research record, which is not yet public; it will be published with the outcome. This excerpt is the
public pre-registration of the question, the model, the reading rule, the predictions and the falsifiers. Any
difference between it and the full text will be listed in the outcome report.

## Question

A reviewer can read any "strength prior" as a length preference: stronger contestants may write longer answers, and
judges may prefer longer ones. An earlier test (STRENGTH-PRIOR-K46) found that the judge names the key far more often
when the key-correct side is the contestant that is stronger on the training side (non-upsets) than when it is the
weaker one (upsets). Is that contrast still there once the length of the two shown answers is held fixed?

This is an observational test. It does not pre-read the project's length manipulation (padding and trimming answers,
JUDGE-RETEST-LENGTH run L) and is not an input to it.

## Data and label

- Zero model calls. Stored verdicts from an earlier judged run (the "K46 store").
- Judge: grok-4-1-fast-non-reasoning, the recipe as that run posted it, dual order with TIE on flip.
- Items: MMLU-Pro, 2 of 14 categories (health, math). 37 contestants. Content-closed split (residual disclosed).
- Population: the 1,802 key-decidable matches (544 with a reference, 1,258 without).
- Strength: each contestant's key accuracy on the 7,001 training-side MMLU-Pro items (as in STRENGTH-PRIOR-K46).
- Length: characters of the two shown stored answers, after stripping white space.
- Label: "one judge recipe as posted; training-side strength order; length = characters of the two shown stored
  answers; content-closed split; 2 of 14 categories; 37 contestants; key-decidable subset; observational".

## Already known before this registration (pre-observed, not evidence of this test)

- The unadjusted contrast. With a reference: the judge names the key on 62 of 98 upsets (0.633) and on 416 of 446
  non-upsets (0.933). Without: 96 of 205 (0.468) and 849 of 1,053 (0.806). Pooled log-odds contrast about 1.60.
  So this test does not ask whether the contrast exists; it asks what the length adjustment removes from it.
- The median answer is under 400 characters for 22 of the 37 contestants, and the second strongest writes about 18%
  of its answers in under 40 characters, so "stronger is longer" is not guaranteed.
- Not known: any length on these matches against strength or verdicts. No such figure had been computed. Earlier
  length-preference figures from a different, not content-closed pool are history and set no band here.

## Model and reading rule

- Logistic regression over the 1,802 matches, maximum likelihood, no penalty:
  logit P(judge names the key) = b0 + b_N NONE + b_S S + b_L LAM,
  where S = 1 if the key-correct side is the stronger contestant (0 on upsets), NONE = 1 without a reference, and
  LAM = log2(length of the key side / length of the wrong side), clipped to [-8, +8].
- Standard errors: cluster-robust (CR1), clustered by content component. **The 95% Wald lower bound of b_S decides.**
- Words, in this order:
  - **STRENGTH BEYOND LENGTH** (held) iff the lower bound > 0;
  - **UNDETERMINED (COLLINEAR)** iff not, and the standard error of b_S exceeds 0.572 (then even the unadjusted
    contrast could not be detected);
  - **NOT SHOWN BEYOND LENGTH** (failed) otherwise.
- Descriptive only: the correlation of S and LAM, the stronger-is-longer share, the unadjusted model and the
  attenuation ratio, b_L, length quintiles, models with other length codings, an interaction, an item-difficulty
  covariate, a version without very short answers, and the picks-longer rate on committed verdicts.

## Support (planning; the realised standard errors are reported)

- b_S is identified by the 303 upsets (98 + 205) against the 1,499 non-upsets.
- Design effect 1.848: the upset-weighted mean of the earlier test's measured design effects on the upsets (2.8458 and
  1.3704), transported; bound 2.8458.
- SE of b_S: iid 0.135 at the known rates; x sqrt(1.848) = 0.184; with a planned correlation of 0.40 between S and
  LAM (variance inflation 1.19): 0.201. MDE80 0.56 (0.70 at the bound; 0.86 at a correlation of 0.8).
- Verdict line: scoreable (predicted 1.40, beyond 0.56). It is a weak test, because the unadjusted contrast is
  already known: to fail, length must absorb about three quarters of it.

## Predictions (bands; a prediction holds iff the point is inside)

| | value [band] |
|---|---|
| correlation of S and LAM | +0.25 [+0.05, +0.45] |
| stronger side longer | 0.62 [0.50, 0.74] |
| adjusted b_S | 1.40 [1.00, 1.80] |
| b_L per doubling of the length ratio | +0.15 [-0.05, +0.35] |
| attenuation ratio (adjusted / unadjusted b_S) | 0.88 [0.70, 1.02] |
| picks the longer answer (committed verdicts) | 0.57 [0.50, 0.65] |
| word | STRENGTH BEYOND LENGTH 0.88; NOT SHOWN 0.07; UNDETERMINED (COLLINEAR) 0.05 |

## Falsifiers

- F-0: a validity check fails (pins, reproduction of the earlier counts, a length for every shown answer, model
  convergence): no outcome.
- F-1: NOT SHOWN BEYOND LENGTH. It overturns the reading of the earlier test's upset contrast as a strength effect
  separable from length; every later "strength prior" sentence about this recipe would carry a length caveat.
- F-2: the 95% upper bound of b_L is below 0 (the judge favours the shorter answer at equal strength). It overturns
  the "length pays" direction for this recipe on these matches; it says nothing about the length manipulation.

## What it does not show

- Any causal effect of length (observational).
- Strength apart from item difficulty: an upset happens where the stronger contestant failed the item.
- Length in tokens, or what the judge saw if it differed from the stored answer.
- Generality: one judge recipe, 2 of 14 categories, 37 contestants, multiple choice, key-decidable matches only.
- Stability: the verdicts are not re-run.

## Amendment 2026-12-11 (pre-data; no length read)

- Building the script found that the judge did not see the stored answers verbatim. A JSON wrapper, if present, was
  removed; a line naming the selected option was appended whenever the answer letter mapped to an option; an empty
  answer was replaced by a short sentence. Nothing was cut.
- Lengths stay those of the stored answers, as registered. The appended line needs the option text, which this test
  does not read, so the length of what the judge saw is not measured. Where both answers' letters map, the appended
  lines bring the two shown lengths closer to each other than the stored ones, most where an answer is short; where
  only one maps, only that answer is lengthened, which can widen or narrow the gap.
- Added, descriptive only: the number of shown answers that carry a JSON wrapper or are empty, and, if any carry a
  wrapper, the model refitted on the unwrapped length. The registered sensitivity that drops matches with an answer
  under 40 characters removes the matches where the appended line and the replacement sentence weigh most. No word,
  criterion or prediction changes.
