# Does the positive ninth power survive answer rotation?

This numerical supplement tests the same 13 settings on Qwen3-0.6B and Qwen3-1.7B. The [earlier joint study](https://github.com/song44444/softmax-/tree/d3c8efc7e8596bfd55ffcaddfeb4b7ff27c019be) supplied the clinical motivation and head definitions. Its original-order clinical results were known when the new contrasts were specified. The same underlying reading materials have appeared in previous experiments. The protocol was frozen internally before the new run. There was no public preregistration.

## Paired observations

The only numerical file is `metrics/power_turn.csv.gz`. It contains 522,444 rows. The independent units used for resampling are 16 target patients, 85 articles and 112 other document groups. Neither a rotation nor an answer readout constitutes an independent question. The numeric archive excludes source text, prompts, options, reference and predicted indices, logits, hidden vectors, models, user information, credentials, host identifiers, and the private correspondence between generated codes and source documents.

| Task | Description | Before | Duplicate options | Position references | Final questions | Groups | K | Rotated inputs per setting |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| lh | LongHealth at 24,576 prefix tokens | 320 | 6 | 7 | 307 | 16 | 5 | 1,535 |
| qnative | QuALITY dev, complete long article | 1,531 | 0 | 3 | 1,528 | 85 | 4 | 6,112 |
| lbv2 | LongBench v2, complete input fitting the 31,000-token cap | 113 | 0 | 0 | 113 | 112 | 4 | 452 |

The two exclusion conditions have zero overlap. Duplicate detection folds case and whitespace. A fixed regular expression excludes explicit references to ordering, such as the preceding options. Before scoring, the first rendering of each question must match the source prompt exactly. The longest actual input lengths across rotations are 25,196, 8,529 and 30,565 tokens respectively. The document prefix is shared within each group. The same cyclic shift is applied to all options within a question. This balances positions across the K placements, without covering all K! permutations.

| Column | Meaning |
|---|---|
| model | 0.6B or 1.7B |
| task | lh, qnative or lbv2 |
| cluster | Independent keyed 20-hex group code in this study |
| item | Independent keyed 20-hex question code paired across models |
| arm | Intervention index below |
| roll | 0 through K−1 for a rightward rotation by that many positions. K pools aligned scores across all these rotations |
| readout | 0 for the bare answer letter. 1 for the sum of the bare and leading-space letter probabilities |
| hit | 1 if the correct answer leads among the K options and 0 otherwise |
| nll | Candidate-normalized negative log probability of the correct option in nats, rounded to nine decimal places |

For each question there are 2 models × 13 arms × (K+1) roll entries × 2 readouts. The pooled entry reindexes letter scores by option identity, subtracts the maximum separately in each rotation, and takes an arithmetic average of log scores across the K positions before taking argmax. Exact ties use the first position in the evaluated order. A separate pooled entry is computed for each readout. The per-rotation losses allow the Jensen upper bound on the pooled loss to be verified. The released hits and losses do not suffice to reconstruct the original option scores.

## Interventions

The [checkpoint pins and fixed masks](https://github.com/song44444/softmax-/tree/d3c8efc7e8596bfd55ffcaddfeb4b7ff27c019be) are unchanged. Both models have 28 layers with 16 query heads each. One query head per layer is edited on every suffix token. The document prefill is unchanged. The full mask takes the best signed loss derivative from 16 candidates, trained on synthetic lookup labels. TV4 first keeps four heads by H4-induced total variation. Hard4 first keeps four heads by the two-sided degree-16 approximation error. Each screen uses 128 calibration queries disjoint from the 64 queries used for the derivative. All conditions, including SM, recompute the same mask union in FP32 inside the BF16 models. Each batch uses identical suffixes and padding for all treatments. Reordering the batches can change predictions compared with earlier runs.

| Arm | Operation |
|---|---|
| 0 | Original softmax, SM |
| 1, 2, 3 | Positive ninth power P9 on TV4, full, hard4 respectively |
| 4, 5 | TV4 with H8 and H4 |
| 6 | TV4 keeping exp(z) for z > 0, C |
| 7, 8 | TV4 with all-key attention temperature 0.67 and 0.90 |
| 9, 10, 11, 12 | TV4 with H0, H2, H12 and H16 |

Hd keeps the positive part of the exponential after subtracting its Maclaurin sum through even degree d. Positive-only rules fall back to uniform attention over valid keys if no positive key exists. The scores use their native origin.

## Estimands

Joint correctness requires both readouts to be correct on the same question. Original uses roll 0, rotation average uses the mean of the K joint indicators, and content uses the pooled entry. For each rule also report both readouts separately, success at every rotation and mean NLL over the 2K individual decisions. Aggregate by question, then take paired differences in percentage points for accuracy.

The focal rule is arm 1. The three families have separate simultaneous 95% intervals.

1. Arm 1 minus SM across model, task and the three joint criteria, 18 comparisons.
2. Arm 1 minus each of arms 2 through 8 on rotation average and content across model and task, 84 comparisons.
3. For the primary differences, contrast original minus rotation average, original minus content, and rotation average minus content at each model and task. Also contrast 0.6B minus 1.7B for each task and criterion, 27 comparisons together.

Use NumPy default_rng with seed 20270409, processing lh, qnative and lbv2 in that order and sorting codes lexicographically within task. Independently sample 20,000 multinomial draws of each task's original cluster count with uniform cluster probabilities. Keep all paired conditions together. Weight each replicate by eligible question counts in its sampled groups. Divide each centered contrast by its own bootstrap standard deviation with ddof=1. In each family take the higher 95th percentile of the maximum absolute standardized deviation and form symmetric simultaneous intervals. Exclude zero-variance contrasts from that maximum and report their intervals as null.

The main generalization criterion requires positive simultaneous lower bounds for both the rotation average and aligned content in both external tasks at 0.6B. The comparisons quantify uncertainty over these groups, conditional on interventions and prompts. Clinical and external results are research diagnostics and do not support clinical use.

## Additional decomposition recorded during collection

Before inspecting the new answer scores, we added one secondary family. For each of the two scoring conventions, subtract the loss of the pooled score (roll K) from the average of the K rotation losses. Average the two resulting differences within each question. After realignment to option content, this quantity equals the mean reverse KL from the normalized geometric-mean distribution to each rotation distribution. It is independent of the correct label and includes interactions between content, question and displayed order. It does not isolate additive letter bias. A smaller gap alone need not indicate better reading.

Measure each of the two losses and the difference in nats for arm 1 minus arms 0, 4 and 6 at both models and all tasks. Use one separate 54-contrast family with the same resampling rule and seed 20270410. Keep small rounding residuals as recorded. Each NLL was rounded to nine decimal places.

## Transfer of a clinical choice

A second exploratory check, also specified before inspecting the new scores, uses only LongHealth for calibration. At each model size choose a fixed TV4 rule from two menus. The first offers SM and H0, H2, H4, H8, H12, H16. The second adds P9, C and temperatures .67, .90, in that order. Favor earlier entries in exact ties. Minimize the mean rotation gap just defined, allowing a 2×10⁻⁹ nat tie margin. Compare with maximizing average joint accuracy across rotations with lower loss as tie-breaker and minimizing average NLL on the actual rotations. The existing TV4 masks already used synthetic lookup labels.

Transfer all choices unchanged to the two other tasks. Form 80 contrasts across two models, menus, tasks and rotation average versus pooled content. For each cell compare the three choices to SM and gap selection with both labeled selectors. Reuse the clustered procedure with 20,000 draws in task order qnative then lbv2, seed 20270411. Uncertainty is conditional on clinical selection. Report leave-one-patient-out choice stability separately.
