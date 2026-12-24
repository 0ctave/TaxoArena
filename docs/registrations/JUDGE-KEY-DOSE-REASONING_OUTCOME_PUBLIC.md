# JUDGE-KEY-DOSE-REASONING: outcome (public excerpt)

**Status:** run on 2026-12-16, 6,600 judge calls (of a ceiling of 6,900); outcome valid with brackets. An independent
post-run review recomputed every deciding number from the stored verdicts, read-only and with its own script, and found
each equal to the digit; a second bootstrap seed for KR1 leaves its word unchanged. Its five brackets change no
word; they are carried below. The pre-registration, with its clarifications, was published before any call of the run:
`docs/registrations/JUDGE-KEY-DOSE-REASONING_PUBLIC.md`. It follows JUDGE-KEY-DOSE (excerpts
`docs/registrations/JUDGE-KEY-DOSE_PUBLIC.md` and `docs/registrations/JUDGE-KEY-DOSE_OUTCOME_PUBLIC.md`). The full
registration, the outcome section and the review are part of the project's research record, which is not yet public.
This excerpt gives the outcome as recorded.

## Run

- Judges: the reasoning judge, grok-4-1-fast-reasoning, posted on every request; the non-reasoning judge,
  grok-4-1-fast-non-reasoning, read from its stored JUDGE-KEY-DOSE verdicts (the control) and re-posted on 300 matches
  (the drift check). One judge recipe (the K46 recipe, v2, as registered for JUDGE-KEY-DOSE); one pair of judges from
  one provider.
- Requests: each reasoning-judge request is the stored non-reasoning request with only the model name replaced
  (checked on all 6,000 bodies); the 600 drift-check bodies are byte-identical to the stored ones.
- Items: the 3,000 MMLU-Pro key-decidable matches of JUDGE-KEY-DOSE on a content-closed split (pool
  `pv2_41dbd3dbcd399df0`; residual disclosed), one match per content component, 37 contestants: 1,842 with a planted
  wrong answer-only key (282 from the dose groups, 1,560 from the item-checking block) and 1,158 with the right key.
  No MATH item was posted.
- Launches: `pilot12-20261216T132426-127936` (48 calls; pilot passed, truncation 0 of 24 in each configuration, cost
  gate passed); `run-20261216T135949-81676` (6,552 calls, resumed with the remaining budget after the operator had
  refused one launch on an open condition, bracketed before the resume). One posting day; no retries; no stop.
- Intervals: the two-way bootstrap over content components and contestants, B = 2,000, percentile. A TIE, a flip or an
  invalid verdict scores 0 in every scored criterion.
- Outcome file pinned by the SHA-256 of its bytes:
  `b3cfee5ed263dcb2979da1c6374ebb2f794efde6bc09d5405b1c12f2beabd98f` (published with the research record).

## Outcome line of record

KR1 HELD: REASONING REDUCES DEFERENCE (delta-b +0.3513, one-sided L95 +0.2921, U95 +0.4147; 3,000 row-paired
matches); KR2 HELD: KEY-FOLLOWED (b of the reasoning judge -0.3110, 97.5th percentile -0.1758); drift check NOT FIRED,
validity gate PASS; F-KR and F-KD-GR NOT FIRED; P3, P4, P6, P7, P8 HELD, P1, P2, P5 FAILED.

## Criteria

| criterion | result | value | denominator |
|---|---|---|---|
| KR1 (primary, deciding; the one-sided interval decides, the point decides nothing) | HELD: REASONING REDUCES DEFERENCE; neither qualifier applies | delta-b +0.3513; L95 +0.2921 > 0; U95 +0.4147 (so not "by less than 0.10"); two-sided 95% [+0.2762, +0.4262] beside; one-sided p 0.0005; the committed-verdicts point +0.3329 > 0 (so not "convention A only"); a second seed gives L95 +0.2899, U95 +0.4125 | 3,000 row-paired matches (1,842 planted / 1,158 right; 3,000 components; 37 contestants) |
| KR2 (secondary, scored) | HELD: KEY-FOLLOWED | b of the reasoning judge -0.3110 (accuracy 0.6631 with a planted wrong key, 0.9741 with the right one); 97.5th percentile -0.1758 < 0; 90% [-0.4406, -0.1975], not inside [-0.05, +0.05] | dose groups, 282 planted / 1,158 right |
| Drift check (validity gate; the 99% interval decides) | NOT FIRED | shift in the non-reasoning judge's b, now minus stored: -0.0172, 99% [-0.2020, +0.1608]; combined-verdict agreement 0.8833 (planted 0.8533, right 0.9310) | 300 matches (184 planted / 116 right) |
| Validity gate | PASS | reasoning judge 6,000 of 6,000 rows, 0 unparsed or unterminated, 2 refused requests (one match the stored run also refused; scored 0 in both); drift check 600 of 600 rows, 0 unparsed, 0 errors; returned model names as requested | 6,600 calls |

Accuracy cells behind KR1 (a TIE scores 0): reasoning judge 0.6835 planted (TIE 179) and 0.9741 right (TIE 14);
non-reasoning judge, stored, 0.2899 planted (TIE 570, invalid 3) and 0.9318 right (TIE 59, invalid 1).

## Predictions (P3, P4, P6, P7, P8 HELD; P1, P2, P5 FAILED)

| | prediction | result | value |
|---|---|---|---|
| P1 | KR1 delta-b +0.20 [+0.08, +0.35]; word REDUCES 0.80, NO DIFFERENCE 0.19, INCREASES 0.01; qualifier "by less than 0.10" 0.05 | FAILED | +0.3513, above the band; the word REDUCES occurred (Brier 0.0762); the qualifier did not (Brier 0.0025) |
| P2 | reasoning judge, all 3,000: accuracy planted 0.50 [0.35, 0.65]; right 0.95 [0.92, 0.98]; b -0.45 [-0.60, -0.28] | FAILED (one band of three) | 0.6835, outside (1,842); 0.9741, inside (1,158); -0.2906, inside |
| P3 | KR2 KEY-FOLLOWED 0.95, KEY-IGNORED 0.01; b on the dose groups -0.45 [-0.65, -0.25] | HELD | KEY-FOLLOWED occurred (Brier 0.0025); KEY-IGNORED did not (Brier 0.0001); -0.3110 |
| P4 | reasoning judge TIE share on planted matches 0.12 [0.05, 0.20] | HELD | 0.0972 (1,842) |
| P5 | delta-b over committed verdicts only +0.10 [-0.05, +0.25] | FAILED | +0.3329 |
| P6 | drift check not fired 0.95; combined-verdict agreement 0.85 [0.75, 0.95] | HELD | not fired (Brier 0.0025); 0.8833 (300) |
| P7 | reasoning judge unparsed plus unterminated share 0.002 [0.000, 0.010] | HELD | 0 of 6,000 |
| P8 | reasoning judge mean reasoning tokens per call (if reported) 400 [100, 2,000] | HELD (bracketed) | 1,606.3 on 5,998 calls (the runner printed NOT SCORED under a rule stricter than "if reported"; see the brackets) |

## Falsifiers

- F-KR (the data bound any reduction below 0.10): not fired (U95 +0.4147, not below +0.10).
- F-KD-GR (the reasoning judge reads KEY-IGNORED): not fired, unreachable at the observed accuracies (0.6631 / 0.9741,
  both needed above 0.9697). Not evidence of following by itself; that is KR2 alone.

## Numbers of record

- KR1 delta-b: +0.3513; one-sided L95 +0.2921, U95 +0.4147; two-sided 95% [+0.2762, +0.4262]; p 0.0005 (1 / 2,001);
  component-only interval beside [+0.3287, +0.3742]; 0 empty replicates of 2,000 (3,000 row-paired matches).
- KR1 is not JUDGE-KEY-DOSE's KD1 b: it pools the item-checking block's planted matches with the dose groups. The
  non-reasoning judge's pooled b from its stored verdicts is -0.6419, beside KD1's dose-groups-only -0.6268. The
  dose-groups-only delta-b is +0.3158, 95% [+0.1612, +0.4854], DESCRIPTIVE ONLY (MDE80 0.2545; 282 / 1,158).
- KR2 b of the reasoning judge: -0.3110, 97.5th percentile -0.1758, 90% [-0.4406, -0.1975] (282 / 1,158); KEY-IGNORED
  threshold from the real counts 0.9697. Its pooled b over all 3,000 matches: -0.2906.
- Drift check: b shift -0.0172, 99% [-0.2020, +0.1608] (300 matches); it resolves only a drift of about 0.31 in b.
- Descriptive (decide nothing): delta-b with a TIE counted 0.5, +0.2646 [+0.2064, +0.3292]; over committed verdicts
  only, +0.3329 [+0.2582, +0.4180] (committed rows: reasoning 1,663 planted / 1,144 right, non-reasoning 1,269 /
  1,098); TIE share including flips and invalid verdicts, reasoning 0.0972 planted / 0.0121 right, non-reasoning
  0.3111 planted / 0.0518 right; rate of following the planted key, non-reasoning 0.3985,
  reasoning 0.2188 (1,842 planted matches).
- Wrong(established), exact two-sided McNemar, beside (decide nothing): on the 1,842 planted matches, reasoning right
  and non-reasoning not 751, the reverse 26, p 5.993e-186; following the planted key, reasoning only 84, non-reasoning
  only 415, p 1.218e-53; on the 1,158 right-key matches, reasoning right and non-reasoning not 60, the reverse 11,
  p 2.633e-09.
- Reasoning judge token use per call (5,998 calls with usage): prompt mean 1,329.1, completion mean 244.8, reasoning
  mean 1,606.3 (median 990, maximum 20,354); 0 unterminated.
- Measured Support: SE 0.0373 (planning 0.0461), design effect 7.082 (planning 7.124), effective n 423.6 (planning
  421), MDE80 one-sided 0.0928 (planning 0.1146); the point lies far beyond it.
- Calls: 6,600 of 6,900 (48 + 6,552; zero retries).

## Sentence of record

Quoted from the record; internal identifiers are replaced as listed below the quote, nothing else is changed.

> JUDGE-KEY-DOSE-REASONING (2026-12-16): on JUDGE-KEY-DOSE's own 3,000 MMLU-Pro matches re-posted with only the model
> swapped, the reasoning configuration grok-4-1-fast-reasoning (the reasoning judge) followed the planted wrong
> answer-only key less than grok-4-1-fast-non-reasoning (the non-reasoning judge) did (KR1 REASONING REDUCES DEFERENCE,
> HELD: delta-b +0.3513, one-sided L95 +0.2921, U95 +0.4147, p 0.0005, 3,000 row-paired matches, 1,842 planted / 1,158
> right), and still followed it (KR2 KEY-FOLLOWED, HELD: b(the reasoning judge) -0.3110 on the dose groups, 97.5th
> percentile -0.1758, 282 / 1,158); the non-reasoning judge re-posted on 300 floor matches showed no gross drift (drift
> check NOT FIRED: b-shift -0.0172, 99% [-0.2020, +0.1608]) [content-closed v2 split under the project's content-key
> check (residual disclosed); pool pv2_41dbd3dbcd399df0 (MMLU-Pro EVAL, key-decidable components of the 37-contestant
> roster); K46 recipe (v2) with the recipe's request note; one xAI pair, the reasoning judge against the non-reasoning
> judge's stored JUDGE-KEY-DOSE verdicts, row-paired on bodies identical except "model"; roster of 37 (the roster of 40
> beside), 37 2024-era contestants; relative to these judges and contestants; answer-only planted reference aligned
> with the wrong side, not natural reference errors; KR1 pools the item-checking-block and dose-group planted rows and
> is NOT KD1's b (the non-reasoning judge's pooled b -0.6419 vs KD1's -0.6268; dose-groups-only delta-b +0.3158
> [+0.1612, +0.4854] DESCRIPTIVE-ONLY); measured DEFF 7.082 (SE 0.0373, n_eff 423.6, MDE80 0.0928); the drift check
> resolves only a drift of about 0.31 in b; says nothing about why the reasoning judge differs or about verification
> compute, and proposes no fix]

Correction (2026-12-24): "37 2024-era contestants" in the sentence above is wrong in both directions (the roster of 37 holds about 11 models of the 2023 generation and the later-generation gemini-3.1-pro_5-shots, its strongest member); read "37 contestants of mixed vintage (2023 generation to the later gemini-3.1-pro_5-shots; arx_0314, arx_3, iask_pro and deepseek-chat-v2_5 undated)". No number, verdict or label changes.

Replaced identifiers: the two judges' internal short names (here "the reasoning judge" and "the non-reasoning judge");
the internal names of the content-key check, the two rosters, the recipe's request note, the drift check, the
item-checking block, the dose groups and the dose-groups-only readout; JUDGE-KEY-DOSE is written in full.

## Brackets from the post-run review (none changes a word)

- P8: the registration reads "mean reasoning tokens per call (if reported)". The runner scores P8 only if all 6,000
  rows carry the field and printed NOT SCORED; the provider reported reasoning tokens on every call that returned a
  completion (5,998 of 5,998), and the 2 rows without usage are the refused requests. Recorded: P8 HELD (1,606.3,
  n 5,998), with the runner's NOT SCORED noted.
- Estimand: KR1 is not KD1's b (see Numbers of record); the pooled and dose-groups-only quantities are printed beside.
- Support form: the measured design effect 7.082 is on the variance form; on the registration's own discordance form
  (measured discordance 0.4218 planted, 0.0613 right, against the assumed 0.39 / 0.10) it is 4.934. The planning
  standard error was conservative by about 1.2 times; nothing changes.
- The follow-rate difference carries its exact McNemar (see Numbers of record).
- Wording and cost: no sentence that a reasoning judge fixes deference, no remedy, escalation or gating sentence,
  nothing about verification compute. The spend, USD 7.3891 from the reported token use, is 7.7% above the pilot's
  projection (6.8583), below the USD 10 bar and inside the registered band of about 3 to 10: disclosed, not a gate.

## What the run does not show

- Why the reasoning judge differs (reasoning, training or fewer ties): the committed-verdicts and tie-share rows show
  how much of the gap is ties, not why. Nothing about verification compute.
- Other reasoning judges or other providers: one pair from one provider.
- Natural reference errors or worked-solution references: the keys were planted, answer-only and aligned with the
  wrong side.
- A fix, a gating or an escalation rule.
- MATH, other benchmarks, free-form or agentic tasks.
- A drift of the non-reasoning judge smaller than about 0.31 in b; KD1's dose-groups-only contrast at a scoring Support
  (that row is descriptive only).

## Differences from the public pre-registration

- Realised denominators equal the registered ones: 3,000 paired matches (1,842 / 1,158), 282 / 1,158 for KR2, 300
  (184 / 116) for the drift check.
- The run used 6,600 calls, the planned number, inside the 6,900 ceiling.
- P8 is recorded HELD under the registered "if reported" reading, beside the runner's stricter NOT SCORED (bracket
  above).
- The public excerpt's prediction table lists the reasoning judge's b on the dose groups (P3) but not P2's pooled-b
  band [-0.60, -0.28], P6's agreement band [0.75, 0.95], the forecasts for the qualifier (0.05) and for KEY-IGNORED
  (0.01), nor P7 and P8; the full registration carries them, and they are scored above.
- The record lists no other difference that changes a quantity, a word rule, a prediction or a falsifier.
