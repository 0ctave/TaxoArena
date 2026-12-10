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

## Calls and limits

- **Calls:** 7,200, with a ceiling of 7,500. This is 3,600 dual-order matches, under the 4,000-match rule, but the run
  needs its own go inside the campaign.
- **Pilot re-scope:** if the pilot shows full deference (a planted follow rate of 0.95 or more in both families), the
  run is re-scoped before its go.
- **Not shown:** natural reference-error rates; verification fidelity; other prompts; MATH beyond description.
