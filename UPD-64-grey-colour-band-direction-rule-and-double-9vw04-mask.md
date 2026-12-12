# 9vw04 — UPD 64: colour-band direction rule and the two 9VW04 mask markers

**Date:** 2026-12-12  
**Status:** New reproducible structural hypothesis linking the O-map, the duplicated 9vw04 mask, and the 3×7 mirror. No WIF recovered.

## 1. Question tested

This update tests the stronger question raised by the January mask: can one consistent rule applied to the grey O markers generate a 20-character middle section and recover the 9VW04 motif twice, rather than merely locating two independent-looking strings in the grid?

The canonical source remains the O-preserving 21×50 table from UPD-23. Letter O and digit 0 are kept distinct.

## 2. The 20-character middle from the direct grey selector

Each grey O starts a 26-pair logical line. Its attached digit d selects pair offset d, counting the O-pair as offset 0. Taking the letter from each selected pair in source order gives:

`BOMBNLXHJBKJNMMNOJBK`

This is exactly 20 letters, one per grey O. The first four selectors 1,0,2,1 give BOMB. The paired digit channel is retained separately; the selected pairs are:

`B9 O0 M7 B0 N8 L3 X2 H3 J5 B3 K0 J2 N3 M9 M1 N8 O0 J0 B4 K2`

The 20-letter output is a source-derived candidate for the 20-character gap in the author's mask. It is not asserted to be a final Base58/WIF fragment.

## 3. A direction rule from the coloured letters M, N, and G

Read the custom cycle from O:

`O B M J K H L X Q N P A C D E F G I S T U V W Y Z R`

The coloured markers occur at offsets M=2, N=9, and G=16. They delimit a central coloured arc from M through G:

- central arc: `MJKHLXQNPACDEFG`;
- complementary outer arc: `OBISTUVWYZR`.

For every grey anchor O+d, compare the two candidate pairs at offsets +d and −d in the flattened pair stream. For the actual selector digits in this puzzle:

- when d is 2 through 9, the +d candidate lies on the central arc, while the −d candidate lies on the outer arc; choose −d;
- when d=1, both candidates lie on the outer arc; use the forward candidate as the tie-break;
- when d=0, both directions are the same O0 pair.

This gives one uniform direction rule across all 20 anchors. In compact form for the observed digits: d=1 → forward; d=2…9 → backward; d=0 → the anchor itself. The colour-arc interpretation explains the direction choice; the forward tie-break for d=1 is an explicit part of the rule, not a result of the colour test alone.

## 4. Full result of the direction rule

Grey anchors in source order:

`O1 O0 O2 O1 O9 O6 O7 O5 O3 O1 O4 O3 O9 O2 O2 O9 O0 O3 O1 O4`

Selected pairs, one per anchor:

`B9 O0 Z3 B0 I0 U3 T6 V9 Y0 B3 W3 Y7 I3 Z0 Z9 I1 O0 Y1 B4 W2`

Direction signature:

`+ 0 - + - - - - - + - - - - - - 0 - + -`

This result preserves both symbols in each selected pair. The resulting 20-letter and 20-digit channels are:

- letters: `BOZBIUTVYBWYIZZOYBW`;
- digits: `90300369033730910142`.

## 5. Exactly two ordered 9VW04 subsequences

Search all increasing choices of five distinct selected-pair positions in the 20-pair output. Require one character from each pair in the pattern digit–letter–letter–digit–digit, spelling `9VW04`.

There are exactly two matches:

| Output positions | Selected pairs | Characters taken |
|---|---|---|
| 1, 8, 11, 14, 19 | B9, V9, W3, Z0, B4 | 9, V, W, 0, 4 |
| 1, 8, 11, 17, 19 | B9, V9, W3, O0, B4 | 9, V, W, 0, 4 |

Both paths share the same 9, V, W, and 4. They differ only in the source of the zero: Z0 at output position 14 or O0 at position 17. In the second case the selected character is the digit 0 from pair O0, not the letter O.

These are ordered subsequences selected through the 20 O-map outputs, not contiguous occurrences in the raw 40-character pair stream.

## 6. The 3×7 mirror selects the Z0 path

Assign a backward pick from Oₖ to the preceding O-started block, because it lies before the next O anchor. The first path belongs to logical blocks:

`1 → 7 → 10 → 13 → 19`

Prepend the initial 9VW04 seed as item 1; the five block positions become items 2, 8, 11, 14, and 20 in the 21-item 3×7 scaffold. Their cells are:

- item 2: (row 1, column 2);
- item 8: (row 2, column 1);
- item 11: (row 2, column 4);
- item 14: (row 2, column 7);
- item 20: (row 3, column 6).

This is an exact 180° mirror pattern: (1,2) ↔ (3,6), (2,1) ↔ (2,7), with (2,4) fixed at the centre.

The second path uses block 17 instead of block 13. Its corresponding item 18 is at (row 3, column 4), which is not the 180° counterpart of item 8 at (row 2, column 1). Thus the mirror condition selects the Z0 path and rejects the O0 alternative.

The unique path reads directly from the O anchors:

`O1+1 → B9; O8−5 → V9; O11−4 → W3; O14−2 → Z0; O19+1 → B4`

Taking digit, letter, letter, digit, digit gives `9VW04`.

## 7. A concrete reconstruction of the January mask shape

The seven-pair prefix before the first O is:

`T9 U3 V8 W2 Y0 Z5 R4`

The already-established palindromic mirror selection at pair positions 1,3,4,5,7 gives the first `9VW04`.

The O-map's 3×7 mirror route gives a second `9VW04`. Between them, the direct one-letter-per-O selector gives exactly 20 letters. Therefore the source supports this *mask-shaped structural candidate*:

`******9VW04BOMBNLXHJBKJNMMNOJBK9VW04`

Length check: 6 unknown leading characters + 5 + 20 + 5 = 36 characters, matching the shape of the author's 36-character mask `******9vw04********************9vw04`.

This is a structural reconstruction of the mask, not a recovered WIF. The 6 leading characters remain unknown, the author's mask has not been proven to be a position-exact template for the final key, and the 36-character candidate is not a 52-character compressed WIF.

## 8. What is established and what remains a hypothesis

**Reproducible from the canonical grid:** the 20 direct O+d letters; the full two-sided pair-selection stream under the stated colour-arc rule; exactly two ordered 9VW04 subsequences in that stream; and the fact that only the Z0 route satisfies the 3×7 180° mirror geometry.

**Hypothesis, not author-confirmed:** interpreting M/N/G as the boundaries of a central arc that determines direction; using the direct 20-letter stream as the 20-character mask gap; and treating the 36-character mask-shaped string as a literal positional reconstruction.

**Still unresolved:** the remaining WIF characters, the exact H/R rainbow functions, the transformation from this mask-shaped intermediate to the 52-character Base58Check WIF, and validation against the target Bitcoin address.

Do not promote this result to a private key or claim the puzzle is solved.
