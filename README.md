# LongHealth · Full and stage-specific attention interventions

Paired numerical outcomes on the 24,576-token document-prefix condition and a matched length extension using Qwen3 dense models. This is a separate release from the main branch. The source benchmark is [LongHealth](https://github.com/kbressem/LongHealth). Only the files under **Included measurements** below have been published in this revision.

The main full-stage interventions run throughout the clinical prefix and question. Matched switch tables isolate the two stages. The generation pilot separately tests the token-by-token decoder. The main experiment scores choices directly and has no generative reasoning phase. No model files, inputs, outputs, token sequences, individual answers or links to case identifiers are included. Cluster and item identifiers are independent random 80-bit codes. They pair conditions within files. The main, stage-switch, thinking and native audit tables share random codes for matched items. The legacy and both crossover tables each use separate random identifiers. NLL uses natural logarithms.

## Full-stage panel

The 20 target records have 20 questions each. Seven questions have repeated answer strings and are excluded, leaving 79 calibration questions from four target records (cal = 1) and 314 evaluation questions from 16 other target records (cal = 0). Documents may recur as distractors. The split separates target records and does not imply completely independent text. Models without the Base suffix are post-trained. The projected readout uses FP32 output weights for the individual A–E letters on BF16 hidden states. A change is relative to the Softmax prediction on the same question. Margin is the logit for the correct option minus the largest competing option logit.

The single unmodified condition uses heads = 0, arm = 0. For all other conditions, heads = 1 means all heads, 2 means the easiest fifth to approximate, and 3 means the hardest fifth. The ranking uses fixed order-16 similarity on the 12K calibration set from the [earlier measurements](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111/metrics). Masks remain fixed across arms. Unselected heads stay at Softmax.

Let z be the native scaled attention score before centering. Each row of eligible keys is normalized after the specified change. The fallback for empty support is uniform over the allowed keys.

| Arm | Unnormalized contribution |
|---:|---|
| 1 | exp(z) for z > 0 and zero elsewhere |
| 2 | positive part of exp(z) − 1 |
| 3–6 | positive part of exp(z) minus its Taylor sum at zero through orders 2, 4, 6 and 8, respectively |
| 7 | exp(z / 0.8) |
| 8 | exp(z) times the positive part of 1 − exp(−0.14839664 z) |
| 9 | exp(z) for z > 0 and exp(−2) elsewhere |
| 10 | exp(z) for z > −2 and zero elsewhere |
| 11 | exp(max(z, −2)) |
| 12 | positive part of exp(z) − exp(−2) |
| 13 | exp(max(z, 0)) |

The three equally sized search menus cross each of the three masks with four arms. The Taylor menu uses 3–6, the simple menu uses 1, 2, 7, 8, and the negative-score menu uses 9–12. For each model and menu maximize calibration accuracy, then minimize mean calibration NLL rounded to six places, then use ascending heads and arm. Report evaluation scores only after selection. A fixed all-head comparison is separate. Reusing this test panel makes these exploratory comparisons.

## Legacy reproduction and crossover

Both tables use 1.7B-Base with all heads modified. Readout 0 combines the probability of each bare letter and its leading-space form. Readout 1 uses bare letters. The legacy output head computes the full vocabulary in BF16. The flags legacy_cal and main_cal refer to different historical calibration sets. They are disjoint. Duplicate indicates repeated option text. These checks retain the original target for exact comparability.

* legacy_recheck uses the first ten questions per case. Arms 0–6 are Softmax, positive-only, H0, H2, H4, H6 and H8. Changed indicates a different prediction from Softmax. Readout_changed compares the two readouts.
* cross_recheck uses all 20 questions per case. Last flags the second ten. Prefix, template and readout each use 0 for the historical version and 1 for its replacement. Prefix 0 uses the historical mixed records. Prefix 1 puts the full target at the end. Template changes the question and instructions. Arms 0 and 1 are Softmax and H4. Valid_hit accepts equivalent duplicate answers. Sorted_hit and fp32_hit audit the fully updated cell with all 20 questions sorted by length and with the alternative FP32 letter projection. They use −1 outside that cell. This factorial separates template, context and scoring effects for matched items. It is distinct from the main evaluation.

## Short thinking pilot

Only post-trained Qwen3-1.7B. Two nonduplicate questions were sampled per held-out target record, one from each half, using seed 20261220. Greedy decoding uses the native chat template. Thinking off uses its empty reasoning block. Thinking on uses an explicit opening tag, at most 128 reasoning tokens and a standardized closing tag at the first natural closure, EOS or cap. The final budget is 16 tokens including any optional answer cue and EOS. Capped and eos_early separately mark forced stops. No reasoning text is saved.

Arms 0–5 are Softmax, all H4, all positive-only, all H0, easy-fifth H4 and hard-fifth H4. Strict scoring requires exactly one stripped capital letter followed by EOS within budget. Choice measures the top bare letter at the answer boundary even when text is not in this format. Merged pools the two allowed letter spellings. Mass_nats is the negative log of their total full-vocabulary mass. The additional cue diagnostic forces the same assistant prefix “Answer:” in both conditions on a copy of the same state, using the remaining final budget. This is a prompt-format sensitivity check added after the initial Softmax results. Replay fields recalculate final choices by processing the accepted trajectory through the batched question pass. Match flags compare bare choices against incremental decoding. The native_check file is a separate Softmax audit using the unmodified Transformers model and PyTorch SDPA without batching. Its codes match think_formats. These exploratory scores are separate from direct main-panel readouts.

The decoder is a BF16 implementation and its generated trajectory is not expected to be bit-identical to a different execution path. A one-pair 24K check across six arms and three boundaries agreed on 36 of 36 top tokens and 36 of 36 A–E choices with a teacher-forced full pass. In a synthetic test repeating one token 128 times, two of the six arms exceeded the 0.25 full-vocabulary total variation tolerance after forced closure. For those two arms, repeating the same comparison with a varied sequence reduced the maximum distance from 0.478 and 0.525 to 0.020 and 0.016. At identical Q, K and V, the final attention decoder matched the full BF16 attention kernel exactly in these four checks. This does not make long generated scores precision independent. The separate native audit and replay columns expose that sensitivity.

## Stage assignment

Each switch table uses the same 314 held-out questions as its full counterpart. The codes for heads and arm are unchanged. The clinical prefix and each question are separately encoded. Stage 0 uses Softmax for both. Stage 1 edits only the question including answer readout (Q). Stage 2 edits only the clinical prefix and reuses its KV cache with ordinary Softmax on the question (P). Stage 3 edits both stages (F). Change is relative to stage 0 on the same question. Some SM and F passes were shared with the main grid, others re-evaluated. These contrasts are paired within checkpoint, not independent replication. For each row of accuracy estimates the interaction is F minus Q minus P plus SM.

H4 was evaluated at all three head scopes. A fourth setting was included when selection among the 12 full-stage H candidates using the 79 calibration items yielded a distinct setting. Both versions of 0.6B and 1.7B also include all-head positive-only and H0. No procedure selects a stage using the evaluation labels. This additional experiment was requested after inspecting preliminary full-stage scores. It is exploratory.

The phase_cross table reruns the 1.7B-Base protocol comparison within one GPU family. It includes all eight combinations of prefix, template and output readout from cross_recheck with stages 0–3 defined above, always using all-head H4 where enabled. Each target record has two blocks of ten questions. The first block recreates the 200 historical items, including repeated options for comparability. Labels use the original historical answer throughout. All four stages in one cell are compared within this run. These rows cannot be joined directly to the main or prior crossover tables.

The separate decode_switch table uses post-trained 1.7B on the same 32-item chat sample with the same reasoning and final budgets. It reruns all paired conditions on a single GPU family. Arm 0 is unmodified Softmax. Pairs 1/2, 3/4 and 5/6 respectively apply H4 to all, easy and hard heads. Odd arms apply the intervention throughout. Even arms switch to Softmax immediately after the full input prompt, including the question and chat template. The first generated token is always read from the final prefill logits. The cache is kept, and the switch affects subsequent updates including any standardized close or answer cue. With thinking disabled, unprompted first-letter scores must therefore agree within each pair. The other columns use the same definitions as the short thinking pilot.

## Additional four-model length panel

The length_switch table adds the same four stage assignments at document lengths 4096, 12288, 16384 and 30000. Use the matching rows of switch_small for 24576. Base and post-trained versions of 0.6B and 1.7B were rerun with arms 1, 2 and 4 on all heads, plus unmodified Softmax. The additional lengths use the same 314 evaluation items. Suffix tokens, target answers, choice sets, question identities, target cluster and duplicate flags were checked across lengths. Only new numerical outcomes are in length_switch. No identifiers refer to outside sources.

The length comparison was added after inspecting the stage pattern at 24K. It is exploratory. The 4K crop can remove evidence, from the nominal 12K window onward the target record remains intact at the end, and preceding space can contain other records. A full target can exceed the nominal budget. Length is not an isolated causal variable.

## Numerical interpretation

A matching change flag concerns the selected option, while a change in hit concerns only correctness. All stage tables use the same per-item SM reference within their own runs. Shared clinical-prefix caches are reused only across identical prefill conditions. The historical crossover and the later four-stage crossover use different batches of measurements on different hardware. The former thinking pilot and the decode-switch panel likewise have separate within-run controls. They must not be pooled as additional questions or treated as independent samples.

## Included measurements

* [cross_recheck](metrics/cross_recheck.csv.gz) contains 6,400 rows.
* [decode_switch](metrics/decode_switch.csv.gz) contains 448 rows.
* [full_eight](metrics/full_eight.csv.gz) contains 31,440 rows.
* [full_fourteen](metrics/full_fourteen.csv.gz) contains 31,440 rows.
* [full_large](metrics/full_large.csv.gz) contains 15,720 rows.
* [full_small](metrics/full_small.csv.gz) contains 94,320 rows.
* [legacy_recheck](metrics/legacy_recheck.csv.gz) contains 2,800 rows.
* [length_switch](metrics/length_switch.csv.gz) contains 50,240 rows.
* [native_check](metrics/native_check.csv.gz) contains 64 rows.
* [phase_cross](metrics/phase_cross.csv.gz) contains 12,800 rows.
* [switch_eight](metrics/switch_eight.csv.gz) contains 7,222 rows.
* [switch_fourteen](metrics/switch_fourteen.csv.gz) contains 6,280 rows.
* [switch_large](metrics/switch_large.csv.gz) contains 4,082 rows.
* [switch_small](metrics/switch_small.csv.gz) contains 31,086 rows.
* [think_formats](metrics/think_formats.csv.gz) contains 384 rows.
