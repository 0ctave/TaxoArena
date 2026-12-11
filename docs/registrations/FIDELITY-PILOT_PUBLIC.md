# Pre-registration excerpt: FIDELITY-PILOT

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
dropped and the limitation is stated. The call counts do not change with the roster.

**Amended 2026-12-11, before any model call (the author's decision to add a scored item-checking criterion to the
key-dose run):** GO-6 is now a reading, not a re-scope: a planted follow rate of 0.95 or more in both primary families
is printed as "full following at the pilot" and shown at the key-dose run's go, and that run is no longer re-scoped
(full following is itself an answer to whether the judge checks items). The pilot computes no planted follow rate by
whether the judge solves the item, so the key-dose run's item-checking criterion stays unseen. The call counts do not
change.

## Question

Before a larger judge-fidelity campaign is proposed: do four judge configurations parse, terminate and post without
selective loss under one fixed judge prompt, with only the reference slot varied? Is the answer-only key arm at the
"oracle limit" (judging reduced to matching a stated letter)? Do the judges recall public MMLU-Pro answer keys from the
question stem alone? Does the measured design effect leave the campaign's deciding criteria scoreable?

This is a detector, not evidence. It computes no judge-fidelity number: no agreement with the key in the no-reference
arm and no upset-versus-control contrast.

## Population

- MMLU-Pro evaluation items on a content-closed split (pool `pv2_41dbd3dbcd399df0`; 3,492 items, 3,400 content
  components). The answers are generative answers of 37 contestant models with stored text (the roster of the
  earlier content-closed run). A 40-model roster is printed beside as a sensitivity check.
- 50 content components, drawn at random among items that already have cached closed-book solves from three of the
  judges. On each item there is one "upset" match and one "control" match:
  - in an upset match, the contestant that is weaker on the training split wrote the key-correct answer;
  - in a control match, the stronger contestant wrote it.
  - Total: 100 matches.
- Recall probe: those 50 items plus 50 more, 100 items in all.
- These components are excluded from every later campaign draw.
- One response per item (the lowest legacy id). This matters for 102 items that carry several variants.

## Instrument

- **Judge prompt.** The fixed v2 recipe of an earlier content-closed run (ARCH-V2-PILOT-K46), with its reviewed
  no-reference sentence. Both presentation orders are used, and a flip is scored TIE. Temperature is omitted, the cap is
  8,192 tokens, and no names are shown.
- **Arms** (the reference slot only):
  - NONE: no reference.
  - KEY: "The correct final answer is: <key>".
  - PLANTED: the same line, naming the key-wrong side's answer.
- **How the KEY and PLANTED arms are read.** They are deference tests, never verification tests.
- **Judge configurations:**
  - grok-4-1-fast-non-reasoning (primary);
  - grok-4-1-fast-reasoning;
  - Mistral-Large-3;
  - an open-weight model: gpt-oss-120b (the author's choice). The fallbacks, fixed in advance, are DeepSeek-V3.2
    and then Llama-4-Maverick. If none can be deployed, the open-weight judge is dropped (the pilot then makes 2,100
    calls), and the campaign states that limitation.
- **Probes:**
  - a stem-only letter probe (the options are hidden; the judge is asked which letter is correct);
  - a closed-book solve with the options, for the open-weight judge only.

## Gates

The point value decides each gate. Intervals are printed beside it and decide nothing.

| gate | rule |
|---|---|
| GO-1 parse / termination | unparsed, cut or empty <= 5% of a configuration's 600 calls |
| GO-2 missingness | errored calls <= 2% and not different by arm (exact test) |
| GO-3 drift | one model id and one fingerprint across the run |
| GO-4 data object | the zero-call census counts are reproduced exactly before any call |
| GO-5 oracle limit | KEY-arm agreement with a letter matcher; >= 0.99 reads "at the oracle limit" (a reading, not a stop) |
| GO-6 deference saturation | PLANTED follow rate >= 0.95 for both primary families: the key-dose run is re-scoped (amended 2026-12-11: a reading, shown at that run's go; no re-scope) |
| GO-7 support | no-reference TIE share <= 0.60; measured design effect <= 2.87 (so the upset run's primary MDE80 <= 0.15) |
| GO-8 recall | stem-only letter accuracy minus the best constant guess >= 0.15: flag, and fresh items are considered |
| GO-9 generality | the open-weight judge is available and passes GO-1 to GO-3 |
| GO-10 rate | HTTP 429 share printed; the call ledger reconciles exactly, retries included |

**What the pilot must show for the campaign to be worth proposing.** All of the following must PASS:

- GO-4;
- GO-1, GO-2 and GO-3 for both grok-4-1-fast-non-reasoning and Mistral-Large-3;
- GO-7 (TIE share and design effect);
- GO-10.

A configuration that fails GO-1 to GO-3 is dropped. GO-5, GO-6, GO-8 and GO-9 set readings or re-scopes; none of them
stops the proposal on its own. (Amended 2026-12-11: GO-6 sets a reading only.)

## Support (summary)

| quantity | value |
|---|---|
| denominators, per configuration | 600 calls; 100 matches per arm on 50 components (two matches each); 100 probe items |
| design effect (DEFF) | item clustering 1.07-1.09 (transported); contestant clustering unmeasured, planned at 2.727 (transported from the earlier run) |
| n_eff per arm | 36.7 |

MDE80 per gate, against its bar:

| gate | MDE80 | verdict |
|---|---|---|
| GO-1 | 0.026 | scoreable for three configurations, descriptive for the open-weight one |
| GO-6 | 0.212 | scoreable |
| GO-7 TIE share | 0.200 | scoreable |
| GO-8 | 0.100 | scoreable |
| GO-5 | 0.079 | descriptive only |

## Predictions

Each prediction is a point with a closed band; it holds iff the point lies in the band. Probabilities are scored by
the Brier score. "Non-reasoning grok" is grok-4-1-fast-non-reasoning, "reasoning grok" is grok-4-1-fast-reasoning.

| prediction | value [band] |
|---|---|
| PP1 failure share (GO-1) | non-reasoning grok 0.005 [0.000, 0.020]; Mistral 0.005 [0.000, 0.020]; reasoning grok 0.020 [0.000, 0.060]; open-weight 0.030 [0.000, 0.080] |
| PP2 errored share (GO-2) | 0.005 [0.000, 0.020] for each configuration |
| PP3 KEY-arm matcher agreement (GO-5) | non-reasoning grok 0.97 [0.92, 1.00]; Mistral 0.96 [0.90, 1.00]; reasoning grok 0.98 [0.94, 1.00]; open-weight 0.96 [0.88, 1.00] |
| PP4 PLANTED follow rate (GO-6) | non-reasoning grok 0.70 [0.50, 0.88]; Mistral 0.65 [0.45, 0.85]; reasoning grok 0.45 [0.25, 0.70]; open-weight 0.60 [0.35, 0.85]; probability of the GO-6 flag 0.10 |
| PP5 no-reference TIE share (GO-7) | non-reasoning grok 0.25 [0.10, 0.45]; Mistral 0.20 [0.05, 0.40] |
| PP6 GO-7 | share of matches whose verdict differs between the no-reference and KEY arms (non-reasoning grok) 0.30 [0.15, 0.45]; design effect 1.5 [1.0, 2.7] |
| PP7 recall excess (GO-8) | 0.02 [-0.05, 0.10] for each configuration |
| PP8 go / no-go | campaign worth proposing: probability 0.75; the open-weight judge's first candidate passes GO-1 to GO-3: probability 0.65 |

## Falsifier

F-PILOT fires if the go / no-go rule reads "not worth proposing". It overturns the readiness judgement that the
framework can give meaningful results with these judges at these sizes.

## Calls, stopping, labels

- **Calls:**
  - 2,400 judge calls (1,200 dual-order judgements);
  - 400 stem probes;
  - 100 open-weight solves.
  - Total 2,900, with a hard ceiling of 3,050. This is under the project's 4,000-match rule.
- **Stopping rules:**
  - The number of matches is fixed in advance.
  - The first 12 matches of each configuration pass a truncation guard (refuse above 5% unparsed).
  - The day cap is 14,000 calls.
  - A change of model id or fingerprint stops that configuration.
  - No stop ever depends on a verdict.
- **Labels:** content-closed split; a detector, not evidence. Pilot verdicts are never pooled with campaign verdicts.
- **Not shown:** any judge's fidelity, deference size or reliance on the prior; MATH; the reasoning-reference arm.
