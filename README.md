# Paired attention experiments | Qwen3

These tables contain de-identified per-item numerical outcomes and aggregate attention diagnostics from evaluation experiments. They contain no example text, source IDs, answer keys, choice selections, generated text, model weights, checkpoints or access material. Files are UTF-8 CSV compressed with gzip. Each study uses its own eligible population. The tables are intended for paired analyses. The head_profile and geometry_probe tables average many rows and cannot be counted as independent questions. Never count a repeat in another study, budget, turn, head, readout, model or kernel as a new question.

Link item and cluster only within each documented study scope. Benchmark example aliases are keyed 80-bit pseudonyms. No private correspondence table is published. The synthetic registry studies instead use deterministic 80-bit codes from the generator, with no links to benchmark examples. Use cluster codes for paired cluster resampling. Blank entries are unavailable or inapplicable. Binary hits take values 0 or 1. Losses are in nats. In the basic multiple-choice tables NLL conditions on the choices and margin is the best correct logit less the best incorrect logit. Other tables document their own denominators, including per-token losses, a full vocabulary, or the registry value set. A positive margin favors correctness. Each model string gives the Qwen3 size and optional Base suffix. No claim of official leaderboard comparability is intended.

### Checking this archive

Work in the root of the exact commit on a system authorized to store the tables, or verify the archive as a stream with the companion checker. No GitHub credentials are needed for a public snapshot. Run `sha256sum -c SHA256SUMS` on Linux or `shasum -a 256 -c SHA256SUMS` on macOS. To pin a release independently, compare the SHA-256 digest of SHA256SUMS itself to the value reported alongside that commit. Read the compressed tables directly with a gzip-aware CSV reader. Treat item and cluster as strings even when all characters happen to be digits.

These are repeated observations on public benchmarks. Pseudonyms permit linkage across settings. Numerical covariates may also permit linkage to the public benchmarks. The archive contains no clinical narratives. These evaluation results provide no basis for patient care.

### Reading panels

The table suffix gives the task. The lh panel contains LongHealth, lh_type varies the source of distractors, qnative contains full QuALITY dev articles longer than 4096 model tokens, and lbv2 contains complete LongBench v2 items that fit the 31,000-token cap. Quality and race are separate distractor-augmented evaluations, key tests synthetic retrieval and depth tests directed link following. Native length buckets contain different items. A nominal 12K LongHealth target is allowed to overrun the prefix budget to keep the patient's full record. A 4K crop can remove evidence. Current LongHealth uses 4 calibration and 16 evaluation patients. For main accuracy use split 2 on lh and lh_type, study 0 and duplicate 0. Use all study 1 rows for comparisons with the exploratory legacy panel. The old and current prompts and question populations differ.

* Study codes are 0 = long, 1 = legacy, 2 = legacy_plain, 3 = replica, 4 = gates, 5 = robust, 6 = hardorder, 7 = position, 8 = hf_replay, 9 = hardlayout, 10 = dose. The legacy panel merges bare and leading-space choice token probabilities. Legacy_plain re-scores the same forward pass using only bare letters. Replica provides independently run complete native panels, including full interventions. Gates contains additional shape, shift and mask controls. Robust reruns the 24K comparison with head masks derived from the four calibration cases after removing all distractor notes. Hardorder measures the order sweep for the hardest fifth of heads at 4K, 12K, 16K, 24K and 30K, with repeated easy and hard H4 controls. Position moves the complete target block in a 24K LongHealth context to the front or an intermediate document boundary using the same token multiset. For the unchanged late target use study 0 at 24K. HF_replay independently re-evaluates 320 held-out 24K items with the native model, SDPA and a separate FP32 regularized-gamma implementation for selected heads. Match each study to its own SM and never pool copies.
* Split codes are 0 = external, 1 = cal, 2 = hold. Condition codes are 0 = default, 1 = innocuous, 2 = confusable, 3 = clinical, 4 = nonclinical, 5 = front, 6 = middle.
* Study 9 (hardlayout) uses the 24,576-token LongHealth panel on five post-trained models from 0.6B through 14B and on 0.6B-Base and 1.7B-Base. Each checkpoint has one shared SM and 19 edits at each of the query and full stages. Hard is the global bottom fifth by 12K calibration-prefix sim16. Reverse takes the highest similarities in each layer using exactly the number of hard heads in that layer. The two masks can overlap. Hr0 through hr4 use the same layer counts with random selections at seeds 19402026 through 19402030. These random masks differ from rand0 through rand4, which match easy counts. The hard and reverse selectors each have cut, H0, H2, H4, H6, H8 and T80. Each random selector has H4 only.
* For the hardlayout comparison retain split 2 and duplicate 0 within study 9. Subtract this study's SM, reverse H4, the per-question arithmetic mean of the five random H4 scores, and hard T80 from hard H4, separately for each model and stage. Average the five accuracy indicators and the five NLLs before subtraction. Resample whole patients. For each endpoint form a 40-comparison simultaneous family for the five post-trained models and a separate family of 16 contrasts for the two Base checkpoints. The evaluations reuse patients, so the two families can be statistically dependent. The randomized reference conditions on these five fixed masks.
* Stage codes are 0 = sm, 1 = query, 2 = full. SM is the shared baseline. Query reuses the unmodified prefix cache. Full also changes prefix attention.
* Study 10 (dose) has a separate SM and 12 edits at each stage on the same 24,576-token LongHealth design for the five post-trained models. Both hard and reverse use the study 9 layer allocation. Mix25, mix50, mix75 and H4 use fractions 0.25, 0.50, 0.75 and 1 of normalized H4 attention, with the remaining fraction assigned to ordinary softmax. Apply this mixture on the same input to the selected heads before later computations.
* Eqhalf and eqmax match total perturbation in each layer on the four calibration prefixes. For each mask g sum the per-head calibration mean TV between normalized H4 and softmax over its selected heads in that layer to obtain T_g. Its H4 fraction is r times min(T_hard,T_reverse) divided by T_g, or zero when T_g is zero. Use r of 0.5 for eqhalf and 1 for eqmax. Equality refers to calibration totals. The realized TV on a held prompt may differ.
* In study 10 retain split 2 and duplicate 0 and compare hard eqhalf with SM and reverse eqhalf, then hard eqmax with SM and reverse eqmax. These four contrasts across five models and two stages form 40 comparisons per endpoint. Analyze accuracy and NLL in separate simultaneous families. Keep each study's SM baseline separate even when the treatment name is repeated.
* Heads codes are 0 = sm, 1 = all, 2 = easy, 3 = hard, 4 = layer_hard, 5 = rand0, 6 = rand1, 7 = rand2, 8 = rand3, 9 = rand4, 10 = pos_easy, 11 = pos_hard, 12 = easy5, 13 = easy10, 14 = easy40, 15 = layer_neg, 16 = layer_pos, 17 = layer_entropy, 18 = layer_near, 19 = layer_far, 20 = layer_peak, 21 = layer_auc, 22 = small_neg, 23 = large_neg, 24 = near, 25 = far, 26 = bin0, 27 = bin1, 28 = bin2, 29 = bin3, 30 = bin4, 31 = within0, 32 = within1, 33 = within2, 34 = within3, 35 = within4, 36 = reverse, 37 = hr0, 38 = hr1, 39 = hr2, 40 = hr3, 41 = hr4. Easy and hard are the top and bottom fifth by raw 16th-order similarity on calibration prefixes. Other groups include random controls, alternative rankings, different budgets and fifths.
* Kernel codes are 0 = sm, 1 = cut, 2 = h0, 3 = h2, 4 = h4, 5 = h6, 6 = h8, 7 = t80, 8 = smooth, 9 = sig, 10 = hill, 11 = plus2, 12 = minus2, 13 = plus4, 14 = minus4, 15 = h0mid, 16 = h2mid, 17 = midcut, 18 = mix25, 19 = mix50, 20 = mix75, 21 = eqhalf, 22 = eqmax. H followed by p denotes the renormalized positive part of exp minus its degree-p Taylor polynomial at zero. Cut keeps exact exponentials above zero. When the selected rule leaves no positive score, cut and H kernels fall back to uniform attention over valid keys. T80 uses temperature 0.8. Plus and minus shift logits before H4. The remaining controls change the gate shape or threshold.
* Bucket records the nominal design length, not the exact number of tokens. Duplicate marks repeated alternatives, retained indicates evidence retention when checked, hard is a source difficulty flag, and hops is the controlled synthetic depth. Changed indicates any change in selected option from the same study's SM. Only binary indicators, aggregate scores and treatment codes are released.

### Head and evidence diagnostics

In single_head, one suffix head at a time receives H4. Layer and head are zero based. Deltas are intervention minus matching SM. Flip indicates a change of selected option. All observations for a given item refer to the same model input. In evidence, quantities are head-group averages on questions with usable document annotations. SM and H4 denote reference and frozen-score reweighting. NS drops the first four keys. Null indicates the same patient's other eligible question annotations. Document overlap is a proxy. It is not a causal retrieval test.

### Readout decomposition

In readout_factor the study code is 0 for reconstructed legacy LongHealth, 1 for LongHealth at 24K and 2 for native QuALITY. Readout 0 uses bare tokens, 1 combines bare and spaced forms. Mode codes are 0 SM, 1 easy H4, 2 hard H4, 3 all H4, 4 easy T80, 5 easy cut. All scores use a complete cyclic rotation panel per item. Position combines letter and placement. Content is the mean centered logit of each option over its positions. Interaction is the remaining term. Contributions are exact Shapley allocations of the change in turn-averaged endpoints across these three readout components. Hybrid bit 1 swaps position, bit 2 content and bit 4 interaction from SM to the indicated intervention. Otherdoc subtracts the arm's unlabeled mean centered score from the other documents at the original turn. This is a transductive analysis, not a deployment estimate.

### Option rotations and prompt crossover

Both tables contain paired full-inference measurements. Each cluster and item
has a keyed pseudonym shared with the matching reading panel. Use study and
model when joining repeated measurements. Only complete intervention arms
with a complete softmax comparison are included.

The mode codes are 0 for softmax, 1 for easy-head H4, 2 for hard-head H4,
3 for all-head H4, 4 for all-head negative masking, 5 for easy-head negative
masking, 6 for easy-head T80 and 7 for legacy easy-head H4 in the crossover.
In the rotation table the easy and hard masks follow the study's own calibration.
Readout 0 scores bare letters. Readout 1 combines the probabilities of bare
and leading-space letter tokens, counting identical token IDs once.

In `rotation`, study 0 denotes legacy LongHealth 24K, 1 denotes current
LongHealth 24K and 2 denotes native QuALITY. Turn 0 is the original order.
Turn t shifts every option right by t places modulo five for LongHealth and
four for QuALITY. The same eligibility filter applies to every turn.
One row represents one item, mode, model, study, turn and readout. Average
turns within item before comparing interventions. The pooled metrics score
mean probabilities after mapping each turn back to its original option order.
Stable is one when every turn selects the same original option. Agreement
is the fraction of unordered turn pairs selecting the same original option.
Fixed_letter is one when all turns select the same displayed letter. These
item-level measurements repeat on every turn. Use only one turn for them.

In `prompt_cross`, one row represents one item, mode, model, context,
question template and readout. Context 0 uses the mixed legacy documents,
1 stably moves the same patient's documents to the end and 2 uses the
current labeled context. Template 0 uses the legacy wording and 1 the
current wording. All variants use the same single-answer rule. The valid_
columns additionally score the current accepted-answer set.

Hit is binary correctness. NLL is negative log probability of the accepted
set in natural units. Margin is the best accepted log probability minus
the best remaining log probability. No answer keys, letter selections,
option probabilities, source ordinals or source text are exported.

### Native reading probes

The qnative_probe and lbv2_probe tables contain one row per distinct-option question and model on the intact-document four-choice subsets. Keyed item and cluster codes match the corresponding native reading tables. The same question belongs to just one input-length bucket. Do not count different buckets as repeated measurements.

The hard indicator is one for the dataset-defined difficult questions. Hit, nll and margin describe the frozen softmax probe (correctness, choice-set negative log likelihood in nats and correct minus best alternative logit). Join experimental H4 effects to the softmax control from the same intervention run. Independent probe and intervention baselines can differ numerically.

Stem averages up to the final eight tokens before the options. Query averages the last eight tokens after the options. All averages over all heads. Easy and hard identify the top and bottom fit quintiles selected on independent LongHealth calibration articles. Head groups are distinct from question difficulty.

Sim16 is one minus total variation between normalised order-16 Taylor weights and softmax. Psim16 retains exact nonpositive exponentials. Neg is minus the minimum scaled attention logit. H4tv measures total variation between the positive fourth-order residual and softmax. No question lengths, answer labels, selected answers, text or original identifiers are released. Length-adjusted analyses use private covariates on the experiment host.

### Reasoning and attention diagnostics

Each row represents one question and one Qwen3 model size. The keyed item token is shared across the GSM8K tables and models. MATH-500 uses a separate namespace. Each question is the resampling unit. Rows are sorted by opaque token within a model. No prompts, reference labels, predictions, token sequences or original identifiers are included.

* **gsm8k_greedy** has 1,319 rows per complete model. Columns use arm, seed, prompt budget and metric. Frozen fsm and fh4 run once at s0. LoRA ss, sh, hs and hh run at s0, s1 and s2. The first letter is the training attention and the second the inference attention. S denotes softmax and H denotes H4 on the calibrated easy-fit head subset. Short48 and short512 score the same short-answer trajectory. Cot512 uses a separate stepwise prompt.
* **gsm8k_sampled** has 1,319 rows per complete model. It includes frozen fsm and fh4 at s0 plus LoRA ss and hh at s0, s1 and s2. The original HF sampling settings apply to short48 and cot512. This sensitivity analysis is separate from greedy generation.
* For both preceding tables correct, strict_correct, parsed, truncated and prompt_over_cap are binary. Generated_tokens is the output length excluding EOS.
* **gsm8k_think** has 256 rows per complete model. Arms sm, easy_h4, hard_h4 and easy_cut are scored on prefixes of 256, 512, 1024, 2048 and 4096 tokens of the same native thinking trajectory per arm. Generated and thinking count tokens. A blank thinking count means no opening marker was observed. Binary fields describe correctness, parsing, final-answer availability and completion.
* **math500_probe** has 500 rows per complete model. Prompt measures the end of the problem. Ref and neutral prefixes of 32, 128 and 256 tokens are measured at the natural final token and at an appended common newline (nl). Missing prefix cells mean the item was ineligible. Sim and psim followed by the polynomial order give 1 minus total variation, with psim retaining exact nonpositive exponentials. Neg is minus the minimum attention score, max its maximum, range the difference, negmass nonpositive softmax mass, posfrac the positive fraction, tophit the largest probability, entropy in nats, fallback the fraction with no positive score, h4tv the H4 distance and frac90_16 the fraction reaching 0.90 similarity at order 16. Values average over layers and heads.

### reading_lora

Each row pairs Softmax (sm) and easy-head H4 (h4) inference for a single item under one training condition. Study 0 = QuALITY long articles, 1 = LongHealth at 24,576 tokens, 2 = LongBench v2 in the supported context window. Training 0 = frozen (seed 0 only), 1 = Softmax LoRA, 2 = H4 LoRA. Both adapters use the same ordered 1,024 RACE-high training examples and matching initializations at seeds 0, 1 and 2. Inference changes both document and question attention. Hit is binary, nll is candidate-normalized negative log probability in nats, margin is the best accepted score minus the best rejected score. The primary analysis retains calibration = 0 and duplicate = 0. Calibration marks target patients used for head selection. Duplicate marks questions with repeated options. Item and cluster pseudonyms match the corresponding reading tables. Pair conditions within question and seed, average the three paired seed contrasts within each question, then bootstrap whole target patients or articles. Frozen rows are shared baselines. They are observed once. Intervals are conditional on these three initializations and this single training set. These are transfer evaluations on the specified subsets, without a rotation control in this panel.

### Frozen attention geometry

geometry_probe has 960 patient summaries. Each of the five non-Base checkpoints has 192 records, one per held-out patient, nominal prefix budget and head group. The 16 opaque cluster keys match the LongHealth held-out targets. The item column is a separate one-to-one patient alias used only here, never a question identifier. Heads 1, 2 and 3 denote all heads, the high-similarity fifth and the low-similarity fifth. Three fixed questions and the final eight valid query positions contribute equally within each patient. Use paired patient means across all conditions. These are frozen observations and hypothetical projections, not new answer scores.

Tail prefixes raw, mean, min and max indicate subtraction of zero, the row mean, minimum and maximum before the degree-16 expansion. Reported TV, n and delta compare exact softmax with the separately normalized polynomial on all, strictly negative or nonnegative scores respectively. The complementary side stays exact. W is negative polynomial excess divided by total polynomial mass, m is the exact probability on negative scores, wm is the mean rowwise product, and upper is the mean of w + (1-w) delta. Use w minus wm for the event lower bound. Negative and positive allocations are (n+tv-delta)/2 and (delta+tv-n)/2. Compute a share as a ratio of averages. Do not multiply patient-average w and m.

Sup columns use all eligible keys, the last 4096, the common suffix, or nested uniform samples of 4096 and 12288. Neg is minus the minimum, gap is mean minus minimum, std is population spread and mass is retained native softmax probability. TV and PTV use all scores or only nonnegative scores for Taylor approximation. CTV and CPTV first subtract the mean. H4TV compares the clipped fourth-order exponential residual with softmax. All TV values are fractions, computed with normalization on the stated support. Uniform expected neg and gap integrate the random minimum rank without replacement with a bounded rank-tail approximation. Other uniform columns use a single seeded sample per query row.

Phase columns exist only at 12288 and 30000. A source window spans 2048 relative distances. Starts are 0, 4096 and 8192, with 16384 and 24576 added at 30000. Near and far average across available sources after moving the start to 0 or 24576. Near3 and far3 restrict these averages to the three shared sources. Native3 uses those sources at their actual positions. Safe4 and safe24 exclude the source at zero and use simulated starts 4096 and 24576. These columns are window averages. The downward displacement D is near mean minus far mean. The far-minus-near change in neg equals D plus the change in gap.

At 30000 only, d columns report D for native cached vectors, learned-gain reconstruction, query/key/both equalization of frequency-pair RMS, full coordinate flattening on both/query/key sides, all-unit gains, and both sides divided by layer RMS. Band columns give signed contributions to native D summed over consecutive blocks of eight frequency pairs. Argmin_switch measures the fraction of changed minima. Held4_abs sums absolute held-patient contributions of the four pairs selected on the other 15 patients by absolute mean signed contribution. Divide its patient sum by the sum of total_abs, the absolute contributions of all pairs. These scalars reproduce the point estimate but cannot refit the ranking within bootstrap draws. Empty cells denote absent protocols. No question stream, activation, frequency vector, learned parameter, exact measured length or per-head array is included.

### Calibration and held-out head profiles

In head_profile, item identifies one query head within a model and is shared across all 11 rows for that head. Layer and head are zero-based. Split 1 is the average of four calibration cases at the 12,288-token prefix budget, site 0 only. Split 2 averages 16 held-out cases at five nominal prefix budgets (bucket), at site 0 for the prefix and site 1 for question suffixes. Site 0 averages the eight causal query positions ending at each quarter of the actual prefix. Site 1 averages the last eight positions of questions 1, 10 and 20 in source order. The 24K question profile therefore averages 384 rows per head. These are equally weighted case means. This table cannot reconstruct patient-level uncertainty.

Sim followed by degree is one minus total variation between softmax and normalized Maclaurin weights. Psim uses exact exponentials at all nonpositive scores. The degree grid is 0, 2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 40, 48, 64, 80, 96 and 128. Neg, max and range are the average negative minimum, maximum and span of the valid scaled attention scores. Entropy is in nats. Negmass is softmax mass at nonpositive scores, posfrac the fraction of strictly positive scores, tophit the largest softmax probability, fallback the share of rows without a positive score and h4tv the total variation between softmax and positive H4 on the same scores.

Easy and hard mark the highest and lowest fifths by calibration sim16. Both masks use independent stable sorts in layer-major order. Sim16_rank is the zero-based descending calibration order, including stable tie breaking. Use the released flags for membership. Most measurements are rounded to seven decimal places. Sim16 uses nine significant digits so its FP32 means and ties can be reconstructed. For the paper, use split 2, bucket 24576 and site 1. Correlate with split 1 across heads. For the centered comparison, subtract each layer's mean similarity separately in each panel before ranking globally. No activation tensors, learned weights, individual attention distributions, question identifiers, patient identifiers or model outputs are released.

### Frequency-pair interventions

The gain_response table contains one row per item, model, nominal prefix length and arm. The LongHealth item and cluster codes match reading_lh. Split 2 contains the held targets and split 1 the four calibration targets. Restrict to split 2 and duplicate 0 for the main 314 questions. Each complete model x length has 4,000 rows before exclusions. Repeated questions across lengths and interventions stay paired. Cluster at the target patient.

Arms 0 through 9 are SM, frozen easy-head H4, K25, Q25, random K25, random Q25, K25 plus H4, Q25 plus H4, K100, Q100. K or Q indicates the side of attention whose 64 split-half gain pairs are modified before RoPE. A value of 25 or 100 is the percent interpolation of each pair RMS toward that layer's common RMS, holding within-pair direction fixed. The original post-normalization vector norm is restored per head and token before rounding. Random controls match each layer's gain displacement length. Their actual activation angles can differ. All interventions affect both prefix and question.

Hit, nll and margin use the same forced-choice protocol as reading_lh. All and easy are averages across all query heads or the frozen top similarity fifth, then the final eight unpadded question positions. They summarize scaled post-RoPE logits computed on the live intervention trajectory. Neg is minus the minimum, mean is the row average, gap is mean minus minimum. Tv16 compares normalized order-16 Taylor weights with exact softmax. Ptv16 uses exact exponential values at all nonpositive scores. Entropy in nats, tophit, and negmass describe softmax on the current logits, including in H4 arms. Max is the highest scaled logit. H4tv is the distance between the positive H4 distribution and softmax on those logits. No prediction, original item position, raw score vector or text is exported.

### Activation-angle controls

The angle_response table pairs the same LongHealth items and clusters as reading_lh, at bucket 24576. Each model contributes 4,800 rows for 400 questions and 12 arms. Select split 2 and duplicate 0 for the main 314 questions from 16 held-out target patients. Split 1 denotes calibration patients. Use the target patient as the resampling unit.

Arm numbers 0 through 11 denote SM, K0, Q0, K25, Q25, K100, KR0, KR1, KR2, QR0, QR1, QR2 in that order. All use softmax throughout the prefix and question. SM is unedited. K0 and Q0 replay the native gain through the edit path, including reconstruction and norm restoration. Rounding may change scores. K25 and Q25 move split-half gain-pair RMS amplitudes one quarter of the way toward a common layer RMS on the key or query side before RoPE. K100 uses the full key-side change. Random arms use fixed directions indexed 0, 1, 2 with seeds 20261219, 20261220, 20261221. They target the local activation angle of the corresponding 25 percent edit on their own forward trajectory. Equality of downstream states or attention distributions is not implied.

For each item, subtract the arithmetic mean of the three same-side random outcomes from K25 or Q25, separately for hit and nll. Positive differences mean higher accuracy or higher loss respectively. These are repeated interventions on one item. Joint patient bootstrap intervals cover five models by two sides by two outcomes as one family of 20. Inference is conditional on these random directions. All other contrasts and probe measures are exploratory.

Hit, nll and margin use the forced-choice readout of reading_lh. The all and easy columns describe post-RoPE attention logits across all query heads or the frozen high-similarity fifth and the last eight unpadded question positions. Neg is the negative minimum, mean the average, gap the average minus the minimum, max the maximum. Tv16 and ptv16 are total variation from softmax for order-16 Taylor attention and its variant using the exact exponential on nonpositive scores. H4tv uses positive order-4 residual attention. Entropy in nats, tophit and negmass describe the current softmax distribution. Activation matching diagnostics pool many tokens and belong to the aggregate audit. This table contains no text, source identifier, original item order, answer, choice selection or per-token state.

### gsm8k_fork

Qwen3-4B greedy answer-stage diagnostic. Extension 0 marks the original exploratory 256, 1 marks the remaining 1,063 test questions. The question pseudonym matches other GSM8K tables. Pre and post policies are 0 = SM, 1 = hard H4, 2 = hard T80. Post 3 stores the original full-budget 4,096-token trajectory under the pre policy. Use post equal to pre as the matched-budget control when estimating answer-stage effects. Do not substitute post 3.

The pre policy generates through the first closing delimiter, which remains fixed. The post policy first consumes this delimiter, with the earlier KV cache unchanged. Allowance is the smaller of 256 and the remaining global budget. Saw_close marks observing that delimiter. Exposed requires enough room to generate at least one subsequent token. Unexposed trajectories carry their original metrics unchanged. Verified counts exactly replayed control tokens including EOS if present. Changed flags any difference in the generated suffix from the same-budget diagonal control. Post_cap and global_cap indicate unfinished trajectories at the respective limits and may coincide. Branch-only fields are blank for post 3.

Generated excludes EOS. Thinking is blank without an opening delimiter. Reopened marks a subsequent opening after the first close. Final_tokens refers to the suffix after the last valid close. Correct and parsed retain the original extraction policy. Marker excludes the bare last-line fallback. Hash denotes successful extraction from a #### marker. Robust preserves the original parse, then attempts normalized or fallback extraction. Last uses the last number in an ended final response. Last_equals, last_many and last_step refer to the final nonempty line of the stripped answer. Markdown, currency, dollar, latex and has_equals are overlapping text-pattern flags, with currency also triggered by a dollar sign followed by digits. Hash_line detects a line starting with #### and whitespace. Hash_only_number requires the final line to have this marker followed only by a signed numeric expression or simple fraction. These flags reveal no answer values. Compare post policies within the same question and pre policy. Treat the previous diagnostic as a separate run.

### math500_generate

Each complete model contributes 500 questions × five attention policies × three token caps. Item uses the same keyed MATH-500 pseudonym as math500_probe. Arm 0 = SM, 1 = easy H4, 2 = hard H4, 3 = hard T80, 4 = easy T80. T80 sets attention temperature to 0.8 on the indicated heads. Decoding remains greedy. Budget is a prefix of a single 8,192-token trajectory for that item and policy. Pair by item across policies and budgets.

Generated excludes EOS. Thinking is blank when the opening delimiter was absent. Final_tokens counts the final segment after the last valid closing delimiter. Unfinished marks a prefix without EOS. Opened, closed and reopened describe the thinking delimiters. No_final indicates a missing final response. Boxed, fbox and incomplete_box describe answer-format markers. Correct requires a complete box with a normalized string match. Robust_correct retains strict hits, permits limited mathematical equivalence and can accept an unboxed terminal answer after EOS. Fallback marks such extraction regardless of correctness. Parsed, unparsed and empty_answer partition responses. Incorrect requires a parsed answer that fails robust scoring and a valid reference. Budget_only means unfinished without a parsed answer. Invalid_gold marks an unusable reference. A complete box can score before EOS. Neither extraction policy is a human judgment of proof validity. Problem metadata, reference lengths, reference text and generation content are excluded.

## Matched synthetic graph probe

The graph_probe table records frozen-model measurements. Use the reading_depth table for interventions. Questions require 1, 2, 4, 8 or 12 links of the same 19-node cycle. All five have the same token count per graph. Bucket is the prefix budget. Condition 1 is innocuous and 2 is confusable in both tables. Match on model, cluster, item, bucket and condition, checking hops. Grouping by cluster ties together the same graph across the three lengths, two interference settings and five hop counts.

Block is an unordered, pseudonymized allocation group numbered 0 through 25, shared across checkpoints and all conditions. Each group contains four graphs and balances the four option positions separately at each hop count. Transfer block to reading_depth using the matching key above. Average the four graphs within each block and resample 26 whole blocks with replacement, keeping every repeated measurement together. The 95% pointwise intervals use 10,000 joint draws with seed 43027. Reordering the blocks preserves the point estimates and bootstrap law. Finite Monte Carlo endpoints can differ slightly from the original ordering.

Stem queries precede options. Query uses the last eight prompt positions. All, easy and hard describe head subsets. Sim and psim are one minus the attention total variation with a truncated exponential on all scores or with the nonpositive part computed exactly. Neg is the negative of the smallest valid scaled logit. Negmass is the exact attention mass on nonpositive logits. H4tv is the perturbation magnitude under H4. These metrics average over the indicated rows and heads. Accuracy and acceptable-option NLL are measured without changing the attention kernel. Hops is requested graph distance, not observed execution depth.

### gsm8k_extra

Qwen3-4B native thinking. One row describes a question, decoding method, arm and prefix budget. Items share the keyed pseudonyms of the other GSM8K tables. Method 0 is custom greedy on all 1,319 questions. Methods 1 and 2 use independent Hugging Face SDPA generation on 256 questions with greedy decoding and sampling (seed 1729, temperature 0.6, top-p 0.95, top-k 20), respectively. Arm 0 = SM, 1 = hard H4, 2 = hard cut, 3 = easy H4, 4 = easy cut, 5 = random mask 0 H4, 6 = hard T80, 7 = easy T80. HF covers arms 0 and 1. The random mask matches the easy subset's layer counts. Extension 0 identifies the original exploratory 256 questions, 1 the disjoint remaining 1,063. Both sets come from the same benchmark. The five budgets are prefixes of a single trajectory per method, arm and question.

Generated excludes EOS. Thinking is blank if no opening delimiter was observed. Final_tokens counts tokens after the last valid closing delimiter. Unfinished means EOS had not been reached. Correct and parsed use the original post-close parser. Marker excludes the single-number last-line fallback. Hash marks successful parsing from a #### marker. Completed_correct also requires EOS. Robust retains every original parse and tries normalized formatting and fallback extraction on failures. Last uses the last post-close number only after EOS. Contains_number and many_numbers refer to normalized text. Contains_hash and contains_box detect literal markers. Final_short indicates one to seven final tokens. All flags are binary.

The final nine fields apply only to HF. Post_numeric uses the original numeric recognizer. Numeric_unparsed indicates a number without an original parse. Exact_hash_answer requires a correct hash parse. Unique4 is the fraction of distinct four-token windows, blank below four generated tokens. Repeated_suffix is the longest suffix also seen earlier, allowing overlap. Trailing_repeat counts the longest terminal span of two or more adjacent identical blocks. Suffix_128 and repeated_128 threshold these lengths at 128 tokens. Pair within question. Do not treat budgets, methods or arms as independent questions.

### nolabel

One row per eligible question, model and attention condition. Study 0 = QuALITY, 1 = LongHealth at 24,576 tokens, 2 = LongBench v2. Method 0 = SM, 1 = easy H4, 2 = hard H4, 3 = easy cut, 4 = easy T80, 5 = random mask 0 H4, 6 = all H4. These are full interventions on the document and question. Item and cluster tokens match the reading tables. Cal identifies LongHealth target patients used for head selection. Exclude cal = 1 for primary estimates. Hard is the native item difficulty where recorded. Bucket is the original length bucket. Ambiguous choice boundaries, duplicate options, detected references to option positions and overlength candidates are excluded before scoring.

Each candidate is assessed separately, without the option list or a multiple-choice letter readout. Mean and sum are mean and total conditional token log probabilities of that candidate. Judge uses a Yes versus No log-odds score after the candidate. Noc variants remove the entire document prefix, including its instruction. Noc_sum is blank if the standalone total-score ranking was not recorded. Lift, lift_sum and lift_judge rank candidate-wise differences between with-prefix and without-prefix scores. Gain is the reference candidate's mean token log probability difference in nats per token. Hit splits exact ties uniformly in this experiment. Nll applies a softmax over candidate scores, and margin compares the accepted candidate with the strongest alternative. Score scales vary by definition. Differences need not represent document comprehension or official benchmark accuracy.

Letter fields are populated only where the original, unrotated full intervention and its SM baseline both cover the same analysis subset under one reading study. Letter_study uses the reading source codes 0 = long and 3 = replica. Letter_sm is the matching baseline within that source, not a new observation. Letter scoring breaks ties by display order. Missing comparisons are blank. Never substitute a question-only intervention. Compare conditions within question and resample target patients or source articles as whole clusters.

### Query-only readout decomposition

query_factor has the same column order and item and cluster pseudonyms as readout_factor.
The document uses ordinary softmax. Each edit applies only to the question suffix.
Study 1 is current LongHealth at 24K, study 2 is native QuALITY. Readout 0 uses
bare letters and readout 1 combines bare and spaced tokens. Mode codes in this
table are 0 SM, 1 easy H4, 2 hard H4, 3 reverse H4, 4 hard cut, 5 hard H0,
6 hard H2, 7 hard H6, 8 hard H8 and 9 hard T80. Reverse takes the most similar
heads in each layer using the number of global hard heads selected in that layer.
Match treatments by name across tables because numeric modes differ after 2.

Each model contributes 391 LongHealth and 1,528 QuALITY items for each of 20
mode and readout pairs. The rotation panel already excludes position-referencing
questions. For held, distinct-option comparisons select cal = 0 and duplicate = 0.
This leaves 307 questions from 16 patients and 1,528 questions from 85 articles.
Turn means weigh all cyclic rotations equally. Contributions sum to the change in
the corresponding turn mean from the matching SM readout. Cluster at the target
patient or source article. Never pool both readouts as independent items.

### Query-only candidate scoring

query_candidate uses the same item and cluster pseudonyms and study codes as
query_factor. Study 1 is current LongHealth at 24K and study 2 is native QuALITY.
Modes 0 through 4 are SM, easy H4, hard H4, hard cut and hard T80. Their codes
in query_factor are 0, 1, 2, 4 and 9 respectively. Match by model, study,
cluster, item and the corresponding treatment. Each candidate row is shared
across comparisons with both letter readouts.

The document cache always uses SM. The suffix intervention covers the question,
each candidate and the verification prompt. Each candidate is scored separately
without an option list. This also changes the prompt and decision rule relative
to letter scoring. Cal is 1 for LongHealth calibration patients. Each condition
has 384 LongHealth questions before excluding calibration and 307 after, across
16 held patients. QuALITY has 1,528 questions across 85 articles. The original
length bucket is retained. Hard is the native question difficulty, blank for
LongHealth. Ambiguous choice boundaries, duplicate alternatives, references to
option positions and overlength candidates are excluded. Resample whole patients
or articles and retain pairing within item.

Mean and sum score the candidate's mean and total conditional token log probability.
Judge scores the log odds of Yes against No after the candidate. Noc drops the
whole document prefix and keeps the same suffix policy. The runner omits noc_sum
metrics, represented by three blank fields. Lift, lift_sum and lift_judge rank
candidate-level changes from the no-document scores. Gain is the accepted
candidate's mean log probability difference in nats per token. Hit gives uniform
fractional credit on exact top ties. NLL uses a softmax over the candidate scores
in nats and margin is the accepted score minus the best alternative. Scales vary
by scoring rule. No letters, candidate texts, source identifiers or individual
candidate scores are released.

### Hard-head transfer and high-order pilot

The two files share the following codebook. Task 0 is LongHealth, 1 is native
QuALITY and 2 is native LongBench v2. Split 0 means external, 1 calibration
and 2 held out. Bucket gives the requested prefix budget on LongHealth or the
upper bound on total token count for each native prompt. Stage 0 means SM, 1
means suffix-only editing and 2 means editing the document and suffix. Heads
0 indicates SM, 2 the easiest fifth and 3 the hardest fifth of heads under
the frozen LongHealth calibration. Within these two supplements only, kernel
codes 0 through 9 mean SM, cutoff, H0, H2, H4, H6, H8, temperature 0.8, H12 and
H16. Codes 8 and 9 differ from the original reading tables.

Readout 0 uses bare letter logits. Readout 1 combines bare and leading-space
letter logits using logaddexp before restricting to the allowed choices. Each
pair of readouts shares one forward pass. Duplicate flags repeated alternatives.
Hard denotes the source-defined item difficulty and is blank for LongHealth.
Hit is correctness, NLL is in nats and margin is the best accepted logit minus
the strongest incorrect logit. Changed records a letter switch from the new SM
for the same question, length, model and readout. This flag does not compare
readouts. The SM row serves both intervention stages and all head selections.

The hard_native table has 246,600 rows. Each of five post-trained models covers
1,531 QuALITY questions in 85 articles and 113 LongBench v2 questions in 112
documents, scored under 15 conditions with two readouts. These native subsets
retain all eligible questions without filtering for rotation suitability.

The order_pilot table has 35,200 rows. Each of 8B and 14B covers both 12,288
and 30,000 budgets and 400 LongHealth questions under 11 conditions with two
readouts. Restrict to split 2 and duplicate 0 for 314 questions from 16 held
patients per cell. These suffix-only observations do not estimate full editing.

Cluster and item pseudonyms match the corresponding original reading tables.
Compare a new edit to its own new SM on paired items. Check bare replay by
joining the old records on model, cluster, item, bucket, stage, heads and kernel
for matching conditions through code 7. Keep old study IDs separate. Use the
same patient or document resampling indices across all paired conditions.

### math500_live

Native greedy SM generation uses the same question and chat template as
math500_generate. Item shares its keyed pseudonym with math500_probe and
math500_generate. The stratified pilot samples equal numbers per original
difficulty level where available. These are conditional sample means.

Step counts generated tokens consumed after the template. Step 0 is the common
prompt baseline, present once per query type under arm 0. Later steps include
only items with an opening marker in the template or consumed prefix and no
closing marker or EOS yet. End records the eventual first stopping event up to
this run's cap (0 cap, 1 closing marker, 2 EOS). Opened records whether an
opening marker was ever observed by the stop. End and opened repeat across rows.
They do not define auxiliary tasks or answer accuracy.

Arm 0 replays the generated tokens, 1 replaces them with equal-length neutral
prose and 2 permutes the observed prefix, preserving its final token. Both
controls retain opening markers and their immediate single-token newline where
present. The prose is drawn from repeated, independently permuted blocks.
Natural queries (nl = 0) use the last consumed position. Common queries (nl = 1)
append a single newline to each condition. Probes use causal BF16 replay under
SM and average all layer-head rows equally. Sim16 is one minus total variation
from SM for the degree-16 Taylor distribution. Psim16 retains exact nonpositive
exponentials. Neg is minus the minimum raw score, negmass the nonpositive SM
mass, h4tv the SM-to-H4 distance, max the maximum score, entropy is in nats and
fallback marks no positive scores. Match on model, item, step and query type.
Pair step-to-baseline changes on the same surviving items at each step. The
controls separate some text and order effects at matched length. They cannot
identify a pure causal effect of reasoning or length.

### math500_locality

This order intervention replays a fresh Qwen3-4B greedy rollout on the same
stratified 100-question design as math500_live. Only trajectories still in
the first thinking span after 2,048 consumed tokens are eligible. Item uses
the same keyed pseudonym as the other MATH-500 tables. Arm 0 is the generated
order. Arms 1 through 5 permute the earlier tokens while preserving the last
1, 16, 64, 256 and 1,024 tokens respectively. Each uses the same random
ordering restricted to its movable positions. Arm 6 permutes complete aligned
128-token blocks and leaves the final block and blocks containing protected
markers fixed. Arm 7 permutes the first 63 of the final 64 tokens only.
All arms hold the last token, opening markers and any immediate single-token
newline after those markers fixed. NL 0 is the natural final query and NL 1
appends a common newline. Step, end and opened are 2048, 0 and 1 throughout.
The diagnostic columns and units match math500_live.

Pair arms within item and query type. Compare arm 0 with math500_live arm 0
and arm 1 with math500_live arm 2 for replication. Check the eligible roster
and diagnostics before treating runs as aligned. A numerical match does not
prove that every decoded token was identical. Report independent reruns as
separate cohorts if they disagree. Shuffling preserves vocabulary counts and
alters coherence as well as order. This pilot conditions on reaching the cap
and a single permutation per item. It does not measure answer correctness.

### A matched dose assignment

The table order_direction contains mean 12K derivatives for each of the
two source folds, degrees 0, 2, 4, 6 and 8, and two readouts. Beta scales
SM answer scores before the gradient is taken. These gradients are already
in loss units. Each cell averages the same 32 source questions.
The 24K LongHealth and external test labels are absent from the ranking.

order_response uses the numeric columns of screen_joint. Tasks are 0 held-out
LongHealth, 1 QuALITY, 2 LongBench v2 and 3 source calibration. Each external
question appears in both selector folds. Arm 0 is SM and arm 1 uses the
earlier bare-letter H4 selector. Arm 2 picks one head per layer minimizing
the less favorable of two signed mean H4 derivatives. All remaining
comparisons keep exactly those heads. Arm 3 chooses each head's order by
the same criterion. Arms 4 and 5 take the identical multiset of orders,
giving the highest orders to the lowest and highest S16 heads respectively.
Arms 6, 7, 8 and 9 on the same heads apply cutoff, attention temperature
.8, H0 and H8. Only question suffixes change. Beta here is the per-arm
answer multiplier fitted on the same source labels for reporting calibrated
loss. The two temperature fits are separate. The experiment is exploratory.

### Reversing two degrees within each layer

layer_swap shares the columns, cohorts, folds and output-temperature
procedure of order_response. Arm 0 repeats SM. Arm 1 repeats arm 2 of
order_response, a single H4 edit per layer. Arms 2 to 5 edit layers
0, 2, ..., 26 only. Arms 6 to 9 edit layers 1, 3, ..., 27 only.
In each active layer take the two best heads by the same H4 criterion
as in arm 1. Rank the two heads by prefix S16, lower first. In each
block of four arms the allocations for that pair in order are (8,0),
(0,8), (4,4) and the lower cost of the first two assignments. Cost is
the sum over those two heads of the worse of the two mean derivatives
at the assigned degree, using order_direction. In a cost tie favor (8,0).
Head selection and geometry ties favor the lower head index. A zero
means H0, the rectified subtraction of one. A zero does not mean SM.

Score each arm before averaging. For held questions average the two
external folds where applicable, then average arms of the same type
over even and odd layers. The primary contrast is the first minus the
second assignment, averaged over the two schedules. Keep all outcomes
paired within a target patient, article or document. No new human
items were added. Treat the analysis as a conditional follow-up.

### Matched temperatures after selecting the edit

focused_swap uses 64 new test registries, numbers 800 through 863, at
0.6B only. Follow the length, query and format codes of dose_swap. The
28 local heads are the retrieval mask from retrieval_swap. Degree eight
and temperature .67 are the two choices on the independent dose calibration
inputs. The zero-based arms are sm, dense_sm, native_h8, h8, kl8, cutkl8,
cut, t80, t70, t67, t60, t55, t50, t40 and h4. The two native-computation
arms are sm and native_h8. All other arms including the primary comparator
dense_sm use the same dense FP32 calculation on the 28 heads. Temperatures
are in hundredths. The primary comparisons are h8 minus dense_sm, kl8,
cutkl8 and t67 at each of the three contexts. Use the whole registry as a
paired sampling unit. No new tuning uses this sample.

focused_projection uses the definitions from thermal_projection with
length included. Arms 4 and 5 fit temperatures to H8 using all visible keys
or the positive ones. Each row averages 12096 query-head positions in one
registry and one context. Summaries are measured at the current inputs
of the respective projection trajectory.

### Independent replication on one fixed retrieval condition

repeat_swap uses 256 new 16K Key registries, numbers 900 through 1155,
with eight questions and two paired worlds each. It shares the 28
retrieval heads, task definition and dense FP32 scoring on those heads
with the preceding 0.6B study. No parameters were fitted to these test
registries. Use both-world success as the primary endpoint and resample
the 256 registries together across conditions. The zero-based arms are
dense_sm, h8, kl8, cutkl8, h4, kl4, cutkl4, t67. For each degree the kl
arm uses its own per-row temperature projection. The cutkl arm restricts
that projection to the same positive support. The primary comparisons
subtract dense_sm, kl8 and cutkl8 respectively from h8.

### Joint test of derivative-selected heads

The direction_joint table uses the schema, source labels and test folds of
screen_joint. Arm 0 repeats standard softmax and arm 1 edits one query
head per layer, selecting the lowest signed mean derivative of bare-letter
NLL on the 32 source items per fold. These masks are reconstructed from
head_direction. No test outcomes enter the ranking. Both readouts come
from the same forward pass. Separate output temperatures reuse the same
calibration labels. Direct SM replay is required before comparison with
full and random candidate screens. Coverage is 3,072 rows.

### Held-out controlled binding task

binding_swap has 64 synthetic registries, eight queried keys per registry,
two lengths and two paired worlds per key. Each alternate world exchanges
only the target word and the value of its paired key (queries 0 and 1, 2
and 3, 4 and 5, 6 and 7). Position is zero-based. The original world is 0.
The unchanged question contains no candidate list. Hit indicates a greedy
top-1 full-vocabulary match, foil the exchanged alternative, nll the
full-vocabulary loss of the correct word, gap its logit minus that of the
alternative value. This foil differs from the nearby six-digit distractor key.

Arm 0 is SM. Arms 1 to 7 intervene on the easy fifth and arms 8 to 14 on
the hard fifth in order of cutoff, H0, H2, H4, H6, H8 and temperature .8.
Arms 15 and 16 use the two LongHealth full candidate selectors, 17 and 18
the high-TV shortlists, and 19 and 20 the local derivative selectors.
Interventions apply only to the question suffix. Pair the worlds before
averaging folds. The unit for resampling is the entire registry. No task
labels enter the selectors. The registry is generated for this study and
does not measure clinical reasoning or unconstrained multi-token recall.

### Two independent value-swap follow-ups

retrieval_swap and confirm_swap have the outcome schema of binding_swap.
Registry ranges in generator order are 100 through 163 and 300 through
363. The calibration range 64 through 71 uses only the original 4K
world. The template and value vocabulary are shared. Each trial uses
eight queries per registry and two context lengths. Keep each paired
world together, then average repeated policies, then resample registries.
All three panels intervene on the query only.

retrieval_direction reports two statistics over 64 synthetic labels per
model and head. Grad and absgrad are the mean and mean absolute directional
derivative of full-vocabulary correct-word loss toward H4 at the unedited
model. Each retrieval_swap policy selects one head per layer unless
unmodified. Local takes the lowest mean, opposite the highest mean, magnitude
the largest mean absolute derivative. Hard and easy use the lowest and
highest LongHealth calibration S16 in each layer. Grad_min uses two
LongHealth folds. Kernel-only names edit the local mask. Unspecified
kernels are H4. Arm indices start at zero in this order:
sm, local, random0, random1, random2, random3, grad_min0, grad_min1,
cut, t80, opposite, magnitude, hard, easy, h0, h2, h6, h8, t67, t90.

confirm_swap uses existing global LongHealth hard and easy masks.
Layer_easy and the four random masks match the global hard count in
each layer, allowing overlap. The same masks serve both orders.
The zero-based order is sm, hard_h4, hard_h8, hard_cut, hard_t90, hard_t80,
hard_t67, hard_h0, hard_h2, hard_h6, hard_h12, hard_h16, easy_h4,
layer_easy_h4, random0_h4, random1_h4, random2_h4, random3_h4, layer_easy_h8,
random0_h8, random1_h8, random2_h8, random3_h8, easy_h8.
Temperature labels t67, t80 and t90 denote 0.67, 0.80 and 0.90.

### Shape versus attention temperature

thermal_swap uses 64 independent registries, IDs 500 through 563. Format 0
is the original Key instruction. Format 1 changes instructions, row wording
and questions to a Box description. All keys, value positions, answers and
query lengths are matched. All edits apply to the original 90 hard heads.
The zero-based arms are sm, dense_sm, h4, h8, kl4, kl8, cutkl4, cutkl8,
t80, t67, t50, t40, t33, t25, native_h4, native_h8, cut. The native arms
and sm use the original mixed precision implementation. The remaining arms
recompute the selected heads with common FP32 scores and value reduction.
The primary unmodified comparator is dense_sm. The six temperatures are
0.80, 0.67, 0.50, 0.40, 0.33 and 0.25.

thermal_projection contains one registry mean for each model, format and
projected arm. On each current query-head row, minimize KL from H4 or H8
to a temperature softmax, optionally on positive keys only. Bisection
uses inverse temperatures in [0,32]. Empty positive support gives the
uniform distribution on valid keys. Rows is the number of averaged rows
over eight queries, two matched worlds, all visible suffix positions and
90 heads. Beta is mean inverse temperature. TV compares the gate with the
projection, sm_tv with ordinary attention, both on the same current scores.
KL is in nats. Moment is the absolute mismatch between expected scores.
Fallback and cap count fractions of rows with no positive key and inverse
temperature above 31.999. These are conditional diagnostics on each arm's
own forward path. The mean inverse temperature is not a shared temperature.

### Strength after objective-specific head selection

dose_swap uses the same local mask and random masks as retrieval_swap.
The two checkpoints freeze their 28 selected heads throughout. Registries
72 through 87 are calibration, Key 4096 only. Registries 600 through 663
are test, Key at lengths 4096 and 16384, Box at 4096. Format 0 is Key and
format 1 is Box. The first 16 calibration cluster keys in generator order
are distinguished by their single context. Reconstruct a group key with
binding_swap.code. The 30 zero-based arms in order are
sm, cut, h0, h2, h4, h6, h8, h12, h16, t97, t93, t90, t85, t80, t67, t50,
m0625, m125, m25, m50, m75, m875, r0h4, r1h4, r2h4, r3h4, r0t90, r1t90,
r2t90, r3t90. Each t is an attention temperature in hundredths. Each m
mixes H4 into the ordinary head outputs with weight .0625, .125, .25,
.5, .75 or .875. An r prefix indicates one of the four random masks.
Only the query is edited.

Select within each family on the same 128 calibration query pairs, by
both-world accuracy, then lower full-vocabulary NLL and then earlier
candidate. Each family includes unmodified softmax first. The seven
remaining candidates are the listed H degrees, the listed temperatures,
or the six mixes followed by H4. Retain those selections across all
three test contexts. Treat a registry as the resampling unit.

### Frozen synthetic policies on reading candidates

natural_transfer links to query_candidate by model, study, cluster and item.
Study 1 contains 307 eligible LongHealth questions from 16 held patients at
24,576 tokens. Study 2 contains 1,528 questions from 85 native QuALITY articles.
Arms 0, 1 and 2 are SM, local H4 and local T90. Local selects one head in
each layer by the smallest mean H4 derivative on the original 64 synthetic
4K calibration queries, separately for each model. Arms 3 through 6 use
the four fixed retrieval_swap random masks in order, with H4 for 0.6B and
T90 for 1.7B. These are attention temperatures, without output calibration.

The document uses SM throughout. Only the question and continuation suffix
is edited. Each candidate is scored separately by its mean conditional log
probability per token over the full vocabulary. Hit ranks these scores with
the document. Noc_hit removes the entire prefix. Lift_hit ranks candidate-wise
differences between these scores. Exact top ties receive reciprocal credit.
Gold_nll and noc_gold_nll are the accepted candidate's negative mean log
probability in nats per token with and without the document. Nll, noc_nll
and lift_nll use a softmax over the respective ranking scores in nats.

The designated arm is 1 for 0.6B and 2 for 1.7B. For each model and study,
compare its hit with SM, the mean of four random hits and the other local
arm. The fourth contrast subtracts the corresponding no-document effect
against SM from the with-document effect. This interaction differs from
lift_hit. Keep all 16 contrasts in one family and resample whole patients
or articles jointly across arms and models. No option text, predictions,
individual distractor scores, gold labels or unkeyed IDs are released.

### Local derivative and finite step

path_slope shares its first seven coordinates with the test part of
dose_swap. Only the original world is used. None of the evaluated
gradients enters head selection. Each number is the derivative of target
NLL in nats at the unedited model, along a common infinitesimal movement
toward H4 at the specified heads. Local uses the original 28 retrieval
gradient choices, hard and easy the lowest and highest clinical S16 per
layer, opposite the largest signed calibration gradient per layer.
Uniform averages over all heads within each layer and then adds the
layers, the expectation for selecting one head uniformly in each layer.
The derivative uses the suffix-only attention backward approximation
and the ordinary full-vocabulary output. Actual finite changes use the
world-zero rows of dose_swap. A negative change favors the edit.

### A finite-bank check on 8B

word_swap is a fresh retrieval experiment on registries 700 through 763.
Format 0 uses the original Key completion at 4096 or 16384 prefix tokens.
Format 1 rephrases only the request at 16384 tokens, ending in Answer
followed by a colon. Format 2 wraps the rephrased request in a chat
template with thinking disabled and the same answer cue prefilled.
Length and position always use the underlying Key table coordinates,
before the optional wrapper. All formats keep the same next-token targets.

Arms from zero are sm, hard_h4, hard_h8, hard_h16, layer_easy_h4,
layer_easy_h8, hard_t67, hard_t50, hard_t40, hard_t33, hard_cut. Hard
is the clinical 12K global hard group in confirm_swap. Layer_easy
matches its layer counts. Temperatures are given in hundredths. Only
the suffix is changed. No candidate list is shown. Hit is top-one over
the entire output vocabulary. Bank_hit re-ranks the same scores among
the 64 distinct words occurring as values in that table. In_bank records
whether the unrestricted output belongs to that set. Hit equals bank_hit
times in_bank. Nll and bank_nll are corresponding natural log losses.
Subtracting bank_nll from nll gives the negative log mass of those 64
words. Count both worlds as correct before averaging questions.

### Direction of an isolated change

The head_direction table contains calibration measurements for the two small
post-trained checkpoints. On each fold, four distinct-option questions for
each of eight source patients at 12K give 32 labels. These are the source
folds of screen_joint. No test questions from the patient's other length
participate in their own head selection. Each row describes one suffix head.
The hit and nll columns repeat that question's bare-letter SM score. Grad
is the first-order directional derivative of its loss at zero interpolation
toward the H4 output of that head, summed over valid suffix positions. Norm
is the Frobenius norm of this same change before output projection.
The derivatives approximate the continuous forward pass at BF16 activations.
The 24K single_head rows give separate, finite changes on the opposite fold.
This exploratory screen estimates average effects of isolated edits. It
does not measure joint interventions or wall-clock acceleration.

### math500_windows

This is a follow-up on the 4B MATH-500 pilot using only items still in the
first thinking span after 2,048 generated tokens. The item keys and eight
probe metrics are those of math500_live. The unmodified sequence has gap
and rep both equal to -1. Each other sequence permutes one 63-position
window, keeping the final token fixed. Gap counts the intervening generated
tokens between the end of that window and the final generated token. It
takes values 0, 64, 128, 256, 512, 1024, 1536 and 1920. Within a question
the same permutation of 63 distinct indices is used for all eight gaps at
each repeat (rep 0, 1 or 2). No index is mapped to itself. Repeated token
values can reduce the actual number of changed identities, given in changed.

NL 0 reads the final generated token. NL 1 adds a common newline after
that token. Average permutations within an item before resampling questions.
Windows contain different content, and edits to earlier positions can affect
more downstream states. A gap effect measures sensitivity to these edits
conditional on survival, without adjudicating correctness or retrieval.

### policy_joint

The 74,404 rows describe frozen Qwen3-1.7B query-only edits. Each policy
selects one query head per layer, 28 in total. The document KV cache always
uses ordinary softmax (SM). The question suffix uses the indicated kernel
on the selected heads and SM elsewhere. The two readouts come from one
forward pass with batches of up to ten questions.

Task 0 is LongHealth at 24,576 prefix tokens. Cluster and item keys use
the same keyed mapping as single_head and reading_lh. The 16 held patients
are sorted by their cluster pseudonym. Fold identifies the group used for
calibration. Fold 0 trains the selector on the first eight and evaluates
on the other eight. Fold 1 reverses these roles. Each of the 320 items
appears in only its out-of-fold evaluation. Duplicate marks repeated
alternatives. Excluding duplicate = 1 leaves 314 questions. The scorer
accepts all option labels matching the reference after normalization.

Task 1 covers all 1,531 native QuALITY questions from 85 articles.
Cluster and item keys match reading_qnative. Both LongHealth selection
folds are evaluated on each QuALITY question. SM, easy, hard and random
reuse identical results across folds. Average paired fold effects within
each item before any resampling of articles. Never count the folds or
letter readouts as independent questions.

Arm 0 is SM. Arms 1 through 7 apply H4 to best8, best32, bestall, worst32,
easy, hard and random respectively. Arms 8 through 10 use the best32 mask
with cut, T80 and H0 respectively. The best rules minimize mean 12K
single_head H4 NLL change within each layer on the first one, first four
or all distinct-option questions per calibration patient in pseudonym order.
Worst32 maximizes the same four-question statistic. Easy and hard respectively
maximize and minimize calibration S16 within layer on the separate four-patient
profile. Random uses a common seeded draw per layer. Joint effects are measured
with all selected heads active together. The calibration effects alone do not
determine joint behavior.

Readout 0 uses bare letters. Readout 1 combines each bare and space-prefixed
letter score with logaddexp. Hit uses the first maximum. NLL is the negative
log probability of the accepted set under normalization over choices, in nats.
Margin is the best accepted score minus the best rejected score. The keyed
identifiers use the existing release key, task and document group, with a
zero-based LongHealth ordinal or native question key added for the item.
No answer, prediction, source identifier, prompt or per-choice score is included.

### dual_probe

Each of 64 distinct-option LongHealth questions has 448 isolated H4 edits
and two paired answer readouts under frozen Qwen3-1.7B. The 12,288-token
document cache uses SM. Each intervention changes one zero-based layer and
query head while processing the question suffix. All subsequent layers use SM.
Both readouts use the same hidden states. Readout 0 uses bare letter logits.
Readout 1 combines each bare and space-prefixed pair with logaddexp. Two
same-shape unchanged controls per layer must reproduce the same SM logits
exactly within each readout.

Keys are identical to single_head and reading_lh. Cluster uses the existing
keyed LongHealth group. Item adds the zero-based question ordinal to that
same keyed input. Fold is the calibration half, 0 for the first eight sorted
cluster pseudonyms and 1 for the remaining eight. Each patient contributes
the first four distinct-option questions in pseudonym order from the frozen
best32 calibration subset. Every question in this table is a calibration
item. The two folds should be tested on their respective opposite halves.

SM hit is binary. SM NLL is the negative log probability assigned to the
accepted set under normalization over answer letters, in nats. Dacc and
dnll are the single-head H4 result minus the corresponding SM result. The
NLLs and differences use FP32 storage after evaluation in FP64. Differences
are calculated before storage rounding. The shorter four-question batch can
change numerical results relative to single_head. The exporter compares
both runs but does not infer the cause of discrepancies. No prediction,
source identifier, question text, label or per-choice score is released.

### dual_action

This follow-up tests four ways of ranking single heads by their measured
H4 response at 12K. Use dual_probe at the same fold, task-independent
LongHealth calibration, and average NLL changes over the 32 questions
separately by layer, head and readout. In each layer choose one head.
Minimize either the bare loss change, the merged change, their mean, or
the larger of the two mean changes. Ties favor the smaller head index.

Each arm edits only the query suffix on the 1.7B checkpoint, holding the
document cache at softmax. Arm 0 is SM. Arms 1, 2, 3 and 4 use the four
rules above with H4. Arm 5 applies H4 to the same seeded random heads as
in policy_joint. Arms 6 and 7 use the selection from arm 4 with cutoff
and temperature 0.8. This design compares those controls on an H4-selected
mask. It does not optimize each control's mask separately.

Readout, duplicate, fold, cluster, item, hit, NLL and margin follow
policy_joint. Task 0 is LongHealth 24K (320 questions, retain 314 after
dropping duplicate options) on the patients opposite the calibration half.
Tasks 1 and 2 are QuALITY (1,531 questions) and the supported LongBench v2
subset (113 questions). For external tasks both selection folds evaluate
the same items. Average within item before resampling document clusters.
The selection strategy was developed after observing the single-readout
results. The intervals condition on both masks and the fixed questions
used for calibration. No additional held-out corpus was reserved.

### output_calibration

There are 33,048 rows for Qwen3-1.7B. Item and cluster keys match dual_action.
Tasks 0, 1 and 2 are the same held LongHealth 24K, native QuALITY and supported
LongBench v2 panels. Task 3 consists of the same 64 LongHealth 12K calibration
items as dual_probe. Each fold uses four distinct-option questions on each of
eight patients. All twenty questions per patient are processed in batches of
ten before retaining the four source items. Task 0 always tests on patients
opposite the training half. For tasks 1 and 2 average paired effects over both
folds within each item. Use duplicate = 0 for analysis. Task 3 is in-sample.

Arm 0 uses SM, 1 uses max32 H4 and 2 uses max32 T80, corresponding to arms
0, 4 and 7 in dual_action. Each edit affects only the question suffix on the
same selected heads. Readout 0 uses bare answer letters, 1 combines bare and
space-prefixed letter logits by logaddexp and 2 uses only space-prefixed letters.
The latter readout was excluded from the head selection criteria. Its scores
also enter the merged readout, so these measurements are dependent.

Each of the 18 fold by arm by readout cells fits one positive inverse answer
temperature beta on its own 32 task 3 examples. This minimizes mean candidate
NLL over [0.125, 4] by bisection of the FP64 derivative. For readout 1 the
logits are merged before scaling. Beta is applied only to the final answer
scores. It cannot change the first-maximum prediction. This differs from T80
inside attention. Hit is the original binary correctness. NLL, confidence and
Brier are unscaled. TNLL, tconfidence and tbrier use the fitted beta. NLL
uses natural logs of total accepted probability. Confidence is the maximum
candidate probability. Brier sums squared deviations over all candidates,
using a one-hot target for eligible questions and a uniform target over
accepted labels on excluded multiple-answer rows.

Derivative is the single-question derivative of NLL at the fitted beta.
Within each training cell its mean must be near zero at an interior optimum,
nonnegative at the lower bound or nonpositive at the upper bound. The calibration
and head selection stages reuse the same source questions. Any comparisons are
conditional on these questions and fitted policies. No candidate logits,
predicted letters, answer keys, prompts or source identifiers are disclosed.

### Crossed reading adapters

reader_cross contains 817,600 rows for four Qwen3 checkpoints, ten training
states, five inference policies and two letter readouts. Task 0 is LongHealth
at 24,576 prefix tokens (400 questions), 1 is native QuALITY (1,531) and 2 is
the supported LongBench v2 subset (113 questions from 112 documents).
Cluster and item pseudonyms match
reading_lora. Map task 0, 1, 2 here to study 1, 0, 2 there before joining.

Train 0 is frozen (seed 0 only), 1 is softmax LoRA, 2 is easy H4 LoRA and
3 is hard H4 LoRA. Each trained variant uses the same ordered 1,024 RACE-high
examples and pairwise identical initial parameters at each seed, 0 through 2.
Infer 0 is softmax throughout. Infer 1 and 2 apply H4 on easy or hard heads
only while processing the question suffix. Infer 3 and 4 apply the respective
edit to both document and suffix. Readout 0 uses bare answer letters and 1
combines the bare and space-prefixed logits by logaddexp on the same forward
pass. Hit is binary with first-maximum tie breaking. NLL is candidate-normalized
negative log probability of the accepted set in nats. Margin is the best accepted
score minus the best rejected score. Both continuous scores use six decimal places
in the experiment records. No choice identities, adapter hashes or text appear.

Keep cal = 0 and duplicate = 0 for analysis. This excludes patients used for
head selection and questions with repeated options, leaving 314 LongHealth
questions from 16 target patients and all questions on the other tasks.
Distractor records can recur across target patients. Pair within
item and seed. Share the single frozen baseline across seeds, average paired
effects over the three seeds and resample whole patient or article clusters.
The two readouts are paired measurements. Intervals conditional on these seeds
and training examples do not quantify training-set or initialization uncertainty.

### Four candidates per layer on LongHealth

In screen_joint each of 0.6B and 1.7B uses 64 source observations (task 3, 12K)
and 320 evaluation observations (task 0, 24K). The source questions are the first
four distinct-option items per patient in ascending anonymous item order. Keep
task 0 with duplicate = 0 for the 314-question comparison. Fold 0 uses labels
from the first eight sorted cluster keys, fold 1 from the other eight. Test
patients always use the opposite fold. Earlier patient material can recur as
distractors. Both answer rules use the same forward pass, with 0 for bare letters
and 1 for the two spellings merged by logaddexp. All choices are scored at the
question boundary.

Arm 0 is unmodified. Arm 1 admits all 16 heads per layer to the calibration
screen. Arms 2 to 5 admit respectively the four smallest sim16, largest sim16,
largest h4tv or largest psim8 values per layer. The rankings use split 1 of
head_profile. Arms 6 to 13 admit four heads uniformly without replacement within
each layer, using the same eight draws for both folds and sizes. The generator is
NumPy default_rng(190731), sampling four of 16 without replacement in draw then
layer order. Each candidate pool supplies the single head in each layer with
least mean bare-letter dnll on that fold's 32 labeled questions in single_head
at 12K. Ties use the first head. We edit the 28 selected heads together with H4
on the suffix only. SM is used throughout the document.

Hit is binary correctness, nll the raw choice loss, tnll the score after
multiplying the answer logits by beta. The positive multiplier is fitted
separately on each model by fold, arm and readout combination over its own
32 source questions to minimize mean NLL on [0.125, 4]. It preserves the winning
answer. Average arms 6 through 13 within an item before patient resampling.
These estimates are conditional on the masks and fitted temperatures. The
screen was chosen after inspecting isolated effects on the same patients.

### File inventory

All files use the schema for their table. Compressed bytes are covered by the accompanying SHA-256 manifest. Counts below include repeated experimental conditions.

|Table|Rows|Models|
|:--|--:|:--|
|angle_response|24,000|0.6B, 1.7B, 4B, 8B, 14B|
|binding_swap|86,016|0.6B, 1.7B|
|confirm_swap|196,608|0.6B, 1.7B, 4B, 8B|
|direction_joint|3,072|0.6B, 1.7B|
|dose_swap|199,680|0.6B, 1.7B|
|dual_action|57,728|1.7B|
|dual_probe|57,344|1.7B|
|evidence|8,960|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|focused_projection|384|0.6B|
|focused_swap|46,080|0.6B|
|gain_response|60,000|0.6B, 1.7B, 4B, 8B, 14B|
|geometry_probe|960|0.6B, 1.7B, 4B, 8B, 14B|
|graph_probe|15,600|0.6B, 1.7B, 4B, 8B, 14B|
|gsm8k_extra|57,880|4B|
|gsm8k_fork|15,828|4B|
|gsm8k_greedy|2,638|0.6B, 1.7B|
|gsm8k_sampled|2,638|0.6B, 1.7B|
|gsm8k_think|1,024|0.6B, 1.7B, 4B, 8B|
|hard_native|246,600|0.6B, 1.7B, 4B, 8B, 14B|
|head_direction|57,344|0.6B, 1.7B|
|head_profile|150,656|0.6B, 1.7B, 4B, 8B, 14B, 32B, 0.6B-Base, 1.7B-Base, 4B-Base, 8B-Base, 14B-Base|
|layer_swap|146,880|0.6B, 1.7B|
|lbv2_probe|791|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|math500_generate|37,500|0.6B, 1.7B, 4B, 8B, 14B|
|math500_live|3,410|4B|
|math500_locality|880|4B|
|math500_probe|3,000|0.6B, 1.7B, 4B, 8B, 14B, 32B|
|math500_windows|2,750|4B|
|natural_transfer|25,690|0.6B, 1.7B|
|nolabel|70,875|0.6B, 1.7B, 4B, 8B, 14B|
|order_direction|17,920|0.6B, 1.7B|
|order_pilot|35,200|8B, 14B|
|order_response|146,880|0.6B, 1.7B|
|output_calibration|33,048|1.7B|
|path_slope|3,072|0.6B, 1.7B|
|policy_joint|74,404|1.7B|
|prompt_cross|115,200|0.6B, 1.7B, 0.6B-Base, 1.7B-Base|
|qnative_probe|10,717|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|query_candidate|38,240|0.6B, 1.7B, 0.6B-Base, 1.7B-Base|
|query_factor|153,520|0.6B, 1.7B, 0.6B-Base, 1.7B-Base|
|reader_cross|817,600|0.6B, 1.7B, 0.6B-Base, 1.7B-Base|
|reading_depth|280,800|0.6B, 1.7B, 4B, 8B, 14B|
|reading_key|129,600|0.6B, 1.7B, 4B, 8B, 14B, 1.7B-Base|
|reading_lbv2|37,855|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|reading_lh|1,541,600|0.6B, 1.7B, 4B, 8B, 14B, 32B, 0.6B-Base, 1.7B-Base, 4B-Base, 8B-Base, 14B-Base|
|reading_lh_type|144,000|0.6B, 1.7B, 4B, 8B, 14B|
|reading_lora|28,616|0.6B, 1.7B|
|reading_qnative|540,443|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|reading_quality|38,880|0.6B, 1.7B, 4B, 8B, 14B, 1.7B-Base|
|reading_race|51,840|0.6B, 1.7B, 4B, 8B, 14B, 1.7B-Base|
|readout_factor|156,432|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|repeat_swap|32,768|0.6B|
|retrieval_direction|896|0.6B, 1.7B|
|retrieval_swap|81,920|0.6B, 1.7B|
|rotation|762,776|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|screen_joint|21,504|0.6B, 1.7B|
|single_head|573,440|0.6B, 1.7B|
|thermal_projection|1,024|0.6B, 1.7B|
|thermal_swap|69,632|0.6B, 1.7B|
|word_swap|45,056|8B|
