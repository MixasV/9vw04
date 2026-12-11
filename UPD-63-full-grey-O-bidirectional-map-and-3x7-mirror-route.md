# 9vw04 — UPD 63: full O±d map, four motif paths, and the unique 3×7 mirror route

**Date:** 2026-12-12  
**Status:** Strong structural cross-view result. The O-map path is now connected to the 3×7 O/M/N/G rainbow scaffold. H/R functions and a valid WIF remain unresolved.

## 1. Correction and scope

UPD-62 first tested the grey O±d selector only inside each 50-character physical image row. That produced 33 candidate pairs and two paths, but it discarded valid selections that cross a physical row boundary.

The source itself gives a better line definition: after the seven-pair prefix, every grey O starts a 26-pair / 52-character logical line. The 20 O anchors are exactly 26 pairs apart. Therefore O±d must be evaluated in the flattened pair stream, not artificially stopped at the 25-pair physical row edge.

This update performs that complete logical-line calculation. It preserves letter O separately from digit 0.

## 2. Complete two-sided O±d map

The 20 grey anchors, expressed as one-based global pair positions, are:

`8, 34, 60, 86, 112, 138, 164, 190, 216, 242, 268, 294, 320, 346, 372, 398, 424, 450, 476, 502`

Their attached digits are:

`1,0,2,1,9,6,7,5,3,1,4,3,9,2,2,9,0,3,1,4`

For each anchor at pair position p with digit d, take the pair at p+d (forward) and p−d (backward). If d=0, both directions point to the same pair and it is counted once. Since the logical lines are flattened 26-pair blocks, crossing a physical 25-pair row boundary is allowed.

This gives 40 directional picks but only **38 distinct source locations**: the two grey digits 0 make the forward/backward pick coincide at their own O0 anchor. Those 38 locations contain 35 distinct pair values, because R4, N8 and O0 each occur at two different source coordinates.

The two ordered directional streams are useful to retain separately:

**Forward O+d (one pair from each O-started block):**

`B9 O0 M7 B0 N8 L3 X2 H3 J5 B3 K0 J2 N3 M9 M1 N8 O0 J0 B4 K2`

Letter channel: `BOMBNLXHJBKJNMMNOJBK`  
Paired-digit channel: `90708323530239180042`

This is the same forward 20-pair selector recorded in UPD-54. It begins with `BOMB` from the first four grey digits 1,0,2,1, and its letter channel contains exactly three N and three M. The three N occurrences match the author's three deliberate missing-N spelling errors as a count-level cross-check. This supports source-order forward reading for the 20-character grey selector; it does not prove that the 20 letters are already the WIF middle.

**Backward O−d (one pair before each O anchor):**

`R4 O0 Z3 R5 I0 U3 T6 V9 Y0 R4 W3 Y7 I3 Z0 Z9 I1 O0 Y1 R8 W2`

Letter channel: `ROZRIUTVYRWYIZZIOYRW`  
Paired-digit channel: `40350369043730910182`

This is not the reverse of the forward stream. It is the second, opposite-side selector. Reversing the *order* of the forward stream is a third, distinct operation: `KBJONMMNJKBJHXLNBMOB`. These three readings should not be conflated.

The five-character mirror path uses a symmetric mixture of the two directional channels: forward at blocks 1 and 19, backward at blocks 7, 10 and 13. Its side pattern is F–B–B–B–F. Thus the mirror route does not require reversing the entire 20-character forward selector.

### Pair map by 52-character O-block

The forward selection in block i is at offset dᵢ. The backward selection from the next O anchor is at offset 26−dᵢ₊₁ in the preceding block. The following table lists the selected pair(s) in each block; offsets are zero-based pair positions within the block.

| O-block | Selected pair(s) | Offset(s) | Source / direction |
|---:|---|---:|---|
| 0 (prefix) | R4 | 6 | O1−1 |
| 1 | B9 | 1 | O1+1 |
| 2 | O0, Z3 | 0, 24 | O2±0; O3−2 |
| 3 | M7, R5 | 2, 25 | O3+2; O4−1 |
| 4 | B0, I0 | 1, 17 | O4+1; O5−9 |
| 5 | N8, U3 | 9, 20 | O5+9; O6−6 |
| 6 | L3, T6 | 6, 19 | O6+6; O7−7 |
| 7 | X2, V9 | 7, 21 | O7+7; O8−5 |
| 8 | H3, Y0 | 5, 23 | O8+5; O9−3 |
| 9 | J5, R4 | 3, 25 | O9+3; O10−1 |
| 10 | B3, W3 | 1, 22 | O10+1; O11−4 |
| 11 | K0, Y7 | 4, 23 | O11+4; O12−3 |
| 12 | J2, I3 | 3, 17 | O12+3; O13−9 |
| 13 | N3, Z0 | 9, 24 | O13+9; O14−2 |
| 14 | M9, Z9 | 2, 24 | O14+2; O15−2 |
| 15 | M1, I1 | 2, 17 | O15+2; O16−9 |
| 16 | N8 | 9 | O16+9; next selector is 0 |
| 17 | O0, Y1 | 0, 23 | O17±0; O18−3 |
| 18 | J0, R8 | 3, 25 | O18+3; O20−1 |
| 19 | B4, W2 | 1, 22 | O19+1; O20−4 |
| 20 | K2 | 4 | O20+4 |

This table includes the boundary-crossing selections that were absent from the row-local control in UPD-62:
- N3 at global pair 329 crosses from physical row 13 to row 14;
- J0 at global pair 453 crosses from physical row 18 to row 19;
- R8 and W2 are selected across the row-20/21 boundary.

The row-19 absence of a grey O is not filled by interpolation. It simply lies inside the logical O-block sequence.

## 3. Exhaustive ordered search for 9VW04

Search the 38 selected source locations in increasing O-block order. For each selected pair, either its letter or its digit may supply the next target character, but only one character is taken from a given O-block. The target role pattern is digit–letter–letter–digit–digit, as in the original prefix mirror extraction.

The V and W candidates are unique:
- V occurs only as V9 in block 7;
- W occurs only as W3 in block 10.

The starting 9 must precede block 7; the only eligible source is B9 in block 1. The final 4 after the zero is B4 in block 19. The map has four ordered paths, depending on which later zero candidate is chosen:

| Path | O-block sequence | Zero source | Gaps |
|---|---|---|---|
| A | 1 → 7 → 10 → 13 → 19 | Z0, from O14−2 | 6, 3, 3, 6 |
| B | 1 → 7 → 10 → 11 → 19 | K0, from O11+4 | 6, 3, 1, 8 |
| C | 1 → 7 → 10 → 17 → 19 | O0, from O17±0 | 6, 3, 7, 2 |
| D | 1 → 7 → 10 → 18 → 19 | J0, from O18+3 | 6, 3, 8, 1 |

All four spell 9VW04 when read in increasing block order. The mirror/table geometry selects Path A uniquely.

The unique route's exact source coordinates and grey anchors are:

| Output character | Selected pair | Physical row / pair column | Grey anchor used | Side |
|---|---|---|---|---|
| 9 | B9 | row 1, col 9 | O1 at row 1, col 8; d=1 | forward |
| V | V9 | row 8, col 10 | O8 at row 8, col 15; d=5 | backward |
| W | W3 | row 11, col 14 | O11 at row 11, col 18; d=4 | backward |
| 0 | Z0 | row 14, col 19 | O14 at row 14, col 21; d=2 | backward |
| 4 | B4 | row 20, col 2 | O19 at row 20, col 1; d=1 | forward |

So the direction signature is exactly **F–B–B–B–F**, and the selected grey-anchor digits are **1, 5, 4, 2, 1**. The first and last selected pairs are both one pair to the right of an O1 marker; the three inner pairs are on the backward side of their O anchors.

## 4. The unique path is a 180° mirror in the 3×7 rainbow scaffold

UPD-12's O/M/N/G extraction gives 20 four-digit states. Put the initial prefix seed 9VW04 before them, then arrange the resulting 21 items in the same 3×7 shape as the author's three seven-state rainbow chains:

| Chain / column 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|
| Chain 1 | 9VW04 | **1688** | 0893 | 2732 | 1344 | 9183 | 6087 |
| Chain 2 | **7695** | 5758 | 3894 | **1042** | 4715 | 3659 | **9534** |
| Chain 3 | 2942 | 2125 | 9486 | 0567 | 3685 | **1296** | 4355 |

The five O-blocks on Path A are exactly positions 1, 7, 10, 13, and 19 in this 21-item sequence. Their 1-based row/column coordinates in the 3×7 layout are:

| Motif char | O-block / state index | Selected source pair | 3×7 cell | Rainbow role |
|---|---:|---|---|---|
| 9 | 1 | B9 | (1,2) | Chain 1 H1 |
| V | 7 | V9 | (2,1) | Chain 2 P0 |
| W | 10 | W3 | (2,4) | Chain 2 H2 |
| 0 | 13 | Z0 | (2,7) | Chain 2 P3 |
| 4 | 19 | B4 | (3,6) | Chain 3 H3 |

The mirror relation is exact:
- (1,2) ↔ (3,6);
- (2,1) ↔ (2,7);
- (2,4) is the centre.

Equivalently, the state indices pair as 1↔19 and 7↔13, with 10 fixed at the centre. This is a 180-degree symmetry of the 3×7 table, not a numerological match to an arbitrary modulus.

The three inner positions are all in Chain 2: P0 → H2 → P3. The outer positions pair Chain 1 H1 with Chain 3 H3. Under the standard seven-state rainbow labelling P0,H1,P1,H2,P2,H3,P3, the route therefore traverses:

`Chain 1 H1 → Chain 2 P0 → Chain 2 H2 → Chain 2 P3 → Chain 3 H3`

Reading the same selected cells in reverse block order gives `40WV9`.

## 5. Cross-check with the four grey-stream / mask-chain intersections

UPD-55 compared the forward 20-pair stream with the mask-transpose candidate chain table and found four exact pair intersections at grey-stream positions 5, 7, 14 and 16:

| Forward position / O-block | Pair | Candidate-chain match |
|---:|---|---|
| 5 | N8 | Chain 2, node 1 |
| 7 | X2 | Chain 2, node 3 |
| 14 | M9 | Chain 3, node 1 |
| 16 | N8 | Chain 2, node 1 |

The gaps are 2,7,2, a mirror-symmetric pattern in the 20-item forward selector.

The new two-sided O-map clarifies a particularly useful local relation at **O14=O2**:
- its forward selection O14+2 is **M9**, the position-14 intersection above;
- its backward selection O14−2 is **Z0**, the zero used by the unique mirror-symmetric 9VW04 route at O-block 13.

Thus one and the same grey anchor gives two different, complementary values: M9 on the forward side and Z0 on the backward side. The former links to the candidate rainbow-chain cross-check; the latter completes the mirrored motif. This is a stronger bridge than merely observing that M9 and Z0 occur somewhere in the grid.

There is a similar two-sided structure in O-block 7:
- O7+7 gives X2, the forward-stream intersection at position 7;
- O8−5 gives V9, the backwards-selected V used by the motif path in block 7.

So block 7 contains both the forward chain-state match X2 and the backward motif character V9. In block 10, O10+1 gives B3 while O11−4 gives W3. The path consistently uses the reverse-side candidate for its inner letters.

This cross-check uses UPD-55's candidate mask-transpose table. That table is not yet a cryptographically validated rainbow table, and the exact H/R functions remain unknown. The four intersections are derived from the same source grid, so this is a structural cross-view, not independent cryptographic proof.

## 6. The O14 two-sided anchor meets the N=25 Shanks/HASH160 candidate at M9

There is a second, more cryptographic cross-check. Compare all 38 source locations selected by the full O±d map with the 21 complete two-character states in the best-supported N=25 phase-1 table (UPD-57):

```
Chain 1: T0 S3 I9 G3 F4 E6 D2
Chain 2: C1 A0 P2 N0 Q5 X5 L1
Chain 3: H0 K5 J3 M9 B6 O2 R1
```

The **only complete pair-value intersection** is `M9`. It occurs on the forward side of grey anchor O14:

- O14 is pair position 346, with grey digit 2;
- O14+2 selects pair position 348 = **M9**;
- O14−2 selects pair position 344 = **Z0**, the zero used by the unique mirror-symmetric `9VW04` route.

The M9 in the N=25 phase-1 table is Chain 3, node 4 = **H2**. It is not assembled from the same adjacent source cells: the N=25 table is created by the fixed-25 character sampling, whereas the O±d map selects the physical adjacent pair at row 14, pair-column 23. The equality is between two separate extraction views.

This also agrees with the *conditional* Shanks construction in UPD-16/17:
- BINGO's one-symbol Base58-zero reading turns `9vw04` into candidate `9vw14`;
- interpreting `9vw14` as a Base58 integer gives candidate prime p=101,054,563;
- taking g=5 from the five colour categories gives a primitive-root candidate;
- applying the resulting Pohlig–Hellman / BSGS calculation to the published target HASH160 selects Chain 3, node 4 = **M9/H2** in the N=25 phase-1 table.

The arithmetic is reproducible once those choices are made, but p and g have not been independently confirmed by the author. Therefore this is **not proof** that the finite-field model is intended. Still, the source map's only exact pair-value intersection with the N=25 table is exactly the H2 node selected by that candidate target-HASH160 lookup. Even more specifically, the same grey O14 anchor gives M9 on the forward side (candidate lookup state) and Z0 on the backward side (the motif's numeric zero).

There is one more local detail at this exact source location. Physical row 14, pair-columns 19–25, reads:

`Z0  R4  O2  B6  M9  J3  K7`

In global pair coordinates these are positions 344–350:
- O14 is pair 346, column 21, digit 2;
- O14−2 = pair 344 = Z0 (the motif's numeric zero);
- O14+2 = pair 348 = M9 (the candidate H2 lookup state);
- the immediately following pair 349 is J3.

In the N=25 phase-1 rainbow scaffold, Chain 3 has P1=J3 immediately before H2=M9. Reading this source-row pair order in the mirrored direction gives **J3 → M9**, exactly the candidate P1→H2 edge. UPD-24 §15 / UPD-30 had already found this as the only matching pair-level P→H edge in a bounded scan of all 21 rows, both pair orientations, and all nine candidate edges. The O14 two-sided map now places that same edge immediately beside the selected zero:

`Z0  ←  O2  →  M9 ← J3`

This is the most concrete link so far between the motif extraction and a candidate rainbow lookup transition: the grey O2 anchor selects the numeric zero on one side, the M9/H2 lookup node on the other, and the mirrored predecessor J3 is adjacent to M9. The underlying cryptographic H formula is still unknown; this establishes a source-encoded edge and orientation, not a computed hash equality.

This is currently the tightest bridge between three author hints: the grey-number map, the special Base58-zero clue, and Shanks/BSGS. It links the lookup node to the map, but the transition from that H2 match to a predecessor/private key and a valid WIF remains missing.

## 7. Why the other zero candidates are rejected by the mirror

The three alternative zero blocks put the fourth cell at:
- block 11 = (2,5);
- block 17 = (3,4);
- block 18 = (3,5).

None is the 180-degree counterpart of block 7 = (2,1). The required counterpart is block 13 = (2,7), which contains Z0. Therefore the mirror constraint—not a preference for a nicer text string—selects Path A.

This is the strongest current reason to distinguish digit 0 in pair Z0 (block 13) from the grey anchor pair O0 in block 17. O remains a letter marker; 0 remains the numeric character.

## 8. The two repeated motifs and the 20-character mask gap

The January mask is `******9vw04********************9vw04`: six unknown characters, then the five-character motif, then twenty unknown characters, then the motif again.

The O-map analysis now supplies two relevant source-derived facts:
- the forward one-sided O+d selectors produce exactly **20 selected pairs**, with a 20-letter channel `BOMBNLXHJBKJNMMNOJBK` and a separate paired-digit channel `90708323530239180042`;
- the mirror-themed image displays the same 21×50 grid twice in the same readable orientation. Applying the same unique forward O-map route to each displayed copy would therefore recover `9VW04` twice, matching the repeated motif in the author's mask.

This gives a plausible, compact interpretation of the mask: duplicated grid panels account for the two motif occurrences, while the 20 grey-map selections are a candidate source for the 20-character interval between them. The 20-letter channel begins with `BOMB`, which is a useful source-level crib.

There are important limits. The one-sided 20-letter output contains letter O at positions 2 and 17; the paired-digit stream contains numerical zero at positions 2, 4, 11, 17 and 18. The backward O−d letter channel contains I as well as O. Therefore neither direction can simply be declared a Base58 WIF segment by replacing O globally. The BINGO zero-to-Base58 clue must be applied to the numeric-zero component at an explicitly justified step, while letter O remains distinct. The twenty-star fit is compelling structurally, but the exact 20 WIF characters have not yet been decoded.

Also keep these operations separate:
- reversing the 20 forward selector outputs gives `KBJONMMNJKBJHXLNBMOB`;
- selecting the opposite side O−d gives `ROZRIUTVYRWYIZZIOYRW`;
- reversing the unique five-character route gives `40WV9`;
- duplicating the source image's identical panels gives two forward copies of `9VW04`.

They are four related but different readings, not interchangeable operations.

## 9. What this establishes

**Supported by reproducible source coordinates**
- The O anchors form 20 exact logical lines of 26 pairs (52 characters), after the initial seven-pair prefix.
- Reading each grey digit as a pair displacement ±d around its O anchor gives 40 directional picks / 38 distinct source locations (35 distinct pair values).
- The complete logical-line map has four ordered 9VW04 paths.
- Only one path has exact 3×7, 180-degree mirror symmetry: blocks 1,7,10,13,19.
- The selected cells spell 9VW04 forward and 40WV9 backward.
- Those positions map to Chain 1 H1, Chain 2 P0/H2/P3, and Chain 3 H3 in the O/M/N/G-derived 3×7 scaffold.

**Still not established**
- Whether the author's exact convention is ±d around each O anchor, although this is the simplest rule tested that reproduces the mirrored motif and the table symmetry.
- Whether the two occurrences in the January WIF mask are two literal copies or schematic markers. The duplicate image panels provide a plausible explanation for two identical forward extractions, but this is not yet a full WIF-position proof.
- The cryptographic H and R1/R2/R3 functions.
- How the full 52-character WIF is assembled from the map and rainbow states.
- A valid Base58Check WIF matching the published compressed public key and target address.

A bounded direct-hash control was also applied to the five selected pair → corresponding O/M/N/G state mappings (B9→1688, V9→7695, W3→1042, Z0→9534, B4→1296). MD5, SHA-1, SHA-256, double-SHA256, SHA3-256 and BLAKE2s, projected as digest integer modulo 10,000, do not reproduce the target tuples. Thus the cross-view is a positional/rainbow-role connection, not yet the actual H function.

## Conclusion

The O-map, 52-character logical lines, the repeated motif, the mirror clue and the 3×7 rainbow scaffold now fit one compact structural picture:

1. Each grey O starts a 52-character logical line.
2. Its attached digit gives a pair displacement; both directions are retained.
3. Ordered map candidates contain four possible 9VW04 readings.
4. The 3×7 mirror constraint selects the unique route through blocks 1→7→10→13→19.
5. The route is centred on Chain 2 H2 and mirrored in both the table and the reading order.

This is a substantial structural result, but not a solved Bitcoin key. The next missing piece is to derive the actual H/R transitions from the selected 3×7 states and validate the resulting full WIF end-to-end.
