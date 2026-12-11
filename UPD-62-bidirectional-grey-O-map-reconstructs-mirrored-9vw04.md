# 9vw04 — UPD 62: bidirectional grey-O row map recovers the mirrored motif twice

**Date:** 2026-12-12  
**Status:** Reproducible source-geometry result under an explicit pair-offset interpretation. Strong support for an O-anchored mirror map; not a recovered WIF or H/R function.

## 1. Question

UPD-50's caption says the grey numbers are a map: they indicate which character to look for in each line and in what order. The earlier UPD-52/54 interpretation treated each O as the start of a 26-pair logical block. This update tests a separate, more literal possibility: on each physical 25-pair row, the grey O+d pair is a coordinate anchor and d selects candidate pair positions at equal distance on either side of O.

This distinction matters. The result below is not the same as the earlier 20-character BOMB selector, and it is not the same as the global row-major jump-path search in UPD-60.

## 2. Explicit map rule

Use the canonical UPD-23 21×50 grid, preserving the letter O and digit 0 separately. Each physical row contains 25 letter-digit pairs.

For every physical row containing a grey pair O+d:
- let c be the one-based pair-column of the O in that row;
- let d be its attached decimal digit;
- inspect pair-columns c-d and c+d;
- keep only columns 1 through 25 (no wrap across a row boundary);
- when d=0, c-d and c+d are the same source pair, so count that pair once;
- preserve both characters of each selected pair, with their letter/digit roles.

There are 20 O-bearing physical rows; row 19 has no O marker. This rule produces 33 distinct candidate pairs, or 66 candidate character cells. No row-wrap or cross-row carry is used.

The complete candidate-pair map is:

| Row | O anchor (column) | d | Left candidate c−d | Right candidate c+d |
|---:|---|---:|---|---|
| 1 | O1 (8) | 1 | 7: R4 | 9: B9 |
| 2 | O0 (9) | 0 | — | 9: O0 (centre; counted once) |
| 3 | O2 (10) | 2 | 8: Z3 | 12: M7 |
| 4 | O1 (11) | 1 | 10: R5 | 12: B0 |
| 5 | O9 (12) | 9 | 3: I0 | 21: N8 |
| 6 | O6 (13) | 6 | 7: U3 | 19: L3 |
| 7 | O7 (14) | 7 | 7: T6 | 21: X2 |
| 8 | O5 (15) | 5 | 10: V9 | 20: H3 |
| 9 | O3 (16) | 3 | 13: Y0 | 19: J5 |
| 10 | O1 (17) | 1 | 16: R4 | 18: B3 |
| 11 | O4 (18) | 4 | 14: W3 | 22: K0 |
| 12 | O3 (19) | 3 | 16: Y7 | 22: J2 |
| 13 | O9 (20) | 9 | 11: I3 | — |
| 14 | O2 (21) | 2 | 19: Z0 | 23: M9 |
| 15 | O2 (22) | 2 | 20: Z9 | 24: M1 |
| 16 | O9 (23) | 9 | 14: I1 | — |
| 17 | O0 (24) | 0 | — | 24: O0 (centre; counted once) |
| 18 | O3 (25) | 3 | 22: Y1 | — |
| 19 | no O | — | — | — |
| 20 | O1 (1) | 1 | — | 2: B4 |
| 21 | O4 (2) | 4 | — | 6: K2 |

The candidate map is deliberately row-local. A missing left/right position at the edge is discarded rather than wrapped to the other side of the row.

The O coordinates and digits are:

| Physical row | O pair column c | d |
|---:|---:|---:|
| 1–18 | 8–25 respectively | 1,0,2,1,9,6,7,5,3,1,4,3,9,2,2,9,0,3 |
| 19 | no O | — |
| 20 | 1 | 1 |
| 21 | 2 | 4 |

The exact selected candidate pairs by row are reproducible from the formula above. Boundary candidates outside columns 1–25 are discarded, not wrapped.

## 3. Forward reading recovers exactly two 9VW04 paths

Search the candidate cells in increasing physical-row order. Require one selected character per strictly increasing source row, matching the known motif 9 → V → W → 0 → 4.

An exhaustive enumeration gives exactly two distinct coordinate paths. A useful count check explains why the result is so constrained: across all 66 candidate cells, the motif characters occur with these multiplicities: **9: 4, V: 1, W: 1, 0: 7, 4: 3**. The V and W are unique (rows 8 and 11). With one character per physical row and top-to-bottom order, the 9 must therefore be the row-1 B9; the zero must be after row 11 (only rows 14 or 17 qualify once row 11's K0 is unavailable because W already uses that line); and the 4 must be row 20. This leaves exactly the two zero branches shown below:

### Path A — zero from a non-grey pair

| Motif character | Physical row | Grey anchor | Chosen pair column | Chosen pair | Component / direction |
|---|---:|---|---:|---|---|
| 9 | 1 | O1 at c=8 | 9 | B9 | digit / right (+1) |
| V | 8 | O5 at c=15 | 10 | V9 | letter / left (−5) |
| W | 11 | O4 at c=18 | 14 | W3 | letter / left (−4) |
| 0 | 14 | O2 at c=21 | 19 | Z0 | digit / left (−2) |
| 4 | 20 | O1 at c=1 | 2 | B4 | digit / right (+1) |

This spells **9VW04**. The selected component pattern is digit–letter–letter–digit–digit.

### Path B — zero from the grey O0 pair

The first three selections and the final selection are identical. Only the zero source differs:

| Motif character | Physical row | Grey anchor | Chosen pair column | Chosen pair | Component / direction |
|---|---:|---|---:|---|---|
| 9 | 1 | O1 at c=8 | 9 | B9 | digit / right (+1) |
| V | 8 | O5 at c=15 | 10 | V9 | letter / left (−5) |
| W | 11 | O4 at c=18 | 14 | W3 | letter / left (−4) |
| 0 | 17 | O0 at c=24 | 24 | O0 | digit / centre (0) |
| 4 | 20 | O1 at c=1 | 2 | B4 | digit / right (+1) |

This also spells **9VW04**. The two paths share four of five selected cells; they branch only at the zero.

The component pattern digit–letter–letter–digit–digit exactly matches the initial mirror extraction from the seven-pair prefix (digit at pair 1, letters at pairs 3–4, digits at pairs 5 and 7). This is a useful cross-check: the map-derived motif uses the same letter/digit roles as the seed extraction.

There is also an endpoint symmetry: the opening 9 and closing 4 both come from a **B** pair one position to the right of an **O1** anchor. Row 1 has O1 at pair-column 8 and selects B9 at column 9; row 20 has O1 at pair-column 1 and selects B4 at column 2. Thus the same anchor-plus-one rule supplies both endpoint digits. Path A's full side sequence, right–left–left–left–right, is the clean five-step mirror pattern; Path B keeps the same endpoints and central V/W selections but uses the d=0 O0 centre for its zero.

## 4. Re-express the selected cells in 52-character O-block coordinates

The O markers occur at flattened one-based pair positions 8, 34, 60, ...; hence logical O-block starts are separated by 26 pairs = 52 characters. For a selected source pair at global pair position p, its O-block number is floor((p−8)/26)+1 and its zero-based offset within that block is (p−8) mod 26.

This converts the two map paths into a particularly useful comparison:

| Motif | Source pair position p | O-block | Offset in 26-pair block |
|---|---:|---:|---:|
| 9 (B9, row 1 col 9) | 9 | 1 | 1 |
| V (V9, row 8 col 10) | 185 | 7 | 21 |
| W (W3, row 11 col 14) | 264 | 10 | 22 |
| 0 (Z0, row 14 col 19) | 344 | 13 | 24 |
| 4 (B4, row 20 col 2) | 477 | 19 | 1 |

The O-block sequence is **1 → 7 → 10 → 13 → 19**, with gaps **6, 3, 3, 6**. That is an exact palindrome. More strongly, the 19 complete O-started blocks form an odd-length run whose centre is block 10: the selected blocks pair as **1 ↔ 19** and **7 ↔ 13**, with **10** as the centre (1+19=20 and 7+13=20). The within-block offsets are **1, 21, 22, 24, 1**. Thus Path A is symmetric both in physical-row direction and in the order of the 52-character logical blocks.

The alternative zero from row 17 is at global pair position 424, exactly O-block 17 offset 0. Its block sequence is **1 → 7 → 10 → 17 → 19**, with gaps **6, 3, 7, 2**. This is not mirrored. Therefore, under the additional requirement that the selected O-block progression itself mirror, **Path A through Z0 is the unique preferred route**. This is also consistent with keeping the grey letter O distinct from the selected numeric zero.

The selected letters of Path A are B, V, W, Z, B. In the O-rotated alphabet `OBMJKHLXQNPACDEFGISTUVWYZR`, their indices are 1, 21, 22, 24, 1, matching the within-block offsets above. This is a consistency check on the coordinate interpretation; it is not independent cryptographic evidence, because the canonical grid's letters already follow the same 26-letter cycle.

## 5. The mirror pass gives 40WV9 twice

Reverse the order of the same selected physical rows (bottom-to-top), without reversing any pair's internal letter/digit order. The two paths read:

- Path A reversed: 4 → 0 → W → V → 9;
- Path B reversed: 4 → 0 → W → V → 9.

Thus the same two coordinate paths produce **9VW04 in forward row order and 40WV9 in reverse row order**. This gives a concrete O-map interpretation of the mirror clue: mirror the traversal order of the selected rows, not the glyph orientation of every row.

The side-direction pattern of Path A is right–left–left–left–right, itself symmetric. Path B has right–left–left–centre–right, with the zero selector staying on its O0 anchor.

## 6. Controls

The result depends on a specific, stated interpretation. Bounded controls were applied:

- Use only c+d (right/forward side): zero 9VW04 paths.
- Use only c-d (left/backward side): zero 9VW04 paths.
- Use both c-d and c+d, in legal pair columns, with no row wrap: exactly two paths.
- Interpret d as a raw character offset from the O glyph instead of a pair offset: zero paths.
- Preserve the digit/letter component roles and require the seed's digit–letter–letter–digit–digit pattern: still exactly two paths.
- Reverse the physical row traversal and search for 40WV9: exactly the same two coordinate paths.
- Sort the physical rows by the O pair-column instead of their displayed top-to-bottom order: zero 9VW04 paths in that alternative order. The matching forward order is the physical image-row order; its mirror pass is the reverse image-row order.

These controls make the two-sided pair-offset rule materially more specific than simply scanning the full grid for the known five-character motif. Nevertheless, the interpretation of d as a pair displacement to either side is still a hypothesis drawn from the map caption; the author has not explicitly specified plus/minus indexing.

## 7. Important distinction from the 52-character O cycles and UPD-60 paths

Three related but distinct structures must not be conflated:

1. **Physical-row O map (this update):** each O+d anchors a row-local pair coordinate; c±d defines candidate pairs. This recovers two mirrored 9VW04/40WV9 paths.
2. **O-started logical 26-pair blocks (UPD-23/12/54):** consecutive O markers are 26 source pairs (52 characters) apart because the physical grid has 25 pairs per row while the O marker advances one pair-column per row. This produces 19 full 52-character blocks and one 48-character tail after the seven-pair prefix. The forward zero-based selector gives the BOMB-prefixed 20-letter stream.
3. **Global row-major jump paths (UPD-60):** a separate search for ordered subsequences with per-jump bound 50. It finds repeated forward and reverse paths with identical jump vectors and matching columns in a 52-wide rewrap. Those paths were not generated by the O±d row-map rule.

The common 52-character spacing is a meaningful connection, but none of these three constructions should be described as the same algorithm until their coordinate transformations are explicitly derived from one another.

## 8. Relationship to the author's repeated mask

The source-derived forward map gives the motif twice as two coordinate routes; reversing row traversal gives the mirrored motif twice. This is consistent with the author's repeated 9vw04 mask and the mirror hint.

However, Paths A and B share four of five selected cells. They are two route embeddings distinguished by the choice of zero, not two completely independent copies of five disjoint cells. This caveat should remain explicit.

The two zero candidates also preserve the author's O/0 distinction:
- Path A selects the digit 0 in the non-grey pair Z0;
- Path B selects the digit 0 in the grey anchor pair O0.

Both are the digit character zero; the letter O is not converted into zero. The author's BINGO/zero-to-Base58 hint may become relevant only at a later representation step; this map result does not justify globally replacing O or 0.

## 9. Assessment

**New result:** under one simple, explicit, pair-based O±d rule, the grey markers define 33 candidate pairs across the 20 O-bearing physical rows. The known motif appears in exactly two increasing-row paths, with the same digit/letter component pattern as the initial mirror seed. The two paths reverse to 40WV9 under bottom-to-top traversal.

This is the strongest operational test so far of the caption that the grey numbers form a per-line character map. It also gives a source-based reason for the repeated motif and mirror reading, rather than relying only on a global scan or a 52-character length coincidence.

**Still open:** why the solver should consider both sides of O, whether a further order rule selects Path A versus Path B, how this row-map connects to the three rainbow H/R stages, how the WIF's remaining characters are derived, and whether the resulting 52-character candidate passes Base58Check and the target public-key/address check.

No valid WIF or private key has been recovered.


## 10. Scope correction from UPD-63

The candidate list and the "exactly two paths" count in this update are for a **row-local control** that discards c±d positions falling outside the same physical 25-pair row. This is not the complete logical-line map if "line" means the O-started 26-pair / 52-character block.

UPD-63 extends the same ±d rule across physical row boundaries in the flattened pair stream. That complete map has 40 directional selections / 38 distinct pairs and four ordered 9VW04 paths. The 3×7 mirror constraint then selects one route uniquely: O-blocks 1→7→10→13→19, using Z0 rather than the alternative zero candidates. Therefore the row-local two-path count here must not be quoted as the final full-map count.
