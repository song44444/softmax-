# Following edited evidence in natural passages

This study compares answering the original question and continuing an exact fragment from the same passage. It uses previously fixed masks and a new set of questions. The hypotheses, contrast families and target policies were recorded internally before item selection and scoring. There was no public preregistration. Earlier studies informed the choices.

## Data

We adapt the training split of [SQuAD v1.1](https://aclanthology.org/D16-1264/) by Rajpurkar et al. (2016). The [source dataset](https://rajpurkar.github.io/SQuAD-explorer/) is distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Original documentation and license apply to the source. The evaluation combines paragraphs, changes one answer token and constructs a second prompt. The table contains only anonymous numeric results. It contains no passage text, prompt text, token IDs, generated strings, model files, credentials or patient identifiers.

Use the official training split as evaluation material. Require a unique answer position, a single English word represented by a single token with leading space, and 12 consecutive preceding tokens that form an unambiguous fragment. We select 128 articles by a fixed digest ordering, four different target paragraphs per article, with one question per paragraph. A further article is used for one smoke test. The new questions are distinct from our earlier development-set questions. Some source passages may have been background in the earlier work. Training contamination is unknown.

For each question use a replacement token of the same capitalization pattern from another article. The original answer occurs once. The replacement does not occur in the original document. Neither token occurs in either prompt. The edited document differs by one token and the target changes accordingly. This is a test of lexical evidence tracking. An edit can be factually false or ungrammatical. We do not relabel it as a verified answer to a natural question.

Include whole background paragraphs from outside the selected articles. At 4K, A P C consists of two background blocks around the evidence paragraph P. At 16K near, A B P C adds 12,288 background tokens before the evidence and preserves the suffix from the answer onward. At 16K far, A P B C moves the same block after the evidence. All long pairs have the same token multiset, and every document is exactly 4,096 or 16,384 tokens before the query. The first query uses the original question and an answer prefix. The second asks for exact continuation and supplies the twelve original tokens just before the answer. The prompts differ in length and task as well as lexical overlap. Neither condition is an official SQuAD metric.

Source SHA-256 3527663986b8295af4f7fcdff1ba1ff3f72d07d61a20f487cb238a6ef92fd955. The 513-entry input manifest, including the unused smoke item as its first row, has SHA-256 53b33578fc95862397dc9f517bccccea8435c48bc02628fd70429fba4cbb0197. Only the remote run host uses these sources. The numerical archive suffices for statistical replay.

## Masks and interventions

Use Qwen3-0.6B at c1899de289a04d12100db370d81485cdf75e47ca and Qwen3-8B at b968826d9c46dd6066d109eabc6255188de91218. Reconstruct the masks from the [earlier clinical profile and synthetic lookup gradients](https://github.com/song44444/softmax-/tree/8487874413fc05a9bd32415e1a097bb5a590c111). No gradient or ranking is fitted on these questions.

| Group | Model | Mask | Selection | Designated operator |
|---|---|---|---|---|
| small | 0.6B | 0 | 90 of 448 query heads with lowest clinical S16 | H8 |
| large | 8B | 0 | 230 of 1,152 query heads with lowest clinical S16 | H16 |
| lookup | 0.6B | 1 | One of 16 heads per layer with lowest signed H4 loss derivative on 64 synthetic queries | P9 |

S16 is one minus total variation between ordinary attention and a normalized polynomial through degree 16 at the original score origin. The clinical profile comes from four earlier 12K LongHealth calibration patients. The current texts are general-domain passages. The document uses ordinary attention. In every suffix position the selected heads use FP32 scores and value aggregation with TF32 disabled. Each mask has its own ordinary reference. Both prompts are right-padded in one batch with the logit read at the last actual input token.

Use scaled, untranslated causal dot products x after rotary position encoding. Every operator normalizes over valid keys. SM uses exp(x), C keeps exp(x) only on positive scores, H8 and H16 keep the positive part of exp(x) minus the Maclaurin sum through degree 8 or 16. T0.40 uses exp(x/0.40) on all valid keys. P9 and P17 normalize positive scores raised to 9 or 17. Use a uniform valid-key fallback for a positive-only rule if the positive support is empty.

## metrics/power_echo.csv.gz

129,024 predictions over 512 questions, three model and mask combinations, three layouts, two prompts, two worlds and seven operators. Every row scores one first-token prediction. Several rows can come from the same question. No original question or answer identifiers are supplied.

| Column | Definition |
|---|---|
| model | 0.6B or 8B |
| cluster, item | 20-hex article and question digests |
| mask | 0 for the clinical screen, 1 for 0.6B lookup |
| mode | 0 near 4K, 1 near 16K, 2 far 16K |
| length, position | Actual prefix length and zero-based answer offset |
| query, qlen | 0 question, 1 fragment continuation, and number of suffix tokens |
| world | 0 original or 1 one-token replacement |
| arm | 0 SM, 1 C, 2 H8, 3 H16, 4 T0.40, 5 P9, 6 P17 |
| pool | Number of single-token candidates from the original evidence paragraph plus the replacement token |
| hit, bank_hit | Current answer token wins in the entire vocabulary or in the candidate set |
| in_bank | Unrestricted winner is in the candidate set |
| nll, bank_nll | Negative log probability of the current answer under each normalization, in nats |
| foil, gap | Unrestricted winner equals the answer from the other world, and score of the current answer minus the other answer |

## Inference

Require the correct first token in both worlds of one question, within each placement and prompt. This is a paired success. Average the two 16K placement scores after determining success separately. For losses average the two worlds first. Restricted scores receive extra information about the possible words.

- Primary family of 12. Each designated operator minus its own SM on original-world question accuracy, paired question success, paired continuation success, and the continuation gain minus the question gain. A group passes the natural-question check only if both question lower limits exceed zero.
- Simple controls, 24 comparisons. The same four outcomes against C and T0.40.
- Order and placement, 90 comparisons. Paired success for H16 minus H8, P9 minus H8 and the designated operator minus SM. Include all three layouts, 16K near minus 4K near, and 16K far minus 16K near in each prompt and group.
- Diagnostics, 24 comparisons. For each group and prompt compare the designated operator with SM on paired restricted success, strict positive gap in both versions, full loss and restricted loss, averaged over the two 16K placements.

Use 20,000 shared bootstrap draws of 128 articles with replacement. Sort article digests before generating multinomial counts with NumPy default_rng seed 20270306. In each family use the higher 95th percentile of the maximum absolute centered difference divided by the fixed bootstrap standard deviation of each contrast. Omit interval claims for non-varying effects. Rate differences are in percentage points. Intervals condition on the material construction, fixed prompts, donor choices, model checkpoints and the previously selected head groups. They do not adjust for other studies.
