# 9vw04 — UPD 19: revalidating the phase-zero extraction and WIF-shaped assembly

**Date:** 2026-12-10  
**Status:** Unsolved. This update records a recheck of the source alphabet, the best WIF-shaped candidate, and the remaining checksum/public-key failures.

## 1. The original third pair is I9, not T9

A visual ambiguity in the glyph at the start of row 3 led to a false attempted correction in an earlier draft of this note. The correct glyph is **I**, not T.

This is independently confirmed by the explicitly described permuted 26-letter cycle. The first letters of successive rows are:

```
T S I G F E D C A P N Q X L H K J M B O R
```

This follows the same cycle, taking 25 letters per row. In particular:
- row 1 starts at T;
- row 2 starts at S, the 26th letter in the cycle;
- row 3 therefore starts at I;
- rows 4–21 continue G, F, E, ..., R.

Taking the first character and the character at zero-based column 25 of each row therefore gives the original, correct 3×7 table:

```
T0 S3 I9 G3 F4 E6 D2
C1 A0 P2 N0 Q5 X5 L1
H0 K5 J3 M9 B6 O2 R1
```

The temporary `T9` transcription was wrong and is withdrawn. The original `I9` extraction in UPD-15/18 was correct.

## 2. Candidate construction using the mask and three reduction jumps

For each two-character pair:
1. Interpret it as a standard Base36 integer.
2. Add 54, the zero-based Bitcoin Base58 index of lowercase `w`.
3. Encode as exactly two Base58 characters.
4. In each seven-state chain, apply backward Base58 Caesar rotations to the P1, P2, and P3 states (columns 3, 5, and 7) by R1=2, R2=21, and R3=28 respectively. Each rotation shifts both characters of that two-character Base58 block, modulo 58.
5. Concatenate the three chains in row-major order.
6. Insert `9vw14` after the first three pair blocks and after the next ten pair blocks, placing the two motifs at WIF positions 7–11 and 32–36 as in the author's mask example.

The transformed blocks are:

```
Chain 1: Kw  KN  BE  Bv  px  Aj  gZ
Chain 2: 9Q  89  FT  GD  wo  NW  kW
Chain 3: CV  ES  Bk  Fk  mW  Gs  pE
```

The 52-character result is:

```
KwKNBE9vw14BvpxAjgZ9Q89FTGDwoNW9vw14kWCVESBkFkmWGspE
```

Its five segments are:

```
KwKNBE | 9vw14 | BvpxAjgZ9Q89FTGDwoNW | 9vw14 | kWCVESBkFkmWGspE
   6        5              20                5             16
```

The zero conversion here is only the single-symbol change `0 → 1`. It does not interpret the complete token as a Base36 integer.

## 3. WIF structural checks

Base58 decoding gives 38 bytes:
- version byte: `0x80`;
- private scalar: `02e8bf4d30cd72c85fff84173bbaa24bd7d3a48c9f880c58fa994c7a44be7d09`;
- compressed-key marker: `0x01`;
- included checksum: `c2531123`;
- required double-SHA256 checksum: `2ab5620d`.

Thus the candidate has the correct mainnet compressed-WIF **payload shape**, but does not pass Base58Check.

Re-encoding this candidate scalar with the correct checksum produces:

```
KwKNBE9vw14BvpxAjgZ9Q89FTGDwoNW9vw14kWCVESBkFkhdVnLC
```

That is a valid compressed-WIF encoding of this candidate scalar, but the corresponding compressed public key is:

```
02a2d1c9b1caa06d62cfd484746c4ae97f3d63ee3a9ea04c9551a7b4087bb82ac8
```

The puzzle's required compressed public key is:

```
039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b
```

They do not match. The candidate is therefore not the solution, even after its checksum is corrected.

## 4. Fixed-interval phase control

The 50-character rows allow 25 possible starting phases for a step-25 extraction. The even phases 0,2,...,24 were tested as letter-digit pairs; the odd phases 1,3,...,23 were also tested in mirrored digit-letter order.

Under the same Base36/+54/reduction/mask construction, phase 0 is the only one of these 25 phases that produces both:
- WIF version byte `0x80`;
- compressed-key marker `0x01`.

This is a finite, clue-constrained phase check, not a private-key brute-force search. It supports the row-start phase used in the original every-25 extraction.

## 5. Relation to the M9 lookup

The selected third-chain/fourth-node state is still `M9`, with predecessor `J3`. This is unaffected by the row-3 first-letter clarification, because the third chain is unchanged.

The P2WPKH HASH160 / finite-field hypothesis therefore continues to point to M9/H2, but it does not yet explain the candidate scalar or supply the missing H/R chain.

## 6. Current conclusion

The strongest WIF-shaped assembly remains:

```
KwKNBE9vw14BvpxAjgZ9Q89FTGDwoNW9vw14kWCVESBkFkmWGspE
```

It fits the 52-character length, both mask motifs, the expected version byte, and the compressed-key marker. The fixed-interval phase check also makes the chosen source alignment distinctive.

But its checksum fails, and its decoded scalar does not derive the published public key. The candidate is a useful intermediate or a near-format construction, not a recovered key.

The remaining task is to determine the actual H/reduction step that changes the candidate into the target scalar. The current Caesar-reduction construction uses the repeated-path jumps in a consistent way, but the author has not confirmed that these are the intended reduction functions.
