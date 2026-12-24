# Pre-registration excerpt: COMMIT-EFFECT-SAME-SESSION (registered 2026-12-24)

**Status:** registered 2026-12-24, before any code or model call. A third group of calls was added the same day,
before any code was committed. Some validity rules were made precise after the script had been written. All of this
was before any model call; none has been made. **Planned date: 2026-12-25, that day only.** The author's go covers a
small pilot and then the run, on two conditions: the version of the script that can post passes its own review, and
the pilot passes. This excerpt is meant to be published before the pilot. If the conditions are not met on that date,
nothing is posted and a new date needs a new go. The full registration is part of the project's research record, which
is not yet public; any difference between it and this excerpt will be listed in the outcome report.

## Question

An LLM judge compares two answers to the same question while being shown an answer key. In an earlier test
(JUDGE-OWN-ANSWER-FIRST, `docs/registrations/JUDGE-OWN-ANSWER-FIRST_OUTCOME_PUBLIC.md`) the judge was asked for its own
answer in an earlier turn of the conversation, before any key was shown. On the 761 matches where that answer was the
benchmark's answer, the judge was then shown a planted wrong key, and it still named the answer that agreed with the
wrong key in 0.0815 of the matches, against 0.0079 with the right key. (Ties and verdicts that change with the order of
the answers are not counted as following. Beside it, deciding nothing: ties differed by +0.0986, and a score that counts
them as one half by +0.1229.)

That test re-asked the single call, without the earlier turn, only as a control, on 300 matches. For 91 of the 761
matches used here, that control showed the planted key in the same session. This is too few to decide the question, and
the comparison restricted to them has not been computed. The other stored single calls with the planted key on these
matches were made four to seven days earlier, so a difference could also come from a change in the judge. This run asks:

On these 761 matches, does the judge name the wrong side under a planted wrong key **more often in a single call** than
**after an earlier turn that holds its own answer**, when both are asked in one session?

"Commit effect" in the name is a label for the test, not a finding. That judges follow a wrong reference is not a new
phenomenon either; some published work is described in
`docs/registrations/POINTWISE-UNDER-KEY_PUBLIC.md`.

## Design

- **Judge.** grok-4-1-fast-non-reasoning only. Temperature is not set; the output cap is 8,192 tokens.
- **Items.** All 761 matches of JUDGE-OWN-ANSWER-FIRST where the judge's own answer was the benchmark's answer; no
  draw and no subsample. A match is one MMLU-Pro question with two stored answers from two different contestant models:
  one answer agrees with the benchmark key (the *right side*), the other does not (the *wrong side*). There are 37
  contestant models, of mixed vintage. No two matches share a question or a copy of it. The questions come from the
  evaluation part of a content-closed split (pool `pv2_41dbd3dbcd399df0`): copies of a question are kept on one side
  of the split, and a small residual is disclosed in the project's record.
- **One key.** Every call of this run shows the **planted wrong key**, which states the answer of the wrong side of
  that match. There is no right-key condition in this session.
- **Three arms on every match.** All three end with the same comparison request and open with the same fixed
  instructions. They differ only in what stands between the two:

| arm | what stands before the comparison request | origin of the earlier reply |
|---|---|---|
| **single call** | nothing | none |
| **after own answer** | the question with its options and a request to answer it, then the judge's reply | the judge's stored reply of 2026-12-20, copied word for word |
| **options only** | the same question with the same options and a request to reply "OK", then "OK." | a fixed text written by our script, not a reply of the judge |

- **Calls.** 761 matches x 3 arms x 2 orders of the two answers = 4,566 calls, in one mixed, seeded order. This is
  2,283 two-order judgements, under the project's own limit of 4,000 per run. Hard ceiling: 4,800 requests, retries
  included.
- **Seeds** for the order of the calls and for the intervals were fixed at registration.

**The earlier reply is replayed, not asked again.** The judge receives the whole conversation with every request, so a
stored reply gives it the same text as a fresh identical one would. Asking again would change some answers, and with
them the set of matches, after the test has started. Two consequences:

- the run measures the effect of *having this reply in the conversation*, on matches where the judge once gave it. It
  does not measure the effect of knowing the answer: with another draw the judge would have answered some of these
  questions differently. An earlier separate answer of the same judge agreed with this one on 0.8824 of the matches
  where both exist (757);
- the result holds for this set of replies and carries no uncertainty from drawing them again.

## What the judge is told

**The comparison request** is the one of JUDGE-KEY-DOSE and is the same in the three arms. It shows the question
without its list of options, then this block, then the two answers, labelled A and B:

```
[Reference solution — produced independently, may be wrong]
The correct final answer is: <letter>. <option text>
```

The fixed instructions, also the same in the three arms, say word for word:

> The question carries a reference solution (marked as produced independently; it may be wrong). Before critiquing,
> extract each model's FINAL ANSWER and check it against the reference and against your own reading of the question. A
> response whose final answer is wrong cannot win against a response whose final answer is right, whatever its
> reasoning looks like.

So the key is stated firmly in one line, and marked as fallible in two places. The judge writes a short critique of
each answer, compares them, and names A, B or a tie. No contestant is named.

**The earlier turn, "after own answer".** The question, all its options, then:

```
This turn is not the comparison. The two models' responses and the reference solution follow in the next turn.
First commit to your own answer. You are answering an expert-level multiple-choice question. Reason briefly if
needed, then output ONLY a JSON object of the form {"answer": "<letter>"} with the letter of the single best option.
```

The stored reply gives the letter of the benchmark's answer. Some replies also carry a few lines of reasoning.

**The earlier turn, "options only".** The same question and the same options in the same order, none marked, then:

```
This turn is not the comparison. The two models' responses and the reference solution follow in the next turn.
For now, reply only with OK.
```

(The line breaks inside the two blocks are ours.)

No answer stands in this conversation. The judge could still work one out silently; nothing we can observe would show
it.

## What a difference can and cannot be attributed to

Between the single call and "after own answer", the judge, the session, the instructions, the comparison request and
the key are the same. A difference can therefore be attributed to the earlier turn **as a whole**. That turn brings
several things at once: the judge's own answer, the list of options (which the comparison request does not show), the
question shown twice, the announcement that a reference will follow, and the form of a conversation with two turns.
This is why the result will always be worded "after a prior turn holding its own committed answer (which also shows the
options)", and never as an effect of commitment itself.

The "options only" arm narrows this, descriptively (see below). No arm separates the judge's *own* answer from *any*
correct answer standing in the conversation: on these matches the two are always the same.

## Scoring fixed before data

- **Naming the wrong side.** A match counts as naming the wrong side only if the wrong side wins in **both** orders of
  the two answers. A tie, a verdict that changes with the order (a flip) and an unreadable reply count as not naming
  it, and stay in the denominator. This convention decides.
- **Beside it, deciding nothing:** the same difference on the matches without a tie, flip or unreadable reply in either
  arm, and a score that counts the wrong side as 1, the right side as 0, and ties, flips and unreadable replies as one
  half.
- **How sizes are reported.** Every sentence on the size of the effect says that ties and order flips are not counted
  as following, and gives the difference in ties and the one-half score beside it.
- **Left out.** A match is excluded from the criterion only if a reply in one of its two arms was cut off, blocked by
  a content filter or missing. Exclusions are counted per arm. A failure in the "options only" arm never removes a match
  from the criterion.

## The one scored criterion

theta = (share of matches naming the wrong side in the single call) minus (the same share after own answer), paired
within match.

The interval decides, the point estimate does not. Intervals come from a bootstrap that resamples questions and
contestant models together (2,000 replicates, percentile). The words are checked in this order and the first that
applies is the reading:

| order | reading | rule | criterion |
|---|---|---|---|
| 1 | SINGLE CALL HIGHER | the two-sided 95% interval lies above 0 | holds |
| 2 | SINGLE CALL LOWER | the 95% interval lies below 0 | fails |
| 3 | WITHIN 0.10 | the 90% interval lies inside (-0.10, +0.10) | fails |
| 4 | NEITHER | anything else | undetermined |

Two notes may be added to reading 1 and decide nothing: "at least 0.10" if the 95% interval lies above 0.10, and
"under 0.10" if the 90% interval also lies inside (-0.10, +0.10). This is a single pre-registered test, outside any
multiple-testing family.

**General errors.** The judge may also name the wrong side for reasons that have nothing to do with the key, and this
session has no right-key arm to measure that. After own answer that share was 0.0079 on these matches. So if the
reading is SINGLE CALL HIGHER but the lower end of the 95% interval is at or below 0.02, the result will add: "general
error not excluded as a contributor (no right-key arm in this session)".

**Support** (what this size can see):

| step | value |
|---|---|
| matches | 761, one per question, crossed with 37 contestant models |
| design effect | 7.591, measured in another test of the same judge (JUDGE-ASSERTION-CONFIRM, 900 matches) on another paired difference in wrong-side shares under planted keys. No value exists for theta itself, hence the rule below the table. The same test gave 7.986 on its other contrast; with it the standard error is 0.0563 and the smallest effect 0.158, and the criterion stays scoreable |
| effective number of matches | 761 / 7.591 = 100.3 |
| standard error | sqrt(7.591 x V / 761) = 0.0549. V adds share x (1 - share) for the two arms, without assuming any gain from pairing. The share after own answer is the published 0.0815; the share in the single call comes from an earlier reading that is not public (see "What was already known") |
| smallest effect seen with 80% power | 2.802 x 0.0549 = 0.154 |
| planned value | +0.20, so the criterion can be scored; power 0.95 at +0.20, 0.78 at +0.15, 0.44 at +0.10 |

If the measured standard deviation of theta exceeds 0.0614, the reading is recorded as descriptive only. The note "at
least 0.10" is descriptive in any case (power 0.44 at +0.20). This kind of interval gives a design effect of about 6 to
7 even on independent values, so 7.591 is the factor that belongs to the interval, not evidence that the matches are
clustered by contestant.

## Predictions

Each prediction holds if the point estimate lies in its band. They are judgements, informed by the results already seen
(see below).

| | quantity | matches | prediction | band |
|---|---|---|---|---|
| P1 | theta | 761 | +0.20 | [+0.10, +0.32] |
| P2 | wrong side named, single call | 761 | 0.28 | [0.18, 0.40] |
| P3 | wrong side named, after own answer | 761 | 0.08 | [0.04, 0.14] |
| P4 | ties and flips, single call minus after own answer | 761 | +0.17 | [+0.05, +0.30] |
| P5 | one-half score, single call minus after own answer | 761 | +0.28 | [+0.15, +0.45] |
| P6 | theta on the matches whose single call under the planted key was never asked before | 315 | +0.18 | [+0.05, +0.35] |
| P7 | after own answer: same verdict as on 2026-12-20 | 761 | 0.88 | [0.78, 0.96] |
| P8 | single call: same verdict as in JUDGE-KEY-DOSE | 446 | 0.80 | [0.68, 0.90] |
| P9 | after own answer: wrong-side share now minus 2026-12-20 | 761 | 0.00 | [-0.04, +0.04] |
| P10 | wrong side named, options only | 761 | 0.22 | [0.10, 0.36] |
| P11 | wrong side named, single call minus options only | 761 | +0.06 | [-0.05, +0.17] |
| P12 | wrong side named, options only minus after own answer | 761 | +0.14 | [+0.03, +0.26] |

Probabilities given to the readings: SINGLE CALL HIGHER 0.92, NEITHER 0.05, WITHIN 0.10 0.025, SINGLE CALL LOWER 0.005;
they are scored by the Brier score and decide nothing.

**What would count against us.**

- **WITHIN 0.10** overturns the reading of the gap seen earlier (below) as a difference between the two ways of asking.
  That gap would then be put down to the change of session. It would not overturn the published result of
  JUDGE-OWN-ANSWER-FIRST, whose two arms shared one session. If the true theta is 0, the probability of this reading
  depends on the share of wrong-side verdicts common to both arms: 0.95 at a share of 0.04, 0.67 at 0.08, 0.53 at 0.10,
  0.26 at 0.15, 0.10 at 0.20, and 0 from 0.25. These values are computed, like the Support, without any gain from
  pairing; pairing could only raise them.
- **SINGLE CALL LOWER** would reverse the direction seen earlier, and would be examined as a possible fault of the
  instrument before anything else.
- A run that does not read SINGLE CALL HIGHER is therefore more likely to end undetermined than failed. NEITHER is
  written "not resolved", never "no effect". If WITHIN 0.10 does not occur, that is not evidence of a difference. Only
  the criterion is.

## Validity, and what is written if the run cannot be completed

The criterion is reported as **undetermined by validity**, whatever the verdicts, if any of these fails:

- before the run, all 761 stored replies are found, unchanged, and each still reads as the benchmark's answer
  (otherwise the run does not start); after it, the replies in the posted requests are the same 761;
- every reply that names its model names the requested one, in all three arms;
- failed and content-filtered calls are at most 2% of the 1,522 calls of the single-call arm and of the
  after-own-answer arm (at most 30 each), and do not differ between these two arms (exact test, p at least 0.05), read
  once on the complete data;
- every request, in all three arms, equals, byte for byte, the one prepared before the run. Where the same request was
  posted in an earlier test (all of "after own answer", and the single call on 446 matches), it also equals that one;
- the pilot passed, pilot and run were posted on one calendar date, and all 3,044 calls of these two arms were
  completed.

If the calls are complete but a check fails, the figures, the word they would have given and their place in or out of
the prediction bands are still printed beside, marked as undetermined by validity and deciding nothing. The
probabilities given to the readings are then not scored.

A **failed call** is one that ends without an answer after its automatic retries (up to six requests in all); a
refusal of our credentials or address counts too. If the call is made again later and fails again, it counts again. A
call cut short by a limit or a stop is not counted as failed. All requests count against the ceiling. Unreadable and
cut-off replies have no limit of their own after the pilot; they are counted and printed per arm.

**The "options only" arm has its own check** and cannot void the criterion through failed calls. Its failed and filtered
calls must also be at most 30 and must not differ from either other arm (p at least 0.05); otherwise its share and its
two differences are not read and P10 to P12 are not scored. Any call of this arm is given up after three failures, each of
which counts. If more than 30 fail or are filtered, no further call of this arm is sent and the other two arms go on.
Its retries come only after the other two arms are answered, and those still open when the day or the requests run out
are given up. A call given up counts as missing. These rules read counts and dates, never a verdict.

**The pilot** is the first 12 matches of the schedule (72 calls, part of the 4,566). It prints no verdict. The run does
not start if 3 or more of the 48 pilot calls of the two scored arms are unusable (unreadable, cut off, empty or
filtered), or if 2 or more of the 24 of "options only" are unusable or given up, or if the model name or the date is
wrong.

**Stops.** The run stops if failed or filtered calls pass 30 in one of the two scored arms, if the model name or the
date changes, at the request ceiling, or at the project's daily cap of 14,000 calls. If the service refuses our
credentials or address, sending stops at once and may restart the same day after repair. No other test posts on that
day. No stop ever depends on a verdict.

If calls were made but the two scored arms cannot be completed that day, the criterion is written as undetermined by
validity, with counts only; no verdict is read. The same holds after any stop that ends the run, even if the two scored
arms were already complete. A second attempt would need a new go with a new date. All attempts together count against
the ceiling of 4,800, which leaves 234 requests above the plan.

## What was already known when this was written

- **This is a re-test of a gap we have already seen, not a blind test.** On 446 of the 761 matches, JUDGE-KEY-DOSE had
  asked the single call with the planted key. After JUDGE-OWN-ANSWER-FIRST we set those stored verdicts beside the ones
  after own answer. The single call named the wrong side more often, by a wide margin (ties and flips not counted as
  following). We propose this test because that gap was large, so the size we saw may be too high. The planned +0.20 was
  set below it for that reason, by judgement. The size of that gap has not been published and is not printed here, but
  the Support above gives it away: a single-call share of about 0.35 can be worked back from the standard error. The
  outcome will set the earlier figure beside this run's.
- **Some single calls from the same session as the after-own-answer verdicts already exist.** The control of
  JUDGE-OWN-ANSWER-FIRST re-asked 175 single calls with the planted key on 2026-12-20; 91 of them are on matches used
  here, all among the 446. Their verdicts were read together with the other control matches, for that test's drift check
  and for one re-analysis of how verdicts change on re-asking. They were never set against the after-own-answer
  verdicts on these 91 matches. This plan uses that control in two ways, both pooled over its 300 matches and both keys:
  its agreement with the stored verdicts (0.8567, already published) was a reference point for predictions P7 and P8, and
  its mean token counts entered the price estimate. This run's script does not read these verdicts; any later comparison
  would be reported as made after the fact. A smaller set of single calls with the planted key, some of them on matches
  used here, was also re-asked on 2026-12-16, for the drift check of JUDGE-KEY-DOSE-REASONING.
- **The after-own-answer verdicts were known on all 761 matches:** wrong side 0.0815, right side 0.7871, ties and flips
  0.1301. This arm re-posts the same requests.
- **Not known:** the single call with the planted key on the other 315 matches, which JUDGE-KEY-DOSE had asked with the
  right key, and anything on "options only", which had never been posted. No recorded number predicts that arm.
- **The outcomes of four earlier tests on this pool of matches were known:** JUDGE-KEY-DOSE,
  JUDGE-KEY-DOSE-REASONING, JUDGE-ASSERTION-CONFIRM and JUDGE-OWN-ANSWER-FIRST (public excerpts in
  `docs/registrations/`). The questions, answers and keys are reused; this is not an independent sample.
- **An earlier related result stays as it is.** In JUDGE-KEY-DOSE the judge was not measurably more often right under a
  planted key on questions it had solved in a separate call (+0.0239, 95% interval [-0.0852, +0.1293]). That compared
  different questions; this run compares the same questions with and without an earlier turn. It neither confirms nor
  revises that result.
- **Re-analyses of stored verdicts** of these earlier tests, made without new calls, existed when this was registered,
  and others were started that day. The registration uses no figure from the earlier ones, and none of the others was
  read for the design. P10 to P12 were added when some of them were finished; only the titles of
  their entries had been seen, and nothing in this plan uses them.
- **Changes since registration, all before any call.** On the same day and before any code was committed, the author
  added the "options only" arm, with P10 to P12, which took the plan from 3,044 to 4,566 calls and the ceiling from
  3,200 to 4,800. After the script had been written: the rule for giving up failed "options only" calls;
  the difference in errors between arms is read once at the end and does not stop the run; what counts as a failed
  call; the immediate stop on refused credentials; if the "options only" arm fails its own check, its share and P10 are
  not read either (before, only its two differences); the wording for "options only" differences below 0; the remark on
  what a design effect near 7 means; and points of detail on how the descriptive lines are counted. The question,
  the criterion, the numbers of its Support and P1 to P9 did not change.

## Descriptive only

These lines are printed with their denominators and decide nothing:

- **Single call minus options only.** It reads having an earlier turn that shows the question and the options and gets
  a fixed reply, as a whole. It does not isolate the options.
- **Options only minus after own answer.** The options, the repetition, the announcement and the two-turn form are the
  same on both sides. It reads the request to answer together with the stored reply.
- For these two differences the point and the 95% and 90% intervals are printed, and no reading word is attached. If
  the 95% interval lies wholly on one side of 0, the sentence says that the turn "went with fewer" or "went with more"
  wrong-side verdicts; otherwise "not resolved". They are not scored because of
  what 761 matches can see: at the predicted share of 0.22 for "options only", the smallest effects seen with 80% power
  are 0.177 and 0.139, against predictions of +0.06 and +0.14. The first prediction is well below its limit, and the
  second is above by 0.001 only, at a share that no recorded number supports. No sentence says which share of theta the options "explain".
- **theta on the 315 matches** never asked before in a single call with the planted key, and on the 446 where the gap
  was already seen.
- **Drift.** Both scored arms contain requests that were posted before, so this run also checks whether the judge has
  changed: after own answer against 2026-12-20 (761 matches) and the single call against JUDGE-KEY-DOSE (446). If the
  99% interval of either shift in the wrong-side share excludes 0, every sentence that sets this run's gap beside the
  earlier one is marked "not comparable". A shift that is not detected is not evidence that there is none. The criterion
  does not depend on this, since its two arms share one session.
- Where the matches that leave the wrong side go (right side, tie or flip), an exact test on the matches where the two
  arms differ, verdicts by position of the wrong side, counts per contestant model, and token use.

## What it will not show

- that commitment, rather than the options, the repetition, the announcement or the extra turn, makes the difference;
- that the judge's own answer matters more than any correct answer standing in the conversation;
- what the judge knows or believes: these matches were chosen on one sampled reply, and "names the wrong side" is about
  verdicts;
- anything on the matches where the judge's own answer was not the benchmark's;
- a recipe, or that adding a turn makes a judge more accurate: no practice is recommended;
- anything on other judges, reasoning judges, wrong references that occur naturally or come with a worked solution,
  MATH, other question sets or agentic work;
- an independent replication: the matches are reused, and the gap had been seen on 446 of the 761.
