# 9vw04 — UPD 5: audit of the rainbow-table example and five-character-block theory

**Date:** 2026-12-09  
**Status:** Puzzle unsolved. No WIF recovered. This note tests the DeepSeek interpretation against the exact grid and standard rainbow-chain mechanics.

## 1. The useful part of DeepSeek's interpretation

The general model is correct:

```text
P0 --H--> h1 --R1--> P1 --H--> h2 --R2--> P2 --H--> h3 --R3--> P3
```

A rainbow chain alternates hash and reduction operations. With three reductions, the visible chain contains seven values:
`P0, h1, P1, h2, P2, h3, P3`.

If a target hash is known to occur at a particular hash column, endpoint lookup works by applying the reductions/hashes that remain to the right:
- target at h3: R3(target)
- target at h2: R2(target), H, R3
- target at h1: R1(target), H, R2, H, R3

The result is compared against stored endpoints; a matching chain is regenerated from its start to locate the target. This is the valid kernel of DeepSeek's reverse-search explanation.

## 2. What DeepSeek overstates or gets wrong

- A five-character target such as `9vw04` is not automatically a hash. Its length alone proves nothing about its role.
- A reduction is not generally “take the first five characters of the hash”. It maps a hash into a defined candidate space, often using a column-dependent rule. Without the candidate alphabet, length, and reduction formula, the output cannot be inferred.
- If the full chain is visible, a target found as a hash node is preceded by a password/candidate node, but only after the node types and chain ordering are established. “Take the previous five characters” in an arbitrary text stream is not a valid general rule.
- The example words in the textbook diagram are illustrative, not puzzle data. They should not be mined as literal passphrases.
- A standard rainbow table normally stores start/end pairs, not all intermediate values. The author's diagram is an explanatory construction diagram, not evidence that the puzzle grid is already formatted as a conventional stored table.

## 3. Literal five-character chunk test

The audited grid has 1,050 characters. Splitting each 50-character row into ten consecutive five-character blocks yields 210 blocks. The first row is:

```text
T9U3V | 8W2Y0 | Z5R40 | 1B9M6 | J2K7H
0L3X1 | Q5N8P | 7A4C9 | D3E6F | 2G8I7
```

No five-character block equals `9VW04`. The alternating block shapes (mostly `LDLDL` and `DLDLD`) follow automatically from the source grid's letter/digit alternation and do not by themselves establish password/hash alternation.

Thus DeepSeek's specific proposed grouping is not demonstrated by the raw row-major five-character chunks.

## 4. The mirror extraction gives a much stronger 3 × 7 structure

The row-one occurrence of `9VW04` can be extracted from pair positions 1, 3, 4, 5, 7. The pair-position gaps are `[2,1,1,2]`, a palindrome. Applying the same mask to all rows gives 21 five-character states:

```text
Chain 1:
9VW04  0UV32  1TU45  2ST20  6IS15  7GI83  5FG46

Chain 2:
8EF57  2DE63  6CD24  4AC61  6PA43  3NP12  4QN72

Chain 3:
0XQ43  0LX87  1HL58  5KH73  2JK51  1MJ36  6BM17
```

This is exactly three groups of seven five-character states. It is structurally compatible with the seven-value chain shown in the rainbow-table diagram. The 21 states can be provisionally assigned to positions P0/h1/P1/h2/P2/h3/P3, but **the role assignment is not yet validated**.

Correction to UPD 4: it was premature to state that the two letters in each state are definitely labels and the three digits are definitely independent numeric payload. That is a hypothesis only. No evidence yet establishes the semantic role of those character positions.

## 5. Three digit streams extracted from the states

Taking the three digit positions within each five-character state (positions 1, 4, and 5) gives:

```text
Channel A: 9012675 | 8266434 | 0015216
Channel B: 0342184 | 5626417 | 4857531
Channel C: 4250536 | 7341322 | 3783167
```

Grouped into the three seven-state chains:

| Chain | Three-digit values (positions 1, 4, 5 of each state) |
|---|---|
| 1 | 904, 032, 145, 220, 615, 783, 546 |
| 2 | 857, 263, 624, 461, 643, 312, 472 |
| 3 | 043, 087, 158, 573, 251, 136, 617 |

The three digit columns do not show a simple constant-difference progression across rows. Their role as three reduction inputs remains unproven; do not assume one channel equals R1, another R2, another R3 without a derivation.

## 6. Direct hash-transition sanity check

Under the provisional seven-node interpretation, the H transitions would be:
- node 1 → node 2
- node 3 → node 4
- node 5 → node 6

I checked common direct digest candidates (MD5, SHA-1, SHA-256, SHA3-256, double-SHA256) on the uppercase/lowercase five-character source tokens, comparing simple five-character hex/Base36/Base58 prefix/suffix representations against the next token. There were no matches.

This only rejects these direct, simple encodings. It does not reject the rainbow-table interpretation because the actual H, input normalization, digest truncation/encoding, and reductions are unknown.

## 7. Important interpretation issue: is 9vw04 the target hash?

DeepSeek assumes yes, but the puzzle author separately says the five characters in `9vw04` appear twice in a masked private-key example, and the solver1998 public theory searches for two occurrences of the sequence in the extracted material. That evidence does not establish that `9vw04` is a hash output. It could instead be a start state, a marker, a candidate, or a substring used to identify a chain.

Also, WIF uses Base58Check and its alphabet excludes `0`; the author's statement that zero appears “as is in the WIF” is therefore a deliberate unresolved contradiction, not a reason to silently reinterpret `9vw04` as a standard Base58 hash.

## 8. Current assessment

**Strongest supported observation:** a mirror-symmetric extraction yields 21 five-character states, naturally grouped into three seven-state rows matching the example chain's number of nodes.

**Not yet supported:** that consecutive states are linked by the pictured H/R operations; that `9vw04` is a hash; that raw five-character chunks are password/hash pairs; that the three digit columns encode R1/R2/R3.

The next meaningful test is to identify an independently justified H representation and candidate-space/reduction rule from the original post's explicit clues. Without those, trying arbitrary hashes or arbitrary reductions would be parameter fishing.
