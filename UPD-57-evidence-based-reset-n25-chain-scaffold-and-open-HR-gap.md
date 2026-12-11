# 9vw04 — UPD 57: evidence-based reset, the N=25 chain scaffold, and the still-open H/R gap

**Date:** 2026-12-11  
**Status:** Re-ranking of evidence after review. No WIF recovered. The purpose is to separate source-driven results from attractive but underdetermined arithmetic.

## 1. Why the standard has changed

A calculation is not progress merely because it returns a number that factors into puzzle dimensions. To count as a real step, a proposed operation must be fixed by a source clue before its output is inspected, work across all three chains, and contribute to a WIF that passes Base58Check and the published public-key/address check.

Under that standard, the recent small-curve model in UPD-56 is **demoted**. Its group arithmetic is reproducible once the assumptions are chosen, but the puzzle has not independently specified:
- dividing 21,000,001 by 11 to obtain the field modulus;
- interpreting Base58(9vw14) as the x-coordinate of a point;
- the try-and-increment lift and digest-parity rule;
- reflecting the lifted point and multiplying by the chosen cofactor.

Those choices create several degrees of freedom. The coordinate decompositions 3/12 and 34/42 are therefore not counted as progress toward the key. Keep UPD-56 as a falsifiable alternative, not as the main model.

## 2. Source clues that are actually confirmed

The author's record explicitly establishes the following:
- the final format is WIF;
- every word is intended to matter and the solver should “look in the mirror”;
- “Every Nth character” may hide a fixed-interval skip;
- the zero is digit zero, not letter O;
- the BINGO reply was given to a proposed one-symbol zero-to-Base58-character interpretation;
- “Rainbow table my friend” and the three-chain H/R1/R2/R3 diagram explicitly point to a rainbow-table mechanism;
- the author said the hash-lookup framing was close, while declining to identify which hash target.

The source archive preserves the exact wording and chronology. See its hint list and rainbow-table discussion: https://puzzles.agntn.dev/collections/9vw04.

The Stanford slide that the author supplied is specifically headed **Cryptographic Salts** and shows three chains with alternating H and R1/R2/R3 operations. The adjacent lecture material defines a salt as additional input to a hash and explains why salt changes rainbow-table hashes. This makes salt relevant context, but does not tell us what the puzzle's salt is or how it is encoded.

## 3. Strongest fixed-interval extraction: N=25, phase 1

The step 25 is source-motivated in two separate ways:
1. every visible grid row has 50 characters, so 25 is its half-width;
2. the two five-character motifs in the author's mask start at positions 7 and 32, separated by 25.

The first announcement paragraph also has 50 whitespace-delimited slots when the standalone `≈` is retained. The motif positions align with slots 7 and 32. This is a plausible text/image overlay, not proof that the mask is a literal WIF position template.

Apply a fixed 25-character interval to the flattened 1,050-character grid, starting at source character 1. This produces 42 characters, grouped as 21 pairs and then as three groups of seven:

```text
Chain 1: T0 S3 I9 G3 F4 E6 D2
Chain 2: C1 A0 P2 N0 Q5 X5 L1
Chain 3: H0 K5 J3 M9 B6 O2 R1
```

Interpret the seven positions provisionally as:

```text
P0, H1, P1, H2, P2, H3, P3
```

This is the exact alternation shown in the author's textbook rainbow-table diagram. The state-role assignment is a model of the diagram, not a cryptographic proof that the selected pairs are already valid P/H values.

### The phase test

UPD-40 scanned all 25 possible starting phases under the same step-25 rule. Exactly two phases put all four exceptional marker letters G/N/M/O in H positions. A second source-derived reconstruction using the literal N=14 reading matches **all 18 non-seed states** in phase 1 and **none** in phase 24.

That makes phase 1 the best-supported N=25 phase. Important caveat: the N=14 reading itself is not confirmed by the author, and both extractions come from the same grid. The 18/18 check is a strong internal cross-view consistency test, not independent cryptographic verification.

The remaining P0 ambiguity is:
- N=25 phase 1: T0 / C1 / H0;
- alternate seed view: T9 / C8 / H0.

The third seed H0 agrees; the first two seed digits do not. This must remain open until another source rule decides it.

## 4. A source-text mirror selector points to the blue M channel

Retain the original paragraph as 50 whitespace-delimited slots, including the standalone `≈` symbol at position 32. Taking the final alphanumeric character of each word produces seven N-ending tokens at positions:

```text
9, 10, 11, 29, 31, 45, 48
```

They cluster as:
- 9,10,11 (gaps 1,1);
- 29,31 (gap 2);
- 45,48 (gap 3).

Reverse each token and apply ordinary alphabet reflection. Every reversed token begins with N, which reflects to M. In the source grid M is a blue marker. This is a more direct route from the author's word/mirror clues to the M channel than treating M/N/G as arbitrary reduction labels.

Indexing the 20-entry O-aligned M digit stream with those seven positions modulo 20 gives:

```text
807 | 87 | 17
```

The same indices select existing O-aligned tuples whose candidate roles are:
- first cluster: chain 2 P1 → H2 → P2;
- second cluster: the P-state endpoints of that segment;
- final cluster: H nodes in chains 1 and 2.

This is an exact source-position correspondence, but it does not yet define the hash H or the reduction functions R1/R2/R3. The gaps 1/2/3 are selector geometry; they must not be mistaken for the reductions themselves.

## 5. The 52 predecessor-letter stream: real extraction, missing interpretation

Taking the letter immediately preceding each of the 52 true numeric-zero cells gives the exact 52-character stream:

```text
YHSOXUHWBPIKFVMSLTJEYXUMPVKIRQUJFZHIKAVLIOXTJAWHIBXT
```

This is a genuine source-derived object and remains part of the early line associated with the author's approximate 75% feedback. But its role is not settled:
- direct A1Z26 + 53 is not a valid compressed WIF;
- the 52-letter string by itself has not been shown to be the final WIF;
- direct salted-hash attempts with the five-character seed did not validate a key.

The Stanford slide makes a salt-based interpretation worth testing, but it does not identify this 52-letter string as the salt.

### New bounded control: the most literal salt placements do not fit

As a narrow test, the phase-1 two-character P states were hashed with the following candidate salts: the 52 predecessor letters, their reverse, `9vw04`, and `9vw14`. Tested hash functions were MD5, SHA-1, SHA-256, SHA256d, HASH160, and SHA-512. Tested input layouts were salt||P, P||salt, salt||":"||P, and P||":"||salt. Each digest was reduced to the natural 260-state domain (26 custom-cycle letters × 10 digits).

None of these common salted-hash/projection combinations reproduced even one of the nine expected P→H pair transitions across the three chains. This rejects those literal salt placements and that simple 260-state projection only. It does not reject a different source-defined salt encoding, a five-character-state H function, or a more elaborate reduction.

## 6. What is now genuinely established—and what is not

| Item | Evidence status |
|---|---|
| WIF target format and published public key/HASH160 | Confirmed |
| Mirror, every-word, fixed-interval, rainbow-table, three-chain H/R1-R3 clues | Author-confirmed |
| N=25 as the leading fixed-interval candidate | Source-motivated by 50-column rows and 25-spaced mask motifs |
| Phase 1 3×7 pair scaffold | Best internal fit: four colour markers in H positions and 18/18 cross-view match |
| Seven N-ending source words map through mirror to M | Exact under the 50-token text alignment |
| M-channel selections 807 / 87 / 17 | Exact indexing result |
| 52 predecessor letters | Exact extraction; semantic role unknown |
| BINGO means a one-symbol Base58-zero mapping | Confirmed only at that narrow scope |
| Which hash is the rainbow table target | Still ambiguous: post-derived text hash vs target HASH160 |
| H and R1/R2/R3 | Unknown; no common transition rule validated |
| P0 values T0/C1 vs T9/C8 | Unresolved for chains 1 and 2 |
| Any valid final WIF | Not found |

## 7. The actual remaining problem

The missing piece is not another modulus. It is the rule that makes the three chains real:

```text
P0 --H--> H1 --R1--> P1 --H--> H2 --R2--> P2 --H--> H3 --R3--> P3
```

One and the same H must explain all nine P→H transitions (three per chain). Each R-stage must be fixed from the source-text/M-channel selectors and must explain all three chains at its stage. The resulting target lookup must work for both possible target candidates or establish, by a source rule, which one is intended. Only then should a WIF be assembled and checked against the public key.

The next research pass should therefore focus on deriving H and the three R functions from the 52-zero predecessor stream and the three N-word clusters, not on building a new finite-field model. Until that is done, we should not claim to be beyond the author's earlier 75% estimate.

## Conclusion

The strongest defensible progress is the source-driven N=25 phase-1 3×7 scaffold, tied to the 25-spaced mask motif and cross-checked against the fixed-14 reconstruction, plus the mirrored N-word selection of the blue M channel. These constrain the intended chain layout and source controls substantially better than the speculative curve calculations. They still do not recover H/R or the private key. The puzzle remains unsolved.
