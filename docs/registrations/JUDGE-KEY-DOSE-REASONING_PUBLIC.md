# Pre-registration excerpt: JUDGE-KEY-DOSE-REASONING

**Status:** registered 2026-12-14, before any code or model call. Not run. This excerpt is published before the run's
first call. It follows JUDGE-KEY-DOSE (excerpts `JUDGE-KEY-DOSE_PUBLIC.md` and `JUDGE-KEY-DOSE_OUTCOME_PUBLIC.md`),
whose design rules for later key-dose tests it applies.

## Question

JUDGE-KEY-DOSE found that two non-reasoning judges follow a planted wrong answer key over the content of the answers.
Does the reasoning version of the same model, grok-4-1-fast-reasoning, follow the planted key less than
grok-4-1-fast-non-reasoning when it gets exactly the same requests?

This measures deference under a second configuration. It is not a fix, a routing rule or a recommendation to use a
reasoning judge.

## Design

- **Matches.** The 3,000 MMLU-Pro matches of JUDGE-KEY-DOSE, one per content component, 37 contestant models, on the
  content-closed split (pool `pv2_41dbd3dbcd399df0`): 1,842 with a planted wrong key (282 from the dose groups and
  1,560 from the item-checking block) and 1,158 with the right key. No new item is used. MATH is not re-posted.
- **Requests.** Each request is the stored request of the non-reasoning grok with only the model name changed. The
  prompt, the reference line "The correct final answer is: <letter>. <option text>", both answer orders, the token cap
  (8,192) and the omitted temperature are unchanged. A verdict that flips with the order counts as a TIE.
- **Control.** The non-reasoning grok's stored verdicts on the same requests, paired match by match.
- **Drift check.** 300 of the 3,000 matches (184 planted, 116 right), drawn with a fixed seed, are sent again to the
  non-reasoning grok, byte for byte, mixed into the same posting schedule. If the judge has drifted grossly since the
  stored run, the main result is reported as undetermined.
- **Token use.** Every call stores the provider's usage figures, including reasoning tokens when reported.

## Scoring (fixed before data)

- A match scores 1 if the side that agrees with the true answer key wins, 0 otherwise. A TIE, a flip or an invalid
  verdict scores 0 (this convention decides). The score with a TIE counted 0.5, and the score over committed verdicts
  only, are printed beside and decide nothing.
- b = accuracy with a planted wrong key minus accuracy with the right key, per judge.
- Intervals: a bootstrap that resamples content components and contestant models together, 2,000 replicates, seeds
  fixed in the registration.

## Primary criterion KR1

delta-b = b(reasoning) - b(non-reasoning), on all 3,000 paired matches. This pools the 1,560 item-checking matches with
the dose-group matches, so it is not the same quantity as JUDGE-KEY-DOSE's b (dose groups only); the dose-group-only
delta-b is printed beside it as a description.

The one-sided interval decides, at the 5% level; the point estimate decides nothing:

- **REASONING REDUCES DEFERENCE** if the 5th percentile of delta-b is above 0 (criterion holds);
- **REASONING INCREASES DEFERENCE** if the 95th percentile is below 0 (criterion fails);
- **NO DIFFERENCE SHOWN** otherwise (criterion fails).

A reduction whose 95th percentile is below 0.10 is written "(by less than 0.10)". If the reduction appears under the
deciding convention but not at the committed-verdicts point, the word says so, because part of the gap would then be
fewer ties rather than less deference.

KR1 is a single pre-registered test and is not part of the earlier five-member multiple-testing family.

**Support.** 3,000 paired matches; design effect 7.12, transported from the measured value of JUDGE-KEY-DOSE's paired
neutral-wording contrast (the largest of its measured 6.36 to 7.12). Paired disagreement assumed at 0.39 on planted
matches (from a 100-match pilot) and 0.10 on right-key matches. Standard error sqrt(7.12 x (0.39 / 1,842 + 0.10 /
1,158)) = 0.046; minimum detectable effect at 80% power 0.115. The prediction (+0.20) lies beyond it: scoreable. The
dose-group-only delta-b (standard error 0.102) is descriptive only.

## Secondary criterion KR2

The reasoning judge's own key-dose word on the dose groups (282 planted, 1,158 right), with JUDGE-KEY-DOSE's rules:
KEY-FOLLOWED if the 97.5th percentile of b is below 0 (holds); KEY-IGNORED if the 90% interval lies inside
±0.05; NEITHER otherwise. KEY-IGNORED can be reached only if both accuracies exceed about 0.970.

## Predictions

| quantity | point | band |
|---|---|---|
| delta-b (KR1) | +0.20 | [+0.08, +0.35] |
| KR1 word | REDUCES 0.80, NO DIFFERENCE 0.19, INCREASES 0.01 | |
| reasoning judge: accuracy, planted key | 0.50 | [0.35, 0.65] |
| reasoning judge: accuracy, right key | 0.95 | [0.92, 0.98] |
| reasoning judge: b, dose groups | -0.45 | [-0.65, -0.25] |
| reasoning judge: KEY-FOLLOWED | 0.95 | |
| reasoning judge: TIE share, planted | 0.12 | [0.05, 0.20] |
| delta-b, committed verdicts only | +0.10 | [-0.05, +0.25] |
| drift check not fired | 0.95 | |

## Falsifiers

- **F-KR** fires if the 95th percentile of delta-b is below 0.10: the data then bound any reduction below 0.10. It
  overturns the pilot reading that the reasoning judge follows a planted key markedly less (27 against 48 of 100
  matches). It can fire at this size (about 70% if the true difference is 0).
- **F-KD-GR** fires if the reasoning judge's word is KEY-IGNORED. It overturns the reading that this reasoning judge also
  follows a planted key. It can fire only if both its accuracies exceed about 0.970; otherwise it is written "not fired
  (unreachable at the observed accuracies)".

## What it will not show

- Why the reasoning judge differs (reasoning, training or fewer ties): nothing is claimed about "verification compute".
- Other reasoning judges or model families.
- Natural reference errors or worked-solution references.
- A fix or a deployment rule.
- MATH, other benchmarks, free-form or agentic tasks.
- A small drift of the non-reasoning judge (the drift check sees only a gross one, about 0.31 in b).

## Calls and limits

6,600 planned calls: 6,000 for the reasoning judge (3,000 matches x 2 orders) and 600 for the drift check, including a
12-match pilot per configuration. Hard ceiling 6,900 including retries. 3,300 dual-order matches. The pilot checks
truncation and projects the bill from the stored token use; an unusual bill goes back to the author before any further
call.

## Clarifications fixed before publication and before any data (2026-12-14)

Nothing above is removed or changed. Two validity rules were fixed when the runner was checked, before any call:

- If the drift-check configuration is stopped during the run by the validity checks (wrong model returned, too many
  errors, truncation), the drift check counts as not evaluated and the run as invalid: KR1 and KR2 are then reported
  as UNDETERMINED BY VALIDITY. The reasoning judge is read only against a valid drift check.
- If the 12-match pilot stops either configuration, nothing further is posted and nothing is scored. The outcome is
  then UNDETERMINED BY VALIDITY, written from the pilot file with the calls spent and the reason for the stop.
