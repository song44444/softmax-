# Shared rotary-plane amplitudes and separate Q and K shapes

An exploratory follow-up using the same 16 held-out LongHealth patients and 314 distinct-option questions at each length. It addresses the ambiguity of splitting a gain into Q and K factors. The protocol was fixed internally after inspecting the original gain-removal results. No public preregistration was made.

## Invariance and scope

For rotary plane j, comprising coordinates j and j+64, let u and v be the two positive RMS values of the learned Q and K normalization gains on that plane. Write G = uv. At the final valid question token on the ordinary BF16 trajectory, take the native post-rotation Q and K vectors divided by u and v on each plane as the two shapes. The unit-gain vectors still use RMS normalization and position rotation. Use the original pairing of queries with key groups. No variant affects later computation.

In real arithmetic, multiplying Q and its gains in any plane by a positive c and dividing K and its gains by c preserves the native dot product, G and the two shapes. Replacing just one side by unit gains depends on c. This is a statement about scaling the observed vectors, not a rerun after quantizing rescaled model weights. Shapes retain rounding and within-plane signs. Scores use FP32 with TF32 disabled and the inverse square root of 128. Weighting each product is implemented on the query operand.

## metrics/power_balance.csv.gz

The 2,304 rows cross three post-trained Qwen3 models (0.6B, 1.7B, 8B), 16 anonymous target clusters, two document budgets (12288 and 24576), and 24 variants. Each row has model, cluster, length, variant, n, neg, pos. The cluster pseudonym matches the corresponding crossed-key measurement. The number n counts eligible questions for that patient. The last two fields are the mean of max(0, minus the smallest score) and max(0, largest score), respectively, across questions, layers and query heads. Scores use the full valid history, including the current position. Means are rounded to 12 significant digits. There are no question texts, model parameters, identifiers from the source, individual token scores or vectors.

| Variant | Definition |
|---|---|
| 0 through 7 | The low bits 1, 2 and 4 enable G, Q shape and K shape respectively. Start with the unit-gain vectors for disabled shapes and amplitude one unless enabled. Variant 7 reconstructs native scores. |
| 8 and 9 | Restore the native pair, then set Q or K gains to one, respectively. |
| 10 and 11 | Balance the plane RMS values to the square root of G, then set Q or K gains to one, respectively. |
| 12 and 13 | Replace each G by its layer arithmetic mean, at neither or both shapes enabled. |
| 14 and 15 | Same with the layer RMS of the G values. |
| 16 through 23 | Use both shapes. The low bits 1, 2 and 4 restore G on the fast, crossing and slow groups, respectively, otherwise use amplitude one. |

The group boundary is a full turn in 2π times 1000000 raised to j/64 positions, for j from 0 through 63. Indices 0 through 35 turn within 12,288 positions. Indices 36 through 38 cross that threshold but turn within 24,576. Indices 39 through 63 take longer. These groups have unequal numbers of planes. The measurement restores amplitudes without deleting any plane.

## Checks and uncertainty

Variants 16 and 23 match 6 and 7. Variants 0, 7, 8 and 9 are compared to variants 3, 0, 1 and 2 (original pairs) from the [crossed-key table](https://github.com/song44444/softmax-/tree/fb639297de808c6bf058ec7ade7685de51b88d41). All 768 overlapping means must agree within 0.0002 score units. The preflight compares the cached prefix and final suffix state against the native path.

For the negative extent, compare long minus short at each scale and each of the two smaller models minus 8B at each length. For each group of three factors average the marginal effects over all six orders of restoration. The three families of 42 contrasts each consist of seven gaps by six quantities.

1. Native, both unit gains, the three contributions of G and the two shapes, and Q shape minus K shape.
2. Full amplitude effect at both native shapes (7 minus 6), its three band contributions, native minus 13 and native minus 15. Conditioning on both shapes differs from averaging over restoration orders in the first family.
3. Two-variable Q and K contributions in three parameter conventions. They are native, Q times two with K divided by two, and balanced RMS within each rotary plane. For native score summary A, unit Q only B, unit K only C and both unit D, the Q contribution is (A−B+C−D)/2 and K is the remainder of A−D. The second convention replaces B,C with B/2,2C. The third uses variants 10 and 11.

Sort clusters by pseudonym and pair all conditions. Use NumPy default_rng(20270402) to draw 20,000 multinomial samples of 16 clusters with equal probabilities. Reweight by n within each draw. In each family use the higher 0.95 quantile of the maximum absolute centered bootstrap deviation divided by the bootstrap standard deviation (ddof 1). Constant contrasts have no interval. The intervals describe these patients and constructed documents conditional on the checkpoints. They give no evidence of an accuracy effect or of how the parameters were learned.
