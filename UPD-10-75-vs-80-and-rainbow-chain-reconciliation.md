# 9vw04 — UPD 10: comparing the 75% and 80% paths and reconciling the rainbow-table diagram

**Date:** 2026-12-10  
**Status:** Unsolved. No candidate WIF has passed Base58Check and target-public-key verification.

This update compares the user's early 75% path with solver1998's publicly visible 80%-level working theory, then applies the author's new rainbow-table diagram to the existing observations. It does not claim that the percentages are measurable or that the remaining step has been recovered.

## 1. What the 75% and 80% comparison can—and cannot—tell us

The user reports that the author rated their work about 75% close when solver1998 was about 80% close. The user's estimate was already given after UPD-1/2, before the latest rainbow-table image. The user also reports the author's separate message:

> “You are on the right track. Once the pieces fall into place you’ll see it 😊”

The public solver1998 profile shows these concrete elements in their working theory:

- Find two appearances of `9vw04` in a sequence.
- The three deliberate missing/incorrect `n` clues may indicate three different jump types, rather than one fixed skip.
- Determine whether characters must be removed before the jumps.
- Determine upper/lower case and the decimal/Base58 interpretation of the zero.
- The proposed extension `9vw04wy28` was asked about, but no public confirmation of that exact string is visible.

The author replied with a BINGO GIF to solver1998's question asking whether the task was to find the correct jump sequence that makes `9vw04` appear twice. This confirms the repeated-occurrence direction, not the exact jump vector or the proposed `9vw04wy28` continuation.

Sources:
- https://www.sotwe.com/solver1998
- https://www.sotwe.com/solver1998?lang=en

### Most plausible explanation for the five-point gap

This is an interpretation, not a fact about the author's scoring:

- The user's early work had a strong mirror extraction, the 21-state / 3×7 structure, the custom 26-letter cycle, and the 52-zero / preceding-letter stream.
- solver1998 appears to have moved further into the *transition rule*: two target occurrences, three jump types, and the question of removing/filtering characters before each jump.
- The new diagram makes the missing connection unusually clear: a rainbow chain has three **column-specific reduction functions** R1, R2, R3, alternating with H. Thus the 80%-level idea of three different jumps is structurally compatible with the diagram, while the 75%-level extraction gives us a possible table to which those reductions can be applied.

The author’s percentages are subjective. We cannot prove that this is exactly what the five-point difference represented. Also, solver1998's public posts still ask about case and the zero, so the 80% rating did not mean the final WIF had been recovered.

## 2. The user's 21 mirror states map naturally to the seven positions in the diagram

The mirror selection from each source row uses pair positions 1, 3, 4, 5, 7, with the palindromic gap pattern 2,1,1,2. It produces 21 five-character states, naturally grouped 3×7:

| Diagram role | Chain 1 | Chain 2 | Chain 3 |
|---|---|---|---|
| P0 | `9VW04` | `8EF57` | `0XQ43` |
| H1 | `0UV32` | `2DE63` | `0LX87` |
| P1 | `1TU45` | `6CD24` | `1HL58` |
| H2 | `2ST20` | `4AC61` | `5KH73` |
| P2 | `6IS15` | `6PA43` | `2JK51` |
| H3 | `7GI83` | `3NP12` | `1MJ36` |
| P3 | `5FG46` | `4QN72` | `6BM17` |

This is the most economical way to lay the 21 states against the seven-node diagram:

`P0 → H1 → P1 → H2 → P2 → H3 → P3`

The role labels are provisional. A genuine rainbow chain must satisfy the operations, not only the dimensions:
- H1, H2 and H3 must be outputs of the same hash function H applied to the preceding P state (with the same input convention/salt).
- P1, P2 and P3 must be outputs of the column-specific reductions R1, R2 and R3 applied to the preceding hash.
- R1 must be consistent across all three chains; likewise R2 and R3.

No such transition has yet been validated.

## 3. The repeated `9VW04` path may contain the three reduction jumps

Under the previously documented search model (cell-type-aware forward subsequence, each gap no greater than the 50-character visual row width), the same jump vector occurs twice:

```
[11, 2, 21, 28]
```

The two paths are:

| Character | First path | Second path |
|---|---|---|
| 9 | R7C6 | R16C24 |
| V | R7C17 | R16C35 |
| W | R7C19 | R16C37 |
| 0 | R7C40 | R17C8 |
| 4 | R8C18 | R17C36 |

The paths are exact translations by +9 physical rows and +18 character columns. Their flattened starting positions differ by 468 characters:

`468 = 9 × 52 = 9 × 50 + 18`.

If the first gap of 11 is treated as an initial offset to the first V, the remaining three gaps are:

```
R1 candidate = 2
R2 candidate = 21
R3 candidate = 28
```

And:

`2 + 21 + 28 = 51 = 52 − 1`.

This is a notably good fit to the diagram's three distinct reduction columns and to a 52-character WIF window.

**Critical qualification:** the repeated vector was unique only within the earlier model that limits every gap to 50. The author has not confirmed that bound. Therefore 2, 21, 28 are candidate reduction/jump parameters, not proven R functions. The equality to 51 is a structural clue, not a recovered WIF.

## 4. How the last rainbow-table hint changes the older hypotheses

| Existing observation | Possible role in a rainbow-chain model | Current assessment |
|---|---|---|
| 21 mirror-extracted states | Three chains × seven nodes | Strongest structural fit; H/R operations not verified |
| Three missing/incorrect `n` clues and solver1998's three jumps | Three different reduction columns R1/R2/R3 | Strong conceptual match; exact formulas unknown |
| Repeated `9VW04` with gaps [11,2,21,28] | Anchor plus candidate R1/R2/R3 jumps 2,21,28 | Promising, but depends on the ≤50 search model |
| Two `9vw04` copies in the mask | Repeated target/chain marker, or a salt used in more than one place | Unresolved; the 36-character mask does not establish exact 52-character positions |
| `0` and the BINGO reply | Zero is a numerical value that can map to one legal Base58 character; preserve literal ASCII zero in intermediate input where indicated | The BINGO reply concerns this zero/Base58 idea, not the repeated-jump vector. It does not prove that the entire token must be converted as Base36 |
| 52 true zeroes and the 52 preceding letters | Candidate input stream or candidate space for the chain/reduction procedure | Early high-priority path; the simple +53-to-Base58 WIF construction failed |
| Custom 26-letter cycle and the 21 consecutive reverse pairs | Candidate ordering/index system for reduction functions | Exact structure; its reduction role remains unknown |
| Five colours and special G/M/N/O letters | Possible classification of states, columns, or reduction families | Not mapped consistently to P/H roles yet |
| Shanks / Baby-step Giant-step | Possible efficient lookup/step geometry once a valid finite search space is derived | Separate from rainbow chaining; no justified scalar interval or exact BSGS role yet |
| WIF mask and 52-character length | Final encoding/format check after recovering the private scalar | Do not concatenate unvalidated chain states directly into WIF |

## 5. What the Stanford slide actually contributes

The supplied image matches Stanford CS45 Lecture 14, slide 33. The surrounding slides matter:

- Slide 32 defines a cryptographic salt as random data added as input to a hash function.
- Slide 33 shows rainbow tables and the three-chain construction with `H, R1, H, R2, H, R3`.
- Slide 34 illustrates repeated password hashes before salt.
- Slide 36 explains that a salt makes hashes different and prevents ordinary precomputed rainbow-table reuse.

References:
- https://web.stanford.edu/class/archive/cs/cs45/cs45.1234/lectures/14-cryptography.pdf#page=32
- https://web.stanford.edu/class/archive/cs/cs45/cs45.1234/lectures/14-cryptography.pdf#page=33
- https://web.stanford.edu/class/archive/cs/cs45/cs45.1234/lectures/14-cryptography.pdf#page=36

The diagram therefore contributes three distinct ideas—not just "three rows":
1. H is the same hash operation at each hash column.
2. R1, R2 and R3 are different, position-dependent reductions.
3. To use a rainbow table, one searches from a target hash through the remaining suffix operations to a stored endpoint, then regenerates the matching chain from its start to recover the preimage.

This gives a concrete interpretation of solver1998's "three types of jumps": the jumps should not be treated as arbitrary skips repeated identically. They may correspond to three different reductions at fixed chain positions.

The salt context raises a specific test: whether `9vw04` is part of the H input (salt) rather than a literal WIF substring. This remains a hypothesis, because the author's mask and zero comment also support other interpretations. A BINGO response to the zero/Base58 suggestion is not proof that `9vw04` is the salt.

## 6. Direct checks performed in this comparison

A small deterministic sanity test treated the 3×7 mirror states as chain nodes and tested common direct H interpretations from P0/P1/P2 to H1/H2/H3:
- MD5, SHA-1, SHA-256, double-SHA-256 and SHA3-256;
- exact and lowercase source states;
- literal `9vw04` / `9VW04` and `2U6u1` salt forms as prefix/suffix;
- simple first/last five-character hex, Base36 and Base58 projections.

No direct transition matched the listed H node. This rules out only these straightforward H representations. It does not disprove a clue-derived input encoding or the rainbow-chain interpretation.

The previous UPD-9 every-25th-character / Base36-pair construction also remains unvalidated: its +54 assembly failed the compression-marker, checksum and public-key checks. Keep it as a tested side branch, not the main 75% path.

## 7. The integrated path to test next

The next test should stay within this combined model:

1. Keep the early mirror extraction and the 3×7 state matrix.
2. Treat each row as a candidate chain with node roles P0/H1/P1/H2/P2/H3/P3.
3. Test the repeated path's three candidate reductions 2, 21, 28 as R1/R2/R3, rather than as one repeating fixed skip.
4. Use the existing 52-zero / preceding-letter material and the custom 26-letter order only as clue-derived inputs/indexing data for H and R; do not assume the previous +53 mapping is the final answer.
5. Test `9vw04` both as a possible H salt and as a target/anchor. Preserve the literal zero in intermediate inputs; apply the BINGO-supported one-character Base58 interpretation only at the encoding stage where justified.
6. Perform a proper rainbow lookup: project each possible target-H column through the remaining R/H suffix, compare with the three candidate P3 endpoints, and regenerate a matching chain from P0.
7. Only then derive the private scalar and encode the final 52-character compressed WIF. Require Base58Check, compression marker `0x01`, the published compressed public key and address all to match.

The crucial missing object is still a reproducible H/R rule. The new image makes the *shape* of that rule much clearer: one H and three column-specific reductions, organized as three seven-node chains. It does not provide the actual functions by itself.

**Conclusion:** the most plausible reading of the author's 75%/80% assessment is that both researchers had the correct repeated-token / skip-cipher direction, but solver1998 had progressed further toward recognizing three distinct transitions. Our mirror-based 3×7 extraction gives a concrete structure for those transitions. The rainbow-table hint now tells us how to assemble and search that structure. The 2,21,28 candidate is the most specific bridge found so far, but it is not yet a solution.
