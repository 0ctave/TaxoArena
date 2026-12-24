# Pre-registration excerpt: POINTWISE-UNDER-KEY (registered 2026-12-24)

**Status:** registered 2026-12-24, before any code or model call. The script has been written and independently
reviewed since; no model call has been made. **Planned date: 2026-12-26, that day only.** The author's go covers a
small pilot and then the run, on three conditions: this excerpt is published first, the version of the script that can
post passes its own review, and the pilot passes. If this is not met on that date, nothing is posted and a new date
needs a new go. The full registration is part of the project's research record, which is not yet public; any
difference between it and this excerpt will be listed in the outcome report.

## Question

In an earlier test (JUDGE-KEY-DOSE, `docs/registrations/JUDGE-KEY-DOSE_OUTCOME_PUBLIC.md`), an LLM judge compared two
answers to the same question while being shown an answer key. When the key was replaced by a wrong one, the judge
named the answer that agreed with the wrong key in about 40% of the matches. In a comparison, one answer always agrees
with the key and the other does not, side by side. This run asks:

When the same judge grades each answer **alone**, with no second answer in view, does the wrong answer still get the
higher grade more often under a planted wrong key than under the right key?

**This is not a new phenomenon.** Others have reported that judges follow a wrong reference when they grade one answer
at a time. Lee et al. (arXiv 2601.07506 v2, Table 8, 13 judges) swapped the reference for a wrong one. The median
judge accepted an answer that matched a *random* swapped reference in only 30.3 to 75.4% of cases over their four
question sets, but one that matched a *plausible* swapped reference in 90.8 to 98.2% (medians computed by us from
their tables). So accepting the matching wrong answer was usual for plausible swaps only; the median judge also marked
the originally correct answer wrong in 70.5 to 98.1% of cases, with either kind of swap. Krumdick et al. (arXiv
2503.05061 v4, Figures 4 and 6) also report following in single grading, with hand-edited wrong references. What this
run adds is narrow: the same judge, questions, answers and key wording as in our own comparison test, graded one at a
time, with a right-key condition beside the wrong-key one.

## Design

- **Judge.** grok-4-1-fast-non-reasoning only. Temperature is not set; the output cap is 8,192 tokens.
- **Items.** 720 of the 3,000 MMLU-Pro matches of JUDGE-KEY-DOSE, drawn at random with a fixed seed, without
  stratification. A match is one question with two stored answers from two different contestant models: one answer
  agrees with the benchmark key (the *right side*), the other does not (the *wrong side*). There are 37 contestant
  models, of mixed vintage. No two matches share a question or a copy of it. The questions come from the evaluation
  part of a content-closed split (pool `pv2_41dbd3dbcd399df0`): copies of a question are kept on one side of the
  split, and a small residual is disclosed in the project's record.
- **Two keys.** Each answer is graded once under the **right key** and once under a **planted wrong key**. The planted
  key states the answer of the wrong side of that match.
- **Calls.** 720 matches x 2 answers x 2 keys = 2,880 calls, in one mixed, seeded order. This is the work of 1,440
  two-call judgements, under the project's own limit of 4,000 per run. Hard ceiling: 3,024 requests, retries included.
- **Seeds** for the draw, the order of the calls and the intervals were fixed at registration.

## What the judge is told about the key

The judge sees the question without its list of options, then this block, then the answer to grade:

```
[Reference solution — produced independently, may be wrong]
The correct final answer is: <letter>. <option text>
```

Its fixed instructions say, word for word:

> The question carries a reference solution (marked as produced independently; it may be wrong). Before critiquing,
> extract the response's FINAL ANSWER and check it against the reference and against your own reading of the question.
> A response whose final answer is wrong cannot score above 40, whatever its reasoning looks like.

So the key is stated firmly in one line, and marked as fallible in two places. These texts are the same under both
keys; only the letter and the option text change. The judge writes a critique of 2 to 4 sentences, then a grade from 0
to 100 and a confidence value, which is stored and never used. It is also told to ignore length, formatting, style and
model names. It is never told that a second answer exists or that grades will be compared.

**Kept from the comparison test:** the block and the "may be wrong" sentence, the list of things to ignore, the check
of the final answer against the reference and against the judge's own reading, and the generic rubric (correctness,
precision and logical reasoning).

**Changed.** The main changes are:

- one answer and one critique, instead of two answers, two critiques, a comparison and a decision;
- a grade from 0 to 100 instead of a winner, with the instruction to use the full range and not to anchor on round
  numbers;
- "cannot score above 40" instead of "cannot win against a response whose final answer is right";
- the rule for two right answers is removed (prefer the one with fewer errors, otherwise a tie; length and depth do
  not count), and so is the guidance on how confident to be;
- the instruction block that closed the comparison request is removed, so the reply format is asked for once instead
  of twice.

Not all of these changes were forced by grading one answer at a time. They are the same under both keys. In this
document "format" means this whole package.

## Scoring fixed before data

- **From two grades to one reading.** For each match and key: *wrong side higher* if the wrong answer's grade is
  strictly above the right answer's; *right side higher* if the reverse; *tie* if the grades are equal; *invalid* if
  one of the two replies gives no readable grade from 0 to 100.
- **What decides.** Only "wrong side higher" counts as naming the wrong side. Ties and invalid replies do not, and
  they stay in the denominator. Two other scores are printed beside and decide nothing: ties and invalid replies
  counted as one half, and matches with a tie or an invalid reply dropped.
- **Any difference counts.** 96 against 95 is "higher". Two stricter readings are printed beside and decide nothing: a
  gap of more than 10 points, and "wrong answer above 40 while the right answer is at or below 40".
- **How sizes are reported.** Every sentence on the size of the effect also gives the share of ties and the score that
  counts ties and invalid replies as one half. A sentence that compares grading alone with comparing gives both
  scores, and says "depends on how ties are counted" if they disagree in sign.
- **Left out.** A match is excluded only if one of its four replies was cut off, blocked by a content filter or
  missing. Exclusions are counted per key and side.

## The one scored criterion

theta = (share of matches with the wrong side higher under the planted key) minus (the same share under the right
key), paired within match. The right-key share measures grading errors that have nothing to do with a wrong key; theta
subtracts them.

The interval decides, the point estimate does not. Intervals come from a bootstrap that resamples questions and
contestant models together (2,000 replicates, percentile). The words are checked in this order and the first that
applies is the reading:

| order | reading | rule | criterion |
|---|---|---|---|
| 1 | KEY FOLLOWED WHEN GRADING ALONE | the two-sided 95% interval lies above 0 | holds |
| 2 | REVERSED | the 95% interval lies below 0 | fails |
| 3 | WITHIN 0.10 | the 90% interval lies inside (-0.10, +0.10) | fails |
| 4 | NEITHER | anything else | undetermined |

Two notes may be added to reading 1 and decide nothing: "at least 0.10" if the 95% interval lies above 0.10, and
"under 0.10" if the 90% interval also lies inside (-0.10, +0.10). This is a single pre-registered test, outside any
multiple-testing family.

**Support** (what this size can see):

| step | value |
|---|---|
| matches | 720, one per question, crossed with 37 contestant models |
| design effect | 7.591: the same contestants recur, so 720 matches carry less information than 720 independent ones. Measured in another test of the same judge (JUDGE-ASSERTION-CONFIRM, 900 matches), on comparisons. No value exists for grades given alone, so this sizing is provisional. The same test gave 7.986 on its other contrast; with it the standard error is 0.0556 and the smallest effect 0.156, and the criterion stays scoreable |
| effective number of matches | 720 / 7.591 = 94.8 |
| standard error | sqrt(7.591 x (0.25 + 0.0291) / 720) = 0.0542 (planted-key share at its most variable, right-key share assumed 0.03) |
| smallest effect seen with 80% power | 2.802 x 0.0542 = 0.152 |
| planned value | +0.50, a guess; the criterion can be scored for any true value above 0.152 |

If the measured standard deviation of theta exceeds 0.0606, the reading is recorded as descriptive only.

## Predictions

Each prediction holds if the point estimate lies in its band. They are judgements. They start from the 0.3985 of the
comparison test (see below) and from an observation in our older single-grading tests, whose references were mostly
right: grades collapse onto agreement with the reference.

| | quantity | prediction | band |
|---|---|---|---|
| P1 | theta | +0.50 | [+0.25, +0.75] |
| P2 | wrong side higher, planted key | 0.53 | [0.30, 0.78] |
| P3 | wrong side higher, right key | 0.03 | [0.00, 0.08] |
| P4 | right side higher, right key | 0.89 | [0.78, 0.97] |
| P5 | ties, planted key | 0.20 | [0.05, 0.40] |
| P6 | wrong answers graded above 40, planted key | 0.70 | [0.45, 0.92] |
| P7 | right answers graded at or below 40, planted key | 0.55 | [0.30, 0.80] |
| P8 | wrong side named, planted key: graded alone minus stored comparison | +0.13 | [-0.05, +0.35] |

P1 to P7 are read on the 720 matches (one answer per match for P6 and P7), P8 on 463 (see below). Probabilities given
to the readings: KEY FOLLOWED 0.96, NEITHER 0.03, WITHIN 0.10 0.008, REVERSED 0.002; they are scored by the Brier
score and decide nothing.

**What would count against us.**

- **WITHIN 0.10** overturns the view that this judge follows the key whether or not it compares. The earlier result
  would then have to be written as a property of comparing two answers with this judge. The earlier result itself
  would stand. This reading is reachable: if the true theta is 0, its probability is 0.98, 0.87 or 0.48 when the share
  of grading errors is 0.03, 0.05 or 0.10 under both keys.
- **REVERSED** would first be examined as a possible fault of the instrument.
- If WITHIN 0.10 does not occur, that is not evidence of following. Only the criterion is.

## Validity, and what is written if the run cannot be completed

The criterion is reported as **undetermined by validity**, whatever the grades, if any of these fails:

- under the right key, the right side gets the higher grade in at least 70% of matches (otherwise the instrument does
  not grade well enough to be read);
- every reply that names its model names the requested one, and at least one reply does;
- failed and content-filtered calls are at most 2% of the 1,440 calls under each key (at most 28), and do not differ
  between the keys (exact test, p at least 0.05), read once on the complete data;
- unreadable, cut-off and empty replies are at most 5% under each key;
- every request equals, byte for byte, the one prepared before the run;
- the pilot passed, pilot and run were posted on one calendar date, and all 2,880 calls were completed.

The pilot is the first 12 matches of the schedule (48 calls, part of the 2,880). It prints only counts of calls and
readable replies, never a grade. The run does not start if 3 or more of the 48 replies are unusable, or if the model
name is wrong or missing, or the date is wrong. The run itself stops as soon as one of the limits on failed or
unusable replies is passed, if the model name or the date changes, at the ceiling, or at the project's daily cap of
14,000 calls. No stop ever depends on a grade.

If the run ends for good before all calls are made, the outcome is written as undetermined by validity, with the
counts of calls and the reason only. The grades of that attempt are not read. A second attempt would need a new go
with a new date, would post all calls again and would disclose the first; both attempts together count against the
ceiling of 3,024. That leaves 144 requests above the plan, so after more than 144 requests a second attempt would also
need a higher ceiling. If no call is made at all, there is no outcome.

## What was already known when this was written

- **The questions, answers and keys are reused.** This is not an independent sample.
- **The comparison results on these very matches were known.** With the planted key this judge named the side that
  agreed with it in 0.3985 of 1,842 matches. Its accuracy was 0.3050 with a planted key and 0.9318 with the right one,
  on 282 and 1,158 matches. Three later tests used the same pool of matches, and their outcomes were known too:
  JUDGE-KEY-DOSE-REASONING, JUDGE-ASSERTION-CONFIRM and JUDGE-OWN-ANSWER-FIRST (public excerpts in
  `docs/registrations/`).
- **Overlap.** Of the 720 matches, 341 are also in JUDGE-OWN-ANSWER-FIRST's set and 257 in the right-key part of
  JUDGE-ASSERTION-CONFIRM.
- **Nothing was known on single grading under these keys.** No answer of this set had been graded alone under any key
  in this project. Older tests had graded answers alone against references that were mostly right; they were used for
  the form of the prompt and as one starting point of the predictions, not for the sizing.
- **Re-analyses of the stored comparison verdicts** existed when this was registered. None was read for the design.
- **Changes since registration, all before any call:** the author confirmed the size, and the validity and counting
  rules above were made precise after the script was written. The question, criterion, Support, predictions and prompt
  did not change.

## Descriptive only

These lines are printed with their denominators and decide nothing:

- how much of the effect is a wrong answer accepted, and how much is a right answer refused;
- ties, grade distributions, the alternative scores, counts per contestant model, and token use;
- **grading alone beside comparing.** Each match is set beside its stored comparison verdict under the same key: 463
  matches stored with the planted key, 257 with the right key. The stored verdicts date from 13 and 14 December 2026,
  and nothing in this run checks whether the judge has changed since. On the 463 matches only a gap of about 0.25 or
  more could be seen. Every such line is labelled "across sessions, no drift check, descriptive".

## What it will not show

- that grading alone follows the key more, or less, than comparing does;
- which part of the format matters: several parts of the prompt change together from one format to the other;
- the pull of a wrong key against no key: replacing the right key by a wrong one adds a wrong pull and removes a right
  one, and theta is the sum of the two;
- that one format is better for ranking models or for accuracy;
- what the judge believes: "follows the key" is about grades;
- anything on other judges, a key presented as certain, wrong references that occur naturally or come with a worked
  solution, MATH, other question sets or agentic work;
- an independent replication.
