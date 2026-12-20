# Testing two previously selected temperatures on fresh tables

This branch contains a separate replication of the 16K retrieval comparison. The two reference temperatures were fixed using a prior experiment. The prior experiment's eight-question batches selected the full-support 0.30 arm. Its matched two-question batches selected the positive-support 0.40 arm. Here every original pair and its corresponding exchange use batches of two in the same order. The new tables are all test data. No tuning uses their outcomes. This is an internal protocol fixed after looking at earlier cohorts, with no public preregistration.

## Design

Qwen3-8B at b968826d9c46dd6066d109eabc6255188de91218. Use the 230 lowest-similarity heads among 1,152 on the four-patient LongHealth calibration profile. The profile SHA-256 is 237c02c5d9cb2c269a7bb4ebecd73c155b653d9736803aaee909c9e6917ec8b0. The similarity is one minus total variation from the normalized degree-16 Maclaurin polynomial. The head set and the two prompts are unchanged. Use ordinary document attention and edit only the 27-token query suffix. The designated heads use the same FP32 evaluation path with TF32 off, including in the unmodified arm. Table indices 4000 through 4127 are held out. Index 3999 is a software check and contributes no data. Questions and records end with the same cue within each wording, original AA or rewrite BB. Each pair includes one key in each half of the table.

Let x be a valid causal, scaled, post-rotation attention score without translation. T_d is the Maclaurin polynomial of exp through degree d, R_d = exp minus T_d. H_d normalizes R_d on x > 0 and sets other weights to zero. Let m be the largest positive score, t = x/m, r = d+1, a = m + m^(d+1)/(d! R_d(m)), and ell = log(r! R_d(m)/m^r). Normalize each rule across keys. With no positive score, a positive-support rule falls back to uniform over valid keys.

## metrics/power_lock.csv.gz

The 73,728 rows cover 128 tables, two wordings, eight queries per table, two versions and 18 arms.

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

## Analysis

Each wording provides 512 exchanges. The primary endpoint is retrieving both values correctly before and after the exchange with no output restriction. Three secondary endpoints are per-key success in both versions, both keys and versions correct within the 64 eligible values, and mean correct-token negative log probability in nats. Accuracy is reported as a percentage and differences in percentage points.

Compare H16 and arm 3 (Exp16) separately against arms 0, 7 and 14, and compare H16 against Exp16. Arm 7 uses all keys at 0.30. Arm 14 uses positive keys at 0.40. Include both wordings in a family of 14 per endpoint. A second family of 56 per endpoint compares each intervention with each of 14 fixed arms (0, 1 and 6 through 17) in both wordings.

Sort by table pseudonym. With NumPy default_rng(20270401), draw 20,000 multinomial vectors with 128 trials and equal probabilities for the 128 tables. Pair the resampling of all methods, queries, versions and wordings. Use the higher 0.95 quantile of the maximum absolute centered deviation divided by the estimated bootstrap standard deviation (ddof 1). Constant differences get no interval. A method passes the two-reference criterion only if all four corresponding lower limits in the primary family are above zero. H16 and Exp16 meet the equivalence criterion for the primary rate if both primary intervals for their differences lie strictly inside five points on either side of zero.

No model weights, text, token sequences, individual activations or source identifiers are included. The code and paper are separate.
