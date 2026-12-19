# Single-word reading transfer across lengths and evidence positions

This independent numerical supplement tests a fixed mask from the [main release](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111). The archive contains a codebook, a SHA-256 manifest and 18,900 rows of de-identified numerical metrics. No passages, answers, question texts, token IDs or model weights are included.

## Source and scope

The source is the [Stanford Question Answering Dataset v1.1](https://rajpurkar.github.io/SQuAD-explorer/) by [Rajpurkar, Zhang, Lopyrev and Liang (2016)](https://aclanthology.org/D16-1264/). The source dataset is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The input construction selects single-token gold spans from the development set and combines the unchanged source paragraphs with additional training-set paragraphs. This is an altered experimental protocol. Its results are not official SQuAD scores.

There are 540 eligible questions on 418 paragraphs in 46 articles. At least two annotations agree exactly on the same answer span. The answer is a single English word of at least three letters and a single leading-space continuation token. The target is unique in the paragraph and absent from the query. Distractor paragraphs exclude the answer word and the gold token. No model outputs were used for screening.

Use Qwen3-0.6B (c1899de289a04d12100db370d81485cdf75e47ca). From retrieval_direction in the main release, select the smallest signed H4 loss derivative within each layer. The 28 heads are fixed. Only the query suffix is changed. Each document cache uses ordinary attention and is shared by every arm.

## metrics/passage.csv.gz

- model is 0.6B. cluster and item are 20-hex pseudonyms for the source article and the question. Each item is evaluated in all 35 conditions.
- mode is 0 for the source paragraph alone, 1 for near evidence at 4K, 2 for near evidence at 16K, 3 for far evidence at 16K and 4 for 16K with the source paragraph replaced by an unrelated paragraph. Modes 1 and 2 keep the same distance to the document end. Modes 2 and 3 use exactly the same segments, reordered at equal length. Modes 2 and 4 differ by at most three tokens in length.
- arm is 0 for dense softmax, 1 for H8, 2 for weighted-score matching, 3 for entropy matching, 4 for largest single-key probability matching, 5 for H4 and 6 for fixed attention temperature 0.67. Matching uses all visible keys, with a target H8 evaluated on each arm's own current row. The inverse temperature is fit by 20 bisections on [0,32]. Hn normalizes the nonnegative part of exp(z) minus its degree-n Maclaurin polynomial on raw scaled attention scores. Hn and matched controls use the uniform distribution when no scores are positive.
- length counts document tokens including the instruction. query counts suffix tokens. offset is the gold token's zero-based absolute document position or -1 for mode 4.
- hit is full-vocabulary first-token accuracy. in_pool records whether the full winner belongs to the candidate pool. pool_hit is first-token accuracy restricted to that pool. The pool contains leading-space single-token English words from the original gold paragraph, even under mode 4. It is an oracle diagnostic. It is never appended to the prompt. hit equals in_pool times pool_hit.
- nll and pool_nll are negative log probabilities of the gold word in nats. Their difference is the negative log probability mass assigned to the pool. margin is the gold logit minus the highest non-gold logit in the full vocabulary.

## Paired analysis

The primary family compares H8 with arms 0, 2, 3 and 4 on the mean across near and far 16K placements within each question. Subtract each corresponding effect under mode 4 for the other four primary contrasts. All eight simultaneous lower bounds on unrestricted accuracy must be positive to support the full transfer criterion. Secondary contrasts compare H8 to every other arm separately in all five modes. Interactions compare mode 2 minus mode 1 and mode 3 minus mode 2 for the four main contrasts.

Resample whole source articles with replacement, weighting by the actual number of questions in each draw. Keep every condition of every selected item together. Use 20,000 draws with NumPy default_rng seed 20261230. Adjust each family and outcome separately using the 95th percentile of the maximum absolute centered bootstrap deviation standardized by each contrast's own bootstrap standard deviation. Inference conditions on one checkpoint, its selected heads, the sampled background passages and the filtering rule.
