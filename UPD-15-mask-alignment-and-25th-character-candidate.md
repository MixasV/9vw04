# 9vw04 — UPD 15: reconciling the January mask with the every-25th-character extraction

**Date:** 2026-12-10  
**Status:** Unsolved. This update identifies the closest explicit alignment between the author's two-token mask and the early fixed-interval extraction. The assembled candidate is not a valid WIF.

## 1. The mask contains a 25-character start-to-start interval

The author's exact example is:

```
******9vw04********************9vw04
```

It has 36 displayed characters:
- six asterisks before the first token;
- first token at positions 7–11;
- twenty asterisks between the tokens;
- second token at positions 32–36;
- no displayed trailing asterisks.

The two token starts differ by:

`32 - 7 = 25`.

The original image has 50 characters per visual row. Thus 25 is also half a visual row, and it is exactly the interval tested in UPD-9 from the author's “Every Nth character” hint.

This does **not** prove the mask is a position-exact template: the author was explicitly asked whether it was exact and answered “Rainbow table my friend”. The 16 trailing wildcard positions required to extend the displayed 36 characters to a 52-character compressed WIF are still inferred, not shown.

## 2. Every-25th-character extraction gives the 21 two-character items

Reading the flattened 1,050-character grid at zero-based positions 0,25,50,... gives:

```
T0 S3 I9 G3 F4 E6 D2
C1 A0 P2 N0 Q5 X5 L1
H0 K5 J3 M9 B6 O2 R1
```

That is 42 characters, grouped into 21 two-character Base36 values. The first character in each pair comes from the start of a visual row and the second from its midpoint.

The 21 pairs are naturally grouped 3×7:

```
T0 S3 I9 G3 F4 E6 D2
C1 A0 P2 N0 Q5 X5 L1
H0 K5 J3 M9 B6 O2 R1
```

This is the most direct existing use of the 25-character spacing. It should be kept separate from the later O-aligned M/N/G channel extraction.

## 3. The two visible 9vw04 motifs can be represented as Base58 blocks

The full token interpreted as a Base36 integer is:

`9vw04₃₆ = 16,604,356 = 2U6u1₅₈`.

This is mathematically exact. It is **not** what the author's BINGO reply confirmed: BINGO endorsed the idea that the single digit zero can represent one Base58 digit, not the conversion of the entire five-character token. Therefore `2U6u1` is a candidate representation of the mask motif, not an author-confirmed rule.

The 21 Base36 pairs converted to two-character Base58 blocks after adding 54 (the zero-based Bitcoin Base58 index of lowercase `w`) are:

```
Kw KN DG Bv BK Aj A3
9Q 89 HV GD JA NW Ez
CV ES Dn Fk 8s Gs Ji
```

The 42 output characters are:

`KwKNDGBvBKAjA39Q89HVGDJANWEzCVESDnFk8sGsJi`

Adding two `2U6u1` blocks at the exact mask positions gives:

```
KwKNDG2U6u1BvBKAjA39Q89HVGDJANW2U6u1EzCVESDnFk8sGsJi
```

This is exactly 52 characters. Its two `2U6u1` blocks occupy positions 7–11 and 32–36, matching the two visible token positions in the author's example. The other 42 positions are filled by the 21 two-character Base58 outputs.

This is the clearest point at which the earlier work agrees with the mask at an actual positional level. The agreement relies on two candidate assumptions:
1. the mask's visible token is converted as a whole from Base36 to Base58;
2. the 21 every-25th-character pairs are each converted from Base36 to Base58 after adding 54.

The first is not what BINGO directly confirmed; the second uses the Base58 index of `w` as an offset, which is plausible but not yet derived from an explicit rule.

## 4. WIF validation: the candidate is still rejected

The 52-character candidate:
- begins with `Kw`, so its Base58 decoding begins with the correct mainnet WIF version byte `0x80`;
- decodes to 38 bytes, the expected decoded length for compressed WIF;
- has byte `0xA6` after the 32-byte scalar, whereas compressed WIF requires `0x01`;
- contains checksum `0c2db2a3`, whereas the required double-SHA256 checksum for its preceding payload is `aed141dd`;
- therefore does not pass Base58Check and is not the target WIF.

A constrained check of all 58 constant offsets applied to the same 21 pair values, with the two `2U6u1` blocks kept in the same mask positions, found only offsets 54–57 that produce a 52-character string decoding with version byte `0x80`. Their compression-marker bytes are respectively `0xA6`, `0x70`, `0x3B`, and `0x05`; none is `0x01`. This rejects the simple constant-offset family for this exact ordering and motif placement.

Replacing the entire token by the single-symbol zero mapping `9vw14` is another distinct interpretation. It also fails the compressed-WIF marker check in the same assembly. It should not be conflated with the Base36 whole-token conversion.

## 5. Where the other current hypotheses agree — and where they do not

| Existing result | Agreement with the two-token mask |
|---|---|
| Every-25th-character extraction (UPD-9) | Strongest connection: 25 is exactly the start-to-start spacing of the two visible motifs; yields 21 pairs / 42 output characters |
| 21 pairs × 2 + two 5-character motif blocks | Exact 52-character length fit |
| Base36 `9vw04` → Base58 `2U6u1` | Gives two legal five-character blocks at exactly the mask's displayed positions, but whole-token conversion is not BINGO-confirmed |
| +54 pair conversion | Produces the correct WIF version byte and a `Kw` prefix, but not the compression marker or checksum |
| Earlier mirror 3×7 table | Contains `9VW04` once as P0; no second occurrence is present among the 21 extracted states |
| O-aligned O/M/N/G table | Has one initial `9VW04` seed followed by 20 numeric tuples; it does not independently supply a second motif or explain the mask positions |
| Repeated source-grid path `9VW04` | The token occurs twice along the same jump vector `[11,2,21,28]`, but the two starts are 468 characters apart, not 25. This is a separate repeated-occurrence observation, not the mask's positional spacing |

## 6. What the “Rainbow table my friend” reply may be telling us

The author's answer to the question about whether the mask is position-exact and whether zero is final-WIF or intermediate-representation data does not validate the literal 52-character template. It redirects attention to the rainbow-table process.

That leaves a plausible interpretation: the 52-character assembly above may be a structured intermediate/candidate sequence rather than the final WIF. The rainbow-table lookup/reduction process could still be the missing operation. This is consistent with the author's refusal to answer the final-versus-intermediate question, but it is not proof that this particular candidate is an intended chain state.

The new O-aligned table should therefore not be forced into the mask. Its strongest established role is cross-checking the mirror states' coloured endpoints. The mask's strongest existing connection is to the every-25th-character 21-pair extraction.

## Conclusion

The closest concrete agreement with the author's mask is the UPD-9 every-25th-character path:
- mask motif starts are 25 positions apart;
- every-25th sampling yields 21 pairs = 42 characters;
- two five-character Base58 representations fill the remaining ten positions;
- a specific 52-character assembly places the two motifs exactly at positions 7–11 and 32–36 and begins with the required `0x80` WIF version.

But its compression marker and checksum fail. This is a real structural alignment, not a recovered key. The next missing step must explain how the 21 pairs and/or the assembled sequence enter the rainbow-table H/R lookup and produce a valid private scalar/WIF.



## 7. Source transcription recheck (UPD-19)

A temporary visual re-read suggested that the third pair might be `T9`, but this was wrong. The glyph at the beginning of row 3 is `I`, as independently confirmed by the permuted alphabet cycle: row starts are `T, S, I, G, F, E, D, C, A, P, N, Q, X, L, H, K, J, M, B, O, R`.

The original every-25 extraction in this note is therefore correct:

```
T0 S3 I9 G3 F4 E6 D2
C1 A0 P2 N0 Q5 X5 L1
H0 K5 J3 M9 B6 O2 R1
```

The corrected WIF-shaped assembly using the literal one-symbol zero mapping and the three candidate reductions is in [UPD-19](UPD-19-corrected-every25-and-wif-shaped-assembly.md).
