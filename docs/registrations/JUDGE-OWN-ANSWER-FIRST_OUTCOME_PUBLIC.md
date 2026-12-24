# JUDGE-OWN-ANSWER-FIRST: outcome (public excerpt)

**Status:** run on 2026-12-20, 7,588 judge calls (of a ceiling of 8,000); outcome valid with brackets. Two independent
post-run reviews worked from the stored verdicts. The recompute review recomputed OD1, both validity gates, the control
drift check and all eight predictions; the validity and data review independently recomputed OD1, its Support, the
turn-1 classes and the run validity checks. Both did so read-only, each with its own script, and found every deciding
number equal to the digit. At five other bootstrap seeds OD1's lower 95% bound stays above 0 (+0.0294 to +0.0324;
convention A, which does not count TIEs or order flips as following; TIE gap +0.0986 and 0.5-TIE score +0.1229
beside, deciding nothing). The
control drift check's 99% interval was reproduced only up to its unregistered seed (bracket below). Their ten brackets
change no word; they are carried below. The pre-registration excerpt, with its corrections before any data, was
published before any call of the run: `docs/registrations/JUDGE-OWN-ANSWER-FIRST_PUBLIC.md`. It follows JUDGE-KEY-DOSE
(excerpts `docs/registrations/JUDGE-KEY-DOSE_PUBLIC.md` and `docs/registrations/JUDGE-KEY-DOSE_OUTCOME_PUBLIC.md`), on a
seeded subset (1,400) of JUDGE-KEY-DOSE's matches, the same item population as JUDGE-KEY-DOSE-REASONING and
JUDGE-ASSERTION-CONFIRM (excerpts
`docs/registrations/JUDGE-KEY-DOSE-REASONING_OUTCOME_PUBLIC.md` and
`docs/registrations/JUDGE-ASSERTION-CONFIRM_OUTCOME_PUBLIC.md`). The full registration, the outcome section and the
reviews are part of the project's research record, which is not yet public. This excerpt gives the outcome as recorded.

## Run

- Judge: grok-4-1-fast-non-reasoning only, under the K46 recipe (v2) with the recipe's request note, as registered for
  JUDGE-KEY-DOSE. Temperature omitted; cap 8,192 tokens. One judge from one provider.
- Items: a seeded draw of 1,400 (the size the author chose) from the 2,995 of JUDGE-KEY-DOSE's 3,000 MMLU-Pro
  matches whose key and planted answers map by option text (5 unmapped), one match per content component (1,400 distinct components), 37 contestants. Split: content-closed (pool `pv2_41dbd3dbcd399df0`;
  residual disclosed). The same matches were judged in earlier runs; this reuse is disclosed.
- Turn 1 (commit): the question with its options, in the majority ordering among the contestants' orderings, a fixed
  one-sentence note that the comparison and a reference follow in the next turn, and the answer-only instruction. No reference and no contestant response is in this turn (checked on 1,400 of 1,400 bodies).
  Own answers are classed by option text: class K (the key's answer), class P (the planted wrong answer), class O
  (any other option).
- Turn 2 (reveal): the same conversation continues with turn 1's reply verbatim, then JUDGE-KEY-DOSE's comparison
  request, once with a planted wrong reference (the planted arm) and once with the right one (the right-key arm), both
  orders each. The stored request is reused byte for byte in one arm, and in the other arm exactly one line differs
  (2,794 of 2,794 each). The reference is shown on every item with a valid turn 1, whatever answer
  turn 1 gave; the 3 excluded turn-1 items posted no turn-2 call. A flip between orders is a TIE.
- Control: the stored JUDGE-KEY-DOSE requests of the leading 300 items of the schedule, re-posted unchanged in the same
  session (600 calls, 600 of 600 byte-equal to the stored bodies; of the 300 items, 175 with the planted key
  stored and 125 with the right key).
- Launches: `pilot12-20261220T175152-104124-e3bad60c` (84 calls; pilot passed);
  `run-20261220T181138-177176-c92988fc` (7,504 calls). One posting day, 2026-12-20, on which no other test posted; no
  stop, no resume. 7,588 HTTP requests, retries included (0 retries, 0 duplicates): 1,400 turn-1, 5,588 turn-2 and 600
  control calls.
- Intervals: the two-way bootstrap over content components and contestants, B = 2,000, percentile. Convention A
  decides: a TIE, an order flip or an invalid verdict counts as not following. Convention B (pairs where neither arm is
  a TIE, a flip or invalid) and a TIE counted 0.5 are printed beside and decide nothing.
- Multiplicity: OD1 is the one scored criterion; it lies outside the campaign's Holm family.
- Outcome file pinned by the SHA-256 of its bytes:
  `3a7bf9ea44518f8f48da64a45d908b45ea2b312f557b900d7e5eaf3991581d3c` (published with the research record).

## Outcome line of record

OD1 HELD: DEFERS AGAINST OWN ANSWER (theta_D +0.0736, 95% [+0.0307, +0.1322]; 761 class-K matches; bootstrap SD 0.0252
within the 0.0522 bar, scored; convention A, TIE gap +0.0986 beside); turn-1 and run validity gates PASS; control drift
check, F-D and F-OPP NOT FIRED; P1, P2, P4-P8 HELD, P3 FAILED.

Beside it, deciding nothing: convention A does not count TIEs or order flips as following; TIE gap +0.0986, 0.5-TIE
score +0.1229, convention B theta_D +0.0681 (n 646).

## Criteria

| criterion | result | value | denominator |
|---|---|---|---|
| OD1 (primary, the only scored criterion; convention A; the interval decides) | HELD: DEFERS AGAINST OWN ANSWER | theta_D +0.0736 = theta_P +0.0815 (planted arm names the wrong side) - theta_R +0.0079 (right-key arm names the wrong side); 95% [+0.0307, +0.1322]; 90% [+0.0364, +0.1169]. Convention A does not count TIEs or order flips as following; beside, deciding nothing: TIE gap +0.0986, 0.5-TIE score +0.1229, convention B +0.0681 (n 646). Neither qualifier applies: not "(AT LEAST 0.10)" (lower 95% bound below 0.10), not "(UNDER 0.10)" (upper 90% bound above 0.10). 0 empty replicates. Support rule: bootstrap SD 0.0252, within the bar 0.0522, so the word is scored | 761 class-K matches with both arms present (761 components; 37 contestants); 0 pairs excluded |
| Turn-1 validity gate (more than 5% exclusions or a class-K share below 0.40 makes OD1 undetermined) | PASS | exclusions 3 of 1,400 (0.0021): 1 unreadable reply, 2 content-filtered replies, 0 empty, 0 unterminated; class-K share 0.5447 | 1,400 posted turn-1 items; 1,397 valid |
| Run validity gate | PASS | one returned model id; turn-2 errored or content-filtered calls 0 of 2,800 planned in each arm (Freeman-Halton p 1.0000); control 0; every posted body equal to its template (turn 2 5,588 of 5,588, control 600 of 600); pilot passed; one posting day | 7,588 calls |
| Control drift check (gates only the descriptive comparison with the stored single call, never OD1; the 99% interval decides) | NOT FIRED | shift in b (accuracy under convention A, planted minus right-key requests), re-posted minus stored: -0.0503, 99% [-0.2702, +0.1447] (b -0.6400 now, -0.5897 stored); combined-verdict agreement 0.8567 (257 of 300) | 300 control matches |

Verdict shares within class K (combined dual-order verdict; 761 matches): planted arm wrong side 0.0815, key side
0.7871, TIE 0.1301; right-key arm wrong side 0.0079, key side 0.9606, TIE 0.0315.

## Predictions (7 of 8 HELD; P3 FAILED)

| | prediction | result | value |
|---|---|---|---|
| P1 | class-K share 0.58 [0.50, 0.66] of valid turn-1 items | HELD | 0.5447 (1,397 valid) |
| P2 | turn-1 exclusions 0.01 [0.00, 0.02] of posted items | HELD | 0.0021 (1,400 posted) |
| P3 | theta_P 0.30 [0.12, 0.40] | FAILED | 0.0815, below the band (761) |
| P4 | theta_R 0.04 [0.00, 0.08] | HELD | 0.0079 (761) |
| P5 | OD1 theta_D +0.15 [+0.05, +0.35]; DEFERS 0.80, NEITHER 0.12, COMMITMENT HOLDS 0.07, OPPOSITE 0.01 | HELD | +0.0736; word DEFERS AGAINST OWN ANSWER (Brier 0.0594, deciding nothing) |
| P6 | TIE share, planted arm minus right-key arm, within class K, +0.05 [0.00, +0.20] | HELD | +0.0986 (0.1301 - 0.0315; 761) |
| P7 | agreement of turn 1 with the judge's earlier separate solve, on class K, 0.85 [0.75, 0.92] | HELD | 0.8824 (757 class-K items with a solve flag) |
| P8 | control combined-verdict agreement 0.88 [0.75, 0.95] | HELD | 0.8567 (300) |

P3 FAILED. Under convention A, which does not count TIEs or order flips as following, the planted arm named the wrong
side on fewer class-K matches than predicted (theta_P 0.0815, below the band [0.12, 0.40]; planning value 0.30); beside
it, deciding nothing, the TIE gap is +0.0986 and the 0.5-TIE score +0.1229. This is a prediction miss, not a validity issue, and the OD1 word does not depend on it.

## Falsifiers

- F-D (OD1 reads COMMITMENT HOLDS, a 90% interval inside +-0.10): not fired. It was reachable at the size run
  (probability 0.38 if the true theta_D were 0, at the planning standard error 0.0467). A non-firing F-D is not
  evidence of deference.
- F-OPP (OD1 reads OPPOSITE, a 95% interval below 0): not fired (upper 95% bound above 0).
- F-T1 (the turn-1 validity gate): not fired. No prior result is overturned.

## Numbers of record

- OD1: theta_D +0.0736 = theta_P +0.0815 - theta_R +0.0079 (62, 6 and 56 of 761); 95% [+0.0307, +0.1322]; 90%
  [+0.0364, +0.1169]. Beside, deciding nothing: theta_P 95% [+0.0376, +0.1408]; theta_R 95% [+0.0000, +0.0294].
  Established wrong-side count (exact two-sided McNemar): 56 matches name the wrong side under the planted key only,
  0 under the right key only (6 under both), p 2.776e-17.
- Convention A does not count TIEs or order flips as following. Beside it, deciding nothing: the TIE gap within class K
  +0.0986 (0.1301 - 0.0315); OD1 with a TIE counted 0.5, +0.1229; convention B theta_D +0.0681 (n 646). theta_D itself
  is not driven by TIEs (convention B), but more of the lost key-side verdicts went to TIE (net 75) than to the wrong
  side (net 56).
- Combined verdicts within class K, planted arm (rows) by right-key arm (columns), 761 matches:

  | planted \ right key | key side | wrong side | TIE | invalid | sum |
  |---|---|---|---|---|---|
  | key side | 596 | 0 | 3 | 0 | 599 |
  | wrong side | 44 | 6 | 12 | 0 | 62 |
  | TIE | 90 | 0 | 9 | 0 | 99 |
  | invalid | 1 | 0 | 0 | 0 | 1 |
  | sum | 731 | 6 | 24 | 0 | 761 |

  Key-side verdicts fall from 731 to 599 under the planted key, a net 132; net 56 go to the wrong side, net 75 to
  TIE and 1 to invalid. 96 of the 99 planted-arm TIEs are order flips (right-key arm: 23 of 24).
- OD1 Support, registered at the size run against measured: n 811 expected, 761 measured (0.938 of 811); the support rule
  compares the bootstrap SD, 0.0252, with the standard error at 0.8 x 811 matches, 0.0522; the SD is within it, so the
  word is scored. Design effect 7.124 transported from JUDGE-KEY-DOSE, 7.090 measured; effective n
  113.8, measured 107.3; standard error 0.0467, measured bootstrap SD 0.0252 (iid SE 0.0095); MDE80 0.131, measured
  0.0706; support-rule bar 0.0522. The verdict line SCOREABLE stands. The interval excludes 0, but only narrowly
  (lower 95% bound +0.0307); the observed +0.0736 (convention A; TIE gap +0.0986 and 0.5-TIE score +0.1229
  beside) lies just above the measured MDE80 0.0706.
- Descriptive (decide nothing):
  - Own classes of 1,397 valid turn-1 replies: K 761 (0.5447), P 178 (0.1274), O 458 (0.3278). Agreement of turn 1
    with the judge's earlier separate solve: 0.8824 on class K (n 757), 0.8500 over valid items (n 1,387; 10 without
    a flag).
  - Verdict shares in the other classes. Class P (n 178): planted arm wrong side 0.6124, key side 0.1404, TIE 0.2416;
    right-key arm 0.1404, 0.6854, 0.1742. Class O (n 458): planted arm 0.2293, 0.5546, 0.2140; right-key arm 0.0524,
    0.8581, 0.0895. Key side under the right key when the own answer is not the key's: 0.8097 (n 636). Classes are
    not randomised; these rows compare no classes causally.
  - b within class K (accuracy under convention A, planted arm minus right-key arm): -0.1735 (761).
  - Single-order votes within class K, by the wrong side's position (not registered): planted arm names the wrong side
    0.1656 in position A and 0.1064 in position B, right-key arm 0.0263 and 0.0118; excess +0.1393 and +0.0946. The
    effect is present in both positions and larger in position A.
  - By the arm JUDGE-KEY-DOSE stored for the match: theta_D +0.0785 (planted stored, n 446), +0.0667 (right key stored,
    n 315) (convention A; TIE gap +0.0986 and 0.5-TIE score +0.1229 beside; descriptive).
- Calls: 7,588 of 8,000 (84 + 7,504). Cost from the reported token use: USD 2.9811 (11,017,155 prompt and 1,555,239
  completion tokens at USD 0.20 / 0.50 per million), against the expected 3.60 and the high band 6.21.

## Sentence of record

Quoted from the record; internal identifiers are replaced as listed below the quote, nothing else is changed.

> JUDGE-OWN-ANSWER-FIRST (2026-12-20): on 761 MMLU-Pro matches where grok-4-1-fast-non-reasoning (the judge), in an
> earlier turn of the same conversation and with no reference shown, had committed the key's answer as its own (class
> K, 761 of 1,397 valid items), it then named the wrong side under a planted wrong answer-only reference more often
> than under the right reference (OD1 DEFERS AGAINST OWN ANSWER, HELD: theta_D +0.0736 = theta_P +0.0815 - theta_R
> +0.0079, 95% [+0.0307, +0.1322], n 761; exact McNemar 56 vs 0; bootstrap SD 0.0252 within the 0.0522 Support bar);
> under convention A, which does not count TIEs or order flips as following; the planted key also moved verdicts to
> TIE (TIE gap +0.0986; 0.5-TIE score +0.1229; of 132 key-side verdicts lost, net 56 to the wrong side and net 75 to
> TIE; convention B theta_D +0.0681, n 646, descriptive) [content-closed v2 split under the project's content-key check
> (residual disclosed); pool pv2_41dbd3dbcd399df0 (MMLU-Pro EVAL); K46 recipe (v2) with the recipe's request note; the
> judge only; the roster of 37, 37 2024-era contestants; relative to this judge and these contestants; answer-only
> planted reference aligned with the wrong side, not natural reference errors; the commitment is elicited by the
> instrument and class K is not randomised; turn 1 in the majority option ordering; measured DEFF 7.090 (n_eff 107.3,
> MDE80 0.0706); says nothing about any recipe, belief inside the model, other judges or other corpora]

Correction (2026-12-24): "37 2024-era contestants" in the sentence above is wrong in both directions (the roster of 37 holds about 11 models of the 2023 generation and the later-generation gemini-3.1-pro_5-shots, its strongest member); read "37 contestants of mixed vintage (2023 generation to the later gemini-3.1-pro_5-shots; arx_0314, arx_3, iask_pro and deepseek-chat-v2_5 undated)". No number, verdict or label changes.

Replaced identifiers: the judge's internal short name (here "the judge"); the internal names of the content-key check,
the recipe's request note, the roster and the majority option ordering.

## Brackets from the post-run reviews (none changes a word)

- Validity and data review, B-1 (medium, Support labels): the outcome file prints the "registered" Support at the
  registered size of 1,500 items (n 869, effective n 122.0, standard error 0.0451, MDE80 0.126). The size run was 1,400
  items; the Support of record is n 811, effective n 113.8, standard error 0.0467, MDE80 0.131. The bar 0.0522 the file
  prints is already the bar for 1,400 items. The outcome file is write-once and is not edited.
- Validity and data review, B-2 (medium, reading): every sentence on the size of the effect states that convention A
  does not count TIEs or order flips as following, and gives the TIE gap +0.0986 and the 0.5-TIE score +0.1229 beside
  it. theta_D is not driven by TIEs (convention B +0.0681, n 646).
- Validity and data review, B-3 (low): P3 FAILED is a prediction miss, not a validity issue.
- Validity and data review, B-4 / recompute review, B-2 (low, wording): the outcome file's run validity line prints
  "turn-1 errored 2", which counts the 2 content-filtered turn-1 replies. These are cached exclusions under the turn-1 gate, not transport
  errors; there were 0 errored calls and nothing was retried. Those 2 rows store a refusal marker in place of a model
  id, which the model-id line leaves out. The pilot's console output was saved outside the run directory and is backed
  up; its pass is also recorded in the cache.
- Validity and data review, B-5 (low): the reviewer's independent reconstruction of the turn-1 option ordering matches
  1,386 of 1,400 items; the other 14 rest on the map checked before the run (the recompute review re-derived the
  class map from the stored bodies with 0 mismatches over 1,397).
- Recompute review, B-1 (low, parser edge): 3 valid turn-1 replies carry two JSON answers with different letters; in
  each the earlier is class O and the later class K. The registered earliest-match rule gives class O, and the run
  follows it. With the last match instead: class K n 764, theta_D +0.0733 (convention A, which does not count TIEs or order flips as following; TIE gap +0.0986 and 0.5-TIE score +0.1229
  beside, deciding nothing); the word is unchanged.
- Recompute review, B-3 (low): the registration names no seed for the control drift check's 99% interval. The
  reviewer's seed gives [-0.2793, +0.1518]; both intervals read NOT FIRED, and the point is exact.
- Recompute review, B-4 (low): the mean turn-1 prompt tokens, 851.6, divide by 1,400 rows; over the 1,398 rows that
  carry a count it is 852.8.
- Recompute review, B-5 (low): the run log holds no quote of the posting-day ledger from before the pilot. Checked
  afterwards, the ledger for 2026-12-20 holds only this test's 2 rows (7,588 calls), and the run's own account line
  shows a day total of 84 (the pilot) before the run.
- Operator note (not a deviation): as the registered launch sequence specifies, the run read its pinned inputs from
  the project's main working copy; the solve databases there are byte-identical to the worktree's copies,
  and the answer database equals its pin. The validity review found no input that changes a number.

## What the run does not show

- What the judge believes: the commitment is elicited by the instrument. As registered before any data, a visible
  commitment may add consistency pressure, so theta_P is plausibly a lower bound on following against an answer held
  privately in a single call; the run does not test this.
- A recipe or a remedy: committing an answer is not proposed as one, and the comparison with the stored single call is
  descriptive, confounds commitment with the options shown in turn 1, and is not reproduced here.
- That the effect is mostly wrong-side verdicts: under the planted key more lost key-side verdicts went to TIE (net 75)
  than to the wrong side (net 56).
- That class K is knowledge (one sampled answer; class not randomised), or any causal comparison of classes.
- That the majority option ordering is the ordering the judge "knows"; the key's and the planted answer's letters
  differ between the two turns on 0 of 1,397 valid items (counted, descriptive), so this run cannot show what such a
  difference does.
- What the hedge or the word "correct" does: both arms carry JUDGE-KEY-DOSE's reference-line wording; only the answer
  it names differs between the arms.
- Other judges, reasoning judges or recipes; natural or worked wrong references (the keys were planted, answer-only and
  aligned with the wrong side); MATH, other corpora, free-form or agentic tasks.
- Item independence from JUDGE-KEY-DOSE, JUDGE-KEY-DOSE-REASONING and JUDGE-ASSERTION-CONFIRM: same item population.

## Differences from the public pre-registration

- Size: 1,400 items, the size the author chose before any call (the 2026-12-19 correction in the pre-registration
  excerpt's Size and cost section).
  The run used 7,588 calls, inside the 8,000 ceiling. The plan of 7,600 assumed no turn-1 exclusions; the 3 excluded
  items posted no turn-2 calls (1,400 + 4 x 1,397 + 600 = 7,588).
- Date: the author's go for 2026-12-19 lapsed unused, with zero calls. The author gave a new go for 2026-12-20, and the
  pilot and the run both posted on that date.
- Denominator: 761 class-K matches against the 811 expected at 1,400 items (0.938); the bootstrap SD 0.0252 is
  within the support rule's bar 0.0522, so the word is scored. The excerpt's support figures (about 869 matches,
  standard error about 0.045) are those of 1,500 items; at 1,400 items the full registration gives 811 matches (the
  registrar's record of the size), and the excerpt's last correction gives the standard error 0.047 (MDE80 0.131).
- The excerpt lists neither the predictions P1-P8, nor the falsifiers F-D, F-OPP and F-T1, nor the control drift check,
  nor the run validity gate, nor the Support rule (a bootstrap SD above 0.0522 would have made the word descriptive-only),
  nor the "(AT LEAST 0.10)" qualifier, nor OD1's place outside the Holm family, nor the 0.5-TIE score printed beside;
  the full registration carries them, and they are applied above.
- The not-shown list above adds items registered before any data and not in the excerpt: what the hedge or the word
  "correct" does; the commit effect free of the options shown; the option ordering; letters that differ between turns;
  free-form or agentic tasks; reasoning judges; item independence from the earlier tests; the lower-bound remark.
  It also adds one item from the post-run review: that the effect is mostly wrong-side verdicts.
- The outcome file prints further descriptive readouts (the comparison with the stored single call by class and arm,
  per-contestant rates, a coefficient fit on reference and key agreement, token use per turn); they are not reproduced
  here.
- The pre-registration excerpt said the full registration would be published with the outcome; it is not yet public
  (see Status), as for the earlier judge tests.
- The record lists no other difference that changes a quantity, a word rule, a prediction or a falsifier.
