# Do terms beyond the leading monomial change lookup?

This standalone numerical release uses the [original head selection](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111) and the [prompt of the shape study](https://github.com/song44444/softmax-/tree/6422aa4b2ff62c05ecc0777222e74a965198b900). The two files in metrics are de-identified numerical outcomes and per-table averages. They contain no questions, answers, token IDs, model weights, credentials or machine identifiers.

The model is Qwen3-0.6B revision c1899de289a04d12100db370d81485cdf75e47ca. The one selected head in each layer has the smallest signed H4 loss derivative in the 0.6B portion of the retrieval_direction calibration. Document attention is shared. Only the selected heads in the 27-token query suffix change. We test a fixed continuation on 128 new tables from binding-v1, indices 1500 through 1627. Each has eight targets spanning the eight depth octiles. Adjacent queries in index order point to opposite halves. An exchanged world swaps the two values at a pair of targets, leaving the key locations fixed.

## Arm codes

- 0 is dense softmax on the shared FP32 evaluation path.
- 1 is H8. Hn normalizes the nonnegative part of exp(z) minus its degree-n Maclaurin sum on visible, scaled attention scores z.
- 2 and 3 are respectively the all-key and positive-key temperature projections matching the H8-weighted mean score.
- 4 and 5 normalize the fifth and ninth powers of the positive part of the score.
- 6 adds a fixed exponential factor exp(z/10) to the ninth power by multiplication.
- 7 fits a temperature on positive keys to match the H8 probability of the most likely single key.
- 8 is H4.
- 9 multiplies the positive ninth power by exp(bz) and fits b to the H8-weighted mean score.

Each fit uses 20 bisection steps on the arm's own row. Temperature projections constrain inverse temperature to [0,32]. Arm 9 constrains b to [0.1,1]. The fallback when no score is positive is uniform over visible keys for all arms except ordinary softmax.

## metrics/bracket_swap.csv.gz

20,480 rows from 128 tables, eight queries, two worlds and ten arms.

- model is 0.6B. cluster and item are 20-hex table and query codes. Both worlds and all policies of one query have the same item code.
- length is 16384. format is 0 for the continuation. query and position give the zero-based question index and the document offset of the value. world is 0 for the original and 1 for the swap. arm is defined above.
- hit and bank_hit mark a correct unrestricted or 64-word first prediction. in_bank marks an unrestricted winner in the table bank. hit equals bank_hit times in_bank.
- nll and bank_nll give unrestricted and bank-restricted correct-word losses in nats. foil marks an unrestricted winner equal to the alternative value. gap is the correct logit minus the alternative logit.

The primary endpoint requires unrestricted hits in both worlds. The eight primary arm contrasts are 1−5, 1−6, 1−9, 8−4, 1−8, 1−3, 1−7 and 1−0. The five auxiliary contrasts are 1−2, 9−3, 9−7, 5−0 and 6−0. Resample whole tables jointly over all conditions 20,000 times with NumPy default_rng seed 20270101. Within each family and outcome, use the 95th percentile of the maximum absolute centered bootstrap deviation standardized by each contrast's bootstrap standard deviation. Only estimable primary simultaneous intervals strictly inside (−2,2) percentage points qualify for the chosen practical margin. This is a task-specific difference in mean rates. It does not imply agreement on individual examples.

## metrics/bracket_projection.csv.gz

640 rows from 128 tables and five comparisons with H8. The model, cluster, length, format and arm fields use the same coding. Rows are diagnostics for arms 3, 5, 6, 7 and 9, computed on the same H8 trajectory. These computations are separate from the task scores on each intervention's own trajectory. rows counts the 12,096 attention rows for 16 query-world examples, 27 suffix tokens and 28 heads. The remaining fields average those observations within a table.

- beta is the coefficient on z in the log weight. It is zero for the pure ninth power and 0.1 for arm 6 on nonfallback rows. Let q be the evaluated distribution and h the corresponding H8 distribution.
- tv is total variation from q to h. sm_tv compares ordinary softmax with h. kl is forward KL(h || q) in nats with negative roundoff clamped to zero.
- moment, entropy_err and peak_err are absolute differences in weighted score, entropy in nats and largest single-key mass.
- variance_diff, entropy_diff and peak_diff are the signed differences q minus h for score variance, entropy and peak.
- fallback is the fraction of rows without any positive score. cap is the fraction with inverse temperature above 31.999 for arms 3 and 7, or a coefficient above 0.99999 for the three power controls.

The fixed-coefficient power controls have no fitted objective. Table averages cannot be disaggregated into head-level scores.
