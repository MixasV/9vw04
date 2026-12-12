# 9vw04 — UPD 68: 92,404 as a 52-scaled O-map coordinate selects M9; fixed-14 phases recover the chain tail

**Date:** 2026-12-12  
**Status:** New source-anchored transaction/O-map interpretation and a uniform extraction of Chain 3's M9→B6→O2→R1 segment. This is stronger than the earlier UUB→118 guess, but the actual cryptographic H/R functions and a valid WIF remain unresolved.

## 1. Correct the status of the 92,404 clue

The author reportedly replied to the researcher's question about the 2024-11-28 transaction:

> “I sent it like that for a reason.”

This supports deliberate intent behind the transaction arrangement. It does **not** confirm Base58 conversion, the number 118, or any particular interpretation of the amount.

UPD-49's Base58 branch (92,404 → UUB → custom-order digits 1,1,8 → 118) remains an alternative numerical observation only. Do not treat UUB or 118 as author-confirmed. The present note tests a different reading which directly uses the already established 52-character O-map and its special offsets.

## 2. Read 92,404 in base 52 as an O-map coordinate

A full compressed WIF is 52 characters, and each complete O-started cycle is 26 letter-digit pairs = 52 characters. This motivates using 52 as the scale between the three coordinate fields.

The exact quotient/remainder decomposition by powers of 52 is:

```text
92,404 = 34 × 52² + 9 × 52 + 0
       → coordinate tuple (34, 9, 0)
```

Interpret the three components as an O-map coordinate tuple:

1. `34`: one-based global letter-digit pair position 34 (the leading quotient; it happens to be below 52, so this particular number also has a three-digit base-52 expansion);
2. `9`: zero-based offset 9 within the O-started 26-pair cycle;
3. `0`: the digit attached to the grey O anchor.

The canonical grid gives exactly:

- global pair **34** = `O0`, the second grey O anchor;
- pair 34 + offset 9 = global pair **43** = `N9`, because N is at fixed O-cycle offset 9;
- the anchor's own paired digit is indeed **0**.

Thus:

```text
92,404 (decimal)
  → (34, 9, 0) base 52
  → pair 34 = O0
  → +9 pairs = pair 43 = N9
```

There is a useful reciprocal check in the source itself: the selected pair at global position 43 is `N9`, so its attached digit also sends the reader back nine pairs:

```text
O0 at pair 34  -- +9 -->  N9 at pair 43
O0 at pair 34  <-- −9 --  N9 at pair 43
```

The coordinate's middle 9 and the N pair's own digit 9 independently agree on the same return distance. This is a closed two-way selector, not merely a one-sided hit on N.

This is directly connected to the visible motif `9vw04`: the 9 is the O→N offset and the 0 is the selected grey anchor's digit. The remaining decimal digits are not independently assigned to v/w; they arise from the positional encoding above. No v=2 or w=4 substitution is assumed.

## 3. Apply the source's mirror operation: N9 → M9

The established text-mirror clue reverses the N-ending words and reflects N to M (ordinary alphabet mirror/Atbash: N↔M). Preserve the paired digit when reflecting the marker letter:

```text
N9 → M9
```

The phase-1 N=25 / fixed-14 cross-view chain scaffold places **M9 at Chain 3, H2**:

```text
Chain 3:
H0 → K5 → J3 → M9 → B6 → O2 → R1
P0    H1   P1   H2   P2   H3   P3
```

This gives a source-anchored route from the intentional transaction amount to the exact rainbow-table node selected by the earlier target-HASH160 candidate:

```text
92,404 → (34,9,0)₅₂ → O0 → N9 →mirror→ M9 = Chain 3 H2
```

Unlike the UUB→118 path, this interpretation uses the O-map itself and yields the state M9 without using a provisional finite-field parameter.

## 4. Bounded uniqueness test over the O-map

There are 20 grey O anchors. Their one-based global pair positions and attached digits are:

```text
8:1, 34:0, 60:2, 86:1, 112:9, 138:6, 164:7, 190:5,
216:3, 242:1, 268:4, 294:3, 320:9, 346:2, 372:2,
398:9, 424:0, 450:3, 476:1, 502:4
```

The four fixed special offsets inside each O-cycle are the source-derived marker positions:

```text
O=0, M=2, N=9, G=16
```

Use the standard three-digit base-52 coordinate form

```text
candidate = anchor_pair_position × 52²
          + special_offset × 52
          + digit_attached_to_O
```

Because 92,404 is below 52³, its leading coordinate must be less than 52. Among the 20 O anchors, only pair positions 8 and 34 meet that condition. Each has four allowed special offsets (0, 2, 9, 16), so the valid control set has **2 × 4 = 8** coordinate triples—not 80. Exactly one produces a five-digit decimal number matching the motif's fixed digit mask `9??04`. The eight values are:

```text
21633 21737 22101 22465
91936 92040 92404 92768
```

Only `92404` has the fixed `9??04` shape. Its coordinate row is:

| Candidate | O anchor | Special offset | O digit | Interpretation |
|---:|---:|---:|---:|---|
| **92,404** | **34** | **9 (N)** | **0** | **O0 → N9** |

The match therefore does not come from choosing an isolated O block after looking for M9. The same coordinate operation is applied to all eight valid three-digit anchor/channel combinations; 92,404 is the sole output with the fixed `9??04` shape.

This is a bounded internal control over the eight source-valid three-digit coordinates, not a formal probability estimate. The 52-character scale and the output mask are both motivated by the WIF/motif clues, but the author has not explicitly confirmed that this is the intended numerical encoding.

## 5. One uniform rule extracts M9 → B6 → O2 → R1

The downstream segment can be recovered by the existing fixed-14 skip method (UPD-25), without hand-selecting source pairs.

### 5.1 Fixed procedure

- Split the 21 physical rows into three seven-row bands.
- Take the first pair of the first row in each band as P0: `T9`, `C8`, and `H0`.
- For the six remaining columns, sample 25 adjacent letter-digit pairs in each band at the same fixed **14-character interval**.
- Sweep the six starting phases in the same order: `14, 12, 10, 8, 6, 4` (each phase is lower by exactly two characters).
- At every one of these six phases, the 25 sampled letters are distinct and omit exactly one of the 26 custom-order letters.
- In each band, find the row whose first letter is the omitted letter; pair that row's first letter with the digit at character 26 of that same row.

The P0 seed rule and six phase-sweep rules are applied identically to all three seven-row bands. The interval stays 14 throughout, and the phase decrement stays 2 throughout. No special selection is introduced for Chain 3.

### 5.2 The Chain 3 phases

For the third seven-row band, the relevant omitted letters and character-26 digits are:

| Phase start | Omitted letter in Chain 3 | Source row | Character 26 | Recovered state |
|---:|---|---:|---:|---|
| 10 | M | 18 | 9 | **M9** |
| 8 | B | 19 | 6 | **B6** |
| 6 | O | 20 | 2 | **O2** |
| 4 | R | 21 | 1 | **R1** |

Therefore the continuous phase sequence is:

```text
10 → 8 → 6 → 4
M9 → B6 → O2 → R1
```

The whole three-chain scaffold confirms this is not a one-chain fit. Its letter rows are:

```text
Chain 1: T S I G F E D
Chain 2: C A P N Q X L
Chain 3: H K J M B O R
```

In the custom order `TUVWYZROBMJKHLXQNPACDEFGIS`, each chain's seven letters form a consecutive run in reverse order:

- Chain 1 indices: 0,25,24,23,22,21,20 (wrap at the start);
- Chain 2 indices: 19,18,17,16,15,14,13;
- Chain 3 indices: 12,11,10,9,8,7,6.

So the segment `M → B → O → R` is exactly the third chain's consecutive custom-order run `9 → 8 → 7 → 6`. The paired digits 9,6,2,1 are restored by the same omitted-letter / character-26 procedure.

## 6. What this does—and does not—solve

**New coherent source-level connection:**

```text
92404 → base-52 coordinate (34,9,0)
      → O0 at global pair 34
      → N9 at O-offset 9
      → mirror N→M, preserve digit 9
      → M9 = Chain 3 H2
      → fixed-14 phases 10,8,6,4
      → B6 → O2 → R1
```

This links the deliberate transaction to the O-map, the mirrored N/M clue, and a specific rainbow-table state. It is a much more direct candidate relationship between the satoshi amount and `9vw04` than simply declaring UUB to mean 118.

**Still unresolved:**

- The 52-scaled coordinate interpretation is a source-motivated hypothesis, not an author-confirmed decoding instruction.
- The fixed-14 omission method extracts the chain states; it does not yet implement the cryptographic functions H, R2, or R3.
- The fact that letters descend one place in the custom order does not by itself compute the numeric payloads.
- No final 52-character WIF or valid private scalar has been recovered.

The next acceptable step is to explain the digit transitions and the alternating H/R roles with one common function across all three chains. Do not promote the UUB→118 branch unless it independently helps derive those transitions.

No WIF has been recovered.

## 7. Cross-view role clarification after UPD-69

The fixed-14 two-character scaffold and the earlier five-character mirror table share a 19-letter alignment, but their node roles are shifted. In the fixed-14 table, M9 is labelled H2 and R1 is labelled P3. In the five-character mirror table, the matching M-letter is node 6/H3 (`1MJ36`), while the matching B-letter is node 7/P3 (`6BM17`); O2 and R1 extend beyond that five-character chain's endpoint. See [UPD-69](UPD-69-two-3x7-views-share-a-19-letter-arc-and-52-predecessors-match-four-13-char-salts.md).

Therefore do not claim that M9 and R1 have already been proven to be H2 and P3 in the same author-intended rainbow table. The O0→N9→M9 coordinate route is a candidate into the fixed-14 two-character scaffold; the 19-letter alignment is an exact structural bridge to the five-character mirror view, but the numeric/role transformation connecting the two remains unresolved.