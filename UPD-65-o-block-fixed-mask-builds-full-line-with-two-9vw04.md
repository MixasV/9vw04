# 9vw04 — UPD 65: one O-block mask builds a complete line with two 9VW04 markers

**Date:** 2026-12-12  
**Status:** New unified extraction candidate. The full line is reproducible; the interpretation of the block-height and jump derivation remains a hypothesis. No WIF recovered.

## 1. Correction to the previous update

UPD-64 did not answer the whole-string question. It combined a prefix extraction, a direct O+d extraction, and separate O±d motif paths. Its proposed colour-arc rule was not independently established. Do not treat the 36-character mask-shaped assembly in UPD-64 as one extraction algorithm.

This update instead gives one fixed mask, applied identically to every adjacent pair of O-started lines, and returns one complete output string.

## 2. O-map coordinates

The canonical table contains 20 grey O anchors, exactly 26 letter-digit pairs apart. Starting at the first O and cutting at each subsequent O gives 20 logical lines:
- 19 complete blocks of 26 pairs = 52 characters;
- one final 24-pair = 48-character tail.

The O-aligned letter cycle is:

`OBMJKHLXQNPACDEFGISTUVWYZR`

Its zero-based pair offsets are:
- F = 15
- L = 6
- N = 9
- M = 2
- G = 16
- U = 20
- V = 21
- W = 22

The grey digits attached to the twentieth O anchors, in this O-line order, are:

`1,0,2,1,9,6,7,5,3,1,4,3,9,2,2,9,0,3,1,4`

## 3. One fixed mask over every adjacent O-line pair

Concatenate O-line i with O-line i+1. From that 104-character window, take the following five positions (zero-based):

`31, 42, 44, 65, 93`

Equivalently, start at character 31 of O-line i and use the same four positive jumps every time:

`+11, +2, +21, +28`

The positions have a fixed source interpretation:
1. character 31 = digit paired with F (pair offset 15) in the first O-line;
2. character 42 = letter V (pair offset 21) in the first O-line;
3. character 44 = letter W (pair offset 22) in the first O-line;
4. character 65 = digit paired with L (pair offset 6) in the next O-line;
5. character 93 = digit paired with U (pair offset 20) in the next O-line.

Slide the two-line window forward by exactly 52 characters and repeat. There are 20 O-lines, so this gives 19 five-character outputs. The final 48-character tail is sufficient for the last two selected characters.

This is one uniform extraction; no prefix seed is prepended, no reverse path is separately appended, and no character is chosen differently for the two target occurrences.

## 4. Complete output

The 19 five-character outputs are:

```text
 1  2VW20
 2  6VW52
 3  5VW19
 4  6VW63
 5  0VW38
 6  9VW04
 7  1VW92
 8  6VW40
 9  7VW54
10  1VW25
11  9VW70
12  7VW48
13  0VW51
14  7VW68
15  9VW04
16  3VW72
17  4VW35
18  1VW61
19  4VW43
```

The complete 95-character line, without separators, is:

`2VW206VW525VW196VW630VW389VW041VW926VW407VW541VW259VW707VW480VW517VW689VW043VW724VW351VW614VW43`

It contains exactly two contiguous `9VW04` substrings, at five-character output blocks **6** and **15**. In lowercase these read `9vw04`; the source grid itself supplies uppercase V/W, so the intended case conversion is not yet established.

## 5. Why this particular start and jump vector are plausible

### Start coordinate from the author's recent block hint

The author recently posted “Block 138,725 ifykyk” on the puzzle account. The profile copy records the post; the cited block explorer identifies block 138,725 as containing the Len Sassaman ASCII tribute.

The O-map has dimensions 20 logical lines by 26 pair positions. Taking the two natural residues:

- 138725 mod 20 = 5, selecting zero-based line index 5 = O-line 6;
- 138725 mod 26 = 15, selecting pair offset 15 = F.

O-line 6 has pair `F9` at that offset. Taking its digit gives the first character 9 of the first matching output block. This is a plausible coordinate interpretation of the new block-height clue, not an author-confirmed instruction.

### Jump vector from the O digits and the rainbow markers

The O-line digits at lines 15 and 16 are 2 and 9. The coloured marker positions in the O-cycle are M=2, N=9, G=16, so M→N and N→G are both gaps of 7.

The candidate jump derivation is:

- first jump: O-line-15 digit + O-line-16 digit = 2+9 = 11;
- second jump: O-line-15 digit = 2;
- third jump: 3 rainbow chains × 7 = 21;
- fourth jump: 4 special O/M/N/G marker letters × 7 = 28.

This yields `[11,2,21,28]`, the same gap vector as the fixed character mask above. The construction uses the three-chain rainbow diagram and the four special letter channels.

The mapping of these quantities to the four successive jumps is a hypothesis. It is concise and reproduces the observed path, but it is not yet forced by an explicit author statement.

## 6. Exhaustive repeated-path check

Independently search the raw 21×50 row-major source for ordered `9 → V → W → 0 → 4` paths, restricting each positive jump to 1–50 characters (the physical row width).

The exhaustive search gives:
- 234 paths in total;
- 233 distinct four-jump vectors;
- exactly one vector occurs twice: `[11,2,21,28]`.

Its two source paths are:
- zero-based character positions `305,316,318,339,367`;
- zero-based character positions `773,784,786,807,835`.

Their starts differ by 468 characters = 9 × 52. In O-line coordinates they are exactly the F-digit starts in O-lines 6 and 15. The fixed mask above applies the same vector to every O-line start and turns the two matching paths into two tokens in one 95-character output.

The repeated occurrence is therefore not created by separately stitching two motif paths together; it is reproduced by applying the same mask to all 19 adjacent O-line windows.

## 7. Limits and unresolved parts

This is a stronger whole-string candidate, but it is not yet a solution:
- The O markers define the 52-character line boundaries, and the two grey digits on O-lines 15 and 16 enter the candidate jump derivation. The remaining 18 grey digits are not yet used by this mask.
- The choice to interpret block 138,725 by residues modulo 20 and 26 is plausible from the O-map dimensions, but is not confirmed by the author.
- The derivation of jumps 21 and 28 from 3 chains, 4 special markers, and interval 7 is a hypothesis requiring further independent validation.
- The 95-character output is an intermediate extraction, not a 52-character compressed WIF. The case conversion from VW to vw and the later rainbow H/R functions remain unresolved.
- No Base58Check WIF matching the target address has been recovered.

## 8. Source references

- Author's profile with the recent “Block 138,725” post: https://www.sotwe.com/GemfinderOfX
- Block 138,725 record (Len Sassaman ASCII tribute): https://www.blockchain.com/explorer/blocks/btc/138725
- Canonical O-preserving source table: UPD-23.
- Previous full O±d map control: UPD-63.
