# Fixed head selections with matched degree menus

This study asks whether the ordering of two head-selection rules at a shared degree survives separate calibration. It reuses the [frozen head rules](https://github.com/song44444/softmax-/tree/d779f1dbeb23f9049f756bf40b52955f3db5c379), [labeled gradients](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111) and [unlabeled attention statistics](https://github.com/song44444/softmax-/tree/8bca9e65bb010d75d3e6a515dfb0b77f75b6e7e6). It uses new lookup tables and an existing LongHealth cohort. Comparisons were recorded internally before running this study. There was no public preregistration.

## Intervention indices

Qwen3-0.6B and Qwen3-1.7B are fixed at c1899de289a04d12100db370d81485cdf75e47ca and 70d244cc86ccca08cf5af4e1e306ecf908b1ad5e respectively. The document uses ordinary attention. Apply the intervention to every suffix position on exactly one query head in each of 28 layers. Each checkpoint has its own three masks, fixed across tasks, lengths, phrasings and operators. All arms including the ordinary reference recompute scores and value aggregation in FP32 on the same union. Do not treat baselines from different numerical paths as identical.

- Arm 0 is ordinary attention (SM).
- Arms 1 through 10 use the signed derivative toward H4 of correct-token negative log likelihood on 64 original 4K retrieval queries. In each layer take the lowest mean derivative among all 16 heads (full).
- Arms 11 through 20 use the same derivative among the four heads with the largest mean total variation between SM and H4 (TV4).
- Arms 21 through 30 use the same derivative among the four heads with the largest mean total variation between SM and the normalized even degree-16 polynomial (hard4).
- Both screens use the final position on another 128 unlabeled 4K queries. The derivative uses the whole suffix. The designated screen is TV4 at 0.6B and hard4 at 1.7B. The alternative is the other four-head screen applied to the same checkpoint.

Each block of ten uses this order. C retains the exponential on strictly positive scores only. H0, H2, H4, H8, H12 and H16 subtract the Maclaurin sum through the corresponding degree from the exponential and retain only positive residuals. P9 takes the ninth power of positive scores. Two final arms use standard attention at temperatures 0.90 and 0.67, dividing every valid score by the temperature. All arms renormalize across valid keys. The positive-support operators use a uniform fallback on valid keys if no score is positive. Scores are scaled post-RoPE dot products without translation.

## metrics/power_joint.csv.gz

206,336 rows. The 4K AA calibration uses tables 2500 through 2515 with eight questions each. Test tables 2600 through 2663 have the same eight target keys at 4K and 16K in matched relative depth bins. Within each table the pairs span opposite halves. Each question is asked in its original world and again after swapping the values assigned to its target and its partner. AA and BB differ in the shared delimiter of the records and the prompt.

| Field | Definition |
|---|---|
| model | 0.6B or 1.7B |
| cluster, item | Table and target digests, 20 hexadecimal characters |
| length, format | Prefix budget and cue. 0 means 4096 AA, 1 means 16384 AA, 2 means 16384 BB |
| query, position | Zero-based query index and answer token position. Queries 0 and 1 are partners, likewise 2 and 3, 4 and 5, 6 and 7 |
| world | 0 original, 1 after exchanging the pair of words |
| arm | Integer from 0 through 30 as above |
| hit, bank_hit | Correct unrestricted prediction and correct prediction among 64 possible words |
| in_bank | Unrestricted winner belongs to that set |
| nll, bank_nll | Negative log probabilities of the correct word under the two normalizations, in nats |
| foil, gap | Unrestricted winner is the partner word, and the correct logit minus the partner logit |

The main outcome is the fraction of questions with both predictions correct over the entire vocabulary. Also report the 64-way counterpart, average full-vocabulary loss across both predictions, and the fraction of two-key exchanges with all four full-vocabulary predictions correct. At test there are 512 queries or 256 exchanges per condition.

## metrics/power_joint_lh.csv.gz

79,360 rows. The task is five-choice reading on the same 16 held patients as the main study, 20 questions per patient. We evaluate the joint suffix interventions with no clinical labels used for tuning. The tasks and patients have already been used for other experiments. Treat these comparisons as exploratory transfer checks.

| Field | Definition |
|---|---|
| model | Checkpoint size |
| cluster, item | Independent keyed 20-hex patient and question codes, shared within this study only |
| length | 12288 or 24576 nominal prefix budget. The entire target record is preserved |
| arm | Same as in the lookup study |
| readout | 0 uses bare letters. 1 sums the probabilities of each bare letter and its leading-space variant from the same final state |
| duplicate | 1 if normalized options contain a duplicate. Exclude these six questions before analysis |
| hit, nll | Highest-scoring letter is accepted, and negative log probability of the accepted set after normalizing over the five choices |

Only the 314 eligible questions enter accuracy or average loss. Each patient carries the number of eligible items in each resample. Neither file contains patient text, prompts, completions, reference answers, token IDs, predictions as answer strings or indices, model weights, linkage keys, private machine metadata or access information.

## Calibration, contrasts and uncertainty

For each checkpoint and mask use the 128 short calibration queries to choose between SM and the six H degrees, maximizing full-vocabulary paired accuracy, breaking ties by lower unrestricted mean loss, then by earlier arm. The temperature menu separately offers SM and its two temperatures. Label budgets match. Menu sizes differ. All choices are fixed across the test conditions, including reading.

1. Compare the designated degree choice with SM, the alternative screen's degree choice, the full candidate pool's degree choice, H8 on the designated mask, and the designated temperature choice. Adjust 30 contrasts together on lookup and 40 on reading. To claim that the earlier ordering persists on long tables, all four simultaneous lower bounds against the alternative screen must be positive across the two checkpoints and two 16K phrasings. Check superiority to SM separately.
2. Compare the designated H8 with SM, H8 on the alternative screen, C on the designated mask, and P9 on the designated mask. Adjust 24 contrasts on lookup and 32 on reading.
3. For each mask compare the mean of H8, H12, H16 with the mean of H0, H2, H4 at each length and compute the long-minus-short change. Lookup uses AA only. Reading uses both scoring rules. Adjust 18 and 36 contrasts respectively.

Each family and metric has its own joint correction. Order clusters by ascending digest. Use NumPy default_rng with seed 20270301 for 64 lookup tables or 20270302 for 16 patients. Take 20,000 multinomial draws of the original cluster count at equal cluster probabilities with replacement. Keep all conditions paired. Center each contrast on its observed value, divide by its bootstrap standard deviation (ddof 1), then take the linear 95th percentile of the largest absolute value within the family. Use that critical value times the same standard deviation as the symmetric margin. Zero-variance contrasts have no direction test. Inference is conditional on the earlier masks and calibration decisions.
