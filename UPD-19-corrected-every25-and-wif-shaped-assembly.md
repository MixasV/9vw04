# 9vw04 — UPD 19: corrected every-25 extraction and the strongest WIF-shaped assembly

**Date:** 2026-12-10  
**Status:** Unsolved. This update corrects a source-transcription error and records a more coherent WIF-shaped candidate. It is not a valid WIF and does not derive the published public key.

## 1. Correct the every-25th source extraction

A visual recheck of the original 21×50 image corrects the third sampled pair. It is **T9**, not I9.

Taking the first character and the character at zero-based column 25 of each visible 50-character row gives:

```
T0 S3 T9 G3 F4 E6 D2
C1 A0 P2 N0 Q5 X5 L1
H0 K5 J3 M9 B6 O2 R1
```

This correction matters. The earlier UPD-15/18 stream beginning `T0 S3 I9...` was based on a misread of row 3 and must be treated as superseded.

The third chain and the selected H2 state are unchanged:
`H0 K5 J3 M9 B6 O2 R1`.
Thus the finite-field/table-coordinate cross-check at M9 is not affected by this particular correction.

## 2. Assemble the 52-character candidate using the literal one-symbol zero mapping

The author's BINGO reply supports the single-symbol Base58-zero interpretation, so use `9vw14` for the two mask motifs. This does **not** convert the whole token from Base36 to Base58.

For each two-character pair in the corrected 3×7 table:
1. Interpret the pair as a standard Base36 integer.
2. Add 54, the zero-based Bitcoin Base58 index of lowercase `w`.
3. Encode the result as exactly two Base58 characters.
4. At the P1, P2, and P3 positions (columns 3, 5, and 7) of each seven-position chain, apply the candidate reduction shifts backwards by R1=2, R2=21, and R3=28 respectively. Each shift is a Caesar rotation of both Base58 characters modulo 58.
5. Concatenate the three chains in row order.
6. Insert `9vw14` after the first three pairs and after the next ten pairs. These are positions 7–11 and 32–36, as in the author's 36-character mask example.

The transformed pair blocks are:

```
Chain 1: Kw  KN  J4  Bv  px  Aj  gZ
Chain 2: 9Q  89  FT  GD  wo  NW  kW
Chain 3: CV  ES  Bk  Fk  mW  Gs  pE
```

The resulting candidate is:

```
KwKNJ49vw14BvpxAjgZ9Q89FTGDwoNW9vw14kWCVESBkFkmWGspE
```

It partitions exactly as:

```
KwKNJ4 | 9vw14 | BvpxAjgZ9Q89FTGDwoNW | 9vw14 | kWCVESBkFkmWGspE
   6        5              20                5             16
```

## 3. WIF structural validation

Base58 decoding of this 52-character string gives 38 bytes:
- version byte: `0x80` — correct for mainnet WIF;
- 32-byte scalar: `02e903ba5d3ffa4550de275f8722bc59dbe0ac232ca661f2e3c4926d12820809`;
- compression marker: `0x01` — correct for compressed WIF;
- embedded checksum: `c2531123`;
- required double-SHA256 checksum: `0a13b9a1`.

So it has the correct **WIF payload shape**, but it fails Base58Check.

The Base58Check string obtained by recomputing the checksum for this candidate scalar is:

```
KwKNJ49vw14BvpxAjgZ9Q89FTGDwoNW9vw14kWCVESBkFkgo7sxt
```

This is a valid compressed-WIF encoding of the candidate scalar, but its derived compressed public key is:

```
038a8e8cf1cefb551a9de6f05cb97fd066ae3f7bdf4f31127f6251386e4ae86e9b
```

The puzzle's required compressed public key is:

```
039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b
```

They do not match. Therefore neither the candidate string nor its checksum-corrected version is the answer.

## 4. Why this assembly is worth retaining

This is stronger than the earlier `+54` candidate for four reasons:

- The source extraction is now corrected from the original image.
- The literal zero mapping is kept separate from the unsupported whole-token Base36 conversion.
- The three previously identified jumps `2,21,28` are used as three position-specific reductions at the P1/P2/P3 columns, consistently across all three chains.
- The resulting Base58 string has both expected WIF structural bytes: `0x80` version and `0x01` compressed-key marker.

The reduction rule is still a hypothesis. A reduction in a standard rainbow table maps a hash output into a candidate-password space; we have not demonstrated that Caesar rotation of both characters in the encoded P-state is the author's intended reduction.

## 5. Fixed-interval phase check

The image rows have 50 characters. For a step of 25, each even starting phase 0,2,...,24 gives 21 letter-digit pairs by sampling two positions in each row. Odd phases 1,3,...,23 were also checked in the mirrored digit-letter order.

Under the same candidate Base36/+54/R1-R3/mask construction:
- phase 0 alone produced both WIF version `0x80` and compressed marker `0x01`;
- the other 12 even phases and 12 mirrored odd phases did not produce both bytes.

This is a finite, clue-constrained phase check, not a search over private keys. It strengthens the choice of the row-start phase, but still does not validate the checksum or the target public key.

## 6. What remains unresolved

The best current interpretation is that the corrected every-25 extraction plus the mask and three reduction shifts produce a WIF-shaped **intermediate candidate**. The finite-field lookup's M9/H2 selection remains a possible way to identify where the target hash belongs in the 3×7 table.

The missing step is still decisive: a consistent, simple H/R chain must transform the selected predecessor/state into the scalar whose compressed public key is the published point. The current candidate scalar is demonstrably not that scalar.

Do not report the candidate as a recovered key. It is a useful near-format construction, not a solution.
