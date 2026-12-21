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
