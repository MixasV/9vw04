# 9vw04 — UPD 37: 26,000-state domain, exhaustive brainwallet control, and reduction tests

**Date:** 2026-12-11  
**Status:** New bounded tests and a candidate state-space projection. The H/R mechanism is still not recovered; no target WIF.

## 1. Why test this domain

The 21 mirror-extracted five-character states all have the form:

```text
D + L_i L_(i+1) + DD
```

where D is a decimal digit and the two letters are adjacent in the cyclic custom order

```text
TUVWYZROBMJKHLXQNPACDEFGIS
```

There are 26 possible directed adjacent-letter pairs and 1,000 possible three-digit combinations (one leading digit plus two trailing digits). This gives a natural structured state domain of exactly:

```text
26 × 10³ = 26,000 states
```

For reproducibility, encode a string `dXYab` as:

```text
state_index = 1000 × ORDER.index(X) + int(d + ab)
```

The inverse writes the three decimal digits as the first and last two characters around the adjacent letter pair.

This is a more constrained domain than arbitrary five-character Base36/Base58 strings. It is not yet proven to be the author's password or hash domain.

## 2. Exhaustive direct brainwallet control over all 26,000 states

Every state in the full 26,000-element domain was tested as a direct brainwallet passphrase under these conventional constructions:

- SHA-256(passphrase) interpreted as a big-endian secp256k1 private scalar;
- double-SHA-256(passphrase) interpreted the same way;
- uppercase input, lowercase input, and input with the two adjacent letters reversed;
- scalar converted to a compressed secp256k1 public key, then HASH160 compared byte-for-byte with the published target HASH160.

Counts:

| Family | Input forms | Checks | Target HASH160 matches |
|---|---:|---:|---:|
| SHA-256 | uppercase and lowercase | 52,000 | **0** |
| double-SHA-256 | uppercase, lowercase, reversed letter pair | 78,000 | **0** |
| **Total** | | **130,000** | **0** |

This exhausts the direct brainwallet interpretation of the stated 26,000-state domain under these standard derivations. It does not reject the use of these states as inputs inside a rainbow table with an additional reduction or salt stage, and it does not test non-standard passphrase-to-scalar encodings.

## 3. Direct P→H projection into the 26,000-state domain

The mirror table's alternating roles are provisionally P0,H1,P1,H2,P2,H3,P3. For each of its nine P→H edges, the uppercase five-character P state was hashed as raw ASCII using SHA-256, double-SHA-256 and Bitcoin HASH160.

For each digest two natural state-domain projections were tested:

1. `digest_integer mod 26,000`;
2. `(digest_integer mod p) mod 26,000`, with the existing candidate `p=101,054,563`.

Across 9 edges × 3 digest functions × 2 projections = **54 comparisons**, none produced the expected next H state.

This is a bounded negative result for direct hashing into the structured state domain. It does not reject a compound hash/reduction pipeline or a different input serialization.

## 4. Testing the proposed 2 / 21 / 28 reductions in this encoding

The proposed repeated-path distances `2,21,28` were tested as direct additive reductions on the encoded 26,000-state index:

```text
P_next = (H_index ± R) mod 26,000
R = 2, 21, or 28
```

The test was applied to all nine H→P transitions in the 5-character mirror chains, in both forward and reverse directions. Result: **0 of 9 transitions matched** for all three positive offsets and all three negative offsets.

Therefore the observed distances 2, 21 and 28 must not be used as literal additive R1/R2/R3 functions in this natural state encoding. Their geometric/count interpretation may remain useful, but it does not close the cryptographic reduction.

## 5. Candidate BSGS values projected into the 26,000-state domain

The following values were independently recalculated from the existing candidate `p=Base58(9vw14)=101,054,563`, `g=5` model. The projection is a diagnostic: turn each integer modulo 26,000 into a `D + adjacent pair + DD` state.

| Branch | Integer being projected | Modulo 26,000 | Encoded state | Adjacent pair present in 21 mirror states? |
|---|---|---:|---|---|
| Target HASH160 | full HASH160 integer | 3,695 | `6WY95` | No — WY is omitted |
| Target HASH160 | HASH160 mod p = 100,106,468 | 6,468 | `4RO68` | No — RO is omitted |
| Target HASH160 | DLP x = 14,998,805 | 22,805 | `8FG05` | Yes — FG occurs |
| Original announcement | SHA256d integer | 12,556 | `5HL56` | Yes — HL occurs |
| Original announcement | SHA256d mod p = 23,099,249 | 11,249 | `2KH49` | Yes — KH occurs |
| Original announcement | DLP x = 28,222,442 | 12,442 | `4HL42` | Yes — HL occurs |
| UPD-19 intermediate | its HASH160 integer | 6,933 | `9RO33` | No — RO is omitted |
| UPD-19 intermediate | HASH160 mod p = 34,207,794 | 17,794 | `7PA94` | Yes — PA occurs |
| UPD-19 intermediate | DLP x = 101,021,917 | 11,917 | `9KH17` | Yes — KH occurs |

The 21 visible mirror states contain 21 of the 26 possible adjacent letter pairs. The five omitted pairs are exactly:

```text
WY, YZ, ZR, RO, OB
```

Two target-HASH160 projections land on omitted edges (WY and RO); the invalid UPD-19 intermediate's raw HASH160 projection lands on RO as well. The original-paragraph hash projections listed above land on represented edges (HL and KH).

This is a concrete and reproducible asymmetry between the target-hash and source-text branches. It raises a testable possibility that the target lookup touches states outside the 21 visible mirror-state subset, perhaps related to the five omitted adjacent pairs or the unresolved lower-image boundary. It is **not** a recovered reduction rule: the choice of the 26,000-state encoding is motivated by the state shape, while the p/g construction remains a hypothesis, and no missing digits/rows can be inferred from these projections alone. Do not append five hypothetical rows to the canonical table on this basis.

## 6. The Block 138,725 clue is more specific than a generic “20-byte” match

The author-referenced Block 138,725 memorial to Len Sassaman uses 20-byte P2PKH output payloads as 20-character ASCII lines. One line is rendered:

```text
LEN "rabbi" SASSAMA
```

The final `N` of `SASSAMAN` is missing because the line format uses 19 characters plus a space in a 20-byte field. This is a literal missing-N / fixed-20-byte detail, not merely a name-length coincidence.

Sources:
- https://writteninbitcoin.com/en/stories/len-sassaman
- https://bitcoinbazis.hu/bbm/exhibits/a-portrait-that-cannot-be-spent

This strengthens the relevance of the puzzle's 20-byte HASH160 dimension and its repeated N-ending word positions. It still does not specify how any of the four O/M/N/G channels are transformed into a numeric reduction.

## 7. Check of the author-recommended starting page

The author-recommended page https://privatekeys.pw/puzzles/9vw04 was inspected alongside the independent archive https://puzzles.agntn.dev/collections/9vw04 and the Written in Bitcoin puzzle record https://writteninbitcoin.com/en/puzzles/gem-finder.

The recommended page is a puzzle/tracking description: it repeats the WIF requirement, public key, grid dimensions and hint chronology, but publishes no H function, R1/R2/R3 formula, reduced key range or recovered WIF. The external records continue to label the puzzle unsolved at their latest recorded checks. The page therefore adds no missing transition rule and must not be mistaken for a published solution.

## 8. Current conclusion

The new tests establish:

- The direct brainwallet search over the natural 26,000-state five-character domain is exhausted for SHA-256 and double-SHA-256 under the tested spellings: 130,000 checks, zero target matches.
- Direct SHA-256, SHA256d and HASH160 projections of the nine mirror-table P states into the same 26,000-state domain do not reproduce the nine next H states.
- The repeated-path values 2,21,28 are not literal additive reductions on the 26,000-state code.
- The target HASH160 has two clue-shaped projections into omitted letter edges WY and RO; this is a lead about the unseen state space, not yet an algorithm.
- Block 138,725 supplies a literal 20-byte / missing-final-N reference, but not a numeric H/R procedure.

**The original gap remains open.** No single H and position-specific R1/R2/R3 family has been derived that predicts all three chains and reconstructs the target private scalar. No 52-character WIF passes Base58Check and the published public-key/address checks. The next valid advance must provide one explicit formula, then predict the full set of transitions without changing parameters between chains.


## 9. Full rainbow-lookup control using the three natural projections

The three 26,000-domain projections in §5 suggest a candidate family of reductions:

```text
R1(x) = encode_26000(x)
R2(x) = encode_26000(x mod p)
R3(x) = encode_26000(log_g(x mod p))
```

This is a testable construction because the puzzle supplies the candidate p/g interpretation and the mirror states define the 26,000-state domain. It is not assumed to be correct merely because the operations are natural.

A standard reverse rainbow lookup was simulated from the published target HASH160. For each of the six possible assignments of these three reductions to chain positions 1/2/3, and for each possible target location at H1, H2 or H3, the remaining reductions and hashes were applied in the correct forward order to produce a candidate P3 endpoint.

The common H function was tested as:

- SHA-256 of the five-character candidate state;
- double-SHA-256;
- direct HASH160 of the candidate text;
- brainwallet HASH160 (SHA-256 text → secp256k1 private scalar → compressed public key → HASH160);
- SHA-1;
- MD5.

This is 6 reduction-order permutations × 3 target-column alignments × 6 H variants = **108 complete lookup extensions**. The resulting P3 states were compared with the three source-derived mirror-chain endpoints:

```text
5FG46 / 4QN72 / 6BM17
```

Result: **zero endpoint hits**. The discrete logarithms were computed modulo the candidate p using g=5; intermediate hash values were not replaced by guessed or hand-selected residues.

This rejects the direct candidate family `R1=raw mod 26000`, `R2=mod-p then mod 26000`, `R3=discrete-log then mod 26000` as a complete rainbow lookup mechanism for the six tested common H functions. It does not reject other R functions, other H encodings, or another interpretation of the 26,000-state domain.
