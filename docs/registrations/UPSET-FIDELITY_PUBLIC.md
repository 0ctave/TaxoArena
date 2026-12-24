# Pre-registration excerpt: UPSET-FIDELITY

**Status:** registered 2026-12-10, before any code or model call. Not run. This excerpt is published before the
run's first call. The full registration and the shared rules of the judge-fidelity programme are part of the project's
research record, which is not yet public; they will be published with the outcome. This excerpt is the public
pre-registration of the question, the design, the criteria, the predictions and the falsifier. Any later change is
dated and added, never rewritten, and any difference between this excerpt and the full text will be listed in the
outcome report.

**Amended 2026-12-10, before any model call (the author's decision):** the 37-model roster of the earlier content-closed
run (ARCH-V2-PILOT-K46) is primary; the 40-model roster is printed beside it as a sensitivity check and decides nothing.
The open-weight judge is gpt-oss-120b; the fallbacks, in this order, are DeepSeek-V3.2 and then Llama-4-Maverick;
availability is checked with zero inference before the pilot, and if none can be deployed the open-weight judge is
dropped and the limitation is stated. If it is dropped, this run makes 19,800 judge calls (9,900 dual-order judgements).
The call counts do not change with the roster.

**Amended 2026-12-11, before any model call (the author's decision to add a scored item-checking criterion):** F-UF1's
reading is narrowed: it would overturn the strength-prior reading of judge agreement in the thesis (history); it does
not overturn the recorded outcome of STRENGTH-PRIOR-K46, which is not a strength-prior reading. Whether the judge checks
items itself is decided by a scored criterion of the key-dose run (CI1); here the judge-solved readouts stay
descriptive, and one is added (below). The call counts do not change.

## Question

The question is asked on MMLU-Pro matches from a content-closed split (pool `pv2_41dbd3dbcd399df0`), with 37
contestant models with stored answers (40 printed beside), under one fixed judge prompt.

- **Upset matches:** the contestant that is weaker on the training split wrote the key-correct answer.
- **The question:** how much less often does a pairwise judge pick the key-correct side on an upset match than on a
  prior-agreeing match of the *same* item?
- **Conditions:** with no reference, and with a natural reasoning reference.
- **Judges:** four judge configurations.

On an upset match, a pure "pick the stronger model" rule scores 0. On the control match it scores 1. The judge sees
no model names, so any gap comes from what is visible in the answers.

## Design

**Draws:**

- 1,000 upset matches, one per content component.
- On 500 of those items, one control match on the same item. This matches within item and removes item difficulty from
  the gap.
- A MATH leg of up to 150 items (one upset and one control match each, no-reference arm only) is reported as
  **descriptive only**.
- MATH correctness counts only where three scorers agree on both sides and both answers terminated.
- MATH strength comes from the hybrid scorer's training-split accuracy, because the official scorer's order is
  degenerate (7 of 18 models score near zero on it).

**Arms** (the reference slot only):

- NONE: no reference, with the reviewed no-reference sentence.
- REF: the natural grok-4-1-fast-reasoning solve as the reference.
  - Cached solves cover about 30% of the upset items. About 704 new solves are planned, with a hard ceiling of 800.
  - The reference is never selected by its correctness.

**Judges:**

- grok-4-1-fast-non-reasoning (primary);
- grok-4-1-fast-reasoning;
- Mistral-Large-3;
- one open-weight judge: gpt-oss-120b, with DeepSeek-V3.2 and then Llama-4-Maverick as fallbacks fixed in advance;
  dropped if none can be deployed.

The prompt is the fixed v2 recipe of ARCH-V2-PILOT-K46. Both presentation orders are used, a flip is scored TIE,
temperature is omitted, and the cap is 8,192 tokens.

## Criteria

All criteria use convention A: TIE counts as not correct. Intervals come from a two-way bootstrap over content
components and contestants. The interval decides.

**U1** (primary; non-reasoning grok; no reference). G = accuracy on control minus accuracy on upset, paired by item.
The words are checked in this order:

1. PRIOR-FREE if the 90% interval lies inside +-0.08.
2. Otherwise PRIOR-DRIVEN if the 95% lower bound is above 0.
3. Otherwise ANTI-PRIOR if the 95% upper bound is below 0.
4. Otherwise UNDETERMINED.

**Secondary criteria:**

- **U1-R:** U1 for the other three judges, with a Holm adjustment.
- **U3:** the reference effect on upsets, accuracy(REF) minus accuracy(NONE). It reads REF-HELPS or REF-HURTS from
  the interval, and UNDETERMINED otherwise.
- **U4:** DG = G without the reference minus G with it (non-reasoning grok, matched items). It is descriptive by support unless the pilot measures a design
  effect below 2.39.

**Descriptive readouts:**

- judge-solved against unsolved items;
- reference right against reference wrong;
- with the reference, upsets whose reference is wrong, split by whether the judge solves the item itself (added
  2026-12-11; the natural-reference counterpart of the key-dose run's CI1);
- length strata;
- near-empty answers;
- the 40-model roster (sensitivity);
- the same-developer stratum;
- the MATH leg.

## Support (U1)

| step | value |
|---|---|
| (a) denominator | up to 500 matched items, one paired difference per content component |
| (b) design effect | 1.00 (item clustering absorbed) to 2.727 (contestant clustering, transported; the pilot measures it) |
| (c) n_eff | 500 to 183 |
| (d) SE | sqrt(0.50 x DEFF / 500) = 0.032 to 0.052 |
| (e) MDE80 | 0.089 to 0.146 |
| (f) verdict line | predicted G 0.30: SCOREABLE |

PRIOR-FREE is reachable only near G = 0 at a low design effect.

U3's MDE80 is 0.048-0.080, against a predicted +0.24.

## Predictions

Each prediction is a point with a closed band; it holds iff the point lies in the band. Probabilities are scored by
the Brier score. Unless stated, the judge is the non-reasoning grok.

| prediction | value [band] |
|---|---|
| P1 U1 word | PRIOR-DRIVEN (probability 0.80) |
| P1 G, no reference | 0.30 [0.15, 0.45] |
| P2 upset accuracy, no reference | 0.48 [0.36, 0.60] |
| P2 control accuracy, no reference | 0.78 [0.68, 0.88] |
| P3 U3 word | REF-HELPS (probability 0.90) |
| P3 U3 effect | +0.24 [+0.12, +0.36] |
| P3 upset accuracy with the reference | 0.72 [0.60, 0.82] |
| P4 G with the reference | 0.15 [0.05, 0.25] |
| P4 DG | +0.15 [0.00, +0.30] |
| P5 G, Mistral | 0.25 [0.10, 0.40] |
| P5 G, reasoning grok | 0.15 [0.03, 0.30] |
| P5 G, open-weight | 0.25 [0.08, 0.42] |
| P5 reasoning grok has the smallest no-reference G of the four | probability 0.60 |
| P6 reference correct on upset items | 0.76 [0.68, 0.84] |
| P7 TIE share on upsets, no reference | 0.25 [0.10, 0.40] |
| P8 upset accuracy, judge-solved minus unsolved items (no reference) | +0.20 [+0.05, +0.35] |
| P9 MATH leg, G no reference (descriptive only) | 0.20 [0.00, 0.40] |

## Falsifiers

- **F-UF1:** U1 reads PRIOR-FREE or ANTI-PRIOR. Within an item, the verdict would then not favour the generally
  stronger contestant's answer. (Amended 2026-12-11: this overturns the strength-prior reading of judge agreement in
  the thesis, history; it does not overturn STRENGTH-PRIOR-K46's recorded outcome. The firing rule is unchanged.)
- **F-UF2:** U3 reads REF-HURTS.

## Calls, stopping, labels, limits

- **Calls:**
  - 26,400 judge calls (13,200 dual-order judgements), with a hard ceiling of 27,700;
  - at most 800 reference solves.
  - The run is above the project's 4,000-match rule. It needs the author's explicit go for this run and for the
    campaign, and it is never split to pass the rule.
- **Stopping rules:**
  - The number of matches is fixed.
  - A truncation guard runs on the first 12 matches per judge.
  - The day cap is 14,000 calls.
  - A model-id or fingerprint change stops that judge.
  - Errored calls above 2%, or errors that differ by arm, stop the run.
  - No stop ever depends on a verdict.
- **Labels:** content-closed split; relative to these judges and these 2024-era contestants. G is a behavioural gap,
  not a measured belief.
  - Correction (2026-12-24): "2024-era" is wrong in both directions; read "these contestants (the 37-model roster, of
    mixed vintage: 2023 generation to the later gemini-3.1-pro_5-shots)". No criterion, bar or label otherwise changes.
- **Not shown:** why the judge favours the stronger writer (style, length and confidence are confounded with strength);
  behaviour under an answer-only key; fresh items; human agreement; the frontier order.

## Amendment 2026-12-11b (pre-data; before any code or model call)

The design effect that the pilot measures, and that this run reads for planning (Support (b)) and for U4's upgrade
(below 2.39), is now measured on the usual scale (1 with no clustering): a dyadic-cluster-robust design effect over
content components and contestants, as amended in the pilot's excerpt. The thresholds do not change. The pilot's
earlier statistic, a two-way bootstrap ratio, was about 6.3 even with no clustering.

The deciding intervals here come from the same two-way bootstrap over components and contestants, which adds its own
excess (about 6.3x on the pilot's draw with no clustering) on top of the design effect, while the support above uses
the usual scale. A dated ruling on the deciding interval will be added and published before this run's go; this run is
not proposed before it. The question, criteria, words, predictions and falsifiers are unchanged.
