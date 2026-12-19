# A paired replication of positive powers in key lookup

This release contains two de-identified numerical tables and their checksums. There are no prompt strings in the tables, token IDs, output text, model parameters, credentials or host identifiers. The [calibration data](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111) and [earlier comparison](https://github.com/song44444/softmax-/tree/3061027a693783976a9cce456bacad10a40637af) are independent archives. The comparison of power nine with the clipped eighth-degree remainder was chosen after the earlier comparison. The primary criterion below was fixed internally before the new evaluation. This is not a public preregistration.

## Model and data

Each checkpoint uses a separate fixed mask of 28 heads selected on 64 previous retrieval queries. Within each layer choose the smallest signed derivative of answer loss along the H4 intervention. Qwen3-0.6B uses revision c1899de289a04d12100db370d81485cdf75e47ca and Qwen3-1.7B uses revision 70d244cc86ccca08cf5af4e1e306ecf908b1ad5e. Document attention is shared across arms within model and condition. Only selected heads in the 27-token question suffix change. Their baseline and modified attention calculations use the same FP32 path.

The 128 tables are new binding-v1 indices 1700 through 1827. Each contains eight target queries, one per depth octile. In each exchange, two targets in opposite halves trade their values. Both checkpoints use identical stimuli. At each length the query wording agrees with the record ending. A uses “has value:” and B uses “maps to:”. In the 16K conditions the two wordings preserve key and value positions. The 4K and 16K inputs share queries, target answers and depth octiles. The longer version changes positions and the number of distractors.

## metrics/power_swap.csv.gz

The 122,880 rows cross 128 tables, eight queries, two models, three conditions, two worlds and ten arms. There are 1,024 paired queries per model and condition.

- model is 0.6B or 1.7B. cluster and item are 20-hex identifiers for each table and query. These identifiers are shared across all comparison axes.
- length is the document length in tokens. format is 0 for 4K AA, 1 for 16K AA and 2 for 16K BB. query is the within-table index from 0 to 7. position is the zero-based document offset of the value. world is 0 before and 1 after the exchange.
- arm is 0 for dense softmax, 1 for H8, 2 for H4 and 3 through 9 for positive powers 5, 7, 9, 11, 13, 17 and 21 in that order. Thus the ninth power has arm code 5.
- Hn normalizes the positive part of exp(z) minus its Maclaurin sum through degree n, where z is the unshifted scaled score. Pure powers normalize max(z,0) raised to the indicated power. When no visible score is positive all modified rules fall back to uniform attention on visible keys.
- hit identifies a correct unrestricted next token. bank_hit scores that token only against the 64 candidate words. in_bank checks membership of the unrestricted winner in the bank. hit equals bank_hit times in_bank.
- nll and bank_nll are correct-word losses in nats, unrestricted and restricted to the bank. foil identifies an unrestricted winner equal to the alternative word. gap is the correct logit minus the alternative logit.

## Contrasts

The primary endpoint requires two unrestricted hits on a query, one in each world. Compute paired differences in percentage points. Resample 128 whole tables with replacement jointly across both checkpoints, conditions and arms, using 20,000 multinomial draws with NumPy default_rng seed 20270103 and table codes in lexical order. Within each outcome and comparison family, use the 95th percentile of the maximum absolute centered deviation divided by the bootstrap standard deviation of each estimable contrast.

1. The primary family has six comparisons of power nine minus H8. The replication criterion requires a strictly positive simultaneous lower bound for 0.6B, 16K AA. The remaining five conditions probe transfer.
2. The secondary family has six comparisons of power nine minus ordinary attention.
3. The interaction family uses the primary differences. Compare 16K AA minus 4K AA and 16K BB minus 16K AA for both models, plus 1.7B minus 0.6B in each condition. These seven differences share a family.
4. The power family compares power nine with the other six powers in all six cells, giving 36 contrasts. H4 is a descriptive reference.

An interval for one family does not control error across all families or across earlier studies. Differences between checkpoints include differing selected heads. The measured task is a matched continuation with synthetic records.

## metrics/power_spectrum.csv.gz

An exploratory diagnostic was added during the fifth study, before opening the new accuracy results. It uses the 16 tables 1700 through 1715 already included in the paired comparison. It does not add independent examples, change any answer scores or affect the replication criterion.

We observe all heads at the final token of the question in the original, unswapped AA world only. Each checkpoint uses its ordinary trajectory in both lengths, retaining the same dense calculation for selected heads as in the baseline. The numerical checks compare final hidden states with a separate call to that baseline. All distribution comparisons below use fixed raw scaled scores. The target is the token position holding the queried key's value in the original document.

There are 28,672 records indexed by model, cluster, length, layer and head. The cluster code matches the preceding table. Head and layer numbers start at zero. selected identifies the single retrieval-selected head in that layer. Each record averages n=8 queries. valid counts rows with at least one positive score. Statistics are serialized to ten significant digits.

- s16 is one minus total variation from softmax to the normalized degree-16 Taylor polynomial. neg and pos are the positive parts of the negated smallest score and largest score respectively. sm_peak and sm_target are the largest ordinary attention weight and the weight at the target position. All five use n as denominator.
- The remaining columns average over valid rows only, with a zero placeholder if valid is zero. For p equal to 4 and 8, append p as a suffix to the field names in the following bullets.
- On the positive support let S_m be the sum of score powers z^m, and define pi_m proportional to S_m/m! over all m greater than p. The normalized rectified remainder H_p is a mixture of the normalized positive powers P_m with weights pi_m. first is pi_(p+1), first_two adds pi_(p+2), and degree is the mean order in the mixture.
- tv_first is the distance between H_p and P_(p+1). tv_sm and tv_sm_first compare ordinary softmax with H_p and P_(p+1) respectively. All distances are total variation in [0,1].
- peak and peak_first are the largest weights under H_p and P_(p+1). target and target_first are the weights at the target position under these same two distributions.
- tv_h4_pow9 is the additional distance from H4 to the normalized positive ninth power.

Coarse statistics of a fixed attention row cannot establish causal effects on a task score. The selected and remaining heads are observational groups.

## Additional selection analysis on the same scores

An exploratory analysis fixed during the run uses registry indices 1700 through 1715 at 4K only to choose among ordinary attention and the seven positive powers. It first maximizes unrestricted paired success, then minimizes the mean full-vocabulary loss, then prefers the earlier menu entry. The menu order is ordinary attention followed by increasing power. The shared rule averages the two checkpoints' calibration objectives and chooses one common entry. The separate rule selects one per checkpoint. Indices 1716 through 1827 supply 896 test pairs for each condition. This reanalysis does not add independent replication items.

Use ascending original table indices for the selection analysis. For each checkpoint and context compare the separate rule with softmax, power nine, H8 and the shared choice in one family of 24 contrasts. Compare the equal-checkpoint average difference between separate and shared choices in a family of three contrasts. For the conditional test intervals use 20,000 whole-table draws of 112 test tables with seed 20270105. Report the stability of each rule separately using 20,000 whole-table resamples of the 16 calibration tables with seed 20270106.
