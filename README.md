# New random candidate sets and short-to-long selection

These anonymized numbers cover an independent follow-up to the [two-rule replication](https://github.com/song44444/softmax-/tree/d779f1dbeb23f9049f756bf40b52955f3db5c379). The rank of a strong random shortlist was persistent across two earlier cohorts. That observation motivated new random draws. This additional study was specified internally before seeing the new scores. It leaves previous criteria unchanged. It is not a public preregistration.

## Frozen inputs and policies

- Checkpoints are Qwen3-0.6B at c1899de289a04d12100db370d81485cdf75e47ca and Qwen3-1.7B at 70d244cc86ccca08cf5af4e1e306ecf908b1ad5e. [Gradients](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111) come from 64 earlier 4K prompts. The [geometry](https://github.com/song44444/softmax-/tree/8bca9e65bb010d75d3e6a515dfb0b77f75b6e7e6) uses the same original 4K rows of AA as the previous replication. No ranks were tuned on these tables.
- The 4K calibration set consists of 16 new tables numbered 2300 through 2315, with eight keys per table and AA wording. The 16K test consists of 48 disjoint new tables numbered 2400 through 2447, with eight keys per table and AA and BB wording. AA repeats the first record delimiter in the query, BB repeats the alternate delimiter. Each pair of keys spans the two halves of the table. We change only those two values in the swapped world of the pair. The item key links the same question across worlds, policies, models and wordings.
- 0 denotes ordinary attention. All 35 edits use H8 on the 27 query tokens only, one head per layer. For each valid scaled score z at its original origin, use the positive part of the exponential minus its Maclaurin sum from 0 to 8, normalized over valid keys. If all scores are nonpositive, use uniform attention. All arms share a document cache per input and use the same FP32 path on the union of the affected heads, including the reference arm. These unions contain 226 and 246 heads. Comparisons are internal to this run.
- For each layer, arm 1 minimizes the signed loss derivative toward H4 among all 16 heads. H4 is the same operation with degree four. Arm 2 (TV4) retains four heads with largest total variation under H4 before minimizing the derivative. Arm 3 (hard4) retains four with smallest similarity to the raw normalized degree-16 approximation before minimizing the derivative. Ties go to lower head indices. Similarity is one minus total variation.
- Arms 4 through 35 are r00 through r31. For draw i from 0 to 31 use NumPy default_rng(20270200+i) and call permutation(16)[:4] for each of the 28 layers in order. Both checkpoints have the same candidate indices. Within each layer choose one of the four by the same checkpoint-specific derivative. There is no direct random choice of the final head.

## metrics/power_panel.csv.gz

There are 129,024 data rows plus a header. The 16 fields are listed below. No prompt, record value, answer text, token ID, generation, model file, host detail or credential is included.

| Field | Definition |
|---|---|
| model | Checkpoint size |
| cluster, item | 20-character table and question digests from the shared synthetic generator |
| length, format | 4096 and 0 for calibration AA, 16384 and 1 or 2 for test AA or BB |
| query | Zero-based key index in 0 through 7. Adjacent even and odd indices are swap partners |
| position | Zero-based position of the answer word in the document |
| world | 0 original, 1 swapped for this pair of keys |
| arm | Policy index from 0 through 35 |
| hit | Correct first word under unrestricted top-one prediction |
| bank_hit | Correct first word under top-one prediction among 64 table words |
| in_bank | Unrestricted top-one prediction is in the 64-word set |
| nll, bank_nll | Natural-log negative log probabilities of the correct word over both spaces |
| foil | Unrestricted prediction is the other word in the swap |
| gap | Correct-word logit minus partner-word logit |

## Comparisons fixed before scoring

Each question passes when both worlds produce the correct first token. Compute this indicator separately for every physical policy. Never multiply averaged rates. The primary contrasts compare TV4 at 0.6B and hard4 at 1.7B with ordinary attention, the alternative of the two shortlist rules and the average of 32 new draws. The other 12 contrasts compare the 4K choice among ordinary, TV4 and hard4 with ordinary, the mean winner over all 496 pairs of random draws plus ordinary in each choice, and full derivative search. Each family pools two checkpoints, two test prompts and three comparisons. A comparator is beaten throughout only if all four adjusted lower bounds are positive. Also report the winner among ordinary and all 32 draws on the short calibration set. All 4K choices maximize the number of passed questions, breaking ties by lower unrestricted mean loss and then lower arm index. All decisions are shared across the two test wordings.

Use one 12-comparison adjustment for each family and metric. Secondary metrics are paired hits in the 64-word set, mean unrestricted loss per prediction in nats and all four hits on both keys of one swap (192 test swaps per cell). On the test set, report Spearman correlations for the 32 candidate sets against their 4K paired rates, using average ranks for ties. Correlations and rank counts are descriptive.

Independently resample 48 complete test tables and 32 complete candidate sets, both with replacement. Keep the same draws across models, wordings and policies. Use NumPy default_rng(20270240) with 20,000 multinomial table draws in ascending digest order followed by 20,000 multinomial mask draws in arm order. Recompute the 496 distinct slot pairs on each draw. Slots can contain copies of one mask. Standardize each deviation from the original estimate by the sample standard deviation of that contrast across draws. Take the linear 95th percentile of the largest absolute standardized deviation in each family to form symmetric simultaneous intervals. Do not infer a direction for an invariant contrast. Also report intervals resampling tables only. All intervals are conditional on calibration. This empirical resampling does not cover pretraining, checkpoint selection or all earlier exploration.
