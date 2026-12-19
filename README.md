# Wording interaction on 64 unseen 16K tables

This release contains one numerical table and a checksum file. It extends the [prompt and projection study](https://github.com/song44444/softmax-/tree/6422aa4b2ff62c05ecc0777222e74a965198b900) and uses the [frozen 0.6B retrieval heads](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111) from the main study. No text, token IDs, model weights, account information or machine identifiers are in the data.

We evaluated Qwen3-0.6B revision c1899de289a04d12100db370d81485cdf75e47ca on binding-v1 tables 1400 through 1463. One head per layer was selected by the smallest signed loss derivative toward H4 in the original 4K calibration. Only query attention in these 28 heads changes. Each table contains eight target positions, one per depth octile. Each neighboring pair of queries targets opposite halves. In world 1 the corresponding two values exchange places. In world 0 the table is unchanged. Each query has the same target offset in the four document and query combinations. Both cues are three tokens and differ at the first two positions. The 27-token suffix keeps all other tokens fixed. The design tests two specific phrasings.

## metrics/cue_swap.csv.gz

The 16,384 rows cover 64 tables, eight queries, four cue combinations, two worlds and four attention policies.

- model is 0.6B. cluster and item are 20-hex synthetic table and query codes shared by all conditions of that table and query.
- length is 16384. format is 0, 1, 2 or 3 for AA, AB, BA or BB. The first letter indexes the document wording and the second indexes the query wording. A is the original wording. B is the equal-length paraphrase.
- query and position give the zero-based query index and answer offset. world is 0 or 1 as above.
- arm is 0 for dense softmax, 1 for H8, 2 for all-key mean matching and 3 for positive-key peak matching. H8 normalizes the positive part of the difference between the exponential and its degree-eight Maclaurin polynomial. Each matching policy fits an inverse temperature to H8 on its own current scores. Matching the mean means matching the attention-weighted score. The peak is the probability of the most highly weighted individual key. The fallback with no positive scores is uniform over visible keys.
- hit and bank_hit indicate a correct top word under unrestricted and 64-word scoring. in_bank marks an unrestricted winner in that set. hit equals bank_hit times in_bank.
- nll and bank_nll give the corresponding losses of the correct word in nats. foil marks an unrestricted winner equal to the exchange partner. gap is the correct word logit minus that partner's logit.

## Analysis

The primary endpoint is the product of both unrestricted hit indicators within each query. Let C = (AA + BB − AB − BA) / 2 on that endpoint. The primary family contains C for H8 and C for the three differences H8 minus each alternative. Evidence favoring an interaction with matching cues over softmax requires positive simultaneous lower bounds on both C for H8 and C for H8 minus dense softmax. There are 12 secondary comparisons within wording combinations and eight auxiliary main effects of the two wording factors. Whole tables are resampled in pairs across all conditions 20,000 times using NumPy default_rng seed 20261231. For each endpoint and family use the 95th percentile of the maximum absolute centered deviation standardized by each contrast's bootstrap standard deviation. Constant contrasts have no reported interval.
