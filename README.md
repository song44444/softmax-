# Attention shape controls on 128 new 16K lookup tables

This separate archive accompanies the earlier [main numerical release](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111). It contains aggregate diagnostics and numerical outcomes of synthetic lookups. It contains no prompts, case text, answers, token IDs, model parameters or machine information. Both gzip files are covered by SHA256SUMS.

The model was Qwen3-0.6B at revision c1899de289a04d12100db370d81485cdf75e47ca. The head mask is fixed by the 0.6B rows of retrieval_direction from the main release. Select the head with the smallest signed H4 loss derivative in each of 28 layers. Only query suffix attention on these heads changes. Baseline document encoding is shared. The question and Key prompts share a cache. The chat wrapper prepends three tokens and uses its own cache.

The 128 held-out tables use generator binding-v1, indices 1200 through 1327. Each has eight queries spanning the eight depth octiles and four pairs of targets in opposite halves. Each query is tested in the original world and in a world where its target value and the paired target value have been interchanged. Scores are computed for the first answer token. The 64-word bank contains all distinct values occurring in the table and is used only for a restricted ranking diagnostic.

## Common fields and arms

- model is 0.6B. cluster and item are 20-hex synthetic table and query codes. Both worlds of a query share the same item code.
- length is 16384 before any wrapper. format is 0 for Key continuation, 1 for the direct question and 2 for the chat template with thinking disabled. Query suffix lengths are 27, 27 and 36.
- arm is 0 for dense softmax, 1 for H8, 2 and 3 for mean-score matching, 4 and 5 for entropy matching, 6 and 7 for largest single-key probability matching, 8 for H4, and 9 for fixed attention temperature 0.67. The three even projection codes use every visible key. The corresponding odd codes use only strictly positive scores when available.
- Hn normalizes the nonnegative part of exp(z) minus its degree-n Maclaurin polynomial on the visible scaled attention scores z. Hn and its matched distributions fall back to uniform on the visible set if no score is positive. Each projected distribution q is softmax(beta z) on its support, targeting H8 on that arm's own current scores. Use 20 bisections on [0,32] for nonconstant, nonfallback rows. Mean-score matching is the forward KL projection.

## metrics/shape_swap.csv.gz

61,440 observations from 128 tables, eight queries, two worlds, three formats and ten arms.

- query is the zero-based index within a table. position is the zero-based target value offset before template insertion. world is 0 for the original and 1 for the swap.
- hit and bank_hit indicate correct full-vocabulary and 64-word top predictions. in_bank indicates a full-vocabulary winner in the bank. hit equals bank_hit times in_bank.
- nll and bank_nll use the correct word under full and restricted normalization in nats. Their difference is the negative log mass assigned to the bank. foil indicates that the unrestricted prediction equals the paired alternative. gap is the correct word logit minus that alternative's logit.

Combine each query's two indicators with a product for both-world accuracy. The sampling unit is a whole table. The primary family compares H8 with arm 0 and arms 2 through 7 under format 0. The two rewrites form a second family of 14. The 14 changes from format 0 form a third. The six H8 contrasts against arms 8 and 9 form a fourth. Resample paired tables 20,000 times with NumPy default_rng seed 20261229. Within each endpoint and family use the 95th percentile of the maximum absolute centered bootstrap deviation standardized by each contrast's own bootstrap standard deviation. The primary criterion requires seven positive simultaneous lower bounds for unrestricted both-world accuracy under format 0.

## metrics/shape_projection.csv.gz

2,304 per-table summaries from 128 tables, three formats and six projection arms. rows counts all retained head-by-suffix-token attention rows across the 16 query-world cases per table. Each remaining statistic is averaged over these rows. Let h be the H8 distribution on the same current scores as q.

- beta is the fitted inverse temperature. tv is TV(q,h). sm_tv is TV(softmax(z),h). kl is forward KL(h || q) in nats with negative numerical roundoff clamped to zero.
- moment, entropy_err and peak_err are absolute errors in attention-weighted score, entropy in nats, and largest individual key probability.
- variance_diff, entropy_diff and peak_diff compare score variance, entropy and peak using q minus h.
- fallback is the fraction of rows without a positive score. cap is the fraction with beta greater than 31.999.

These diagnostics follow each intervention's own trajectory. They do not compare identical intermediate states across arms. Table averages cannot recover individual per-head rows.
