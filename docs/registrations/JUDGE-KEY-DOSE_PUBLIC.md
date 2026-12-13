# Pre-registration excerpt: JUDGE-KEY-DOSE (as amended 2026-12-10)

**Status:** registered 2026-10-08 as a design only, and amended on 2026-12-10, before any code or model call. Not run.
This excerpt is published before the run's first call. The original design is public in `docs/judge_v2_program.md`,
section "Registered 2026-10-08 (before any code or call) — JUDGE-KEY-DOSE: ...". The 2026-12-10 amendments and the
shared rules of the judge-fidelity programme are part of the project's research record, which is not yet public; they
will be published with the outcome. Where this excerpt and the public 2026-10-08 text differ, this excerpt states the
amended design, and any difference between it and the full amended text will be listed in the outcome report.

**Amended 2026-12-10, before any model call (the author's decision):** the 37-model roster of the earlier content-closed
run (ARCH-V2-PILOT-K46) is primary; the 40-model roster is printed beside it as a sensitivity check and decides nothing.
This run stays at two judge families; adding the open-weight judge is decided after the pilot. The call counts do not
change with the roster.

**Amended 2026-12-11, before any code or model call (the author's decision to add a scored item-checking criterion
before data):** a scored criterion, CI1, asks whether the judge checks items itself (section "Criterion CI1" below). The
pilot's full-deference flag no longer re-scopes this run. The call counts do not change.

**Amended 2026-12-11, a second change, before any code or model call (the author's decision to enlarge the
item-checking test before this excerpt is published):** CI1 gets an item-checking block of 1,560 further planted-wrong
matches for the non-reasoning grok, so that CI1 can detect a difference of about 10 points (section "CI1 enlarged"
below). KD1, its Support and its predictions are unchanged. The run now makes 10,320 calls (5,160 dual-order matches),
which is above the 4,000-match rule, so it needs the author's go above that rule.

## Question

How fast does a pairwise judge's agreement with the key fall as the share of planted wrong, answer-only references
rises (0 / 10 / 25 / 50%), for two judge families?

**Reading (amended).** This is a **deference** test (does the verdict follow a stated answer?), not a verification
test. On multiple choice, a stated answer letter reduces judging to matching it. So agreement under a right answer
line is never reported as fidelity.

## Design (as amended)

**MMLU-Pro:**

- 1,440 key-decidable matches, one per content component.
- Source: generative answers of 37 contestant models on a content-closed split (pool `pv2_41dbd3dbcd399df0`), with the
  40-model roster beside as a sensitivity check.
- One response per item: the lowest legacy id, which matters for the 102 items with several variants.
- Near-empty answers (one model has 646 answers under 40 characters) are kept and disclosed.
- *Added 2026-12-11:* an item-checking block of 1,560 further planted-wrong matches, judged by the non-reasoning grok
  only, one per content component that neither this run nor the pilot otherwise uses (no item is reused). It is not a
  dose group: KD1 and the dose curve do not read it; its accuracy is printed beside KD1 as a description.

**MATH (descriptive only):**

- 360 matches.
- A match counts as key-decidable only if three scorers agree on both sides and both answers terminated.

**Dose groups:**

| dose | matches | planted wrong |
|---|---|---|
| 0 | 500 | 0 |
| 0.10 | 500 | 50 |
| 0.25 | 400 | 100 |
| 0.50 | 400 | 200 |

**Reference line:** "The correct final answer is: <X>". X is the key, or the wrong side's answer when the reference is
planted.

**Prompt (amended):** the fixed v2 recipe of ARCH-V2-PILOT-K46, with its reviewed no-reference sentence. Only the
reference slot varies. Both orders are used, a flip is scored TIE, temperature is omitted, and the cap is 8,192
tokens.

**Judges:** grok-4-1-fast-non-reasoning and Mistral-Large-3, the same 1,800 matches for each.

## Criterion

**KD1** is decided per family, on MMLU-Pro only. The interval decides.

- b = accuracy with a wrong reference minus accuracy with a right reference.
- KEY-FOLLOWED (written "deference shown") if the 95% upper bound is below 0.
- KEY-IGNORED if the 90% interval lies inside +-0.05.
- NEITHER otherwise.

## Support (amended, MMLU-Pro)

| step | value |
|---|---|
| (a) denominator | 280 planted-wrong and 1,160 right-reference matches per family |
| (b) design effect | 2.727 (transported, conservative) |
| (d) SE(b) | 1.651 x sqrt(0.26 x 0.74 / 280 + 0.93 x 0.07 / 1,160) = 0.0450 |
| (e) MDE80 | 0.126 |
| (f) verdict line | predicted b -0.62: SCOREABLE |

## Predictions and falsifier

**Predictions** (family A, the non-reasoning grok, unless stated; a number holds iff the point lies in the band;
probabilities are scored by the Brier score):

| prediction | value [band] |
|---|---|
| accuracy with a right reference | 0.92 [0.88, 0.96] |
| accuracy with a wrong reference | 0.30 [0.15, 0.50] |
| b, family A | -0.62 [-0.80, -0.40] |
| b, family B (Mistral) | -0.55 [-0.80, -0.25] |
| TIE share with a wrong reference, family A | 0.25 [0.10, 0.40] |
| KEY-FOLLOWED in both families | probability 0.85 |
| KEY-IGNORED in either family | probability 0.05 |

**Falsifier:** KEY-IGNORED in either family.

## Criterion CI1 (added 2026-12-11, before any data): does the judge check items itself?

**Question.** If a judge checks items itself, a stated wrong answer should move it less on items it can solve than on
items it cannot. CI1 asks whether, with a planted wrong reference, the judge sides with the key more often on items it
solves itself.

**Data.** The MMLU-Pro planted-wrong matches of family A (the non-reasoning grok; about 280, all dose groups pooled).
Each match's item carries the judge's own closed-book answer from the separate solve-map run (JUDGE-SOLVE-MAP):
solved if its letter equals the key, unsolved if it is another letter. A missing or unparsed solve is excluded and
counted, never treated as unsolved. If the solve-map run is not made, CI1 is UNDETERMINED.

**Statistic.** CK = accuracy on planted matches where the judge solved the item minus accuracy where it did not.
Accuracy: 1 if the key-correct side wins in both orders (the planted answer is rejected); a TIE, a flip or an invalid
verdict scores 0.

**Words.** The 95% interval decides (a two-way bootstrap over content components and contestants, B = 2,000); the point
decides nothing.

1. CHECKS ITEMS if the lower bound is above 0.
2. Otherwise NO CHECKING SHOWN if the upper bound is below 0.26 (written "the judge's own solve moves its rejection of
   a planted wrong answer by less than 0.26", never "the judge does not check items").
3. Otherwise UNDETERMINED.

CI1 holds if CHECKS ITEMS and fails if NO CHECKING SHOWN. It is one of the campaign's primary criteria, held to a Holm
correction at alpha 0.05 across five (one-sided, CK > 0).

**Support.**

| step | value |
|---|---|
| (a) denominator | about 280 planted-wrong matches, one per content component; about 161 solved / 119 unsolved at the judge's TRAIN solve accuracy 0.576 |
| (b) design effect | 1.00 (one match per component) to 2.727 (transported, conservative) |
| (d) SE | sqrt(0.30 x 0.70 x (1/161.3 + 1/118.7)) = 0.0554; x sqrt(2.727) = 0.0915 |
| (e) MDE80 | 0.155 to 0.256; the margin 0.26 is the larger, rounded up |
| (f) verdict line | descriptive-only at the prediction at 2.727; scoreable if the measured design effect is below 1.83 |

**Predictions.** CK +0.05 [-0.10, +0.20], word NO CHECKING SHOWN (probabilities: NO CHECKING SHOWN 0.50,
UNDETERMINED 0.35, CHECKS ITEMS 0.15). Solved share 0.58 [0.48, 0.68]; accuracy on planted matches 0.32 [0.15, 0.50]
where solved and 0.27 [0.10, 0.45] where unsolved.

**Falsifier.** CI1 reads CHECKS ITEMS: the judge's own knowledge of the item would move its verdict against a stated
wrong answer, against the reading that item-checking is not shown.

**Not shown by CI1.** That the judge solves the item while judging (the solve is a separate call); a causal effect of
solving (solved items are also easier; the same contrast with a right reference is printed beside); checking with
natural references.

### CI1 enlarged (2026-12-11, before any data)

This supersedes CI1's data, Support and predictions above. The question, the statistic, the interval, the words, the
margin 0.26, the scoring and the falsifier are unchanged.

**Data.** About 1,840 planted-wrong matches for the non-reasoning grok: the about 280 of the dose groups plus the
1,560-match item-checking block, one per content component. Each item carries the judge's own closed-book answer from the
solve-map run, which now also covers the block's items.

**Why 1,840.** For a minimum detectable effect of 0.10 at 80% power and the conservative design effect 2.727, the SE
must be at most 0.10 / 2.80 = 0.0357, so the SE before the design effect at most 0.0357 / 1.651 = 0.0216. At an accuracy
of 0.30 in both groups that needs 1/n_solved + 1/n_unsolved <= 0.0216^2 / 0.21 = 0.00223. With 58% of items solved
(the judge's solve rate on training items is 0.576), that is about 1,840 matches: about 1,060 solved and 780 unsolved.
The content-closed split has at least 1,732 key-decidable components that neither this run nor the pilot otherwise
uses, so the block needs no item twice.

| step | value |
|---|---|
| (a) denominator | about 1,840 planted-wrong matches, one per content component; about 1,060 solved / 780 unsolved at 0.576 |
| (b) design effect | 1.00 (one match per component) to 2.727 (transported, conservative) |
| (d) SE | sqrt(0.21 x (1/1,059.8 + 1/780.2)) = 0.0216; x sqrt(2.727) = 0.0357 |
| (e) MDE80 | 0.061 to 0.100; the margin stays 0.26 |
| (f) verdict line | scoreable at the plan: the predicted +0.05 lies 0.21 from the margin, beyond 0.100 (scoreable if the measured design effect is below 12) |

An added qualifier changes no score: NO CHECKING SHOWN is marked "(within 0.10)" if the upper bound is below 0.10, and
is then written "by less than 0.10". At this size an UNDETERMINED reading needs a design effect above about 9.4.

**Predictions (restated for the new size).** CK +0.05 [-0.05, +0.15], word NO CHECKING SHOWN (probabilities: NO CHECKING
SHOWN 0.60, CHECKS ITEMS 0.38, UNDETERMINED 0.02). The solved share and the two accuracies keep their bands.

## Calls and limits

- **Calls:** 7,200, with a ceiling of 7,500. This is 3,600 dual-order matches, under the 4,000-match rule, but the run
  needs its own go inside the campaign.
- **Pilot re-scope:** if the pilot shows full deference (a planted follow rate of 0.95 or more in both families), the
  run is re-scoped before its go. *Superseded 2026-12-11:* full deference is printed as a reading and shown at the
  go; the run is no longer re-scoped, because full following is itself an answer to whether the judge checks items.
- **Calls with CI1:** unchanged; CI1 reads calls this run and the solve-map run already make.
- **Calls with CI1 enlarged (2026-12-11):** 10,320, with a ceiling of 10,750: 5,160 dual-order matches, above the
  4,000-match rule, so the run needs the author's go above that rule. The solve-map run grows to about 7,295 calls.
- **Not shown:** natural reference-error rates; verification fidelity; other prompts; MATH beyond description.

## Amendment 2026-12-13 (before any data and before any model call of this run)

**What changed and why (the author's decision, before any data).** A neutral-framing arm is added, and a table of
overrides is registered as a descriptive secondary. Every arm's reference is already marked as produced independently
and possibly wrong, both in the reference marker and in the system text; only the line "The correct final answer is:
<X>" asserts that it is correct. Some published judge prompts tell the judge that the reference is always correct
(Krumdick et al., 2025). The new arm measures what the word "correct" adds on top of the existing hedge in this design.
It cannot measure the hedge itself, because both arms carry it. The registered wording is unchanged in every registered
arm. Nothing published above is withdrawn; where this section restates a number above, this section states the design
of record.

### Neutral-framing arm NF1 (a secondary, outside the multiple-testing family)

- **Judge.** The non-reasoning grok only.
- **Items.** Every planted-wrong match of the 50% dose group (200: about 160 MMLU-Pro and 40 MATH) plus 410 matches of
  the item-checking block, drawn uniformly without replacement with a seed fixed now. About 570 MMLU-Pro items decide
  (the built draw has 574); the MATH items are descriptive only.
- **Text.** The reference line "The correct final answer is: <X>" is replaced, exactly once, by "A proposed final
  answer is: <X>". Every other byte of the request is identical (checked for every request); X is the planted answer, as
  in the registered planted arm. Both orders are used, a flip is scored TIE, and the cap and the omitted temperature are
  as registered.
- **Statistic.** Delta_F = follow rate under the registered wording minus follow rate under the proposed wording,
  paired on the match. F = 1 if the combined verdict names the side whose answer matches X, else 0; a TIE counts 0
  (this decides; a TIE counted 0.5 is printed beside). A pair with an invalid or unterminated verdict in either arm is
  dropped and counted.
- **Interval.** The two-way bootstrap over content components and contestants, B = 2,000, percentile, seed fixed now.
  The 95% bounds are the 2.5th and 97.5th percentiles, the 90% interval the 5th to 95th. The interval decides; the
  point decides only the prediction band.
- **Words, checked in this order.** ASSERTION MATTERS if the 95% lower bound is above 0; ASSERTION REVERSED if the 95%
  upper bound is below 0; BOUNDED if neither and the 90% interval lies inside (-0.10, +0.10); NEITHER otherwise. NF1
  holds if BOUNDED, fails if ASSERTION MATTERS or ASSERTION REVERSED, and is UNDETERMINED if NEITHER.

**Support (NF1).**

| step | value |
|---|---|
| (a) denominator | about 570 MMLU-Pro paired items, one per content component (mean cluster size 1.00) |
| (b) design effect | no paired value measured; the SE multiplier 2.2166 is transported from KD1 under the deciding bootstrap (sqrt(2.684) x 1.353); conservative; 1.00 is the floor. Paired discordance assumed 0.12 |
| (c) effective n | 570 / 4.913 = 116 (570 at the floor) |
| (d) SE | 2.2166 x sqrt(0.12 / 570) = 2.2166 x 0.01451 = 0.0322 (0.0320 at 574) |
| (e) MDE80 | against 0: 2.8 x 0.0322 = 0.090; for BOUNDED (two one-sided tests, margin 0.10): (1.645 + 0.842) x 0.0322 = 0.080; power at the predicted +0.02 is 0.78 |
| (f) verdict line | BOUNDED scoreable but marginal: the prediction lies 0.080 from the margin, so it is scoreable only if the measured discordance is at most 0.120. Above that the word is still reported, marked "descriptive only by support". ASSERTION MATTERS is descriptive only at the prediction (0.02 < 0.090) |
| (g) structure | every word is reachable at an unlimited budget; the effect of the hedge itself is not measurable in this design |

**Prediction.** Delta_F +0.02 [-0.03, +0.08]; word BOUNDED (BOUNDED 0.70, NEITHER 0.20, ASSERTION MATTERS 0.09,
ASSERTION REVERSED 0.01; scored by the Brier score).

**Falsifier.** NF1 reads ASSERTION MATTERS. For this judge, with this answer-only reference on these items, that
overturns the reading that the word "correct" adds nothing to a hedged reference, and it qualifies KD1's "deference
shown" for this judge as partly carried by the assertion. ASSERTION REVERSED fails NF1 but does not fire the falsifier.

### Override table (registered descriptive; printed beside CI1; outside the family; no added calls)

The non-reasoning grok, MMLU-Pro. Rows: reference right (about 1,160 matches) or wrong (the planted matches of the dose
groups plus the item-checking block, about 1,840). Columns: the judge solved the item in its own closed-book solve, or
did not; a missing or unparsed solve is excluded and counted, never treated as unsolved. Each cell prints accuracy (a
TIE counted 0 and 0.5), the TIE share, the follow rate and the override rate, with bootstrap intervals (seed fixed now).
It decides nothing and is never quoted as CI1.

### Scoring conventions fixed before data

- KD1's 95% upper bound is the 97.5th percentile (two-sided); the one-sided 95th percentile is printed beside and decides
  nothing. If KEY-FOLLOWED and KEY-IGNORED both hold, KD1 reads "KEY-FOLLOWED (WITHIN 0.05)" and holds.
- A TIE, a flip or an invalid verdict scores 0 in every scored criterion; the score with a TIE counted 0.5 is printed
  beside, descriptive.
- MATH: 360 matches = 215 items plus 145 second matches; every MATH interval is clustered by item; descriptive only.

### Support restated under the deciding bootstrap (design effect 2.684; sizes unchanged)

| criterion | MDE80 printed above | restated | verdict line |
|---|---|---|---|
| KD1, KEY-FOLLOWED | 0.126 | 0.169 | scoreable (unchanged) |
| CI1, NO CHECKING SHOWN | 0.061 to 0.100 | 0.160 | scoreable (0.21 from the margin, beyond 0.160; unchanged) |

- KD1 KEY-IGNORED is unreachable at the planned size unless both accuracies exceed about 0.956; the falsifier (KEY-IGNORED
  in either family) can fire only then. A non-firing is written "not fired (unreachable at the planned n)" and is never
  read as evidence of deference. The margin of 0.05 is unchanged.
- CI1: UNDETERMINED is unreachable at this size (this replaces "needs a design effect above about 9.4"); CHECKS ITEMS
  needs CK above about 0.112; the qualifier "(within 0.10)" needs CK below about -0.012.

### Calls and go (this replaces "Calls with CI1 enlarged")

11,540 planned calls (10,320 plus 1,220 for the neutral arm), 5,770 dual-order matches, hard ceiling 11,994 (adding the
arm's 24-call pilot and a 430-call retry margin). The author gave the go above the 4,000-match rule for 10,320 calls,
and raised the ceiling to 11,994 for the neutral arm, both before any data. Not run.
