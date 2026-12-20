# Fixed temperatures, a clinical movement bound and matched query batches

The two main experiments address separate questions. They were designed after the first peak-slope accuracy results. Choices were recorded internally before collecting these new measurements. This is not a public preregistration. All identifiers and metrics below are numerical or coded. No patient rows, questions, labels, model weights or raw token IDs are included.

## Frozen choices and functions

Use Qwen3-0.6B at c1899de289a04d12100db370d81485cdf75e47ca and Qwen3-8B at b968826d9c46dd6066d109eabc6255188de91218. For each checkpoint rank all query heads by similarity of ordinary attention to the normalized degree-16 Maclaurin polynomial, smallest first. This is a global ranking measured on the earlier four-patient 12K LongHealth calibration set. Take the first 90 of 448 and 230 of 1,152 heads, respectively. The compressed profile has SHA-256 237c02c5d9cb2c269a7bb4ebecd73c155b653d9736803aaee909c9e6917ec8b0. Check both the stored flags and the independently reconstructed ranks. The diagnostic additionally uses Qwen3-1.7B at 70d244cc86ccca08cf5af4e1e306ecf908b1ad5e with 90 of 448 heads. Hard always refers to this calibration ranking and never to a current test label or outcome.

Let x be a valid causal, scaled, post-rotation attention score without translation. T_d is the Maclaurin polynomial of exp through degree d, R_d = exp minus T_d. H_d normalizes R_d on x > 0 and sets other weights to zero. Let m be the largest positive score, t = x/m, r = d+1, a = m + m^(d+1)/(d! R_d(m)), and ell = log(r! R_d(m)/m^r). Normalize each rule across keys. With no positive score, a positive-support rule falls back to uniform over valid keys.

## metrics/power_ladder.csv.gz

36,864 predictions from Qwen3-8B. Only question suffixes are intervened on. All arms including the baseline use the same FP32 path for the designated heads with TF32 off. Table indices 3000 through 3015 calibrate a single temperature shared by both prompts. Tables 3016 through 3063 test the frozen choice. The two prompts match record and query cues using either the original form (AA) or a rewrite (BB). Each exchange pairs targets in opposite halves of the table. Table 2999 was reserved for code checks.

| Field | Definition |
|---|---|
| model | 8B |
| cluster, item | 20-hex pseudonyms for the table and query key |
| length, format | 16384 document tokens, 0 for AA or 1 for BB |
| query, position | Zero-based query number and original token offset. Consecutive indices starting with each even index are exchange partners |
| world | 0 original, 1 after swapping the two values |
| arm | Code below |
| hit, bank_hit | Top-one correct unrestricted and within 64 value tokens |
| in_bank | Unrestricted winner belongs to these 64 |
| nll, bank_nll | Correct-token negative log probabilities in nats under the two normalizations |
| foil, gap | Unrestricted winner equals partner value and correct minus partner score before output softmax |

Arm 0 uses exp(x). Arm 1 restricts it to positive scores. Arms 2 through 5 use d=16. Arm 2 is H16. Arm 3 is exp(a(t-1)) on positive scores. Arm 4 uses the same temperature m/a on all valid keys, falling back to ordinary attention without a positive key. Arm 5 uses t^r exp(ell(t-1)) on positive keys. Arms 6 through 11 use exp(x/T) for T in 0.20, 0.30, 0.40, 0.50, 0.60, 0.80. Arms 12 through 17 restrict the respective temperatures to positive scores. Temperature applies to attention only.

A complete exchange requires both keys correct in both worlds, unrestricted. There are 128 calibration exchanges pooled across wordings and 192 test exchanges per wording. Pick the fixed arm with the most complete calibration exchanges, then lower mean NLL, then full support, then higher temperature. Repeat within each support. Also report per-key both-world success, restricted complete exchanges and NLL. Twenty contrasts per metric cover the selected comparisons. Another family has 56 contrasts against individual fixed arms. Reuse whole-table multinomial draws within each family and take the 95th percentile (higher) of the maximum absolute centered mean deviation divided by its bootstrap standard deviation. No decision from a constant contrast. The 20,000 test draws with NumPy default_rng(20270315) condition on the frozen choices. Another 20,000 calibration draws with seed 20270316 describe choice stability. Sort each split by table pseudonym.

## metrics/power_cap.csv.gz

12,288 rows of head aggregates. Reuse 16 previously evaluated LongHealth patients, 314 questions per length after duplicate-option exclusions. At the final valid question token, use scores recomputed in FP32 on an ordinary BF16 model trajectory and diagnose normalized rows in FP64. The diagnostic never replaces model weights or attention outputs. The questions, groups and lengths are repeated measures.

| Field | Definition |
|---|---|
| model, length, degree | 0.6B, 1.7B or 8B, length condition 12288 or 24576, d in 4, 8, 16 |
| layer, head, hard | Zero-based layer and query head, with a frozen selection flag |
| n, valid | Total questions and count with a positive maximum |
| cert | Count attaining m at least 17.772, 22.355 or 31.263 for d = 4, 8 or 16. With at most 32,768 keys this guarantees TV(H_d,SM) at most 0.05 |
| still | Count with TV(H_d,SM) at most 0.05 |
| poor, pospoor | Counts with TV to SM at least 0.50 using T_d on all scores or only positive scores, respectively. In the latter case retain exp on nonpositive scores |
| poor_still, poor_cert, pospoor_still, pospoor_cert | Intersection counts for the named events |
| peak | Mean of max(0,m), counting zero if no positive key |
| tv_raw, tv_pos, tv_edit | Mean TV from SM for the two fits and H_d |
| tv_lead, tv_slope, tv_secant, tv_cut | Mean TV from H_d for positive-support t^r, t^r exp((a-r)(t-1)), t^r exp(ell(t-1)) and exp(x) |

Means include all 314 questions. TV is half the sum of absolute differences between normalized weights. Report coverage as cert divided by still, and the share with small movement among each type of poor fit using its own denominator. Leave undefined ratios empty. Counts across heads do not represent independent observations.

## metrics/power_layout.csv.gz

This numerical sensitivity check was added after inspecting the peak study and before scoring the new temperature tables. Its 79,872 rows are new predictions for existing queries. Do not count them as independent questions. The column definitions are those of power_ladder above. Only the original world (0) is recomputed. Evaluate each adjacent pair of questions in its own batch, keeping the original order. Swapped questions already used this layout. Replace the ordinary world in the parent by joining on the first nine coordinates exactly and keep the swapped rows from the parent. All published values are from actual runs, including numerically identical reruns if present.

- For table codes from indices 2800 through 2863, use the peak-slope study. This contributes 61,440 rows for 0.6B and 8B, with original 4096 and 16384, rewritten 16384 and a chat-formatted direct question at 16384. Chat uses format 2. Length and target position are relative to the underlying document. Arms in order from zero are SM, cutoff, H8, H16, T40, P9, P17, Exp8, Pow8, Exp16, Pow16, Curve8, Mix8, Curve16 and Mix16. These are the exact choices and identifiers of power_peak.csv.gz.
- For table codes from indices 3000 through 3063, use power_ladder in this release. This contributes 18,432 rows for 8B with the same arm order as that table. Apply the original calibration and test split. Keep the original analyses as primary.
- Check that all observed table codes occur in exactly one of the two parent sets. The first 20 lowercase hex characters of SHA-256 over the ASCII string `binding-v1/block/{g}` give the cluster code for integer table index g. Append `/item/{q}` before hashing for the item code of zero-based query q.
