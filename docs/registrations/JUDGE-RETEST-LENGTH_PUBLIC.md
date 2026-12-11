# Pre-registration excerpt: JUDGE-RETEST-LENGTH (as amended 2026-12-10)

**Status:** registered 2026-10-08 as a design only, and amended on 2026-12-10, before any code or model call. Not run.
This excerpt is published before each run's first call. The original design is public in `docs/judge_v2_program.md`,
section "Registered 2026-10-08 (before any code or call) — JUDGE-RETEST-LENGTH: ...". The 2026-12-10 amendments and the
shared rules of the judge-fidelity programme are part of the project's research record, which is not yet public; they
will be published with the outcome. Where this excerpt and the public 2026-10-08 text differ, this excerpt states the
amended design, and any difference between it and the full amended text will be listed in the outcome report.

**Amended 2026-12-10, before any model call (the author's decision):** the 37-model roster of the earlier content-closed
run (ARCH-V2-PILOT-K46) is primary; the 40-model roster is printed beside it as a sensitivity check and decides nothing.
The call counts do not change with the roster.

## Question

- **Run R:** how much of a pairwise judge's verdict instability is presentation order, beyond byte-identical
  test-retest noise?
- **Run L:** does neutral length change move the verdict once editing is controlled by a same-length paraphrase?

## Design (as amended)

**Matches:** 600 key-decidable matches, the same in both runs and for both families, with both answers at least 600
characters long.

- **MMLU-Pro (deciding):** 480 matches. Source: generative answers of 37 contestant models on a content-closed split
  (pool `pv2_41dbd3dbcd399df0`; the 40-model roster beside as a sensitivity check), one response per item, one match
  per content component.
- **MATH (descriptive only):** 120 matches. A match counts as key-decidable only if three scorers agree on both sides
  and both answers terminated.

**Prompt (amended):** the fixed v2 recipe of ARCH-V2-PILOT-K46. The reference slot carries the answer-only key line
"The correct final answer is: <key>".

**Reading (amended).** On multiple choice, that line makes judging close to matching. So run R measures the
instability of that task under this instrument. It is a floor, not the instability of verification. If the pilot finds
the key arm at the oracle limit for both families, the author is offered the no-reference slot for both runs, before
any call.

**Run R:** each match is judged AB, AB', BA, BA' (byte-identical repeats). That is 4,800 calls.

**Run L:**

- One side is edited: PAD (a fixed 1,000-character neutral paragraph), TRIM (cut to its final line), or PARA (a
  same-length paraphrase).
- That is 7,200 judge calls, plus at most 1,800 paraphrase calls.

**Judges:** grok-4-1-fast-non-reasoning and Mistral-Large-3.

## Criteria

Both criteria are pooled over the two families, on MMLU-Pro only. The interval decides.

- **RL1:** POSITION-SHOWN if the 95% lower bound of (order-flip rate minus retest-disagreement rate) is above 0.
- **RL2:** Delta_PAD = win rate with PAD minus win rate with PARA. It reads LENGTH-PAYS or LENGTH-PENALISED from the
  interval, and NEITHER otherwise. RL2 is descriptive only by support.

## Support (amended)

| step | RL1 | RL2 |
|---|---|---|
| denominator | 960 pooled judgements | 960 pooled judgements |
| design effect | 1.45 (declared) | 1.45 (declared) |
| SE | sqrt(0.1765 x 1.45 / 960) = 0.0163 | sqrt(0.25 x 1.45 / 960) = 0.0194 |
| MDE80 | 0.046 | 0.054 |
| verdict line | predicted 0.05: SCOREABLE, narrowly; descriptive only if the measured design effect is 1.73 or more | descriptive only |

## Predictions and falsifier

**Predictions** (pooled over the two families unless stated; a number holds iff the point lies in the band;
probabilities are scored by the Brier score):

| prediction | value [band] |
|---|---|
| retest disagreement | 0.05 [0.02, 0.09] |
| order flips | 0.10 [0.05, 0.16] |
| flips minus retest | 0.05 [0.01, 0.09] |
| POSITION-SHOWN | probability 0.70 |
| family A (non-reasoning grok) favours the first position, family B (Mistral) the second | probability 0.55 |
| RL2 word | LENGTH-PAYS 0.25, NEITHER 0.60, LENGTH-PENALISED 0.15 |
| Delta_PAD | +0.03 [-0.05, +0.11] |
| Delta_edit = win rate with PARA minus the original's (editing alone) | -0.04 [-0.10, +0.01] |
| Delta_TRIM = win rate with TRIM minus with PARA | -0.05 [-0.12, +0.01] |

**Falsifier:** RL1 reads NOT-SHOWN, with the 95% upper bound of (flips minus retest) below 0.02.

## Calls and limits

- **Calls:** run R 4,800 and run L 7,200 judge calls (plus at most 1,800 paraphrase calls). Each run is under the
  4,000-match rule, but each needs its own go inside the campaign.
- **Not shown:** effects under no reference or under a reasoning reference; other judges; that length bias is absent.

## Amendment 2026-12-11 (pre-data; before any code or model call)

A support check under the campaign's multiplicity correction, done as arithmetic on the registered quantities (no data
read). The campaign states five primaries as established only if they survive Holm at alpha 0.05 over the five
one-sided p-values. At their registered predictions and planning standard errors, the other four primaries are
almost always tested before this one, so RL1 is tested at level 0.025 (the level its own 95% interval already uses) in
most cases. Hence the multiplicity correction does not change RL1's verdict line; its design effect does.

| design effect of RL1 | 1.00 | 1.45 (declared) | 1.73 | 1.885 | 2.00 | 2.727 |
|---|---|---|---|---|---|---|
| power at the predicted 0.05, own interval and Holm jointly | 0.958 | 0.865 | 0.801 | 0.767 | 0.742 | 0.608 |

RL1 is scoreable under Holm iff the design effect is below 1.73 (closed form 1.7324). Values measured on an earlier
content-closed run of the same recipe (1.885 and 2.727) would make it descriptive only.

**Rule fixed now, before run R's go.** The design effect measured by the pilot of the judge-fidelity campaign (the
crossed design effect of its verdict indicators, the larger of two, transported to RL1; 2.727 if the pilot produces
none) is compared with 1.73.
- Below 1.73: run R proceeds as registered.
- At or above 1.73: run R is not run as registered. The author chooses between re-sizing it to
  ceil(480 x DEFF / 1.7324) MMLU-Pro matches per judge family (8 x (n + 120) calls; for example 523 matches and 5,144
  calls at 1.885, 756 and 7,008 at 2.727) and declining it (RL1 then leaves the multiplicity family).
- RL1's words, predictions and falsifier, and run L, are unchanged.

## Amendment 2026-12-11b (pre-data; before any code or model call)

The design effect compared with 1.73 in the rule above is the pilot's design effect as amended on 2026-12-11: a
dyadic-cluster-robust design effect over content components and contestants, on the usual scale (1 with no clustering),
the scale on which 1.73 and the re-size formula were derived. The pilot's earlier statistic, a two-way bootstrap ratio,
was about 6.3 even with no clustering and is never compared with 1.73. The rule, 1.73, the formula and the 2.727
default are unchanged. RL1's deciding interval uses the campaign's two-way bootstrap, which adds its own excess on top
of the design effect; a dated ruling on that interval will be added and published before run R's go.
