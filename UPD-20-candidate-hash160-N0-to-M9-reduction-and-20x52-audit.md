# 9vw04 — UPD 20: the WIF-shaped candidate's own HASH160 lands at N0, one reduction from M9

**Date:** 2026-12-10  
**Status:** Unsolved. This update adds a candidate-to-target table-coordinate relation and audits the 20×52 helical layout. The WIF-shaped candidate remains invalid and is not the answer.

## 1. Keep the current WIF-shaped candidate as a table state

The candidate from UPD-19 is:

```
KwKNBE9vw14BvpxAjgZ9Q89FTGDwoNW9vw14kWCVESBkFkmWGspE
```

It decodes to the 32-byte scalar:

```
02e8bf4d30cd72c85fff84173bbaa24bd7d3a48c9f880c58fa994c7a44be7d09
```

Its checksum is wrong and its derived compressed public key does not match the puzzle. Nevertheless, its scalar is well-defined, so its compressed public key and P2WPKH HASH160 can be computed as an **intermediate-state diagnostic**.

The candidate scalar derives compressed public key:

```
02a2d1c9b1caa06d62cfd484746c4ae97f3d63ee3a9ea04c9551a7b4087bb82ac8
```

and HASH160:

```
01c291a091dd44956efee627ddcb3d4222e8d935
```

Reducing this HASH160 modulo the candidate prime `p=101,054,563` gives:

```
h_candidate = 34,207,794
```

Solving `5^x = h_candidate (mod p)` gives the exact exponent:

```
x_candidate = 101,021,917
x_candidate mod 3 = 1
x_candidate mod 7 = 3
x_candidate mod 21 = 10
```

The published target HASH160 gives:

```
h_target = 100,106,468
x_target = 14,998,805
x_target mod 3 = 2
x_target mod 7 = 3
x_target mod 21 = 17
```

Thus the candidate's own P2WPKH hash and the published target hash select:
- the **same fourth position** in the seven-node chain (`x mod 7 = 3`);
- two adjacent chain rows: candidate → row 2 / target → row 3;
- every-25 table cells `N0` and `M9`, respectively.

This is a nontrivial cross-check between the constructed WIF-shaped stream, the P2WPKH HASH160, the finite-field logarithm, and the 3×7 extraction. It suggests that the candidate may be an intermediate table state one chain away from the target location. It does **not** make the candidate a valid private key.

## 2. The single-zero mapping and R3=28 give an exact small-number transition

The candidate-selected cell is `N0`; the target-selected cell is `M9`.

Apply the author's endorsed one-symbol zero interpretation to the first pair:

```
N0 -> N1
```

Interpreting these two-character values in Base36:

```
N1 = 23×36 + 1 = 829
M9 = 22×36 + 9 = 801
829 - 801 = 28
```

Therefore:

```
R3(N1) = N1 - 28 = M9
```

This is an exact, hand-checkable connection between:
- the BINGO-confirmed single-character zero mapping;
- the two HASH160-derived H2 cells;
- the third repeated-path jump, 28.

It is the strongest bridge yet between the WIF-shaped candidate and the finite-field/table-coordinate hypothesis. It may identify the meaning of the third reduction at this selected location.

Caution: the mapping is established only for this candidate/target pair. We have not demonstrated that the same R3 rule transforms all applicable states in all three chains, nor that it is the complete rainbow reduction function rather than a local numeric relation.

## 3. What the other exact projections say

The Pohlig–Hellman residues for the candidate and target are:

| Projection | Candidate's own HASH160 | Published target HASH160 |
|---|---:|---:|
| `x mod 3` | 1 | 2 |
| `x mod 7` | 3 | 3 |
| `x mod 49` | 38 | 3 |
| `x mod 17` | 12 | 11 |
| `x mod 20,219` | 7,793 | 16,526 |

The same mod-7 residue selects the same fourth position. The mod-3 residue moves one chain row. The larger subgroup residues differ substantially; the candidate is not a small scalar offset from the target, and the bounded secp256k1 difference search remains negative.

## 4. Audit of the 20×52 helical layout

The 1,050-character source stream can be split into 20 consecutive 52-character blocks plus a 10-character tail:

```
1050 = 20×52 + 10
tail = T0U3V2W8Y6
```

Each 52-character block contains 26 letter-digit pairs. Because the physical image is 25 pairs wide while the custom alphabet cycle is 26 letters long, advancing one 52-character block moves one physical row and one pair-column forward; the `column − row` letter coordinate remains fixed. Consequently every block traverses the same 26-letter ORDER cycle (with the grey O glyph normalised from `0` to `O`).

The 20 digit columns are exactly the 20 per-letter digit streams. The final ten characters are the 21st appearances of the first five ORDER letters `T,U,V,W,Y`, which are the only five letters with 21 occurrences in the 525-pair grid.

This is a real geometric property of the tableau and explains the 20×26 digit matrix. It is also compatible with the block-138,725 clue's 20-byte HASH160 context and the 52-character WIF length, but the dimension identity alone does not give a WIF.

Deleting the ten characters from the two repeated `9VW04` source paths and reshaping the remaining 1,040 characters into 20×52 does **not** preserve the clean helical ORDER pattern. So the naive “remove the two tokens, then reshape” operation is rejected.

## 5. Direct HASH160-to-grid lookup test: simplest forms do not finish the key

The target HASH160 is 20 bytes, matching the 20 rows of the helical table. Two natural cell-selection rules were checked:

1. For byte `b_i`, choose the letter column `b_i mod 26` in row i and emit that cell's digit. This gives the 20-digit string:

   ```
   23115010025302663362
   ```

   The corresponding selected letter-digit pairs are:

   ```
   W2 W3 B1 O1 V5 V0 K1 J0 Y0 W2 G5 X3 U0 O2 R6 G6 R3 O3 Y6 K2
   ```

2. Interpret each hash byte as a base-260 cell coordinate `(letterIndex, digit) = divmod(byte,10)` and compare it with the corresponding row's table cell. Only 3 of 20 coordinates match exactly.

The first rule is a plausible grid reduction but its output is only a 20-digit index stream; the second does not behave as an exact hash-to-cell lookup. Neither yields a valid WIF or a complete H/R chain. They should not be treated as the missing step.

## 6. Status and next constraint

The promising new observation is specifically the candidate/target HASH160 coordinate relation:

```
candidate HASH160 -> N0 -> N1 - 28 -> M9 <- target HASH160
```

It gives a concrete local interpretation for R3=28 while preserving the WIF-shaped candidate as an intermediate. The next step is to derive matching R1 and R2 transitions from the same source-defined arithmetic and require them to work consistently across all three chains.

No checksum-valid WIF has been recovered. The current candidate remains a research intermediate only.


## 7. Check that the three shifts belong to the reduction outputs, not the hash-input cells

The 3×7 interpretation alternates `P0,H1,P1,H2,P2,H3,P3`. In a textbook rainbow chain, each reduction `R_i` acts on the preceding hash output and produces the next P-state.

Accordingly, the candidate WIF construction applies the 2/21/28 Base58 rotations to the *following P-state blocks* (positions 3, 5, 7 in each seven-state row), not to the H-state blocks (positions 2, 4, 6).

A control construction applying the same three rotations to the H-state blocks, with the same clue-derived +54 Base58 offset and the two `9vw14` mask insertions, did not yield any 38-byte Base58 decoding that simultaneously had WIF version `0x80` and compressed marker `0x01` across the eight sign choices.

The P-state placement remains the only tested placement that produces both structural bytes. This is consistent with the direction of the standard `H → R_i → P` chain. It still does not validate the checksum, and does not prove that the Caesar rotations are the author's exact reduction functions.


## 8. BSGS coordinates of the candidate and target differ by clue-sized offsets

For the order-20,219 subgroup, BSGS uses `m=143`. The two exact matches are:

| HASH160 | Giant-step index | Baby-step index | Subgroup log |
|---|---:|---:|---:|
| Candidate WIF-shaped scalar's HASH160 | 54 | 71 | 7,793 |
| Published target HASH160 | 115 | 81 | 16,526 |
| Target minus candidate | **61** | **10** | **8,733** |

The matches were independently verified in the BSGS equation `G^j = T × (G^m)^(-i) mod p`:
- target: `G^81 = T_target × (G^143)^(-115)`;
- candidate: `G^71 = T_candidate × (G^143)^(-54)`.

The coordinate differences have unusually direct decompositions into existing clue dimensions:

```
143 = 11 × 13
61  = 50 + 11
    = (2 + 21 + 28) + 10
10  = 2 × 5
8,733 = 61 × 143 + 10
```

Interpretation candidates:
- `143 = 11×13`: 11 is the repeated-fragment separation in 26-letter cycles; 13 is half the 26-letter alphabet.
- `61 = 50+11`: 50 is the physical row width in characters; 11 is the initial displacement in the repeated `9VW04` path.
- `2+21+28=51`: the three observed post-initial jumps sum to the 51-character span of a 52-character WIF.
- The extra `10=2×5` is exactly the total length of the two five-character `9vw04` motifs in the mask.
- The subgroup log difference is `8,733=61×143+10`, exactly the giant/baby coordinate displacement.

These are exact arithmetic identities using the canonical BSGS coordinates (giant indices 54 and 115, baby indices 71 and 81). They strongly reinforce the candidate/target relationship and the relevance of Shanks, the two-token mask, the 50-character rows, and the three jump values. The semantic assignment is still a hypothesis: a BSGS coordinate difference can be expressed in many ways, and this alone does not specify the final private-key reduction.

## 9. Combined candidate-to-target relation

The most coherent current chain of evidence is now:

```
WIF-shaped candidate
  -> its compressed public key
  -> candidate HASH160
  -> finite-field DLP
  -> chain 2 / H2 / N0
  -> 0→1, then subtract 28
  -> chain 3 / H2 / M9
  <- finite-field DLP <- published P2WPKH HASH160
```

The same two hashes also yield BSGS coordinates separated by `(61,10)), with the exact source/mask decomposition above.

This makes the candidate a plausible **intermediate rainbow-table state** rather than a random WIF-shaped string. The remaining task is to derive a consistent R1/R2 continuation and the final transformation to the target scalar. The current candidate still fails Base58Check and does not derive the published public key.
