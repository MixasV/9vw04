# 9vw04 — UPD 55: grey-map selections cross-check the mask-derived chain states

**Date:** 2026-12-11  
**Status:** New structural cross-check between UPD-54 and UPD-24. No H/R function or valid WIF recovered.

## 1. Scope and source data

This test compares two extractions already recorded separately:

- **UPD-54:** take each grey O-started 26-pair block, use its grey digit as a zero-based pair offset, and retain the complete selected letter-digit pair.
- **UPD-24 §17:** the candidate 3×7 table selected from transpose columns 7, 32, and 57, after the documented custom-alphabet mirror and single-symbol zero mapping.

The canonical source is the 21×50 table in UPD-23. Letter O and numeric zero remain distinct.

## 2. Forward grey-map pair stream

The 20 selected pairs in source order are:

```text
B9 O0 M7 B0 N8 L3 X2 H3 J5 B3 K0 J2 N3 M9 M1 N8 O0 J0 B4 K2
```

The corresponding selected-letter and selected-digit channels are:

```text
Letters: BOMBNLXHJBKJNMMNOJBK
Digits:  90708323530239180042
```

The first four selected letters spell `BOMB`, which is a reason to retain forward/source order as the leading reading. It is not, by itself, proof that the remaining letters are plaintext.

## 3. Exact intersections with the UPD-24 candidate chains

The UPD-24 §17 candidate table is:

```text
Chain 1: G1 F2 E6 D3 C5 A9 P2
Chain 2: N8 Q5 X2 L7 H4 K1 J3
Chain 3: M9 B1 O5 R7 Z8 Y2 W6
```

Comparing complete selected pairs—not letters alone—against all 21 states gives exactly four intersections:

| Grey-stream position (1-based) | Selected pair | Candidate-chain coordinate |
|---:|:---:|:---|
| 5 | N8 | Chain 2, node 1 |
| 7 | X2 | Chain 2, node 3 |
| 14 | M9 | Chain 3, node 1 |
| 16 | N8 | Chain 2, node 1 |

The hit positions are therefore:

```text
5, 7, 14, 16
```

Their gaps are:

```text
2, 7, 2
```

They are mirror-symmetric around the centre of the 20-item stream:

- 5 + 16 = 21, and both positions contain N8;
- 7 + 14 = 21, and those positions contain X2 and M9.

Under the **candidate** alternating P/H phase of the UPD-24 table, nodes 1 and 3 are P positions. All four intersections therefore land on candidate P nodes: Chain 2 P0, Chain 2 P1 (node 3), and Chain 3 P0. This P/H labelling remains conditional: UPD-24 does not establish the phase by a cryptographic transition.

The exact statement is that the four matched states occupy odd-numbered nodes 1 or 3 in their candidate chains. It is not yet demonstrated that the grey map is a rainbow-chain traversal or that these are plaintext states.

### 3.1. A simple null-model caution

The ten possible selected letters (O, B, M, J, K, H, L, X, Q, N) each occur exactly once among the 21 labels in this candidate table. If the selected payload digits were independent and uniform over 0–9, each of the 20 selected pairs would therefore have a 1/10 chance of matching a table state: the expected count would be 2, not 4. Under that deliberately simple binomial model, the chance of at least four matches is about 13.3%. So the count of four matches alone is not compelling evidence.

Conditioning on exactly four hits and treating their positions as exchangeable, 45 of the C(20,4) = 4,845 possible four-position sets are mirror-symmetric about the centre. The observed set is one such set; 45/4,845 is about 0.93% under this simplistic conditional model, with the specific observed gap pattern 2–7–2. This is a useful geometric observation, not a calibrated p-value: the selector stream and candidate table both come from the same source grid, and the extraction/order hypotheses were explored after inspecting that grid. Their dependencies invalidate a clean independent-randomness interpretation.

## 4. Ordering controls

Three orderings should remain distinct:

1. **Forward O-started source order:** gives the four matches at positions 5, 7, 14, 16 and the positional 2–7–2 palindrome.
2. **Reverse O-started source order:** preserves the same symmetric set of hit positions (the sequence is reversed), so this mirror geometry alone cannot decide forward versus reverse. The forward order has the additional BOMB crib.
3. **Sorting O-markers by physical pair-column, left-to-right:** gives the selected-pair order `B4 K2 B9 O0 M7 B0 N8 L3 X2 H3 J5 B3 K0 J2 N3 M9 M1 N8 O0 J0`. Its candidate-table hits occur at positions 7, 9, 16, and 18; these do not form the same 2–7–2 mirror pattern about the 20-item stream.

Thus the source-order reading has two separate structural attractions—BOMB and the symmetric intersection geometry—but the reverse source order remains a mirror-symmetric control. Do not claim that the four hits alone establish traversal direction.

## 5. Preserve the two channels and the O/0 distinction

The four matching states are not the only output of the grey map. The complete pair stream must remain intact. In particular, `O0` occurs at positions 2 and 17: the letter selected by offset zero is O, and its paired digit is zero. They are different source symbols.

The grey selector is a pair offset; the second digit is a separate payload. Do not replace every O with 0, every 0 with 1, or discard one channel globally. The author's BINGO response supports a one-symbol Base58-zero interpretation at an appropriate conversion stage, not a global source normalisation.

## 6. Negative direct-hash control

One simple serialization of the selected pairs is to combine the selected offset (d) and its paired digit (v) as the two-digit integer (10d+v), retaining leading zeroes. This gives:

```text
19 00 27 10 98 63 72 53 35 13 40 32 93 29 21 98 00 30 14 42
```

As 20 bytes, the corresponding hex stream is:

```text
13001b0a623f4835230d28205d1d1562001e0e2a
```

Direct standard-hash controls on this byte stream and its reverse, as well as on the forward/reversed ASCII decimal rendering, did not reproduce the target HASH160:

```text
1d370807509edbc004b999aad16f0665bc071e3f
```

This rejects only the naive idea that this particular 20-value serialization is itself a direct preimage. The serialization is a test convention, not a source-confirmed encoding, and the negative result says nothing against a rainbow lookup involving additional H/R operations.

## 7. Interpretation and limits

**New result:** the grey-map selected pair stream intersects the mask-derived candidate 3×7 table at four exact two-character states, and those intersections fall at positions forming a 2–7–2 palindrome. All four land on odd-numbered nodes in the candidate table.

**Why it matters:** this links UPD-54's grey selector to the earlier mask-transpose chain extraction at the level of complete pair states, not just letter labels. It provides a plausible role for the grey map as a selector/control stream that points into the candidate chain table.

**What it does not prove:**

- the UPD-24 table is a valid rainbow table rather than a source-derived candidate layout;
- the odd nodes are definitely P states;
- the grey-map output should be read as a chain path in this order;
- any common H, R1, R2, or R3 function;
- the final WIF or Bitcoin private scalar.

Both tables come from the same source image, so this is a cross-view structural check, not independent cryptographic verification. No valid WIF is recovered.

## Conclusion

Keep the forward grey-map pair stream as the leading extraction, preserve both channels, and retain the four exact intersections at positions 5, 7, 14, and 16. The 2–7–2 positional palindrome is a useful new bridge to the candidate 3×7 chain table. The remaining task is still to derive a single, reproducible H/R mechanism that explains these states and yields a checksum-valid compressed WIF matching the published public key.
