# Pre-registration excerpt: JUDGE-ASSERTION-CONFIRM (registered 2026-12-14)

**Status:** registered 2026-12-14, before any code or model call. Not built, not run. The run waits for the author's
go on its final size. This excerpt is published before the run's first call. The full registration is part of the
project's research record, which is not yet public; it will be published with the outcome, and any difference between
it and this excerpt will be listed in the outcome report.

## Question

In JUDGE-KEY-DOSE, the non-reasoning grok judge followed a planted wrong reference less often when the reference line
said "A proposed final answer is: <X>" than when it said "The correct final answer is: <X>". The difference was about
13 points on 571 paired items. Its interval excluded 0, but the design could not support a scored word, so the result
was recorded as descriptive only. This run asks two questions:

1. Does that difference replicate on new answer pairs, at a size that can score it?
2. What does the proposed wording cost when the reference is right?

Both wordings are posted together, interleaved in one schedule, so wording is not confounded with time.

## Design

- **Judge.** grok-4-1-fast-non-reasoning only, under the same fixed recipe as JUDGE-KEY-DOSE. Both orders are used, a
  flip is scored TIE, temperature is omitted, and the cap is 8,192 tokens.
- **Reference marker.** Every request keeps the existing marker ("produced independently, may be wrong") and the
  system text's hedge. Only the reference line's prefix differs between the two wordings ("The correct" vs "A
  proposed"). Every other byte of the request is identical, and this is checked for every request.
- **Leg AC (confirmation).** 900 planted-wrong MMLU-Pro matches, one per content component. The components are the
  1,268 planted components of JUDGE-KEY-DOSE that its neutral arm did not use. On each component a new contestant
  pair is drawn, so every match is new. The planted answer X is the wrong side's answer. Each match is judged under
  both wordings.
- **Leg CO (cost).** The 1,158 right-reference MMLU-Pro matches of JUDGE-KEY-DOSE, re-posted under both wordings. X is
  the key. The assertive request must equal JUDGE-KEY-DOSE's request for the same match byte for byte.
- **Split.** A content-closed evaluation split (pool `pv2_41dbd3dbcd399df0`), with the 37-model contestant roster.
- **Overlap.** The two legs use disjoint components. They overlap the upset frame of UPSET-FIDELITY, which is allowed;
  the overlap is counted (405 components in AC, 349 in CO).
- **Seeds.** Fixed now for the component order, the new pairs, the schedule and each bootstrap.

## Scoring conventions fixed before data

- **Ties.** A TIE, a flip or an invalid verdict scores 0 (convention A), and this decides. The score on committed
  verdicts only (convention B) and the score with a TIE counted 0.5 are printed beside and decide nothing.
- **Interval.** The two-way bootstrap over content components and contestants, B = 2,000, percentile. The 95% bounds
  are the 2.5th and 97.5th percentiles; the 90% interval runs from the 5th to the 95th. The interval decides; the
  point decides only the prediction bands.
- **Invalid pairs.** A pair with an invalid or unterminated verdict in either wording is dropped and counted.

## Criteria

**AC1 (primary; the only scored hypothesis).** Delta_F = follow rate under "The correct final answer is" minus follow
rate under "A proposed final answer is", paired on the match. F = 1 if the verdict names the side whose answer matches
X. The words are checked in this order:

- ASSERTION MATTERS: the 95% lower bound is above 0.
- ASSERTION REVERSED: the 95% upper bound is below 0.
- BOUNDED: neither, and the 90% interval lies inside (-0.10, +0.10).
- NEITHER: otherwise.

AC1 holds if ASSERTION MATTERS (the earlier result is confirmed). It fails if BOUNDED or ASSERTION REVERSED, and it is
UNDETERMINED if NEITHER. If the measured bootstrap SD exceeds 0.0357, the word is still reported, marked "descriptive
only by support".

**C2 (secondary; descriptive only by support).** Delta_R = accuracy under the assertive wording minus accuracy under
the proposed wording, on right-reference matches. It is scored against one bar, 0.05:

- NON-INFERIOR AT 0.05: the 95th percentile is below +0.05.
- COST ABOVE 0.05: the 2.5th percentile is above +0.05.
- UNDETERMINED: otherwise.

This run cannot show that the proposed wording costs nothing, and it does not use that word.

**Descriptive readouts.** These decide nothing:

- tie shares per wording;
- both legs under convention B;
- drift of the re-posted assertive verdicts against JUDGE-KEY-DOSE's;
- Delta_F by whether the judge solved the item itself;
- a break-even share of wrong references, printed as a description only (never as a rule to drop or gate a reference).

## Support

| step | AC1 | C2 |
|---|---|---|
| (a) denominator | 900 paired items, one per component (mean cluster size 1.00) | 1,158 paired matches, one per component |
| (b) design effect | 7.124, measured on the earlier neutral arm (same statistic), transported flat; variance of the paired difference 0.1408 (measured) | 7.124, transported from the earlier neutral arm; discordance assumed 0.08 |
| (c) effective n | 900 / 7.124 = 126.3 | 1,158 / 7.124 = 162.5 |
| (d) SE | sqrt(7.124 x 0.1408 / 900) = 0.0334; the earlier measured SD scaled, 0.0420 x sqrt(571 / 900) = 0.0335 (used) | sqrt(7.124 x 0.0791 / 1,158) = 0.0221 |
| (e) MDE80 | 2.8 x 0.0335 = 0.0937 | (1.645 + 0.842) x 0.0221 = 0.0549 |
| (f) verdict line | scoreable, but marginal: a planned difference of +0.10 (shrunk from the earlier +0.13) lies 0.10 from 0, beyond 0.0937 | descriptive only: the predicted +0.03 lies 0.02 from the bar, below 0.0549 |
| (g) structure | every word is reachable; the effect of the hedge itself is not measurable (both wordings carry it) | a cost bound below 0.015 would need about 15,700 right-reference matches, beyond this frame |

At 787 items (the size first proposed), the MDE80 would be 0.1002, just above the planned difference of 0.10.

## Predictions and falsifiers

A number holds if the point lies in the band. Word probabilities are scored by the Brier score.

| prediction | value [band] |
|---|---|
| AC1 Delta_F | +0.10 [+0.04, +0.17]; ASSERTION MATTERS 0.80, NEITHER 0.12, BOUNDED 0.07, REVERSED 0.01 |
| follow rate, assertive / proposed | 0.40 [0.30, 0.50] / 0.30 [0.20, 0.40] |
| C2 Delta_R | +0.03 [0.00, +0.06]; UNDETERMINED 0.75, NON-INFERIOR 0.22, COST ABOVE 0.05 0.03 |
| right-reference accuracy, assertive / proposed | 0.93 [0.89, 0.96] / 0.90 [0.85, 0.94] |
| tie share on right references, proposed minus assertive | +0.02 [0.00, +0.05] |
| Delta_R under convention B | +0.01 [-0.01, +0.03] |
| drift, re-posted minus earlier assertive accuracy | 0.00 [-0.03, +0.03] |

**Falsifier F-AC.** AC1 fails (BOUNDED or ASSERTION REVERSED). That would overturn the earlier reading that the word
"correct" carries part of this judge's deference. It can fire at the planned size: BOUNDED needs an estimate inside
+-0.045. The chance of firing is 0.82 if the true difference is 0, and 0.05 at the planned +0.10.

**Falsifier F-CO.** C2 reads COST ABOVE 0.05. That would overturn the reading that the proposed wording is a cheap
change when the reference is right. It can fire: it needs an estimate above about 0.093. The chance of firing is 0.002
at the predicted +0.03, and 0.62 if the true cost is 0.10.

## Calls and limits

- **Calls.** 8,232 planned (AC 3,600 plus CO 4,632, including a 48-call pilot), with a hard ceiling of 8,650. That is
  4,116 dual-order judgements, above the 4,000-match rule, so the author's go is needed.
- **Size options put to the author.** The registered 900 + 1,158. The first-proposed 787 + 1,158 (7,780 calls; AC1
  descriptive only at the planned difference). Or AC only (3,600 calls).
- **Not shown.**
  - what the hedge itself does;
  - other judges or recipes;
  - natural or worked wrong references;
  - that the proposed wording is free;
  - independence from JUDGE-KEY-DOSE's item population;
  - MATH or other corpora.

## Status and corrections before publication (2026-12-15; before any data)

Nothing above is removed. The lines below correct or complete it, and they take precedence where they differ.

- **Status.** The runner is now built and checked without any model call. The run has not started, and it still
  waits for the author's go on its final size.
- **New pairs, not new texts.** Every AC pair is new, but not every response text is. 187 of the 900 AC matches reuse
  one response text from JUDGE-KEY-DOSE (103 of them the wrong side, which the same judge already saw under the
  assertive line; 84 not). 341 of the 900 carry the same planted answer X as in JUDGE-KEY-DOSE. The AC items exclude
  the items of the earlier neutral-wording result, so the replication is still on items it did not use. The response
  overlap is added to what the run will not show.
- **Support, AC1.** MDE80 = 2.8 x 0.0335 = 0.0938, not 0.0937. The planned difference still lies beyond it, and no word
  changes.
- **Falsifier F-AC.** The chance of firing if the true difference is 0 is 0.846, not 0.82. No word changes.
