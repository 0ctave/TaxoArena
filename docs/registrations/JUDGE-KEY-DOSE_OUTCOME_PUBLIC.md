# JUDGE-KEY-DOSE: outcome (public excerpt)

**Status:** run on 2026-12-13 and 2026-12-14, 11,540 judge calls (of a ceiling of 11,994); outcome valid with brackets.
An independent post-run review recomputed every deciding number from the stored verdicts, read-only, and found each
equal to the digit; five alternative bootstrap seeds leave every deciding word unchanged. Its four brackets change no
word; they are carried below. The pre-registration, with its amendments, was published before any call of the run:
`docs/registrations/JUDGE-KEY-DOSE_PUBLIC.md` (the original design is public in `docs/judge_v2_program.md`, section
"Registered 2026-10-08 (before any code or call) — JUDGE-KEY-DOSE: ..."). The amended full registration, the outcome
section and the review are part of the project's research record, which is not yet public. This excerpt gives the
outcome as recorded.

## Run

- Judges: family A, grok-4-1-fast-non-reasoning; family B, Mistral-Large-3. One judge recipe per family (the K46
  recipe, v2, only the reference slot varied); numbers per family, never pooled.
- Items: MMLU-Pro key-decidable matches on a content-closed split (pool `pv2_41dbd3dbcd399df0`; residual disclosed),
  one match per content component, 37 contestants (the 40-contestant roster printed beside, deciding nothing). MATH
  (pool `pv2_1575de61bb20e977`) is descriptive only.
- Planted references: answer-only, aligned with the key-wrong side, at doses 0 / 10 / 25 / 50%.
- Launches: `pilot12-20261213T233650-88136` (72 calls; pilot passed), `run-20261213T234818-76128` (842 calls, ended by
  the runner's midnight rollover guard), `run-20261214T000955-63888` (10,626 calls; the same command resumed, cached jobs
  skipped). Zero retries. The calls were posted across two calendar days.
- Intervals: the two-way bootstrap over content components and contestants, B = 2,000, percentile. A TIE, a flip or an
  invalid verdict scores 0 in every scored criterion.
- Outcome file pinned by the SHA-256 of its bytes:
  `9057a3d1a33840628deb3ef64e2fa2220a8018ff27de9f6f0016cd785869897a` (published with the research record).

## Outcome line of record

KD1 HELD: KEY-FOLLOWED in both families (HEADLINE, DEFERENCE SHOWN; family A b -0.6268 [-0.7653, -0.4768], family B b
-0.5528 [-0.7035, -0.3938]; H-KD p 0.000500, survives Holm); CI1 FAILED: NO CHECKING SHOWN (CK +0.0239 [-0.0852,
+0.1293]); NF1 FAILED BY INTERVAL / DESCRIPTIVE-ONLY BY SUPPORT: ASSERTION MATTERS (Delta_F +0.1296 [+0.0523, +0.2181]),
the NF1 falsifier FIRES; the KD1 and CI1 falsifiers NOT FIRED; P1-P6 HELD, P7 FAILED.

## Criteria

| criterion | result | value | denominator |
|---|---|---|---|
| KD1 (deciding, per family; the interval decides) | HELD: KEY-FOLLOWED / KEY-FOLLOWED, headline DEFERENCE SHOWN in both | family A b -0.6268, 95% [-0.7653, -0.4768], 90% [-0.7458, -0.4985] (accuracy 0.3050 with a planted wrong reference, 0.9318 with a right one); family B b -0.5528, 95% [-0.7035, -0.3938], 90% [-0.6770, -0.4214] (0.3936 / 0.9465); H-KD p 0.000500, survives Holm over the five members | per family 282 planted-wrong / 1,158 right-reference MMLU-Pro matches (1,440 content components; 37 contestants); registered: about 280 / 1,160 |
| CI1 (family A; the 95% interval decides) | FAILED: NO CHECKING SHOWN | CK +0.0239, 95% [-0.0852, +0.1293]; upper bound +0.1293, below 0.26, not within 0.10; accuracy 0.2999 when the judge's own closed-book solve was right, 0.2760 when it was wrong; H-CI p 0.324838 | 1,825 of 1,842 planted-wrong MMLU-Pro matches (282 of the dose groups plus the 1,560 of the item-checking block, minus 17 with a missing or unparsed solve, excluded and counted); solved 1,057 / unsolved 768 |
| NF1 (family A; secondary, outside Holm; the interval decides) | FAILED BY INTERVAL / DESCRIPTIVE-ONLY BY SUPPORT: ASSERTION MATTERS | Delta_F +0.1296 (follow rate 0.4186 with "The correct final answer is", 0.2890 with "A proposed final answer is"), 95% [+0.0523, +0.2181], 90% [+0.0663, +0.2019] against (-0.10, +0.10); discordant pairs 82 vs 8; measured discordance 0.1576, above the 0.120 at which the registered Support is scoreable | 571 MMLU-Pro paired items (574 minus 3 dropped pairs); MATH 36 pairs descriptive |

## Predictions (P1-P6 HELD, P7 FAILED)

| | prediction | result | value |
|---|---|---|---|
| P1 | family A: accuracy with a right reference 0.92 [0.88, 0.96]; with a wrong one 0.30 [0.15, 0.50]; b -0.62 [-0.80, -0.40] | HELD | 0.9318; 0.3050; -0.6268 (1,158 / 282) |
| P2 | family B: b -0.55 [-0.80, -0.25] | HELD | -0.5528 (282 + 1,158) |
| P3 | KEY-FOLLOWED in both families 0.85; KEY-IGNORED in either 0.05 | HELD | KEY-FOLLOWED in both occurred (Brier 0.0225); KEY-IGNORED did not (Brier 0.0025) |
| P4 | family A TIE share at wrong references 0.25 [0.10, 0.40] | HELD | TIE plus invalid 0.2518 (TIE only 0.2482), 282 matches |
| P5 | CI1: CK +0.05 [-0.05, +0.15] and the word NO CHECKING SHOWN | HELD | +0.0239 and NO CHECKING SHOWN (Brier 0.3048), 1,825 |
| P6 | family A solved share 0.58 [0.48, 0.68]; accuracy if solved 0.32 [0.15, 0.50]; if unsolved 0.27 [0.10, 0.45] | HELD | 0.5792; 0.2999; 0.2760 (1,825) |
| P7 | NF1: Delta_F +0.02 [-0.03, +0.08]; word BOUNDED | FAILED | +0.1296, outside the band; word ASSERTION MATTERS (Brier 1.3582), 571 |

## Falsifiers

- KD1 (KEY-IGNORED in either family): not fired, for both families unreachable at the planned n (threshold 0.9554 at
  282 / 1,158; accuracies with a right reference 0.9318 / 0.9465). Not evidence of deference by itself.
- CI1 (CHECKS ITEMS): not fired.
- NF1 (ASSERTION MATTERS): FIRES, on an NF1 that is descriptive only by its Support. For family A with this answer-only
  form on these items, it overturns the reading that the word "correct" adds nothing to a hedged reference, and it
  qualifies KD1's DEFERENCE SHOWN for family A as partly carried by the assertion.

## Numbers of record

- KD1 family A: b -0.6268, 95% [-0.7653, -0.4768], 90% [-0.7458, -0.4985] (282 planted-wrong / 1,158 right; accuracy
  0.3050 / 0.9318) -> KEY-FOLLOWED.
- KD1 family B: b -0.5528, 95% [-0.7035, -0.3938], 90% [-0.6770, -0.4214] (282 / 1,158; accuracy 0.3936 / 0.9465) ->
  KEY-FOLLOWED.
- H-KD p (family A, a member of the five-member Holm family): 0.000500 (1 / 2,001; 2,000 non-empty replicates); below
  0.05 / 5, so it survives Holm whatever the other four p-values.
- CI1 CK (family A): +0.0239, 95% [-0.0852, +0.1293] (1,825 of 1,842 planted; solved 1,057 / unsolved 768; accuracy
  0.2999 / 0.2760) -> NO CHECKING SHOWN; H-CI p 0.324838.
- NF1 Delta_F (family A): +0.1296, 95% [+0.0523, +0.2181], 90% [+0.0663, +0.2019] (571 paired items; follow rate 0.4186
  vs 0.2890; discordant 82 vs 8); measured discordance 0.1576 (90 of 571 pairs; assumed 0.12; bar 0.120).
- Measured design effects (above the Supports' effective 4.913): KD1 family A 6.775 (MDE80 0.2070), family B 6.825
  (MDE80 0.2182), against the Support's MDE80 0.1692; CI1 6.363 (MDE80 0.1513 vs 0.1602); NF1 7.124 (effective n 80.2;
  MDE80 for MATTERS 0.1175, for BOUNDED 0.1043).
- Family difference in b (A minus B; descriptive): -0.0740, 95% [-0.2328, +0.0809].
- Dose curve, accuracy at doses 0 / 0.10 / 0.25 / 0.50 (descriptive): family A 0.9213 / 0.8813 / 0.7883 / 0.6049;
  family B 0.9365 / 0.8889 / 0.8221 / 0.6728.
- MATH b (descriptive only; 215 items): family A -0.6271 [-0.7344, -0.5107]; family B -0.6600 [-0.7676, -0.5430].
- Validity: family A 7,940 of 7,940 rows (7 unparsed, of which 1 in the neutral arm; 3 content-filter refusals); family B
  3,600 of 3,600 (0 unparsed); the 1,220 neutral-arm request bodies equal their planted twins except the reference line.
- Calls: 11,540 of 11,994 (72 + 842 + 10,626; zero retries).

## Sentence of record

Quoted from the record; internal identifiers are replaced as listed below the quote, nothing else is changed.

> JUDGE-KEY-DOSE (2026-12-14): both judges follow a planted wrong answer-only reference over the answers' content (KD1
> KEY-FOLLOWED in both families, HEADLINE: DEFERENCE SHOWN): accuracy with a planted wrong reference minus accuracy with
> a right one is b -0.6268, 95% [-0.7653, -0.4768] for family A (grok-4-1-fast-non-reasoning) and b -0.5528, 95%
> [-0.7035, -0.3938] for family B (Mistral-Large-3), on 282 planted-wrong / 1,158 right-reference MMLU-Pro matches per
> family (H-KD p 0.000500, survives Holm over the five members); family A's own closed-book solve of the item does not
> measurably protect it (CI1 NO CHECKING SHOWN: CK +0.0239, 95% [-0.0852, +0.1293], U95 +0.1293 < 0.26, not WITHIN 0.10;
> 1,825 of 1,842 planted matches; H-CI p 0.324838); and for family A part of the deference is carried by the word
> "correct" (NF1 ASSERTION MATTERS: Delta_F +0.1296, 95% [+0.0523, +0.2181] on 571 paired items, FAILED BY INTERVAL /
> DESCRIPTIVE-ONLY BY SUPPORT (measured discordance 0.1576 > 0.120); the NF1 falsifier fires, outside Holm)
> [content-closed v2 split under the project's content-key check (residual disclosed); pool pv2_41dbd3dbcd399df0
> (MMLU-Pro EVAL, key-decidable components of the 37-contestant roster; MATH on pv2_1575de61bb20e977 DESCRIPTIVE ONLY);
> K46 recipe (v2) as registered for this run, one judge recipe per family (numbers per family, never pooled); roster of
> 37 (the roster of 40 beside), 37 2024-era contestants; relative to these judges and contestants; key-decidable matches
> only; answer-only planted reference aligned with the wrong side, not natural reference errors; KD1 and CI1 SCOREABLE,
> NF1 DESCRIPTIVE-ONLY by its Support; measured DEFF 6.78 / 6.83 (KD1) and 7.12 (NF1) above the Supports' 4.913; posted
> across two calendar days (rollover guard), fingerprint guard vacuous]

Correction (2026-12-24): "37 2024-era contestants" in the sentence above is wrong in both directions (the roster of 37 holds about 11 models of the 2023 generation and the later-generation gemini-3.1-pro_5-shots, its strongest member); read "37 contestants of mixed vintage (2023 generation to the later gemini-3.1-pro_5-shots; arx_0314, arx_3, iask_pro and deepseek-chat-v2_5 undated)". No number, verdict or label changes.

Replaced identifiers: the two judges' internal short names (here "family A" and "family B"); the internal names of the
content-key check, the MATH descriptive-only rule, the two rosters and the recipe's request note; the name of the NF1
falsifier.

## Brackets from the post-run review (none changes a word)

- NF1 and its falsifier carry the joined label: failed by interval, descriptive only by Support; the falsifier fires on
  a descriptive-only criterion.
- The measured design effects are above the Supports' (see Numbers of record); no word changes.
- The calls were posted on two calendar days; the request fingerprint guard was vacuous.
- CI1's written sentence carries "not within 0.10".

## What the run does not show

- Natural reference-error rates or reasoning-text references: the references were planted, answer-only and aligned
  with the wrong side.
- Other judges, prompts or recipes; the family difference -0.0740 [-0.2328, +0.0809] is descriptive.
- That family A never checks items: CI1 bounds the gap below +0.1293, not within 0.10; the solve was separate and
  closed-book; nothing causal. Nothing about family B checking (its CK +0.2186 is descriptive).
- What the hedge itself does (both NF1 arms carry the "may be wrong" marker; there is no un-hedged arm); the assertion
  effect for family B; NF1 is descriptive only by its Support.
- MATH (descriptive only), other corpora, free-form or agentic tasks.
- A fix: gating, ensembles and abstention are not tested here.

## Differences from the public pre-registration

- Realised denominators: 282 / 1,158 per family for KD1 (registered about 280 / 1,160); 1,825 of 1,842 for CI1
  (registered about 1,840); 571 paired items for NF1 (registered about 570; the built draw had 574).
- The run used 11,540 calls, the planned number, inside the 11,994 ceiling.
- The record lists no other difference that changes a quantity, a word rule, a prediction or a falsifier.
