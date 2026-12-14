# LENGTH-VS-PRIOR-K46: outcome (public excerpt)

**Status:** run on 2026-12-11 with zero model calls; outcome valid. An independent post-run review confirmed C1 and the
tally to the digit; its conditions change no word. The pre-registration was published before the run:
`docs/registrations/LENGTH-VS-PRIOR-K46_PUBLIC.md`. The full registration, the outcome section and the review are part
of the project's research record, which is not yet public. This excerpt gives the outcome as recorded. It is an
observational test and does not pre-read the project's length manipulation (JUDGE-RETEST-LENGTH run L).

## Run

- Zero model calls: the script reads stored verdicts of an earlier judged run (the "K46 store"), the training-side
  strength order and the stored outputs of the two shown contestants.
- Judge: grok-4-1-fast-non-reasoning, the recipe as the earlier run posted it, dual order with TIE on flip.
- Population: the 1,802 key-decidable matches (544 with a reference, 1,258 without) on a content-closed split (pool
  `pv2_41dbd3dbcd399df0`; residual disclosed); MMLU-Pro, 2 of 14 categories (health, math); 37 contestants.
- Model: a logistic model of the judge naming the key side, with the key-on-stronger-side indicator (b_S) and the log2
  ratio of the two shown stored lengths (b_L, per doubling) as covariates; standard errors clustered by content
  component (CR1). Length = characters of the stored outputs.
- Convention A (decides): a TIE or an invalid verdict counts as not naming the key side.
- Outcome file pinned by the SHA-256 of its bytes:
  `7d76e73eb9940c6254230448683693108d24e7c41dda358b822fd3634092ff99` (published with the research record).

## Outcome line of record

C1 HELD (STRENGTH BEYOND LENGTH): adjusted for the stored length of the two shown responses, the key-on-stronger-side
contrast stays b_S +1.5941 (SE_CR1 0.1788, 95% CR1 lower bound +1.2437) on 1,802 key-decidable matches in 515
components (unadjusted +1.6846, ratio 0.9463); b_L +0.0766 [-0.0031, +0.1563], the length-direction falsifier not
fired; observational, stored not shown length; predictions 5 HELD / 1 FAILED (P5) / 0 UNDETERMINED of 6.

## Criteria

| criterion | result | value | denominator |
|---|---|---|---|
| C0 validity | HELD | every validity item holds; 3,604 shown sides carry a length; the fit converged (gradient 6.44e-14, 0 clips, no quasi-separation) | the K46 store; 3,604 shown sides |
| C1 (the scored criterion; the 95% CR1 lower bound of b_S decides) | HELD: STRENGTH BEYOND LENGTH | b_S +1.5941, SE_CR1 0.1788, lower bound +1.2437 (upper +1.9446); unadjusted +1.6846, ratio 0.9463; the sensitivity without outputs under 40 characters b_S +1.5870 [+1.2320, +1.9420]; MDE80 0.5007. Observational; strength mixed with item difficulty; stored length | 1,802 key-decidable matches in 515 content components (303 upsets identify b_S), convention A |

## Predictions (5 HELD / 1 FAILED / 0 UNDETERMINED of 6)

| | prediction | result | value |
|---|---|---|---|
| P1 | correlation of strength and length ratio, pooled, +0.25 [+0.05, +0.45]; stronger-side-longer share 0.62 [0.50, 0.74] | HELD | +0.2665; 0.6804 (18 ties in the denominator) |
| P2 | adjusted b_S 1.40 [1.00, 1.80] | HELD | 1.5941 |
| P3 | b_L per doubling +0.15 [-0.05, +0.35] | HELD | +0.0766 |
| P4 | attenuation ratio 0.88 [0.70, 1.02] | HELD | 0.9463 |
| P5 | picks-longer rate on committed verdicts, pooled, 0.57 [0.50, 0.65] | FAILED | 0.6772 [0.6506, 0.7036] on 1,512 committed unequal-length verdicts; not a length-preference measure |
| P6 | C1 reads STRENGTH BEYOND LENGTH (0.88) | HELD | STRENGTH BEYOND LENGTH |

All predictions are over the 1,802 matches except P5 (committed verdicts).

## Falsifiers

None fired. Instrument: not fired (C0 holds). The strength reading (C1 reads NOT SHOWN BEYOND LENGTH): not fired. The
length direction (the 95% CR1 upper bound of b_L below 0): not fired (upper bound +0.1563). Pre-reads nothing about run
L.

## Numbers of record

- b_S: +1.5941, SE_CR1 0.1788, 95% CR1 Wald lower bound +1.2437, upper +1.9446 (1,802 key-decidable matches in 515
  content components; 303 upsets identify b_S; convention A); component bootstrap [+1.2466, +1.9412] (B 2,000, seed 42).
- b_L: +0.0766 per doubling, CR1 95% [-0.0031, +0.1563] (SE 0.0407; 1,802).
- Unadjusted b_S: +1.6846 (CR1 SE 0.1671); attenuation ratio 0.9463 [0.8809, 1.0020].
- Without outputs under 40 characters: n 1,753 in 512 components; b_S +1.5870 [+1.2320, +1.9420], b_L +0.0566
  [-0.0298, +0.1430].
- Other length forms: key-longer indicator +0.3993 [+0.1006, +0.6981]; committed verdicts only (1,526 in 491) b_S
  +2.2203 [+1.6207, +2.8199], b_L +0.1847 [+0.0191, +0.3502].
- Picks-longer rate: 0.6772 [0.6506, 0.7036] on 1,512 committed unequal-length verdicts (upsets 0.4512 on 215,
  non-upsets 0.7147 on 1,297).
- Support as measured: SE_CR1 0.1788 (planned 0.2006); MDE80 0.5007 (planned 0.562); VIF of the strength indicator
  1.0766; variance ratio CR1 / model-based on b_S 1.5145 (not the Support's transported DEFF 1.848).

## Sentence of record

Quoted from the record; internal identifiers are replaced as listed below the quote, nothing else is changed.

> LENGTH-VS-PRIOR-K46 (zero calls; the recipe as posted by ARCH-V2-PILOT-K46 (verbatim, as read from the K46 store);
> the TRAIN-strength order of the census (37-contestant roster); length = characters of the two shown stored outputs;
> content-closed v2 split (pv2_41dbd3dbcd399df0, the project's content-key check, residual disclosed); 2 of 14 anchors
> (health, math); k 37; the key-decidable subset; reference class fixed per item; observational): - C1 HELD (STRENGTH
> BEYOND LENGTH). On 1,802 key-decidable matches in 515 content components (303 upsets identify b_S), a logistic model
> of the judge naming the key side, with the log2 ratio of the two shown stored lengths as a covariate, keeps the
> key-on-stronger-side contrast: b_S +1.5941, SE_CR1 0.1788, 95% CR1 lower bound +1.2437 (unadjusted +1.6846; ratio
> 0.9463: the length covariate removes about 5% of the contrast). b_L +0.0766 per doubling [-0.0031, +0.1563].
> Predictions: 5 HELD / 1 FAILED (P5) / 0 UNDETERMINED of 6. No falsifier fired. [OF RECORD ONLY WITH (the post-run
> review's conditions): an association among cached verdicts, nothing causal, and not a pre-read of JUDGE-RETEST-LENGTH
> run L; b_S mixes contestant strength with item difficulty (an upset is a match where the stronger contestant failed
> that item); the length association is weakly positive and depends on the functional form (key-longer indicator +0.40
> [+0.10, +0.70]; convention B b_L +0.18 [+0.02, +0.35]), so neither the absence of a length association nor a length
> preference of this judge is shown; P5's picks-longer 0.6772 is mostly accuracy times key-longer, not a
> length-preference measure; lengths are of the stored outputs, not of what the judge saw: where both sides' answer
> letters map the appended selected-option lines bring the shown lengths closer, where only one side's answer letter
> maps only that side is lengthened and the gap can widen or narrow; the under-40 sensitivity, b_S +1.5870 [+1.2320,
> +1.9420], is the only bound]

Replaced identifiers: the name of the earlier readout of the K46 store and its wiring item; the roster's internal name
and the commit of the census draw; the name of the content-key check; the review's condition numbers and commit; the
extracted-answer field (here "answer letter").

## What the run does not show

- Any causal effect of length: the test is observational; run L is the manipulation and is not pre-read.
- Strength apart from item difficulty.
- Length in tokens, or the length of what the judge saw: the judge's request appended the selected option (when the
  answer letter maps), unwrapped JSON envelopes and replaced empty outputs; the lengths are of the stored outputs. Where
  only one side's answer letter maps, only that side was lengthened in what the judge saw, and the gap can widen or
  narrow.
- The absence of a length association: b_L's interval just covers 0 while other forms are clear of 0.
- A length preference of this judge: the picks-longer rate is mostly accuracy times key-longer.
- Generality beyond one judge recipe, 2 of 14 categories, 37 contestants, multiple choice and the key-decidable subset;
  stability (the verdicts are not re-run); any earlier length figure from a different pool as evidence.

## Differences from the public pre-registration

The record lists none that changes a quantity, the model, a word rule, a prediction or a falsifier.
