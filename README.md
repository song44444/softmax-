# Paired attention experiments | Qwen3

These tables contain de-identified per-item numerical outcomes and aggregate attention diagnostics from evaluation experiments. They contain no example text, source IDs, answer keys, choice selections, generated text, model weights, checkpoints or access material. Files are UTF-8 CSV compressed with gzip. Each study uses its own eligible population. The tables are intended for paired analyses. The head_profile and geometry_probe tables average many rows and cannot be counted as independent questions. Never count a repeat in another study, budget, turn, head, readout, model or kernel as a new question.

Use the same opaque item and cluster within a task to join observations across settings. The experiment host generated keyed 80-bit pseudonyms with a private study key. No source-to-pseudonym mapping is published. Opaque cluster codes allow paired cluster resampling. Blank entries are unavailable or inapplicable. Hits are 0 or 1, NLL is choice-conditioned negative log probability in nats, and margin is best correct logit less best incorrect logit. A positive margin favors correctness. Each model string gives the Qwen3 size and optional Base suffix. No claim of official leaderboard comparability is intended.

### Checking this archive

Download the source ZIP of the desired commit from GitHub, extract it, and open the folder that contains the manifest. No GitHub credentials are needed for a public snapshot. Run `sha256sum -c SHA256SUMS` on Linux or `shasum -a 256 -c SHA256SUMS` on macOS. To pin a release independently, compare the SHA-256 digest of SHA256SUMS itself to the value reported alongside that commit. Read the compressed tables directly with a gzip-aware CSV reader. Treat item and cluster as strings even when all characters happen to be digits.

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

### File inventory

All files use the schema for their table. Compressed bytes are covered by the accompanying SHA-256 manifest. Counts below include repeated experimental conditions.

|Table|Rows|Models|
|:--|--:|:--|
|angle_response|24,000|0.6B, 1.7B, 4B, 8B, 14B|
|evidence|8,960|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|gain_response|60,000|0.6B, 1.7B, 4B, 8B, 14B|
|geometry_probe|960|0.6B, 1.7B, 4B, 8B, 14B|
|graph_probe|15,600|0.6B, 1.7B, 4B, 8B, 14B|
|gsm8k_extra|57,880|4B|
|gsm8k_fork|15,828|4B|
|gsm8k_greedy|2,638|0.6B, 1.7B|
|gsm8k_sampled|2,638|0.6B, 1.7B|
|gsm8k_think|1,024|0.6B, 1.7B, 4B, 8B|
|head_profile|150,656|0.6B, 1.7B, 4B, 8B, 14B, 32B, 0.6B-Base, 1.7B-Base, 4B-Base, 8B-Base, 14B-Base|
|lbv2_probe|791|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|math500_generate|37,500|0.6B, 1.7B, 4B, 8B, 14B|
|math500_probe|3,000|0.6B, 1.7B, 4B, 8B, 14B, 32B|
|nolabel|70,875|0.6B, 1.7B, 4B, 8B, 14B|
|prompt_cross|115,200|0.6B, 1.7B, 0.6B-Base, 1.7B-Base|
|qnative_probe|10,717|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|query_candidate|38,240|0.6B, 1.7B, 0.6B-Base, 1.7B-Base|
|query_factor|153,520|0.6B, 1.7B, 0.6B-Base, 1.7B-Base|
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
|rotation|762,776|0.6B, 1.7B, 4B, 8B, 14B, 0.6B-Base, 1.7B-Base|
|single_head|573,440|0.6B, 1.7B|
