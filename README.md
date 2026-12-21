# LongHealth · Three generated tokens

This release covers Qwen3-1.7B-Base (revision `ea980cb0a6c2ae4b936e82123acc929f1cec04c1`) with the historical mixed-record prompt, approximately 24K input tokens. The fixed LongHealth v5 source has SHA256 `82d34d9da47ab279d7aa89a6bdf298c0ac79f1e506e1dd0a3ea69a1ad5e2cb45`. The model uses BF16 and the study's Triton attention kernels. A reusable prefill cache is constructed separately under each intervention. The same intervention continues throughout the question and generation. At each step the highest-scoring token in the entire vocabulary is appended, with no choice restriction. Stop at EOS or three new tokens. No chat wrapper, extra answer cue or forced ending. No candidate probabilities enter scoring.

The original panel contains the first ten questions per target patient (200 questions). The next ten per patient form a second paired check with the same patients. The same 20 patient clusters and 400 questions recur across conditions. Do not pool machine replicas as additional questions. Duplicate choices use the historical single answer for the original comparison. Filtering duplicate=0 gives the unambiguous subset. Further restricting to hold=1 excludes four patients previously used for head calibration.

## Numerical schema

Each row describes one question, intervention and template. Random cluster and item identifiers only support pairing inside this release. No clinical content, question text, generated text, choice IDs, scores, token IDs, weights or credentials are included.

- last is 0 for the historical first half and 1 for the second half. duplicate marks repeated options. hold marks patients outside the head calibration set.
- arm 0 uses unmodified attention. Arms 1, 2 and 3 apply H4 to all, the hardest 20%, and the easiest 20% of query heads respectively. Head masks are fixed by 12K calibration S16 from the earlier study. Arms 4 and 5 apply a positive-only cutoff and H0 to all heads. Arm 9 applies H8 to the same hard heads. For Hk the unnormalized weight is max(0, exp(z) minus its degree-k Taylor polynomial at zero). Rows with no surviving weights use uniform attention on valid positions.
- form 0 is the exact legacy question suffix. form 1 is the newer question suffix with the original mixed prefix retained. Diagnostic forms 2–8 only replace the legacy ending, preserving the preceding blank line. 2 abbreviates the list to A-E, 3 removes the list, 4 also removes the word letter, 5 uses only Answer:, 6 reverses the listed letters, 7 lists C, A, E, B, or D, and 8 uses the new two-line ending. Form 9 adds only the case identifier to the question. Form 10 changes the option delimiters from colons to periods. Options retain their original order.
- used counts non-EOS tokens and eos marks whether EOS was reached in budget. valid requires a standalone uppercase A to E at the beginning, allowing initial whitespace, opening brackets, quotes or markdown emphasis. A conflicting standalone choice invalidates the response. hit is valid and correct. Invalid responses count as incorrect.
- strict_valid requires exactly one uppercase answer letter after trimming whitespace. clean_valid also allows surrounding punctuation from a fixed whitelist. any_valid permits a single distinct standalone choice anywhere. first_valid parses only the first generated token. Each matching hit column uses the same subset rule. at gives the first prefix length where the final valid choice is identifiable, or zero if invalid. No rule requires EOS to credit a valid answer.
- The primary comparison uses form 0, last=0 and arms 0 and 1. Other contrasts are exploratory. Paired percentile intervals resample the 20 patient clusters 50,000 times with seed 20261221.

## Files

- [Primary run](metrics/main.csv.gz) contains 1,600 paired records from a single RTX 3090.
- [Replay and controls](metrics/check.csv.gz) contains 9,200 records. Four RTX 3090 devices split patients. The extended question templates are restricted to the original 200 questions and arms 0 and 1.

## Generating the full text of an option

[Copy experiment](metrics/copy.csv.gz) contains 2,400 records from two methods and three prompts. The historical 24K prefix, 400 questions, patient groups and item identifiers match the three-token study. Free greedy decoding uses the full vocabulary and a cap of 160 new tokens. The longest candidate took 114 tokens. The task uses no explicit chain of thought.

- Form 0 keeps the old question and the five labeled options. The prompt asks for the complete correct option on one line, omitting the label and explanation. Form 1 removes only the five labels. Scoring uses the first nonempty line up to a line break or EOS.
- Form 2 is an adaptation of the Cartridges format with patient metadata, unlabeled options and a requested answer tag pair. The model must generate both tags. Scoring uses the first complete pair. The exact official question format is a separate experiment.
- used counts generated tokens up to the delimiter or before EOS. ended records EOS before a delimiter. capped means no stop within 160 tokens. nonempty requires usable nonempty text. Capped and missing responses get zero for the content measures.
- exact is a verbatim match to any option and correct is a verbatim match to the reference after trimming outer whitespace only. norm_any and norm_hit ignore case and collapse whitespace. near_hit uses the closest option by difflib SequenceMatcher on stripped lowercase strings, resolving ties to the first maximum. Empty and missing responses are incorrect. high_any additionally requires a unique maximum of at least 0.90 and high_hit requires correctness as well.
- All inference used unmodified, frozen Qwen3-1.7B-Base weights. Arm 0 is ordinary attention. Arm 1 applies H4 from the first prefix token through all generated tokens. Reproduction of an option does not by itself establish that the patient evidence was retrieved.

## Format audit and official question template

[Format audit](metrics/review.csv.gz) contains 2,400 records. Forms 0 and 1 replay the two direct copy conditions. Form 2 uses the original [Cartridges question builder](https://github.com/HazyResearch/cartridges/blob/ef34ba97a06049c34820506e2c283746284ae5f0/cartridges/data/longhealth/evals.py#L23-L47) with patient diagnosis, no explicit reasoning instruction, and two trailing newlines for base model completion. The historical 24K mixed prefix and 160-token greedy decoding are unchanged. No chat wrapper, trained cartridge, or 100K panel is used. This tests the question format and does not reproduce the paper's full evaluation. The reference code defaults to the first option on a missing answer tag. Here missing tags always fail the primary and nearest-string metrics.

- label_only marks a standalone uppercase option letter with optional punctuation. label_hit requires that its option content is correct. label_text marks an initial option letter and delimiter followed by text, excluding outputs already equal to a complete option. strip_any and strip_hit repeat the verbatim checks after dropping such a prefix. label_consistent marks a labeled answer in which the label and option text agree exactly.
- token_prefix marks a standalone letter at the beginning of the extracted answer. tag_pair and empty_tag refer only to the tagged prompt. No raw strings, predicted classes or reference labels are published.

For the 1,600 overlapping records, 0 sets of shared indicators differed, including 0 differences in verbatim correctness. Repetitions are not pooled.

## Literal placeholder audit

[Placeholder experiment](metrics/marker.csv.gz) uses the same 400 questions and two attention arms. The original mixed clinical prefix remains fixed. These post hoc tests isolate a base-model continuation failure. They do not measure the performance of the original trained Cartridges system.

- Form 3 replays review form 2, using the official question text without a reasoning instruction, followed by two line breaks. Form 4 changes only the example string from `{YOUR_ANSWER}` to `{OPTION_TEXT}`. Form 5 ends the prompt immediately before the placeholder in that example. The initial opening tag and newline are therefore supplied in form 5. The model must supply the closing tag for its answer to be counted.
- marker_a and marker_b are exact matches to those two literal placeholder strings after trimming outer whitespace. marker_piece detects either literal anywhere in the answer. tag_pair and empty_tag describe the first complete tagged response. Missing tags score zero. The nearest-string diagnostic can select an option even for a non-answer, so it must be read alongside the verbatim content and placeholder counts.
- The version of the [reference evaluator](https://github.com/HazyResearch/cartridges/blob/ef34ba97a06049c34820506e2c283746284ae5f0/cartridges/data/longhealth/evals.py#L101-L131) used for comparison selects the first option if a complete tag pair is absent. These public records omit answer keys and the fallback rule's item-level credit.

The 800 paired replay records showed 0 differences across the shared generation indicators.
