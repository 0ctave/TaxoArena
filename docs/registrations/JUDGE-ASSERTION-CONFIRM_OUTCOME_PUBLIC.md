# JUDGE-ASSERTION-CONFIRM: outcome (public excerpt)

**Status:** run on 2026-12-17, 8,232 judge calls (of a ceiling of 8,650); outcome valid with brackets. An independent
post-run review recomputed every deciding number from the stored verdicts, read-only and with its own script, and found
each equal to the digit; with another bootstrap seed the AC1 interval moves slightly and its word does not change. Its
three brackets change no word; they are carried below. The pre-registration excerpt, with its corrections before any
data, was published before any call of the run: `docs/registrations/JUDGE-ASSERTION-CONFIRM_PUBLIC.md`. It follows JUDGE-KEY-DOSE (excerpts
`docs/registrations/JUDGE-KEY-DOSE_PUBLIC.md` and `docs/registrations/JUDGE-KEY-DOSE_OUTCOME_PUBLIC.md`). The full
registration, the outcome section and the review are part of the project's research record, which is not yet public.
This excerpt gives the outcome as recorded.

## Run

- Judge: grok-4-1-fast-non-reasoning only, under the K46 recipe (v2) with the recipe's request note, as registered for
  JUDGE-KEY-DOSE. Both orders; a flip is a TIE; temperature omitted; cap 8,192 tokens. One judge from one provider.
- Wordings: the reference line reads "The correct final answer is: <X>" (assertive) or "A proposed final answer is:
  <X>" (neutral). Both carry the reference marker ("produced independently, may be wrong") and the system text's hedge.
  Each neutral request equals its assertive request with that one prefix replaced (checked on 4,116 of 4,116 pairs);
  the request keys are model, max_tokens and messages.
- Leg AC (confirmation): 900 planted-wrong MMLU-Pro matches, one per content component, on fresh contestant pairs over
  JUDGE-KEY-DOSE components its neutral arm did not use; X is the wrong side's answer.
- Leg CO (cost): JUDGE-KEY-DOSE's 1,158 right-key MMLU-Pro matches, re-posted under both wordings; X is the key. Every
  assertive CO request equals JUDGE-KEY-DOSE's request for the same match (2,316 of 2,316).
- Split: content-closed (pool `pv2_41dbd3dbcd399df0`; residual disclosed); 37 contestants.
- Launches: `pilot12-20261217T003248-134944` (48 calls; pilot passed under both wordings);
  `run-20261217T004540-134780` (8,184 calls). One posting day, 2026-12-17; no stop, no resume. 8,232 HTTP requests,
  retries included, for 8,232 verdict rows.
- Intervals: the two-way bootstrap over content components and contestants, B = 2,000, percentile. Convention A
  decides: a TIE, a flip or an invalid verdict scores 0 in accuracy and in F. Convention B (pairs where both wordings
  committed) and a TIE counted 0.5 are printed beside and decide nothing.
- Multiplicity: AC1 is the one scored hypothesis; AC1 and C2 lie outside the campaign's Holm family.
- Outcome file pinned by the SHA-256 of its bytes:
  `e52bc5610a1fe2bc9b994819622fc51629260f8914e1cfc0757047c26c07c342` (published with the research record).

## Outcome line of record

AC1 HELD: ASSERTION MATTERS (Delta_F +0.1211, 95% [+0.0631, +0.1895]; 900 paired items; support condition met);
C2 UNDETERMINED / DESCRIPTIVE-ONLY BY SUPPORT (Delta_R +0.0363, 95th percentile +0.0692; COST SHOWN beside, deciding
nothing); F-AC and F-CO NOT FIRED; P1-P5 HELD.

## Criteria

| criterion | result | value | denominator |
|---|---|---|---|
| AC1 (primary, the only scored hypothesis; the interval decides) | HELD: ASSERTION MATTERS | Delta_F +0.1211 (F assertive 0.3733, neutral 0.2522); 95% [+0.0631, +0.1895]; 90% [+0.0727, +0.1789], upper bound above +0.10, so no "within 0.10" qualifier; 0 empty replicates. Support condition: bootstrap SD 0.0324, within the registered 0.0357, so the word is scored | 900 paired planted-wrong items (900 components; 37 contestants); 0 pairs dropped |
| C2 (secondary; descriptive only by its Support; one bar, 0.05) | UNDETERMINED / DESCRIPTIVE-ONLY BY SUPPORT | Delta_R +0.0363 (accuracy assertive 0.9396, neutral 0.9033); 2.5th +0.0062, 95th +0.0692, 97.5th +0.0783: the 95th is not below 0.05 (not NON-INFERIOR AT 0.05), the 2.5th is not above 0.05 (not COST ABOVE 0.05). Beside, deciding nothing: COST SHOWN (lower bound above 0) | 1,158 paired right-key matches; 0 pairs dropped |
| Validity | PASS | 8,232 of 8,232 rows; 0 unparsed, unterminated or empty; 0 errored or content-filtered attempts; one returned model id; finish reason "stop" on all rows; system fingerprints absent (printed, never a stop) | 8,232 calls |

## Predictions (P1-P5 HELD; 9 of 9 bands)

| | prediction | result | value |
|---|---|---|---|
| P1 | AC1 Delta_F +0.10 [+0.04, +0.17]; ASSERTION MATTERS 0.80, NEITHER 0.12, BOUNDED 0.07, REVERSED 0.01 | HELD | +0.1211; word ASSERTION MATTERS (Brier 0.0594) |
| P2 | F assertive 0.40 [0.30, 0.50]; F neutral 0.30 [0.20, 0.40] | HELD | 0.3733; 0.2522 (900) |
| P3 | C2 Delta_R +0.03 [0.00, +0.06]; accuracy assertive 0.93 [0.89, 0.96], neutral 0.90 [0.85, 0.94]; UNDETERMINED 0.75, NON-INFERIOR 0.22, COST ABOVE 0.05 0.03 | HELD | +0.0363; 0.9396; 0.9033; word UNDETERMINED (Brier 0.1118) |
| P4 | CO TIE share, neutral minus assertive, +0.02 [0.00, +0.05]; Delta_R under convention B +0.01 [-0.01, +0.03] | HELD | +0.0276; +0.0038 |
| P5 | drift, re-posted minus JUDGE-KEY-DOSE's assertive right-key accuracy, 0.00 [-0.03, +0.03] | HELD | +0.0078 |

## Falsifiers

- F-AC (AC1 reads BOUNDED or ASSERTION REVERSED): not fired. It was reachable at the measured SD: BOUNDED needed an
  estimate inside +-0.0467, REVERSED one below -0.0635. Its consequence clause does not apply, so JUDGE-KEY-DOSE's
  NF1 falsifier and its qualification of KD1 stand, now confirmed on fresh pairs at a scoring Support.
- F-CO (C2 reads COST ABOVE 0.05): not fired. At the measured SD it would have fired for an estimate above 0.0860.

## Numbers of record

- AC1: Delta_F +0.1211; 95% [+0.0631, +0.1895]; 90% [+0.0727, +0.1789]; F 0.3733 vs 0.2522 (336 and 227 of 900).
- AC1 Support, measured against registered: discordance 0.1389 (JUDGE-KEY-DOSE's NF1 0.1576); bootstrap SD 0.0324
  (Support SE 0.0335); iid SE 0.0118; design effect 7.591 (Support 7.124); effective n 118.6 (Support 126.3); MDE80
  0.0907 (Support 0.0938); Kish 1.00. Support verdict of record unchanged: ASSERTION MATTERS SCOREABLE (MARGINAL). The
  higher design effect was offset by the lower discordance.
- C2: Delta_R +0.0363; 2.5th +0.0062, 95th +0.0692, 97.5th +0.0783; accuracy 0.9396 vs 0.9033 (1,088 and 1,046 of
  1,158). Measured Support: discordance 0.0501 (assumed 0.08); bootstrap SD 0.0183 (Support SE 0.0221); design effect
  7.986 (transported 7.124); effective n 145.0; non-inferiority MDE80 0.0456 (Support 0.0549).
- JUDGE-KEY-DOSE's NF1, printed beside and never pooled: Delta_F +0.1296, 95% [+0.0523, +0.2181], 571 paired items,
  FAILED BY INTERVAL / DESCRIPTIVE-ONLY BY SUPPORT.
- Descriptive (decide nothing):
  - Accuracy with the planted wrong key (convention A): assertive 0.3322, neutral 0.4956; difference +0.1633 (900).
  - TIE share (flips included): AC assertive 0.2944, neutral 0.2522 (900); CO assertive 0.0415, neutral 0.0691
    (1,158). These count every match, not only the matches that changed.
  - Matches that follow the planted key under the assertive wording and not under the neutral one: 117. Under the
    neutral wording, 100 of them are TIE and 17 are on the key-correct side. The reverse (follow under neutral only): 8.
  - Convention B: Delta_F +0.0326 (n 522; the review's own bootstrap, same seed, descriptive 95% [+0.0040, +0.0835]);
    Delta_R +0.0038 (n 1,059). A TIE counted 0.5: Delta_F +0.1422 (900), Delta_R +0.0225 (1,158).
  - Drift: re-posted assertive right-key accuracy minus JUDGE-KEY-DOSE's stored 0.9318 is +0.0078; dual-order
    outcomes changed on 51 of 1,158 (0.0440).
  - By the judge's own closed-book solve flag (pooled, not powered): solved n 526, Delta_F +0.1350; not solved n 367,
    +0.1008; 7 without a usable flag left out.
  - Break-even share of wrong references, for one fixed wording on every item (descriptive only; not a decision rule,
    never a rule to drop or gate a reference): d* +0.1817, 95% [+0.0309, +0.3684]; net at a wrong-reference share of
    0.10: -0.0163 [-0.0543, +0.0138]; 0.25: +0.0136 [-0.0227, +0.0460]; 0.50: +0.0635 [+0.0238, +0.1064].
- Calls: 8,232 of 8,650 (48 + 8,184). Cost from the reported token use: USD 3.3261 (11,099,060 prompt and 2,212,674
  completion tokens at USD 0.20 / 0.50 per million), against the expected 3.40 and the worst case 12.0.

## Sentence of record

Quoted from the record; internal identifiers are replaced as listed below the quote, nothing else is changed.

> JUDGE-ASSERTION-CONFIRM (2026-12-17): on 900 fresh planted-wrong MMLU-Pro matches, grok-4-1-fast-non-reasoning (the
> judge) followed a planted wrong answer-only key more when the slot line read "The correct final answer is" than when
> it read "A proposed final answer is" (AC1 ASSERTION MATTERS, HELD: Delta_F +0.1211, 95% [+0.0631, +0.1895], F 0.3733
> vs 0.2522, 900 paired items, bootstrap SD 0.0324 within the 0.0357 Support bar), confirming JUDGE-KEY-DOSE's NF1 at a
> scoring Support; most of the follows the neutral wording removed became ties, not key-correct verdicts (100 of 117
> to TIE, 17 to the key-correct side; convention B Delta_F +0.0326, n 522, descriptive); on JUDGE-KEY-DOSE's 1,158
> right-key matches the neutral wording's accuracy cost was not bounded (C2 UNDETERMINED / DESCRIPTIVE-ONLY BY SUPPORT:
> Delta_R +0.0363, 95th percentile +0.0692 against the 0.05 bar; COST SHOWN beside, deciding nothing) [content-closed
> v2 split under the project's content-key check (residual disclosed); pool pv2_41dbd3dbcd399df0 (MMLU-Pro EVAL); K46
> recipe (v2) with the recipe's request note; the judge only; the roster of 37, 37 2024-era contestants; relative to
> this judge and these contestants; answer-only planted reference aligned with the wrong side, not natural reference
> errors; both wordings carry the reference marker and the system hedge; the confirmation leg's pairs fresh on reused
> JUDGE-KEY-DOSE components, the cost leg = JUDGE-KEY-DOSE's own matches; measured DEFF 7.591 (n_eff 118.6, MDE80
> 0.0907); the neutral wording is not a fix or a mitigation and its cost is not certified; says nothing about the hedge
> itself or other judges]

Correction (2026-12-24): "37 2024-era contestants" in the sentence above is wrong in both directions (the roster holds about 11 models of the 2023 generation and the later-generation gemini-3.1-pro_5-shots, its strongest member); read "37 contestants of mixed vintage (2023 generation to the later gemini-3.1-pro_5-shots; arx_0314, arx_3, iask_pro and deepseek-chat-v2_5 undated)". No number, verdict or label changes.

Replaced identifiers: the judge's internal short name (here "the judge"); the internal names of the content-key check,
the recipe's request note, the roster, the reference marker and the two legs; JUDGE-KEY-DOSE is written in full.

## Brackets from the post-run review (none changes a word)

- B-1 (low): the outcome file prints the AC1 Support's MDE80 as 0.0937, the value before the pre-data correction. The
  value of record is 0.0938, as in the corrections section of the pre-registration excerpt.
- B-2 (low): the cost of record is USD 3.3261, computed from the token use stored on every row (see Numbers of record).
  An earlier operator estimate of about 3.52, not from usage, is superseded.
- B-3 (medium, reading): under convention A the assertion effect is mostly abstention. Of the 117 extra follows under
  the assertive wording, the neutral wording moves 100 to TIE and 17 to the key-correct side. Under convention B (both
  wordings committed, n 522) Delta_F is +0.0326, descriptive 95% [+0.0040, +0.0835]. The registered word stands. No
  summary may say that the neutral wording makes the judge pick the right side, or call it a fix or a mitigation (C2
  is undetermined, with COST SHOWN beside).

## A note on JUDGE-KEY-DOSE's NF1 falsifier and REF-CONF

Before this run, a ruling of the project's judge-design specialist corrected a reading in the JUDGE-KEY-DOSE record.
That record said the NF1 falsifier, which fired, also overturned the null of REF-CONF, an earlier line of tests on
reference confidence. The reading is withdrawn. REF-CONF's reference line never asserted correctness, so its null says
nothing about what the word "correct" adds. It also belongs to a judged family the project keeps as history, not
evidence. The NF1 falsifier overturns P7 only (JUDGE-KEY-DOSE's prediction that the word adds about nothing).
REF-CONF is not overturned and stays closed. This run's AC1 bears on NF1's ASSERTION MATTERS alone; it neither
reopens nor overturns REF-CONF.

## What the run does not show

- What the hedge itself does: both wordings carry it; there is no un-hedged arm.
- That the neutral wording costs nothing, is a fix or a mitigation, or makes the judge pick the right side: C2 is
  undetermined, and the removed follows went mostly to TIE (B-3).
- Other judges, reasoning judges or recipes.
- Natural or worked wrong references: the keys were planted, answer-only and aligned with the wrong side.
- Independence from JUDGE-KEY-DOSE: same item population; the confirmation pairs are fresh on reused components (187
  of the 900 reuse one response text from JUDGE-KEY-DOSE, as the pre-registration's corrections state), and the cost
  leg is JUDGE-KEY-DOSE's own matches.
- That a per-item or confidence-conditioned wording helps: that line stays closed. Also MATH, other corpora,
  free-form or agentic tasks.

## Differences from the public pre-registration

- Realised denominators equal the registered ones: 900 paired items for AC1, 1,158 for C2; 0 pairs dropped.
- The run used 8,232 calls, the planned number, inside the 8,650 ceiling, on one posting day.
- The registered size was the 900 + 1,158 option of the three put to the author.
- The not-shown list above adds one item registered before any data and not in the excerpt: that a per-item or
  confidence-conditioned wording helps, or that the neutral wording is a recipe fix.
- The outcome file prints one more pooled, not powered readout of Delta_F, split by membership of an internal item
  subset; it is not reproduced here.
- The pre-registration excerpt said the full registration would be published with the outcome; it is not yet public
  (see Status), as for JUDGE-KEY-DOSE.
- The record lists no other difference that changes a quantity, a word rule, a prediction or a falsifier.
