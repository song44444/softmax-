# Fixed queries with all key groups

This branch contains two numerical summaries from a separate exploratory measurement. It reuses the 16 evaluation patients and exactly 314 eligible multiple-choice questions from the LongHealth study. There are no new accuracy observations. The release excludes input text, source identifiers, token IDs, outputs, hidden states, normalization weights and individual score arrays. Each anonymous cluster code indexes one evaluation unit within the experiment. A code carries no source labels.

## Measurement

At the final valid token of each question, keep the unmodified ordinary attention trajectory in BF16. Use the same frozen checkpoint at both lengths. For each layer, cross every query head with the eight key groups at all valid positions in that example. Include the current token and exclude future and padded positions. Compute final dot products in FP32, with TF32 disabled. Scores include the inverse square root of the head size (128). No alternative score is used in the forward pass.

The two outcomes, neg and pos, are max(0, minus the minimum score) and max(0, the maximum score) for the row. The index variant takes these values.

| Index | Definition |
|---:|---|
| 0 | Actual gains on both Q and K |
| 1 | Set the learned coordinate gains on Q to one |
| 2 | Set the learned coordinate gains on K to one |
| 3 | Set the learned coordinate gains on both to one |
| 4 | Use the actual post-rotation directions and set nonzero vector lengths to the square root of 128 |

The first four variants keep the original RMS normalization, precision and rotation. The fifth holds vector lengths fixed after rotation, leaving zeros unchanged.

## Tables

**power_cross.csv.gz** has 163,840 rows. Each coordinate (model, length, layer, head, key, variant) is used once. Length is the document budget 12288 or 24576. Layer, query head and key group are zero-based. The three post-trained Qwen3 checkpoints, 0.6B, 1.7B and 8B, have (layers, query heads per layer) of (28,16), (28,16) and (36,32). For a layer with H query heads the original key is floor(8 times head divided by H). The column n is 314. The last two fields give per-question means of neg and pos. Means are rounded to twelve significant digits.

**power_cross_pair.csv.gz** has 480 rows. Each coordinate (model, cluster, length, variant) is used once. The number of eligible questions n is the weight of this cluster. The four fields own_neg, own_pos, other_neg and other_pos are means over eligible questions, all layers and all query heads. For other, first average the seven keys excluding the head's original key. Each set of 16 clusters pools to the appropriate means of the first table.

## Analysis

Sort clusters by ascending code. Sample the same 16 clusters with replacement for every model, length and condition. Use NumPy default_rng(20270329).multinomial(16, np.full(16, 1/16), size=20000). Within a draw weight by the number of eligible questions. Form two separate families. Each uses the maximum over comparisons of the absolute centered bootstrap estimate divided by its bootstrap standard deviation, with ddof 1. Use the 0.95 quantile with method higher and return no interval for a constant comparison.

The local family has 60 differences. Cross three models, two lengths and two outcomes with five contrasts. They are original minus other keys, original minus variant 2, original minus variant 1, variant 1 minus variant 2, and original minus variant 4. All refer to native pairing except the other-key term.

The gap family uses only neg. Take long minus short for each model. At each length take the smaller models individually minus 8B. For each of these seven gaps report the original, the no-gain version, the Q and K contributions, the fixed-norm version and the mean under the other seven keys. With native pairing denote the original by A and variants 1, 2 and 3 by B, C and D. The two contributions are (A-B+C-D)/2 for Q and (A-C+B-D)/2 for K. Together with D they add to A. These are fixed-state contrasts. They do not identify a training cause or a change in task performance.

For each layer, subtract the grand mean of its matrix of row extrema averaged over questions. The sum of squares splits into query means repeated across eight keys, key means repeated across H queries, and the residual interaction. Pool sums of squares over layers before taking fractions. Repeat with the long-minus-short matrices. These fractions describe the fully crossed grid, including pairings absent from the original model.

Access to the source dataset, its terms and checkpoints must be obtained separately. The synthetic software checks, empirical analysis and article are distributed separately.
