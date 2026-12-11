# 9vw04 — UPD 54: grey-map forward order, the BOMB crib, zero preservation, and mirror reassessment

**Date:** 2026-12-11  
**Status:** Reassessment of UPD-52/53. The 20-line selector is reproducible; forward order is now the leading reading because it exposes `BOMB`. No WIF or complete H/R construction has been recovered.

## 1. Correct the overreach in UPD-53

UPD-53 promoted reverse traversal because it produced a 20-character string that fit the 20 asterisks in the January mask and began with K. That was not an independent reason to choose the reverse order:
- the mask has not been confirmed as a position-exact template;
- the number of stars may not encode a literal character count;
- a leading K is compatible with a compressed mainnet WIF, but that is not enough to validate a middle fragment;
- reversing a string preserves the counts of N, M and O, so those counts cannot distinguish forward from reverse.

**Revised status:** retain reverse traversal as a control, but do not use the 20-star alignment or K prefix as evidence that it is intended. UPD-53 is an alternative, not the current lead.

## 2. Source geometry supports twenty O-started logical lines

The canonical grid contains 525 letter-digit pairs. Its 20 grey letter-O markers are at global pair positions:

```text
8, 34, 60, 86, 112, 138, 164, 190, 216, 242,
268, 294, 320, 346, 372, 398, 424, 450, 476, 502
```

Every separation is exactly 26 pairs. The reason is visible in the source: each physical row has 25 pairs, while the letter cycle has 26 positions. Cutting the flattened stream at each grey O therefore creates:
- a seven-pair prefix before the first O;
- 19 complete O-started blocks of 26 pairs;
- one final O-started tail of 24 pairs.

```text
7 + 19×26 + 24 = 525
```

This segmentation is exact and loses no source characters. It is not a segmentation chosen to fit a 20-character output.

The grey digits attached to the O anchors, in source order, are:

```text
1 0 2 1 9 6 7 5 3 1 4 3 9 2 2 9 0 3 1 4
```

## 3. Direct selector map and the forward result

The custom letter order is:

```text
TUVWYZROBMJKHLXQNPACDEFGIS
```

Starting at the grey O gives the cycle:

```text
OBMJKHLXQNPACDEFGISTUVWYZR
```

Read each grey digit as a zero-based pair offset from the O at the start of its logical block. The letter at that offset is:

| Grey digit | Selected letter |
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

Applying the same rule to every block, without changing conventions, produces:

```text
BOMBNLXHJBKJNMMNOJBK
```

The first four grey digits are `1,0,2,1`; their selected letters are exactly:

```text
1 → B
0 → O
2 → M
1 → B

BOMB
```

This is a meaningful semantic output and is the strongest reason to prefer **source/forward order** over the reverse traversal. It may be deliberate, though four letters alone do not prove the entire interpretation.

## 4. Do not collapse O and 0: preserve both channels

The map selects a pair, not a free-standing character detached from its source. The 20 selected source pairs, in forward order, are:

```text
B9 O0 M7 B0 N8 L3 X2 H3 J5
B3 K0 J2 N3 M9 M1 N8 O0 J0 B4 K2
```

This preserves two parallel outputs:

**Letter channel**

```text
BOMBNLXHJBKJNMMNOJBK
```

**Digit channel from the selected pairs**

```text
90708323530239180042
```

The first four letters spell `BOMB`, but the second selected pair is specifically `O0`. The author has explicitly distinguished the grey letter O from the numeric zero and said the zero matters. Therefore:
- do not silently treat the selected `O` as the digit `0`;
- do not silently discard the paired zero;
- do not globally replace O with 1;
- the BINGO reply supports the idea that a *numeric zero*, at the appropriate Base58 representation step, may correspond to the one-character Base58 zero representation `1`. It does not by itself tell us which of the two channels is the final WIF character stream.

Thus `BOMB` is the letter channel's visible crib, not yet a final Base58 string. Depending on the next operation, the selected pair `O0` may matter as a pair, as a numeric zero, or as a letter plus payload digit.

## 5. The precise connection to 9VW04

The seven-pair prefix before the first grey O is:

```text
T9 U3 V8 W2 Y0 Z5 R4
```

The early mirror extraction selects pair positions 1, 3, 4, 5, and 7:
- digit from pair 1;
- letters from pairs 3 and 4;
- digits from pairs 5 and 7.

It gives:

```text
9VW04
```

The selected pair-position gaps are `[2,1,1,2]`, a palindrome. This is the cleanest source-grounded meaning of the early “look in the mirror” instruction: the selection pattern itself is mirror-symmetric.

The first grey O anchor is pair 8, immediately after this seven-pair prefix. So the source naturally divides into:
1. a mirror-selected seed, `9VW04`;
2. a following map of 20 O-started logical lines, each carrying a selector digit.

This is a stronger source-based connection between `9VW04` and the grey map than the visual similarity of the number 92,404 or the number of asterisks in the mask. It makes `9VW04` a plausible starting value/seed for the next stage. It does not yet explain the author's statement that the five-character motif appears twice in the WIF.

## 6. What “mirror” does and does not justify

There are now two distinct ideas which should not be conflated:

**Supported mirror operation:** the initial 9VW04 selection uses the symmetric pair positions 1,3,4,5,7, with gaps 2,1,1,2.

**Unconfirmed mirror operation:** reversing all 20 O-started blocks. This gives:

```text
KBJONMMNJKBJHXLNBMOB
```

The right-hand grid in the new mirror-themed image is reported to show the same glyph orientation as the left-hand grid. That does not directly instruct a global reversal of all O-lines. Reversing the line order may still be a second pass or a later operation, but it needs an independent reason. The January mask's 20 asterisks are not sufficient evidence.

The most conservative reading is that the repeated mirror theme reinforces the palindromic seed extraction, while the new caption adds a separate grey-number map. Whether that map later needs a reverse pass remains open.

## 7. Does BOMB point to the historical Bombe / Enigma?

A possible clue chain is:
- the forward grey-map letter channel starts with `BOMB`;
- “BOMB” can evoke the historical Bombe machine used in Enigma cryptanalysis;
- the earlier “mirror” wording could evoke the Enigma reflector.

This is worth keeping as a low-confidence lead, not as the solution. There is no identified Enigma rotor order, reflector setting, plugboard, crib procedure, or reproducible decryption of the remaining 16 letters. The puzzle's later explicit rainbow-table and Shanks hints remain better-supported cryptographic directions. Do not turn the word `BOMB` alone into an Enigma theory.

## 8. Revised next tests

The next tests should preserve all source information and avoid selecting whichever result looks most WIF-like:

1. Treat each selected pair as a two-channel result; test the letter and digit channels separately and jointly.
2. Use `9VW04` as the natural seed immediately before the grey map, then test whether the same transformation connects the seed and map outputs to the established 3×7 mirror states.
3. Keep forward order as the default because it gives the meaningful `BOMB` crib; test reverse order only when another source clue predicts it.
4. Work out what the “map” orders: O-block source order, physical O-column order, or a separately encoded order. Do not choose after seeing the resulting text.
5. Keep the 0/O distinction intact until the exact Base58 conversion step is justified.
6. Treat the January mask only as evidence that the five-character motif repeats, not as a guaranteed exact-length positional template.

## Conclusion

The strongest current grey-map interpretation is a zero-based selection from each 26-pair O-started block, read in the source's forward order. It yields the letter crib `BOMBNLXHJBKJNMMNOJBK`, with the full selected-pair stream and its digit channel retained separately.

The early mirror extraction gives `9VW04` in the seven-pair prefix immediately before the grey map. The palindrome gaps explain the mirror clue without inventing a global reverse traversal. The word `BOMB` is a real clue-sized output, but its possible Bombe/Enigma meaning remains unverified.

No complete private key or valid compressed WIF has been recovered.
