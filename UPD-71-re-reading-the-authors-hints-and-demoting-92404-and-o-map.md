# 9vw04 — UPD 71: re-read the author's hints; demote the 92,404 and O-map interpretations

**Date:** 2026-12-12  
**Status:** Method correction. No new WIF or H/R formula claimed.

## 1. The governing instruction

On 21 November 2026 the author wrote:

> Everything I've said and wrote has a reason even if technically not "correct".  
> The main idea of this is not taking things at face value.

This should change the method, not just be quoted as another clue. A technically false statement may itself be intentional data. Do not silently correct it and then treat the corrected statement as the author's instruction. Preserve the literal statement, identify the technical contradiction, and test the possible role of that contradiction separately.

Primary source: https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2026-11-21.md

## 2. The chronology constrains what was probably close

The user's reported ~75% feedback came after the early UPD-1/2 work, before the later finite-field, BSGS, O-channel and multi-view constructions. It therefore cannot validate those later theories.

The early work consisted mainly of:
- the row-wise mirror selection at pair positions 1, 3, 4, 5, 7, yielding 21 five-character states in 3×7;
- the custom 26-letter order beginning T;
- the 52 true digit-zero cells, distinguished from the 20 grey letter-O cells;
- the 52 letters immediately preceding the true digit-zero cells;
- an attempted transformation of that 52-letter stream toward WIF.

This chronology should keep the early extraction and the 52-zero predecessor stream as primary research objects. It does not prove that the earlier +53 Base58 conversion was right: that construction fails the compressed-marker and checksum tests (UPD-2/8).

## 3. Read the repeated rainbow hints as a mechanism, not a colour cipher

The author repeatedly says he does not like rainbows, later confirms the rainbow GIF as a hint, posts a rainbow-gradient table with a `#` on it, says the utility of the repeated rainbow hints matters, then explicitly says “Rainbow table my friend” and posts the three-chain diagram.

This is strong evidence for the rainbow-table architecture:
- one common hash function H;
- three chain rows;
- stage-specific reductions R1, R2 and R3;
- a lookup target and a reverse regeneration step.

It does **not** mean that the colours themselves automatically encode H or R. The diagram's plaintext/hash labels and the three reductions matter as an algorithmic structure. In the standard diagram, the same H is applied at each hash stage; R1/R2/R3 differ by column.

Author-source archive:
- 22 December 2024: https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2024-12-22.md
- 13 January 2025: https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2025-01-13-1878634169410203733.md
- 24 November 2026: https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2026-11-24-2125356189613781186.md
- 8 December 2026: https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2026-12-08-2130427801325154716.md
- 8 December 2026 diagram: https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2026-12-08-2130433759522791891.md

## 4. Keep each intentional technical mismatch visible

| Literal author statement or source detail | Technical tension | Correct research treatment |
|---|---|---|
| `9vw04` appears “as is” in the WIF | Base58 excludes the glyph `0`; WIF string cannot contain that literal substring | Preserve the numeric zero as meaningful; do not assume the glyph survives Base58 encoding |
| “Brian” | Misspells “brain”; the author separately says spelling is intentionally wrong | Keep brainwallet, Brian's Brain and other literal-name readings separate; do not assume one without a cross-chain test |
| “No software ... just your Brian” | Could be a method clue rather than a claim that the cryptography is not algorithmic | The result should be derivable from the post and a simple, explainable process; brute force or arbitrary software search is not supported |
| “Every Nth character ... there could be a fixed interval skip cipher” | “Could be” is tentative; neither N nor the sequence is identified | Do not equate N=14 with a proven instruction. Test the exact text, grid, pair stream and derived sequences as distinct candidate inputs |
| “Daniel Shanks, the creator of baby step giant step” | The useful object is the discrete-log method, not an arbitrary prime chosen from a convenient string | Establish the group, generator and target before using BSGS; p=Base58(9vw14), g=5 remain hypotheses |
| “I want to have you all the chance” | Grammatically unusual; third-party correction to “give” changes the literal source | Preserve `have`; do not normalize or silently fix the text |
| `≈` in the announcement | It denotes approximation, not equality; it is also non-ASCII | Keep it as a distinct source character. Any normalization must be separately justified |
| 36-character mask with two `9vw04` tokens | A compressed mainnet WIF is 52 Base58 characters | Treat the mask as a clue or partial/intermediate representation unless a positional relation is independently derived |

The intentional misspelling is probably not the only deliberately non-literal detail. The grammatical “have”, the approximation sign, the zero/Base58 contradiction, and the “no software” wording should all remain visible rather than being silently normalized.

## 5. Reset the status of 92,404

The transaction's 92,404-sat change output is intentionally arranged according to the user's report of the author's reply. That establishes intentionality, not an encoding.

The following remain unconfirmed interpretations:
- Base58 conversion of 92,404 to UUB followed by reading custom-alphabet indices 1,1,8 as 118;
- base-52 decomposition 92,404 = 34×52² + 9×52 + 0;
- treating (34,9,0) as O0→N9→M9;
- linking the result to the H2 location or a BSGS coordinate.

Neither Base58 nor base-52 was selected by an explicit author instruction for this amount. These readings were developed after the early ~75% feedback and must not be used to explain that earlier progress. Retain 92,404 as an intentional transaction clue but do not use it to configure the main H/R model until one independently motivated rule predicts other source facts as well.

## 6. Reset the status of the O-map

### Exact source facts

The canonical grid contains 20 grey letter-O pairs. Their paired digits, in source order, are:

`1,0,2,1,9,6,7,5,3,1,4,3,9,2,2,9,0,3,1,4`

The O markers occur every 26 pairs in the flattened source. This yields 19 complete 26-pair intervals (52 characters) and a 24-pair tail. These are reproducible source coordinates.

### Candidate rule, not confirmed mechanism

If each O starts a block and its attached digit is treated as a zero-based pair displacement, the selected letters are:

`BOMBNLXHJBKJNMMNOJBK`

The initial `BOMB` is worth retaining, but the full stream is not yet a decoded message and this rule is not author-confirmed.

Other choices change the output:
- index raw characters rather than pairs;
- order by O-started stream position or by physical O-column;
- read forward or backward;
- treat the digit as an index, a distance, a rank, or an instruction to choose one of two directions.

A rule that adds a direction choice, such as O±d, must predict the side and ordering for all 20 markers before looking at whether the result resembles the mask. The earlier F–B–B–B–F motif route is an interesting cross-view, not a proven O-map algorithm.

### Provenance gap

The working notes UPD-50/52 quote a caption saying the grey numbers are a map that selects characters and determines their order. That wording is not currently tied to a specific URL/status ID or file in the archived primary-source list under https://github.com/agntn/puzzles/tree/main/assets/sources/9vw04. Until its author-source provenance is pinned, treat the caption as an unverified input rather than a confirmed instruction. If a separate author image carries it, archive the original URL and the image hash first.

## 7. Other source-text structures worth preserving

The first announcement paragraph has 50 whitespace-delimited tokens when the standalone `≈` is retained, matching the grid's 50 character columns. The two mask motif starts, 7 and 32, align with token slots 7 and 32 under that overlay. This is a stronger direct source/text relation than choosing a modulus after seeing its output.

The five sentence-ending words have initials SNIAM, which reverse to MAINS. The five sentence-ending word lengths are 7,3,2,3,7, a palindrome. These are source facts under the explicit mirror hint; their mapping to specific chain dimensions is still interpretation.

The fourth sentence contains 20 tokens. Taking the final character of each token gives a 20-code-point stream, but the standalone `≈` means its UTF-8 byte length is not 20 unless a further normalization is supplied. This may relate to the 20-byte HASH160 / Len Sassaman reference, but replacing `≈` with `~` is not yet an author-confirmed step.

The 138,725 block reference points to the Len Sassaman ASCII memorial and its 20-byte P2PKH data fields. The mirrored word endings at source positions 7–9 give LEN, aligning with the first mask window. This strengthens the original-text/mirror/20-byte line; it does not decode 92,404 or validate the O-map.

## 8. Working rules from now on

1. Preserve every author statement in its exact form, including errors, case, punctuation and non-ASCII characters.
2. For every technical contradiction, write two entries: the literal reading and the possible intended technical meaning. Do not merge them prematurely.
3. Keep the early 75%-stage objects primary: mirror 3×7 extraction, custom alphabet, 52 true-zero predecessors, and exact original text.
4. Treat the rainbow diagram as the architecture constraint: one H across all chains/stages and one consistent Rj per stage across all chains.
5. Keep 92,404 and the O-map as secondary until their rules are determined independently and predict all source cases without per-row choices.
6. No candidate is accepted until it passes Base58Check, has the compressed marker, derives the published compressed public key and reproduces the target address.

## Conclusion

The evidence supports an intentional, source-heavy puzzle whose technical misstatements are part of the clue surface. It does not currently support a confident 92,404 decode or a complete O-map. The most defensible reset is to return to the early 3×7 mirror extraction, the exact 52-zero predecessor stream and the original 50-token text, while deriving a real, common H and three stage-specific reductions from the explicit rainbow-table clue.

No private scalar or valid WIF has been recovered.
