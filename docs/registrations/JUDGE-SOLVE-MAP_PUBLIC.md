# Pre-registration excerpt: JUDGE-SOLVE-MAP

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
dropped and the limitation is stated. If it is dropped, this run makes about 4,960 calls. The call counts do not change
with the roster.

**Amended 2026-12-11, before any model call:** the non-reasoning grok's closed-book answers on the key-dose run's items
now decide that run's scored item-checking criterion (CI1: with a planted wrong reference, does the judge side with the
key more often on items it solves itself?). A missing or unparsed answer is excluded there and counted, never treated as
unsolved; if this run is not made, CI1 is undetermined. The call counts do not change.

**Amended 2026-12-11, a second change, before any model call (the author's decision to enlarge the key-dose run's
item-checking test):** the non-reasoning grok also solves the 1,560 items of the key-dose run's new item-checking block
(set B-CI below), so that every CI1 match has a solve. This run then makes about 7,295 calls, with a hard ceiling of
7,800 (about 5,795 if the open-weight judge is dropped); the sentence "The call counts do not change" above is
superseded. The criteria, Support and predictions are unchanged and read on sets A and B only.

## Question

On the MMLU-Pro evaluation items of the judge-fidelity campaign (content-closed split, pool `pv2_41dbd3dbcd399df0`):

- Which items can each judge configuration solve closed-book when it sees the options?
- Can each judge name the key's letter from the question stem alone, with the options hidden? That would be recall of
  a public answer key.

## Items and probes

**Items** (fixed by seeds before any call):

| set | items | judges |
|---|---|---|
| A | the 1,000 items of the upset-fidelity run | all four judges |
| B | the 1,440 MMLU-Pro items of the key-dose run | the two non-reasoning judges |
| union | about 2,011 items | |
| B-CI (added 2026-12-11) | the 1,560 items of the key-dose run's item-checking block | the non-reasoning grok only |

Set B-CI serves the key-dose run's CI1 only and enters no criterion here (its counts are printed beside). For the
non-reasoning grok the union is about 3,107 items.

The pilot's components are excluded. MATH is not mapped.

**P-WITH** (a closed-book solve with the options, answered as one letter in JSON):

- It is posted only where no cached solve exists: about 1,530 each for grok-4-1-fast-non-reasoning and
  Mistral-Large-3, and 1,000 for the open-weight judge.
  *Amended 2026-12-11:* about 2,365 for grok-4-1-fast-non-reasoning with set B-CI.
- grok-4-1-fast-reasoning gets no P-WITH call here. Its solved status comes from its reasoning solve, which serves as
  the reference in the upset run. That is a different protocol, and this is disclosed.
- A currency check re-solves 200 cached items per non-reasoning judge. If fewer than 90% of the fresh letters agree
  with the cached ones, that judge's cached rows are re-solved.

**P-STEM** (the recall probe):

- 500 items from set A, for each of the four judges.
- The judge sees only the stem and "Its options, labelled A to <last letter>, are not shown. Which letter is correct?"

## Criterion

**SM1** is primary for grok-4-1-fast-non-reasoning. For the other three judges it is secondary, with a Holm
adjustment. The interval decides.

- E = (P-STEM accuracy) minus b0, where b0 is the share of the most common key letter (the best constant guess).
- NO-MATERIAL-RECALL if the upper bound of the 95% interval is below 0.10.
- MATERIAL-RECALL if the lower bound is above 0.10.
- UNDETERMINED otherwise.
- Consequence of MATERIAL-RECALL: that judge's fidelity readouts are reported only on the items it did not recall, and
  fresh items are considered.

**Descriptive readouts:** solve accuracy per judge; the share of items the judge cannot solve; the contestants at or
above the judge; the currency agreement.

## Support (SM1)

| step | value |
|---|---|
| (a) denominator | 500 items, one per content component |
| (b) design effect | 1.00 by design |
| (c) n_eff | 500 |
| (d) SE at accuracy 0.15 | sqrt(0.15 x 0.85 / 500) = 0.0160 |
| (e) MDE80 against 0.10 | 0.045 (0.052 at the first Holm level) |
| (f) verdict line | predicted E 0.02-0.04, so 0.06-0.08 from the bar: SCOREABLE |

## Predictions

Each prediction is a point with a closed band; it holds iff the point lies in the band.

**P1. Recall excess E** (NO-MATERIAL-RECALL for all four judges, probability 0.80):

| judge | E [band] |
|---|---|
| non-reasoning grok | 0.02 [-0.02, 0.06] |
| Mistral | 0.02 [-0.02, 0.06] |
| reasoning grok | 0.04 [0.00, 0.10] |
| open-weight | 0.02 [-0.02, 0.08] |

**P2. Solve accuracy on set A** (for reasoning grok, its reference solves):

| judge | accuracy [band] |
|---|---|
| non-reasoning grok | 0.50 [0.42, 0.58] |
| Mistral | 0.57 [0.49, 0.65] |
| open-weight | 0.68 [0.55, 0.80] |
| reasoning grok | 0.76 [0.68, 0.84] |

**P3. Currency agreement:** non-reasoning grok 0.92 [0.85, 0.97]; Mistral 0.93 [0.86, 0.98].

**P4. Contestants at or above the judge** (re-stated for the 37-model roster on 2026-12-10, before any data): 10 [6, 14]
of the 37 contestants are at or above the non-reasoning grok's closed-book accuracy on the map items. It is scored on
the 37-model roster; the original 40-model band, 12 [8, 16], is printed beside it and not scored.

## Falsifier

F-SM fires if SM1 reads MATERIAL-RECALL for the primary judge. It overturns the premise that this judge's agreement
with the key on these items is not recall from the stem.

## Calls, labels, limits

- **Calls:** about 6,460, with a hard ceiling of 6,900. There are no pairwise matches, but this is a campaign run and
  needs its own go.
  *Amended 2026-12-11:* about 7,295, with a hard ceiling of 7,800.
- **Labels:** content-closed split. Cached solves are reused as inputs, with a currency check.
- **Not shown:** recall by recognition with the options shown; MATH; that a solved item is verified rather than
  recalled.
