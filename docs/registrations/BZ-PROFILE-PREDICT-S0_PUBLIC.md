# BZ-PROFILE-PREDICT-S0: pre-registration (public excerpt)

Registered 2026-12-10, before any code was written or any response of these models was read for this test.
The full registration is part of the project's research record, which is not yet public; it will be published with the
outcome. This excerpt is the public pre-registration of the question, the predictors, the reading rule, the
predictions and the falsifiers. Any difference between it and the full text will be listed in the outcome report.
It is stage S0 of a follow-up test of a local, unreleased project (benchzoom), BZ-PROFILE-PREDICT, whose own excerpt
describes the design.

**Amended 2026-12-11, before any code was written for S0 (the author's decision), after the parent's run.** The parent's
run found its pooling-strength estimate at the boundary (no pooling) in every fold on MMLU-Pro, which makes the C3
contrast identically zero there whatever the model-specific variance is. Because S0 reads the same MMLU-Pro items, its
C3 would have been a criterion that cannot fail. Four changes, made before any S0 response was read:

1. C3 is decided on P3-MM: P3 with its pooling strength fixed per fold by a split-half moment estimate of the
   model-specific variance (fit items of each cell split into two seeded halves, 20 times; each half's per-model accuracy
   centred over models so that item difficulty cancels; the covariance of the two halves is the variance; strength =
   p(1 - p) / variance - 1 at the fold's pooled rate; a variance at or below zero means no pooling, counted). The
   registered maximum-likelihood C3, its count of boundary folds and a fixed-strength line (64 / 256 / 1,024) are
   printed beside as descriptive.
2. Skill vs topic (D3) becomes descriptive: PS6 is not scored and F-4 is not a falsifier.
3. C4: if S0's maximum-likelihood C3 is at the boundary in every fold, as the parent's was, C4's C3 leg is recorded as
   unchanged but vacuous and C4 is scored on its C1 leg alone (PS10's C3 part likewise).
4. PS4 is restated on the moment estimate: median over 50 folds in [256, 4,096] on MMLU-Pro and [16, 4,096] on BBH; it is
   not blind to the parent's run.

C3's planning Support is unchanged (the parent's declared variance components) and C3 stays scoreable on both datasets.
This amended excerpt is published before S0 is run.

## Question

BZ-PROFILE-PREDICT asks, on 23 MMLU-Pro models, whether a model's accuracy in a fine text cell predicts its correctness
on items hidden from every model better than its accuracy on the item's subject. Its interval is short of models. S0
asks the same question with the same instrument and the same words on more models: the Open LLM Leaderboard per-item
results already on disk, one model per base-weights key. It also asks whether the parent's words change with more
models.

## Data and label

- Zero model calls, no download, no credentials. Stored 0/1 correctness from the Open LLM Leaderboard v2 per-item
  files (5-shot log-likelihood harness only; no other harness is pooled in).
- MMLU-Pro: 126 models on the same 7,197 working-row items as the parent (60% of an earlier item-level split; the other
  40% is never read). BBH, at the subtask level: 125 of those models on 3,457 working-row items of an earlier split
  whose sealed side is never read. The two datasets are never pooled. There is no MATH leg.
- **Independent-model rule (IM-1).** One model per (architecture, parameter count to 0.1 B); merges and adapters
  excluded; within a key an official provider, then a chat model, then the earliest submission. No score is used.
  The pool on disk had been selected earlier from official providers with an MMLU-Pro raw-score floor of 0.12 and a
  cap of 8 per family; that floor is disclosed. 10 of the parent's 23 models are in the roster; the roster is not a
  superset of the parent's.
- The splits are item-level and are not content-closed. Before the run, every working item is checked for content
  twins on every sealed side and pool that holds these public items. The twin counts are disclosed, and nothing is
  dropped.
- Label carried by every number: "follow-up on a local project; stage S0; Open LLM Leaderboard v2 per-item files on
  disk (one harness); 126 MMLU-Pro / 125 BBH models after one-per-architecture-and-size (a proxy for independence) from
  an earlier pool of official providers above a score floor; working rows of item-level splits (not content-closed;
  twin counts beside); items held out from every model by a registered seed; topic maps built on item text including
  held-out items' text, never their responses; items not fresh; zero calls".

## Design

The parent's design, unchanged: 10 x 5-fold item hold-out for every model at once, stratified by fine cell; the same
predictors (P0 global, P1 subject = the comparator, P1L declared label, P1C subject plus a shared cell shift, P2
unpooled cell, P3 pooled cell = the primary fine predictor, P4 skill cells assigned to new items by text, P5 2PL IRT);
held-out log-loss and Brier paired per (model, item); a two-way (model x item) cluster bootstrap, B = 2,000; a leak
canary. On MMLU-Pro the cells, units (7,085 item units) and folds are the parent's. On BBH the subject is the 24
leaderboard subtasks. Seeds (dataset code ds: MMLU-Pro 1, the parent's, BBH 2; repetition r; fold f): folds numpy
default_rng([20261230, ds, r]); skill-cell k-means default_rng([20261231, ds, r, f, s_index]); bootstrap
default_rng([20261232, ds]); topic map benchzoom AtlasConfig seed 0.

Two bridges are checked before any number is read. (1) For the parent's 23 models, the loaded correctness matrix must
equal the parent's, cell for cell. (2) The new code on those 23 models must reproduce the parent's contrasts exactly.

## Reading rule (the interval decides)

- **BETTER** iff L > δ; **NO BETTER** iff U < δ; **UNDETERMINED** otherwise.
- δ = 0.0035 nats per (model, item) on MMLU-Pro and 0.0045 on BBH: the planning minimum detectable effect at 80%
  power at 126 / 125 models, rounded up.
- C1 (MMLU-Pro, deciding) and C2 (BBH): P3 vs P1. C3 (both): P3 vs P1C, the model-specific profile.
  *Amended 2026-12-11:* C3 reads P3-MM vs P1C (see the amendment above); P3 vs P1C is printed beside, descriptive.
- C4 (comparability, MMLU-Pro): the C1 and C3 words at the parent's δ = 0.0065, set beside the parent's words.
  C4 holds iff no word flips (BETTER vs NO BETTER) and none is lost to UNDETERMINED. It fails iff a word flips. It is
  UNDETERMINED otherwise (a word lost to UNDETERMINED, none flipped).
  *Amended 2026-12-11:* if the C3 leg is at the boundary on both S0 and the parent, C4 is scored on its C1 leg alone.

Descriptive: depth 2-4 cells, the rewritten-MMLU rows apart from the rest, the twin-free items, pooling, skill vs topic,
IRT, the declared labels and S-ROUTE (routing new items through a map built without their text, repetition 0).

Reading sentences: the parent's, on MMLU-Pro (C1 with C3) and on BBH (C2 with C3) at this stage's δ, including the
sentence added to the parent on 2026-12-10 before any contrast was computed ("on <dataset>, the fine cells predict new
items better than the subject score; whether part of the gain is model-specific is not determined at this n"), plus one
sentence: "with 126 models, BZ-PROFILE-PREDICT's MMLU-Pro words at its own margin are <C4 categories>". Every reading
carries the label.

## Support (planning; the parent's declared variance components at the new model counts)

| | SE | DEFF | n_eff | MDE80 | verdict at the prediction |
|---|---|---|---|---|---|
| C1 MMLU-Pro (906,822 pairs) | 0.00114 | 32.7 | 27,732 | 0.00319 | SCOREABLE |
| C2 BBH (432,125 pairs) | 0.00149 | 26.6 | 16,213 | 0.00418 | SCOREABLE |
| C3 MMLU-Pro / BBH | 0.00030 / 0.00044 | 88.9 / 91.5 | 10,204 / 4,724 | 0.00083 / 0.00122 | SCOREABLE |

The realised bootstrap SE is reported. A planning SE that is too small can only turn a word into UNDETERMINED.
*Amended 2026-12-11:* the C3 row now applies to P3-MM vs P1C, with the same declared components and the same values.

## Already known before this registration (pre-observed, not evidence of this test)

- The parent is built but not run: no contrast of it exists, and these predictions are blind to it.
  *Amended 2026-12-11:* the parent has since run; the amendment above was written after its outcome, and PS4's
  restated bands are not blind to it. The other predictions are unchanged.
- 320 of the pool's models were read before on MMLU-Pro (a model-specific gain of about 5e-5 nats per (model, item) on
  sealed items, not supported). BBH's working rows were read before for exploratory tree readouts.
- The roster was chosen from metadata only (names, architecture, size, flags, dates), with no score column read.

## Predictions (a point prediction holds iff its point lies inside its closed band, a word prediction iff the word is as stated, a composite iff every part holds)

- PS1 C1 MMLU-Pro G(P3 vs P1) +0.015 [+0.006, +0.035]; word BETTER at 0.0035 (forecast BETTER 0.75, UNDETERMINED 0.15,
  NO BETTER 0.10).
- PS2 C2 BBH G(P3 vs P1) +0.010 [+0.003, +0.030]; word BETTER at 0.0045 (forecast BETTER 0.55, UNDETERMINED 0.25,
  NO BETTER 0.20).
- PS3 C3 G(P3 vs P1C): MMLU-Pro +0.0003 [−0.0005, +0.0015] and BBH +0.0005 [−0.0005, +0.0020], word NO BETTER on both.
  *Amended 2026-12-11:* read on P3-MM vs P1C; bands and word unchanged.
- PS4 Pooling strength (P3 on T2, median over 50 folds): MMLU-Pro in [64, 1,024]; BBH in [16, 1,024] (infinity outside
  both bands).
  *Amended 2026-12-11:* restated on the moment estimate: MMLU-Pro in [256, 4,096], BBH in [16, 4,096] (infinity outside
  both); the maximum-likelihood median is printed beside, not scored.
- PS5 Pooling: G(P2 vs P1) MMLU-Pro −0.002 [−0.015, +0.008]; BBH −0.004 [−0.020, +0.006].
- PS6 Skill vs topic: G(P4 vs P3) MMLU-Pro −0.003 [−0.012, +0.003] and BBH −0.002 [−0.012, +0.004], word NO BETTER on
  both. G(P4 vs P2) MMLU-Pro +0.004 [−0.006, +0.015]; BBH +0.004 [−0.006, +0.018].
  *Amended 2026-12-11:* not scored (descriptive).
- PS7 IRT: G(P5 vs P1) MMLU-Pro +0.006 [−0.004, +0.020], BBH +0.004 [−0.006, +0.015]; G(P3 vs P5) MMLU-Pro +0.008
  [−0.002, +0.020], BBH +0.005 [−0.005, +0.015].
- PS8 Declared label (MMLU-Pro): G(P1L vs P1) +0.012 [+0.004, +0.030]; G(P3 vs P1L) +0.003 [−0.006, +0.012].
- PS9 S-ROUTE: routing new items through a map built without their text changes G(P3 vs P1) by [−0.003, +0.001] on
  both datasets (repetition 0).
- PS10 More models do not change the words: C4 holds, any parent UNDETERMINED among C1 / C3 is resolved (C1 to BETTER,
  C3 to NO BETTER), and the MMLU-Pro gain differs from the parent's by at most 0.005. One prediction, held iff all three
  parts hold.
  *Amended 2026-12-11:* its C3 part follows C4's boundary rule.
- PS11 Depth (MMLU-Pro): the depth-2 cells carry 0.30 to 0.90 of the full fine-cell gain; depth 4 carries at least as
  much as depth 2.
- PS12 The gain is larger on the non-MMLU-derived MMLU-Pro items than on the rewritten-MMLU ones, by +0.002 to +0.020.

## Falsifiers

- F-1: C1 NO BETTER at δ 0.0035 on MMLU-Pro.
- F-2: C3 BETTER on either dataset: a model-specific profile below the subject predicts new items.
- F-3: C4 fails (a word flips): the parent's word does not carry to 126 models (size and composition are confounded).
- F-4: skill cells BETTER than topic cells on either dataset.
  *Amended 2026-12-11:* no longer a falsifier; the skill-vs-topic word is printed and overturns nothing.

## IM-2, later (rule fixed now)

After S0's outcome, a response-correlation cut is measured on 1,000 MMLU-Pro working items drawn by a registered seed.
The threshold is the 99th percentile of the phi coefficient among model pairs of different keys at matched accuracy
(difference < 0.02). Among the 126, pairs above it are processed in descending phi, and the later-submitted model of each
is dropped. The effective number of models (participation ratio) is reported. It changes no S0 number. Predictions:
threshold in [0.35, 0.65]; 2 to 20 of the 126 dropped. Falsifier: 32 or more dropped.

## What it does not show

- A model-count effect separated from roster composition.
- Independence of the 126 (the rule is a proxy; the pool was score-floored), fresh or content-closed items, other
  harnesses, MATH, or MMLU pre-training contamination.
- Novelty (prior art is not cited from memory and must be checked before any claim), a causal reading of a cell, or
  that the fixed sizes are optimal.

## Roster (126 MMLU-Pro models; BBH uses 125)

1. 01-ai/Yi-1.5-34B-Chat
2. 01-ai/Yi-1.5-9B-Chat
3. 01-ai/Yi-6B-Chat
4. CausalLM/14B
5. CausalLM/preview-1-hf
6. CohereForAI/aya-23-35B
7. CohereForAI/aya-23-8B
8. CohereForAI/aya-expanse-32b
9. CohereForAI/c4ai-command-r-plus
10. CohereForAI/c4ai-command-r7b-12-2024
11. Deci/DeciLM-7B-instruct
12. HuggingFaceH4/zephyr-7b-gemma-v0.1
13. HuggingFaceH4/zephyr-orpo-141b-A35b-v0.1 (MMLU-Pro only: excluded from BBH by the earlier BBH census)
14. HuggingFaceTB/SmolLM2-1.7B-Instruct
15. LLM360/K2-Chat
16. NousResearch/Nous-Hermes-2-Mixtral-8x7B-SFT
17. NousResearch/Nous-Hermes-2-SOLAR-10.7B
18. NousResearch/Yarn-Solar-10b-32k
19. Open-Orca/Mistral-7B-OpenOrca
20. Qwen/Qwen1.5-0.5B-Chat
21. Qwen/Qwen1.5-1.8B-Chat
22. Qwen/Qwen1.5-110B-Chat
23. Qwen/Qwen1.5-14B-Chat
24. Qwen/Qwen1.5-32B-Chat
25. Qwen/Qwen1.5-4B-Chat
26. Qwen/Qwen1.5-7B-Chat
27. Qwen/Qwen1.5-MoE-A2.7B-Chat
28. Qwen/Qwen2-0.5B-Instruct
29. Qwen/Qwen2-1.5B-Instruct
30. Qwen/Qwen2-57B-A14B-Instruct
31. Qwen/Qwen2-72B-Instruct
32. Qwen/Qwen2-7B-Instruct
33. Qwen/Qwen2-VL-72B-Instruct
34. Qwen/Qwen2-VL-7B-Instruct
35. Qwen/Qwen2.5-14B-Instruct
36. Qwen/Qwen2.5-32B-Instruct
37. Qwen/Qwen2.5-3B
38. Qwen/Qwen2.5-3B-Instruct
39. Qwen/Qwen2.5-Math-7B-Instruct
40. TencentARC/LLaMA-Pro-8B-Instruct
41. TencentARC/MetaMath-Mistral-Pro
42. abacusai/Liberated-Qwen1.5-14B
43. abacusai/Smaug-72B-v0.1
44. ai21labs/Jamba-v0.1
45. allenai/Llama-3.1-Tulu-3-70B-DPO
46. allenai/OLMo-2-1124-7B-Instruct
47. allenai/OLMo-7B-Instruct-hf
48. allenai/OLMoE-1B-7B-0924-Instruct
49. bigcode/starcoder2-15b
50. bigcode/starcoder2-3b
51. bigcode/starcoder2-7b
52. cognitivecomputations/Dolphin3.0-R1-Mistral-24B
53. cognitivecomputations/dolphin-2.9-llama3-8b
54. cognitivecomputations/dolphin-2.9.2-Phi-3-Medium
55. cognitivecomputations/dolphin-2.9.2-Phi-3-Medium-abliterated
56. cognitivecomputations/dolphin-2.9.2-qwen2-72b
57. cognitivecomputations/dolphin-2.9.3-Yi-1.5-34B-32k
58. cognitivecomputations/dolphin-2.9.4-gemma2-2b
59. databricks/dolly-v1-6b
60. deepseek-ai/deepseek-llm-67b-chat
61. deepseek-ai/deepseek-llm-7b-chat
62. deepseek-ai/deepseek-moe-16b-chat
63. google/flan-t5-base
64. google/flan-t5-large
65. google/flan-t5-small
66. google/flan-t5-xl
67. google/flan-t5-xxl
68. google/flan-ul2
69. google/gemma-1.1-2b-it
70. google/gemma-2-27b-it
71. google/gemma-2-2b
72. google/gemma-2-9b-it
73. google/recurrentgemma-2b-it
74. google/recurrentgemma-9b-it
75. ibm-granite/granite-3.0-1b-a400m-instruct
76. ibm-granite/granite-3.0-2b-instruct
77. ibm-granite/granite-3.0-3b-a800m-instruct
78. ibm-granite/granite-3.0-8b-instruct
79. ibm-granite/granite-3.1-1b-a400m-instruct
80. ibm-granite/granite-3.1-2b-instruct
81. ibm-granite/granite-3.1-3b-a800m-instruct
82. ibm-granite/granite-7b-instruct
83. ibm/PowerLM-3b
84. ibm/merlinite-7b
85. internlm/internlm2-1_8b
86. internlm/internlm2-chat-1_8b
87. internlm/internlm2_5-20b-chat
88. internlm/internlm2_5-7b-chat
89. kyutai/helium-1-preview-2b
90. meta-llama/Llama-2-13b-chat-hf
91. meta-llama/Llama-2-70b-chat-hf
92. meta-llama/Llama-3.2-1B-Instruct
93. meta-llama/Llama-3.2-3B-Instruct
94. meta-llama/Meta-Llama-3-70B-Instruct
95. microsoft/Phi-3-medium-4k-instruct
96. microsoft/Phi-3-mini-4k-instruct
97. microsoft/Phi-3.5-MoE-instruct
98. microsoft/phi-1_5
99. microsoft/phi-2
100. microsoft/phi-4
101. mistralai/Codestral-22B-v0.1
102. mistralai/Ministral-8B-Instruct-2410
103. mistralai/Mistral-Large-Instruct-2411
104. mistralai/Mistral-Nemo-Base-2407
105. mistralai/Mistral-Nemo-Instruct-2407
106. mistralai/Mistral-Small-Instruct-2409
107. mosaicml/mpt-7b
108. nvidia/Hymba-1.5B-Instruct
109. nvidia/Llama-3.1-Minitron-4B-Depth-Base
110. nvidia/Minitron-8B-Base
111. nvidia/Mistral-NeMo-Minitron-8B-Base
112. nvidia/Mistral-NeMo-Minitron-8B-Instruct
113. nvidia/Nemotron-Mini-4B-Instruct
114. rhymes-ai/Aria
115. speakleash/Bielik-11B-v2.0-Instruct
116. stabilityai/stablelm-2-12b-chat
117. stabilityai/stablelm-2-1_6b-chat
118. stabilityai/stablelm-zephyr-3b
119. tiiuae/Falcon3-10B-Instruct
120. tiiuae/Falcon3-7B-Instruct
121. tiiuae/Falcon3-Mamba-7B-Instruct
122. tiiuae/falcon-11B
123. tiiuae/falcon-40b-instruct
124. tiiuae/falcon-mamba-7b
125. togethercomputer/RedPajama-INCITE-7B-Instruct
126. upstage/solar-pro-preview-instruct
