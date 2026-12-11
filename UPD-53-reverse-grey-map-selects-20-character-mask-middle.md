# 9vw04 — UPD 53: reverse grey-map selection produces the 20-character mask bridge

**Date:** 2026-12-11  
**Status:** Strong source-driven selector hypothesis. It explains a 20-character segment and several author hints, but it does not recover or validate the complete WIF.

## 1. Why the 20 O-started lines are a natural map

The canonical source is 21 physical rows × 25 letter-digit pairs. In row-major pair order, the 20 grey letter-O markers occur at global pair positions:

```text
8, 34, 60, 86, 112, 138, 164, 190, 216, 242,
268, 294, 320, 346, 372, 398, 424, 450, 476, 502
```

Every difference is exactly **26 pairs**. This follows from the actual layout: the image rows contain 25 pairs, while the custom letter cycle has 26 letters. Each O marker therefore starts the next 26-pair logical line. There are 19 complete 26-pair blocks and one final 24-pair tail; the seven-pair prefix before the first O completes the 525-pair source:

```text
7 + 19×26 + 24 = 525
```

The attached grey digits, in source order, are:

```text
1 0 2 1 9 6 7 5 3 1 4 3 9 2 2 9 0 3 1 4
```

This makes the caption's phrase “in each line” concrete: there are 20 O-started lines, each with a grey numeric selector at its first pair.

## 2. The selector rule

The custom alphabet read from the grid is:

```text
TUVWYZROBMJKHLXQNPACDEFGIS
```

Rotate it so the grey O marker is position zero:

```text
OBMJKHLXQNPACDEFGISTUVWYZR
```

The simplest consistent interpretation is that the grey digit is a **zero-based pair offset** into its O-started 26-pair line. The selected letter is therefore:

| Grey digit | Offset-zero-based letter |
|---:|:---:|
| 0 | O |
| 1 | B |
| 2 | M |
| 3 | J |
| 4 | K |
| 5 | H |
| 6 | L |
| 7 | X |
| 8 | Q |
| 9 | N |

Applying this once, unchanged, to all 20 lines gives:

- forward line order: `BOMBNLXHJBKJNMMNOJBK`;
- reverse line order: `KBJONMMNJKBJHXLNBMOB`.

The reverse order is obtained by reversing the **20-line traversal only**. The characters inside each line are not reversed. This is the important distinction: the mirror instruction can act on the map's reading order without asking us to flip every physical row.

## 3. Apply the author's confirmed zero-to-Base58 hint

The raw reverse output contains two `O` characters. Both occur exactly where the grey selector digit is zero and the selected pair is the line's initial grey pair `O0`.

In UPD-11 the author responded “BINGO” to the specific suggestion that zero could represent one Base58 character. The corresponding one-symbol Base58 representation of numeric zero is `1`. Applying that **only at these two zero-selector positions** (not globally replacing O with 1) gives:

```text
KBJ1NMMNJKBJHXLNBM1B
```

This has 20 characters, all in the Bitcoin Base58 alphabet.

The forward-order counterpart, under the same zero handling, is:

```text
B1MBNLXHJBKJNMMN1JBK
```

The reversed line order is the more promising reading because it is directly motivated by the repeated mirror hint and the author's two-ended `9vw04` mask.

## 4. Row-by-row reverse selection

The reverse traversal is reproducible from the canonical UPD-23 grid. The selected pair is shown with its original physical row and pair-column location.

| Read order | Source row | O column | Grey digit | Selected pair | Output |
|---:|---:|---:|---:|:---:|:---:|
| 1 | 21 | 2 | 4 | K2 | K |
| 2 | 20 | 1 | 1 | B4 | B |
| 3 | 18 | 25 | 3 | J0 | J |
| 4 | 17 | 24 | 0 | O0 | 1 |
| 5 | 16 | 23 | 9 | N8 | N |
| 6 | 15 | 22 | 2 | M1 | M |
| 7 | 14 | 21 | 2 | M9 | M |
| 8 | 13 | 20 | 9 | N3 | N |
| 9 | 12 | 19 | 3 | J2 | J |
| 10 | 11 | 18 | 4 | K0 | K |
| 11 | 10 | 17 | 1 | B3 | B |
| 12 | 9 | 16 | 3 | J5 | J |
| 13 | 8 | 15 | 5 | H3 | H |
| 14 | 7 | 14 | 7 | X2 | X |
| 15 | 6 | 13 | 6 | L3 | L |
| 16 | 5 | 12 | 9 | N8 | N |
| 17 | 4 | 11 | 1 | B0 | B |
| 18 | 3 | 10 | 2 | M7 | M |
| 19 | 2 | 9 | 0 | O0 | 1 |
| 20 | 1 | 8 | 1 | B9 | B |

The sequence of source rows is therefore:

```text
21, 20, 18, 17, 16, 15, 14, 13, 12, 11,
10, 9, 8, 7, 6, 5, 4, 3, 2, 1
```

Row 19 has no O marker. It is not filled by interpolation or silently assigned a selector.

## 5. Cross-checks against independent author hints

### The 20-character gap in the January mask

The author's mask is:

```text
******9vw04********************9vw04
```

There are exactly **20 asterisks between the two five-character motifs**. The reverse grey-map output also contains exactly 20 characters:

```text
9vw04 [KBJ1NMMNJKBJHXLNBM1B] 9vw04
          20 characters
```

This is the most specific positional alignment produced by the new selector hypothesis. It suggests that the grey map may recover the 20-character bridge between the two repeated motifs. It does **not** establish that the mask is a complete positional template for the entire 52-character WIF: as written, the mask has 36 characters and does not show all 52 WIF positions.

### Three omitted N characters

The reverse selection before the two zero conversions contains exactly three `N` characters. The author deliberately omitted three Ns in the January spelling hints (two instances of “hit” for “hint”, and “a imagine” for “an image”). The custom O-started alphabet maps selector digit 9 directly to N, and the grey stream contains exactly three 9s.

This is a clean, source-grounded count match: no extra arithmetic or parameter fitting is needed.

### Two zeroes and three Ms

The grey selector stream contains two zeroes, which select the two initial `O0` pairs. This matches the two zeroes in the repeated `9vw04` motif. The selector digit 2 occurs three times and selects M three times; M is one of the source's specially coloured letters, while the puzzle's later rainbow-table hint has three chains. This M/three-chain relation is suggestive but weaker than the exact N-count and 20-character-gap matches.

### The mirror and the seed at opposite ends

The original mirror extraction puts `9VW04` at the beginning of chain 1. Reading that seven-state chain backward moves `9VW04` to its end. The reverse grey-map traversal likewise starts at the bottommost O-started line and proceeds upward. Together with the duplicated table panels (shown in the same glyph orientation), this favours reversing the **order of states/lines**, not reversing the glyphs inside every line.

## 6. Controls and limits

- Forward line order produces a different 20-character candidate beginning with B. Reverse line order is preferred because it is the mirror-directed traversal and matches the opposite-end motif clue.
- Reversing the selected position within every O-line (selecting from the right edge instead of the left) produces a different sequence and does not reproduce the same K-starting, three-N result.
- Treating the grey digit as a raw glyph index rather than a pair index does not give the same Base58-valid 20-character bridge.
- A one-based `digit - 1` interpretation is undefined for the two zero selectors. Zero-based indexing is therefore the natural convention and gives those two rows a meaningful result.
- The result is a **20-character candidate segment**, not a 52-character WIF. The two `9vw04` motifs and the exact positions of all remaining WIF characters have not been independently established.
- The 20-character output's Base58 alphabet validity is only a format check. No WIF checksum, private scalar, public key, or address has been recovered from it.

## 7. Why the 75% chronology matters

The author's 75% estimate was given after seeing the repository in its early state: the original README with UPD-1, followed by UPD-2. At that point the work already contained:
- the pair-position mirror extraction `1,3,4,5,7` and its 21 states in a 3×7 arrangement;
- the custom 26-letter cycle;
- the 52 true digit-zero predecessor-letter stream;
- the repeated `9VW04` path and its 52-character geometry.

The later BSGS/p-g constructions did not exist in that early state and cannot explain the 75% rating. The grey-map hypothesis is valuable because it appears to clarify how to read the same early grid and how to order the selected characters. It should be investigated as part of the early extraction path, not used to justify the later numerical models retroactively.

## Conclusion

The current leading interpretation of the new mirror/map hint is:

1. split the flattened grid at each grey O marker into 20 logical 26-pair lines;
2. use the attached grey digit as a zero-based pair selector in its line;
3. traverse those lines in reverse order;
4. when the selector is zero and selects the grey `O0` pair, apply the author's BINGO-endorsed numeric-zero-to-Base58-`1` mapping.

This gives `KBJ1NMMNJKBJHXLNBM1B`, a 20-character Base58-valid sequence. Its length exactly matches the 20-character gap in the author's repeated-`9vw04` mask, and its three Ns match the three deliberate missing-N spellings.

This is substantially more coherent than the earlier arithmetic-fitting attempts. It is still an intermediate-segment hypothesis: the remaining WIF characters, full Base58Check validation, and exact derivation of the target key are outstanding.
