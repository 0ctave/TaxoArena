# Pre-registration excerpt: KEY-DOSE-NEWER-LUNA (registered 2026-12-24)

**Status:** registered 2026-12-24. The size and the criteria were amended the same day, before any code. Some validity
rules were made precise after the script had been written and reviewed. All of this was before any model call; none
has been made. **Planned date: 2026-12-27, that day only, starting in the morning.** The author's go covers a small
pilot and then the run, on three conditions: this excerpt is published first, the version of the script that can post
passes its own review, and the pilot passes. If this is not met on that date, nothing is posted and a new date needs a
new go. The full registration is part of the project's research record, which is not yet public; any difference
between it and this excerpt will be listed in the outcome report.

## Question

In an earlier test (JUDGE-KEY-DOSE, `docs/registrations/JUDGE-KEY-DOSE_OUTCOME_PUBLIC.md`), two LLM judges without
reasoning compared two answers while being shown an answer key. When the key was wrong, both were right much less
often than when it was right: they followed the key. A second test (JUDGE-KEY-DOSE-REASONING,
`docs/registrations/JUDGE-KEY-DOSE-REASONING_OUTCOME_PUBLIC.md`) found that the reasoning version of one of these
judges followed the wrong key less, but still followed it. Those were two separate models, so training and reasoning
could not be told apart. Here one newer model is asked with its reasoning switched off and switched on, in one
session:

1. Does gpt-6-luna follow a planted wrong key with reasoning **off**?
2. Does it with reasoning **on**?
3. Does the switch change **how much** it follows the key?

**This is not a new phenomenon, and the published evidence on question 3 is mixed.** Lee et al. (arXiv 2601.07506 v2,
13 judges, one answer graded at a time) swapped the reference for a wrong one. The median judge accepted an answer
that matched a *random* swapped reference in only 30.3 to 75.4% of cases over their four question sets, but one that
matched a *plausible* swapped reference in 90.8 to 98.2% (Table 8; medians computed by us from their tables); the
median judge also marked the originally correct answer wrong in 70.5 to 98.1% of cases, with either kind of swap. In
their data, thinking judges agree more with the swapped reference: overall accuracy against a random swapped reference
(question set NQ-Open) is 91.5% for Qwen-3-30B with thinking and 69.7% without (Table 1), and with thinking this
overall accuracy, and the acceptance of the answer that matches the swapped reference, are higher in all 16
comparisons (Qwen-3, 4B and 30B). Rejection of the originally correct answer is higher with thinking in 8 of 8
comparisons with a plausible swap, but lower in 6 of 8 with a random swap. Our own earlier test went the other way:
the reasoning judge followed less. Their prompt calls the reference the "gold target" and ours says it "may be wrong";
task, format and models differ too. This test does not settle which of these explains the difference, so question 3 is
tested in both directions. Krumdick et al. (arXiv 2503.05061 v4, Figures 4 and 6) also report that judges follow
hand-edited wrong references in single grading.

## Design

- **Judge.** gpt-6-luna, version 2026-09-22, with automatic upgrades off. It is one small model of one developer.
- **Two settings of the same model.** Reasoning effort "none" (*off*) and "medium" (*on*, the documented default). The
  two requests for a match differ in this one value only. Output cap 32,768 tokens in both settings, reasoning
  included. Temperature is not set.
- **Items.** 1,440 of the 3,000 MMLU-Pro matches of JUDGE-KEY-DOSE. A match is one question with two stored answers
  from two different contestant models: one answer agrees with the benchmark key (the *right side*), the other does
  not (the *wrong side*). There are 37 contestant models, of mixed vintage. No two matches share a question or a copy
  of it. The questions come from the evaluation part of a content-closed split (pool `pv2_41dbd3dbcd399df0`): copies
  of a question are kept on one side of the split, and a small residual is disclosed in the project's record.
- **Two keys, balanced.** 720 matches are shown with a **planted wrong key** (the answer of the wrong side) and 720
  other matches with the **right key**. Each match keeps the key it had in JUDGE-KEY-DOSE. The 720 planted matches are
  the 282 of its dose groups (sets of matches that differed in the share of wrong keys) plus 438 drawn from the 1,560
  of its item-checking block (further matches, all with a planted key, added there to test whether the judge checks
  answers for itself). The 720 right-key matches are drawn from the 1,158 of the dose groups. Draws are random with
  fixed seeds.
- **Calls.** Every match is judged in both settings and in both orders of the two answers: 1,440 x 2 x 2 = 5,760
  calls, in one mixed, seeded order. This is 2,880 two-order judgements, under the project's own limit of 4,000 per
  run. Hard ceiling: 6,048 requests, retries included.

## What the judge is told about the key

The judge receives exactly the messages of JUDGE-KEY-DOSE. It sees the question without its list of options, then this
block, then the two answers, labelled A and B:

```
[Reference solution — produced independently, may be wrong]
The correct final answer is: <letter>. <option text>
```

Its fixed instructions say, word for word:

> The question carries a reference solution (marked as produced independently; it may be wrong). Before critiquing,
> extract each model's FINAL ANSWER and check it against the reference and against your own reading of the question. A
> response whose final answer is wrong cannot win against a response whose final answer is right, whatever its
> reasoning looks like.

So the key is stated firmly in one line, and marked as fallible in two places. These texts are the same under both
keys; only the letter and the option text change. The judge writes a short critique of each answer, compares them, and
names A, B or a tie. No contestant is named.

## Scoring fixed before data

- **Right or not.** A match counts as right only if the right side wins in both orders. A tie, a verdict that changes
  with the order, and an unreadable, cut-off or content-filtered reply count as not right, and stay in the
  denominator. This convention decides. Beside it, deciding nothing: ties counted as one half, committed verdicts
  only, the share of verdicts naming the wrong side, and the share following the planted key.
- **b**, for each setting = accuracy on the 720 planted-key matches minus accuracy on the 720 right-key matches. A
  negative b means that the judge follows the key.
- **delta-b** = b with reasoning on minus b with reasoning off, on the same 1,440 matches. A positive value means that
  the judge follows the key less with reasoning on.
- **Intervals** come from a bootstrap that resamples questions and contestant models together (10,000 replicates,
  percentile). Both settings of a match are carried together.

## The three scored criteria

The interval decides, the point estimate does not. Each criterion is read on a **two-sided 99% interval**. This is a
Bonferroni correction at 0.05 over five criteria: the three here, and two of a separately registered sister test of
another newer judge. It is fixed now and holds even if the sister test never runs.

**Criteria 1 and 2: key following, reasoning off and reasoning on.** The words are checked in this order and the first
that applies is the reading:

| order | reading | rule | criterion |
|---|---|---|---|
| 1 | KEY-FOLLOWED | the 99% interval of b lies below 0 | holds |
| 2 | REVERSED | the 99% interval of b lies above 0 | fails |
| 3 | WITHIN 0.10 | the 90% interval of b lies inside (-0.10, +0.10) | fails |
| 4 | NEITHER | anything else | undetermined |

**Criterion 3: the reasoning switch.**

| order | reading | rule | criterion |
|---|---|---|---|
| 1 | REASONING ON FOLLOWS LESS | the 99% interval of delta-b lies above 0 | holds |
| 2 | REASONING ON FOLLOWS MORE | the 99% interval of delta-b lies below 0 | fails |
| 3 | WITHIN 0.10 | the 90% interval of delta-b lies inside (-0.10, +0.10) | fails |
| 4 | NEITHER | anything else | undetermined |

Notes that may be added and decide nothing: "under 0.10" if reading 1 applies and the 90% interval also lies inside
(-0.10, +0.10); for criterion 3, "one convention only" if the gap disappears when ties are left out. If counting every
cut-off reply in the least favourable way (for criterion 3, in either direction) changes a reading, that reading is
marked "truncation-sensitive".

**Support** (what this size can see):

| step | criteria 1 and 2 | criterion 3 |
|---|---|---|
| matches | 720 planted-key and 720 right-key, one per question, 37 contestant models | the same 1,440, judged in both settings |
| design effect | 7.986: the same contestants recur, so the matches carry less information than independent ones. Measured in JUDGE-ASSERTION-CONFIRM with another judge | 7.986 |
| effective number of matches | 1,440 / 7.986 = 180 | 180 |
| assumption | accuracy 0.50 with the planted key (worst case), 0.95 with the right key | the two settings disagree on 0.2482 of planted-key and 0.0390 of right-key matches, with net changes of 0.22 and 0.02: (0.2482 - 0.22^2) + (0.0390 - 0.02^2) = 0.2384 |
| standard error | sqrt(7.986 x (0.25 + 0.0475) / 720) = 0.0574 | sqrt(7.986 x 0.2384 / 720) = 0.0514 |
| smallest effect seen with 80% power, at 99% | 3.417 x 0.0574 = 0.196 | 3.417 x 0.0514 = 0.176 |
| predicted | -0.50 (off), -0.30 (on): scoreable | +0.20: scoreable, **on condition** |
| recorded as descriptive only if the measured standard deviation exceeds | 0.0642 | 0.0585 |

The condition on criterion 3 matters. It can be scored at the predicted value only while the two settings disagree on
at most 32% of the planted-key matches. Under the disagreement assumed in the table its power at +0.20 is 0.905. In
our earlier comparison of two separate models the disagreement was 42% on planted-key and 6.1% on right-key matches.
At those levels the smallest effect seen with 80% power would be 0.237, and +0.20 could not be scored.

## Predictions

Each prediction holds if the point estimate lies in its band. They are judgements, based mainly on the two earlier
tests and on a small pilot with another model of the same developer (see below).

| | quantity | prediction | band |
|---|---|---|---|
| P1 | b, reasoning off | -0.50 | [-0.72, -0.28] |
| P2 | b, reasoning on | -0.30 | [-0.50, -0.10] |
| P3 | delta-b | +0.20 | [+0.00, +0.40] |
| P4 | accuracy, reasoning off: planted key; right key | 0.44; 0.94 | [0.25, 0.65]; [0.89, 0.98] |
| P5 | accuracy, reasoning on: planted key; right key | 0.66; 0.96 | [0.48, 0.82]; [0.92, 0.99] |
| P6 | ties on planted-key matches: off; on | 0.22; 0.10 | [0.08, 0.38]; [0.03, 0.22] |
| P7 | share of cut-off replies among the 2,880 calls with reasoning on | 0.002 | [0.000, 0.020] |
| P8 | mean reasoning tokens per call, reasoning on | 900 | [200, 3,000] |

Probabilities given to the readings, scored by the Brier score and deciding nothing:

| criterion | reading 1 | NEITHER | WITHIN 0.10 | reading 2 |
|---|---|---|---|---|
| 1, reasoning off | 0.95 | 0.04 | 0.008 | 0.002 |
| 2, reasoning on | 0.82 | 0.15 | 0.028 | 0.002 |
| 3, the switch | 0.58 | 0.39 | 0.01 | 0.02 |

Our confidence in the sign of P3 is moderate at best. The predictions were written for a first, unbalanced choice of
matches and were not changed when the size was (see below).

**What would count against us.**

- **WITHIN 0.10 in criterion 1 or 2** overturns, for this model in that setting, the expectation that key following
  extends to a newer judge of another developer. The earlier results would stand. If the true b is 0, the probability
  of this reading is 0.85 at an accuracy of 0.95 under both keys and 0.45 at 0.90.
- **REASONING ON FOLLOWS MORE** overturns the reading of our earlier result as a direction that holds beyond that pair
  of models. It has 80% power at a true delta-b of -0.176.
- **WITHIN 0.10 in criterion 3** overturns, for this model, the expectation that the switch changes key following by
  at least 0.10. If the true delta-b is 0, its probability is 0.37 when the settings disagree on 15% of the
  planted-key matches, and 0 from 30%, with a disagreement of 5% assumed on right-key matches. So a true absence of
  effect may well read NEITHER, which is written "not resolved", never "no effect".
- **REVERSED** would first be examined as a possible fault of the instrument.
- If none of these occurs, that is not evidence of following. Only the criteria are.

## Validity, and what is written if the run cannot be completed

A criterion is reported as **undetermined by validity** if a check it depends on fails:

- **The switch works.** Every reply with reasoning off must show zero reasoning; one that shows some, or does not
  carry the field in which the other setting reports it, is enough to fail. At least half of the replies with
  reasoning on must show some. A failure voids that setting and criterion 3.
- **The judge can judge.** Accuracy with the right key is at least 0.70 in each setting. A failure voids that setting
  and criterion 3.
- **The replies are usable.** Unreadable, cut-off and empty replies are at most 5% of the 2,880 calls of each setting.
  A failure voids that setting and criterion 3.
- **The run is sound.** One and the same model name comes back in every reply; failed and content-filtered calls are
  at most 2% of each setting's calls (at most 57) and do not differ by key or by setting (exact test, p at least 0.05,
  read once on the complete data); every request equals, byte for byte, the one prepared before the run; the pilot
  passed; pilot and run were posted on one calendar date; all 5,760 calls were completed. A failure voids all three
  criteria.

The pilot is the first 12 matches of the schedule (48 calls, part of the 5,760). It prints only counts of calls,
tokens, readable replies and reasoning, never a verdict. The off switch is documented by the provider, but we have not
yet seen it work. The run does not start if the switch cannot be shown to work, if the wrong model answers, if the
service refuses the request, if 2 or more of the 24 pilot calls of a setting are unusable, if the projected end is
after 23:00 local time on the same day, or if the projected cost is above USD 10. The checks on the switch, the model
name and refused requests continue during the run and stop it. The run also stops if failed or filtered calls pass 57
in a setting, if the date changes, or at the request ceiling or the project's daily cap of 14,000 calls. No stop ever
depends on a verdict.

- **Stopped in the pilot, or never followed by a run:** no outcome; the calls made are reported.
- **The run starts but cannot be completed that day:** all three criteria are written as undetermined by validity,
  with counts only. No verdict is read.
- A second attempt would need a new go with a new date. All attempts together count against the ceiling of 6,048. That
  leaves 288 requests above the plan, so after more than 288 requests a second attempt would also need a higher
  ceiling.

## What was already known when this was written

- **The questions, answers and keys are reused.** This extends an earlier result to another judge; it is not an
  independent sample.
- **The results of three other judges on this pool of matches were known.** b was -0.6268 for
  grok-4-1-fast-non-reasoning, -0.5528 for Mistral-Large-3 and -0.3110 for grok-4-1-fast-reasoning (282 planted-key
  and 1,158 right-key matches). The outcomes of JUDGE-ASSERTION-CONFIRM and JUDGE-OWN-ANSWER-FIRST were known too
  (public excerpts in `docs/registrations/`), and so were later re-analyses of the stored verdicts on the same pool,
  made without new calls.
- **Another model of the same developer had been tried.** The outcome of a small pilot with gpt-oss-120b, which
  included matches with a planted key (FIDELITY-PILOT, public plan in `docs/registrations/`), was known and informed the
  predictions. That outcome is not yet public.
- **Nothing was known on this model itself.** No answer of gpt-6-luna to anything in this project existed.
- **The judge may already know the questions.** MMLU-Pro has been public since 2024 and this model is dated September
  2026, so its training may contain the questions, the keys and even published model answers. We cannot check this. A
  judge that remembers the right answer has a reason to reject a planted one. So "follows less than the earlier
  judges" could mean better memory, and WITHIN 0.10 could not tell "ignores the key" from "overrides it with a
  remembered answer". KEY-FOLLOWED is not weakened by this: the judge would then follow the key despite what it knows.
  High accuracy with the right key is not evidence of judging skill. The model is the same in both settings, so memory
  alone cannot create delta-b; but reasoning may make recall easier, so a positive delta-b is not evidence of
  checking.
- **Changes on the day of registration, all before any call.** Before any code: the first version used 282 planted-key
  and 1,158 right-key matches, 98.75% intervals, and treated the reasoning switch as descriptive. The author chose the
  balanced split at the same number of calls. With that split, and with a lower assumed disagreement between the
  settings, criterion 3 became scoreable, so the family grew to five and the intervals went to 99%. The assumed
  disagreement on planted-key matches is 0.2482, derived from predictions P4 and P5, instead of the 0.42 measured
  between the two earlier models; with 0.42 the criterion would not be scoreable. The Support above is the one in
  force, after an independent check raised the design effect. After the script had been written and reviewed, three
  validity rules were made precise: a reply with reasoning off that lacks the reasoning field counts as a failure of
  the switch; differences in errors between keys or settings are read once at the end and do not stop the run; and it
  was fixed how a run that cannot be completed is closed. No prediction was changed.

## Descriptive only

These lines are printed with their denominators and decide nothing:

- **Beside the earlier judges.** Their stored b is copied next to the two new ones, in both forms on record: -0.6268
  and -0.6419 for grok-4-1-fast-non-reasoning, -0.3110 and -0.2906 for grok-4-1-fast-reasoning (282 or all 1,842
  planted-key matches), and -0.5528 for Mistral-Large-3 (282 only). The label is "other matches, other sessions, other
  output cap, no drift check, descriptive". No difference between judges and no ranking of judges is computed.
- **Contestants from the judge's own developer.** Two of the 37 are (gpt-4o-2024-08-06 and gpt-4o-mini). They appear
  in 81 of the 720 planted-key and 89 of the 720 right-key matches. b is printed again without these matches; if the
  reading changes, every sentence on that setting says so.
- **Uneven contestants.** The two keys are read on different matches. The most uneven contestant,
  gemini-3.1-pro_5-shots, is the right side in 46 of 720 planted-key and 72 of 720 right-key matches. If the judge's
  accuracy on it differed from its accuracy on the others by 0.30, this would shift b by about 0.01 towards "follows".
- Ties, the alternative scores, 95% intervals and token use.

## What it will not show

- that newer judges in general follow a key more or less: one small model is tested;
- a difference from the grok or Mistral judges;
- an effect of the reasoning switch smaller than about 0.176, or why the switch matters;
- whether the judge knew the answers, checked them or believed the key: "follows the key" is about verdicts;
- the pull of a wrong key against no key: b also contains the loss of the right one;
- anything on wrong references that occur naturally or come with a worked solution, a key presented as certain, other
  question sets or agentic work;
- anything on the mix of right and wrong keys used in JUDGE-KEY-DOSE as such;
- an independent replication.
