# Matching the log slope of residual attention at the largest score

This release tests whether simpler row functions reproduce the behavior of eighth- and sixteenth-degree subtraction. The question arose from an earlier [clinical head profile and synthetic swap experiment](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111). The profiles are reused without modification. All scored tables are new. The comparison plan was recorded internally before scoring. Four additional controls were specified after the first synthetic floating-point check and before scoring any table, including the smoke test. There was no public preregistration.

## Checkpoints and masks

Use Qwen3-0.6B at c1899de289a04d12100db370d81485cdf75e47ca and Qwen3-8B at b968826d9c46dd6066d109eabc6255188de91218. For each checkpoint rank all query heads by similarity of ordinary attention to the normalized degree-16 Maclaurin polynomial, smallest first. This is a global ranking measured on the earlier four-patient 12K LongHealth calibration set. Take the first 90 of 448 and 230 of 1,152 heads, respectively. The compressed profile has SHA-256 237c02c5d9cb2c269a7bb4ebecd73c155b653d9736803aaee909c9e6917ec8b0. Check both the stored flags and the independently reconstructed ranks.

Only the suffix changes. Every arm, including ordinary attention, uses the same FP32 score and value path for selected heads with TF32 disabled. The prefix is computed with ordinary attention. Scores are valid causal post-RoPE dot products scaled by the inverse square root of the head dimension, without a row translation. All weights are normalized within their rows. For rules that require positive scores, use a uniform distribution over valid keys if none is positive. Each rule computes its own scores at each successive layer.

## Arms

For x positive, let R_d(x) equal exp(x) less its Maclaurin sum through d. H_d gives zero weight to nonpositive scores and uses R_d otherwise. Let m be the largest positive score, t = x/m, r = d+1 and a = m + m^(d+1)/(d! R_d(m)). The controls use positive scores only with weight Q_b = t^b exp((a-b)(t-1)). These controls share the derivative of log R_d at m. At fixed scores the prefix probabilities in descending score order increase from Q_0 to Q_kappa to H_d to Q_r to Q_a, with kappa = (a-m)(a-d). This ordering does not rank downstream accuracy.

| Code | Arm | Unnormalized weight |
|---|---|---|
| 0 | SM | exp(x) on all valid keys |
| 1 | C | exp(x) on positive scores |
| 2, 3 | H8, H16 | R_d on positive scores for d=8, 16 |
| 4 | T0.40 | exp(x/0.40) on all valid keys |
| 5, 6 | P9, P17 | t^9 or t^17 on positive scores |
| 7, 8 | exp8, power8 | Q_0 or Q_a for d=8 |
| 9, 10 | exp16, power16 | Q_0 or Q_a for d=16 |
| 11, 12 | curve8, mix8 | Q_kappa or Q_r for d=8 |
| 13, 14 | curve16, mix16 | Q_kappa or Q_r for d=16 |

## metrics/power_peak.csv.gz

122,880 predictions. Tables 2800 through 2863 use the same eight target keys across four conditions, with the same relative depth bin across lengths. Every exchange pairs a key in the first half with one in the second half. We score eight original queries together and both affected queries together in each of four swapped versions. Secondary inspection of earlier tables motivated this new test. Table 2799 is used only for smoke testing.

| Field | Definition |
|---|---|
| model | 0.6B or 8B |
| cluster, item | 20-hex pseudonyms for the table and the queried key |
| length, format | 4096 or 16384 before wrapping. 0 for AA, 1 for BB, 2 for chat. The shorter condition uses AA only |
| query, position | Zero-based query number and original token offset. Consecutive indices starting with each even index are exchange partners |
| world | 0 original, 1 after swapping the two values |
| arm | Integer 0 through 14 above |
| hit, bank_hit | Correct first token under unrestricted decoding and when restricted to the 64 possible value tokens |
| in_bank | Unrestricted winner is one of the 64 tokens |
| nll, bank_nll | Correct-token negative log probabilities in nats under the two normalizations |
| foil, gap | Unrestricted winner is the partner's value, and correct minus partner score before output softmax |

AA uses the original shared cue for records and queries. BB rewrites both to a second matched cue. The chat condition wraps the AA table and uses a direct question and assistant prefix. It changes several prompt features together. All three long conditions preserve the original target offsets before wrapping.

## Estimands and decision rules

In each cell require all four unrestricted predictions in the same two-key exchange to be correct. This gives 256 groups. Also report per-key success in both worlds over 512 keys, both success measures under the 64-token restriction, and mean unrestricted loss over 1,024 predictions. The restricted scores exploit knowledge of the possible tokens.

Use a paired whole-table bootstrap with 20,000 multinomial resamples of 64 tables in sorted digest order, NumPy default_rng seed 20270305. Use the 0.95 higher empirical quantile of the largest absolute centered bootstrap contrast divided by its fixed bootstrap standard deviation. Report no interval for constant contrasts. Differences in rates are in percentage points. For each outcome separately, use three families.

- 96 comparisons of H8 and H16 to SM, C, T0.40, the corresponding fixed leading power, Q_0 and Q_a over two checkpoints and four settings. The primary check requires the lower limits for H16 minus T0.40 at 8B to exceed zero on both long AA and long BB, using four-correct success.
- 32 additional comparisons to Q_kappa and Q_r, correcting these separately without changing either original family.
- 18 comparisons of H16 minus H8 including eight direct differences, six changes relative to long AA within checkpoints, and four differences between checkpoints. The length effect subtracts short AA from long AA. BB and chat effects subtract long AA. A reversal requires opposite resolved directions and a resolved checkpoint contrast.

Intervals do not account for other studies or tuning across the entire research history. Overlap with zero does not show equivalence. Neither checkpoint nor prompt contrasts isolate the causal effect of model size or one individual token. The repository contains numeric predictions and head summaries, a codebook and checksums. It omits model weights, source texts, patient records, generated strings and access details.

## metrics/power_probe.csv.gz

This supplementary measurement was specified after deriving the bounds and before any model scored the new tables. It adds no scored arm and no independent test items. Use the first 16 of the 64 registered tables, 2800 through 2815, at 4K and 16K AA. Each original-world input is the same as in the parent study. Check the parent configuration, full stimulus digest and final hidden state. Recompute every query head at the last suffix token on the ordinary trajectory. The 51,200 rows cover 448 and 1,152 heads, 16 tables and two lengths. Each row aggregates the same eight queries.

| Fields | Meaning |
|---|---|
| model, cluster, length | Same checkpoint, table and budget as in the prediction table |
| layer, head | Zero-based query head coordinates |
| selected | Earlier global clinical mask flag |
| n, valid | Eight queries and number of queries with at least one positive score |
| s16 | One minus total variation of ordinary attention and the normalized unshifted Taylor polynomial through 16 |
| neg, pos | Magnitude of the most negative score and largest positive score, each floored at zero before averaging |
| sm_peak, sm_target | Ordinary maximum probability and probability at the original answer token in the input |

All five statistics above average all eight queries. Each name below has suffix 8 or 16 for the removal degree. These are averages over the positive-support queries. The stored value is zero if no query has positive support. Recombine with the valid counts, not an unweighted mean across tables.

- temp, a, kappa and bstar are m/a, the conditional mean order at the largest positive score, the scaled log curvature and a coefficient defined below.
- tv_sm, tv_cut and tv_lead give TV from H_d to SM, the positive exponential cutoff and the leading power P_(d+1).
- tv_exp, tv_curve, tv_mix, tv_power and tv_star give TV from H_d to Q_0, Q_kappa, Q_r, Q_a and Q_bstar respectively.
- tv_inner is TV between Q_kappa and Q_r. tv_outer is TV between Q_0 and Q_a.
- peak and target are the largest weight under H_d and the weight on the answer token's input position. They do not score the output vocabulary.

For the smallest positive ratio t, write Z=t-1-log(t) and F=log R_d(m)-log R_d(mt)+a(t-1). The coefficient bstar is F/Z for non-tied scores, with a numerically equivalent stable expression used for near ties. For exact ties any shift in the permitted range gives the same normalized row. The coefficient minimizes the range of the log weight ratio on the observed positive support. This is not a minimization of TV. No new inference arm uses bstar.

After aggregating within a head, use equal head weights. To compare selected and remaining heads in the same layers, keep layers with both groups, average each group separately in each layer and give each layer its selected-head count as weight for both groups. Omit unsupported heads for conditional summaries and require both groups to have support in a paired layer. Per-table ranges of the selected-head means are descriptive. Numeric fields have ten significant digits. The summaries are observations of fixed attention rows, with no accuracy claims inferred from their ordering.
