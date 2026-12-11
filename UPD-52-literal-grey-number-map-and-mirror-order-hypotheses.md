# 9vw04 — UPD 52: literal reading of the grey-number map caption

**Date:** 2026-12-11  
**Status:** New source-driven extraction hypotheses. No WIF recovered.

## 1. Exact caption transcription

The vertical caption on the wooden strip reads:

> “Those grey numbers aren't just instructions — they're a map. They'll tell you which character to take, and in what order.”

This is more specific than a generic mirror hint. It says the grey numbers define both a character-selection rule and an ordering rule for the selected characters.

The two displayed grids are repeated in the same readable orientation. The right-hand copy is not a glyph-by-glyph horizontal mirror. Therefore a mirrored traversal order is a more plausible first test than flipping every character inside every row.

## 2. Grey markers and the 20 logical O-started lines

The canonical flattened source contains 20 letter-O markers. Cutting the stream at each grey O produces 20 logical lines: 19 complete 52-character blocks and one 48-character tail. Each line starts with a grey pair O + digit:

~~~text
O1 O0 O2 O1 O9 O6 O7 O5 O3 O1 O4 O3 O9 O2 O2 O9 O0 O3 O1 O4
~~~

This segmentation gives a direct candidate meaning to “each line”: every O-started block has an origin marker, followed by its grey selector digit.

## 3. Candidate A: digit is a zero-based pair offset from the O marker

The source is arranged in alternating letter-digit pairs. Treat the grey digit as a zero-based pair offset from the leading O in its O-started line:
- 0 selects the O pair itself;
- 1 selects the next letter pair;
- 2 selects the following letter pair;
- and so on.

Because the letters follow the fixed custom cycle

~~~text
TUVWYZROBMJKHLXQNPACDEFGIS
~~~

and O is at index 7, the digit-to-letter map is:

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

Applying this mapping to the 20 grey digits in source-stream order gives:

~~~text
BOMBNLXHJBKJNMMNOJBK
~~~

This is not yet a plaintext or a WIF. It is a reproducible 20-character selector stream produced without a guessed modulus, arithmetic fit, or ad hoc replacement.

## 4. The ordering question

The physical pair-column positions of the O markers are:

~~~text
8, 9, 10, 11, 12, 13, 14, 15, 16, 17,
18, 19, 20, 21, 22, 23, 24, 25, —, 1, 2
~~~

The marker positions therefore advance diagonally through columns 8–25, then wrap to 1–2. One physical row (row 19) has no O marker.

There are at least two source-grounded orders to test:

**A1 — O-started stream order (top-to-bottom / flattened order)**

~~~text
BOMBNLXHJBKJNMMNOJBK
~~~

The mirror pass is its reverse:

~~~text
KBJONMMNJKBJHXLNBMOB
~~~

**A2 — O-marker column order (left-to-right across pair columns 1–25)**

Sorting the 20 selected characters by the physical column of their O marker gives:

~~~text
BKBOMBNLXHJBKJNMMNOJ
~~~

The mirrored order is JONMMNJKBJHXLNBMOBKB. This is a plausible interpretation of the caption's “in what order”: the O-pair's map location supplies the ordering coordinate, while its digit supplies the selected letter.

Neither order has yet been confirmed by the author. Do not silently choose whichever later produces a convenient string.

## 5. Alternative literal interpretation: raw-character indexing

If the digit indexes raw glyphs, rather than pair positions, in each O-started line (zero-based from the O), the 20 selected glyphs are:

~~~text
1OB10J3711M92BB7O21M
~~~

This interpretation has a weakness: selector values 0 and 1 often point straight back to the O marker or its attached instruction digit. The pair-offset interpretation is therefore structurally cleaner, but this is not enough to prove it is intended.

## 6. “Grey” versus Gray code

The wording also invites a possible Gray-code pun. Applying binary-reflected Gray conversion g = n XOR (n shifted right by one) to each decimal digit gives:

~~~text
1,0,3,1,13,5,4,7,2,1,6,2,13,3,3,13,0,2,1,6
~~~

Directly using those values as pair offsets does not yield an obvious message. At present this is a secondary possibility, not the leading reading: the caption says “grey numbers” and the puzzle already supplies a custom letter cycle that gives a much more direct digit-to-character map.

## 7. Relationship to the two copies and the repeated 9VW04

The January mask contains 9vw04 twice, with the second occurrence at the end. In the source mirror extraction, 9VW04 is at the beginning of the first chain. Reversing the traversal moves it to the end of that chain. The new image's duplicated, same-orientation tables can therefore plausibly represent two passes:
1. one table traversed forward;
2. the second table traversed backward.

This is consistent with the mask's opposite-end placement, but it does not yet prove the final WIF contains a literal duplicated substring.

## Conclusion and next falsifiable test

The strongest new, simple hypothesis is that each grey O-pair starts a logical line, its digit selects a pair offset from O, and the O marker's position (or source-stream order) determines where that selected character belongs. The two candidate outputs are recorded above so the order question remains explicit.

The next test must see whether one of these two orders links consistently to the existing mirror-selected states and the duplicated 9vw04 mask. No extra arithmetic should be introduced unless it predicts all 20 selections and both traversal directions.

No H/R construction or valid WIF has been recovered.
