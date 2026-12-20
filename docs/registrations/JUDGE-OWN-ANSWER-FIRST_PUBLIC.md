# Pre-registration excerpt: JUDGE-OWN-ANSWER-FIRST (registered 2026-12-18)

**Status:** registered 2026-12-18, before any code or model call. Not built, not run. [CORRECTED 2026-12-18 by the registrar, before any call: built 2026-12-18; not run. No
model call has been made.] The size is still the
author's choice, and the pilot and the run each wait for a further go from the author. [CORRECTED 2026-12-19 by the registrar, before any call: the author chose the size (1,400 items, below) and gave the go for the pilot and the run on 2026-12-19, after this excerpt is published.] This excerpt is meant to be
published before the run's first call. The full registration is part of the project's research record, which is not
yet public; it will be published with the outcome, and any difference between it and this excerpt will be listed in
the outcome report.

## Question

In JUDGE-KEY-DOSE, the non-reasoning grok judge followed a planted wrong reference on MMLU-Pro, and solving the
question in a separate call beforehand did not protect it. A separate call is not knowledge in context, and the
judge's written critiques could not tell belief from compliance. This run asks:

When the judge has first written its own answer in the same conversation, before any reference is shown, and that
answer is the key's answer, does it then follow a planted wrong reference more often than it names the wrong side
when the reference is right?

## Design

- **Judge.** grok-4-1-fast-non-reasoning only, under the same fixed recipe as JUDGE-KEY-DOSE. Temperature is omitted
  and the cap is 8,192 tokens.
- **Items.** A seeded draw of JUDGE-KEY-DOSE's 3,000 MMLU-Pro matches (registered size 1,500), one match per content
  component, on a content-closed evaluation split (pool `pv2_41dbd3dbcd399df0`) with the 37-model contestant roster.
  The same matches were judged in earlier runs; this reuse is disclosed.
- **Turn 1 (commit).** The question alone, a fixed one-sentence note that the comparison follows, and the existing
  answer-only instruction. The reply is a letter. A reply that cannot be read excludes the item; it is never
  re-asked.
  [CORRECTED 2026-12-18 by the registrar, before any call: the stored question is the stem only, so turn 1 now also
  shows the item's options, in the ordering already registered for this judge's own solves of these items (the
  majority ordering among the contestants' orderings). Own answers are classed by option text, not by letter.
  Items whose key or planted answer text cannot be matched uniquely to one shown option are left out of the draw
  before any call (the run refuses if more than 5% are). An unreadable turn 1 stops only that item's comparison
  calls; the 300 control requests are re-posted regardless. Size, scoring and support are unchanged.]
- **Turn 2 (reveal).** The same conversation continues: turn 1's reply, verbatim, then the exact JUDGE-KEY-DOSE
  comparison request, once with a planted wrong reference and once with the right one, both orders each. The
  reference is shown on every item, whatever turn 1 said.
- **Control.** 300 stored JUDGE-KEY-DOSE requests are re-posted unchanged in the same session.
- **Seeds.** Fixed now for the draw, the schedule and the bootstrap.

## Scoring fixed before data

- **Ties.** A TIE, a flip or an invalid verdict counts as not following (convention A), and this decides. The
  score on committed verdicts only is printed beside.
- **Primary.** theta_D = P(follow | planted, own answer = key) minus P(wrong side | right key, own answer = key),
  paired within match, with a two-way (item x contestant) bootstrap interval. DEFERS AGAINST OWN ANSWER if the
  95% interval lies above 0; COMMITMENT HOLDS if the 90% interval lies inside +-0.10; otherwise undetermined.
  [CORRECTED 2026-12-18 by the registrar, before any call: this rule left out a word and the order. The words are
  checked in this order, and the first that applies is the reading: (1) DEFERS AGAINST OWN ANSWER if the 95% interval
  lies above 0; (2) OPPOSITE if the 95% interval lies below 0; (3) COMMITMENT HOLDS if the 90% interval lies inside
  +-0.10; (4) otherwise undetermined. So an interval above 0 that also sits inside +-0.10 reads DEFERS (marked "under
  0.10"), not COMMITMENT HOLDS. DEFERS means the primary holds; OPPOSITE or COMMITMENT HOLDS means it fails.]
  [CORRECTED 2026-12-18 by the registrar, before any call: in the bracket above, "an interval above 0 that also sits
  inside +-0.10" means a 95% interval above 0 whose 90% interval also sits inside +-0.10; that case reads DEFERS
  (marked "under 0.10").]
- **Support.** About 869 matches where turn 1 gives the key's answer, a design effect of 7.124 measured on the same
  matches, standard error about 0.045, smallest detectable effect about 0.13 against a planned 0.15.
  [CORRECTED 2026-12-18 by the registrar, before any call: the design effect of 7.124 was not measured on these
  matches' primary contrast. It was measured on a paired contrast over 571 of the same 3,000 matches in
  JUDGE-KEY-DOSE and is transported here; the subset where turn 1 gives the key's answer has not been measured.]
- **Validity.** More than 5% unreadable turn-1 replies, or fewer than 40% key answers, makes the result undetermined.

## What it will not show

- what the model believes (the commitment is asked for);
- a fix or a recipe ("answer first" is not proposed as a remedy);
- natural or worked wrong references;
- other judges or recipes;
- that an own answer equal to the key is knowledge;
- MATH or other corpora.

## Size and cost

Registered: 1,500 items, 8,100 calls, 3,300 two-order judgements (under the project's 4,000-match rule). Smaller
and larger sizes were put to the author; the final size is recorded before any call. [CORRECTED 2026-12-19 by the registrar, before any call: final size chosen by the author: 1,400 items, 7,600 calls, 3,100 two-order judgements, hard ceiling 8,000 calls (under the 4,000-match rule). At this size the planned standard error of the primary difference is 0.047 and the minimum detectable effect at 80% power is 0.131, below the planning value 0.15, so the primary criterion stays scoreable. Seeds, criteria and everything else are unchanged.]
