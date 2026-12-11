# 9vw04 — UPD 51: mirror direction, repeated seed, and the grey O-pair map

**Date:** 2026-12-11  
**Status:** Source-driven orientation analysis. No WIF recovered.

## 1. The repeated mirror clue must affect reading order

The author gave an early instruction to “look in the mirror” (January 4) and has now posted a second mirror-themed image. The new image duplicates the same 21×50 table in two panels, but the characters in the right panel are **not visibly printed in reverse order**.

This distinction matters:
- the image does not tell us to horizontally flip every glyph;
- it does reinforce that the table should be examined through a mirrored reading procedure;
- the caption explicitly assigns the grey numbers a map/selector role: they indicate which character to look for in each line and in what order.

A plausible, falsifiable interpretation is therefore to reverse the traversal/order of lines or chain states, rather than blindly reverse the characters within every row.

## 2. The location of 9VW04 is an orientation clue

The established mirror extraction gives the first seven states:

~~~text
9VW04 0UV32 1TU45 2ST20 6IS15 7GI83 5FG46
~~~

The same chain read in reverse state order is:

~~~text
5FG46 7GI83 6IS15 2ST20 1TU45 0UV32 9VW04
~~~

Thus 9VW04, originally the first state of chain 1, becomes its final state when the chain is traversed in the opposite direction.

This is significant alongside the January 2 author mask:

~~~text
******9vw04********************9vw04
~~~

The mask shows the motif twice, with one occurrence at the end. The reverse-chain reading naturally explains why a source-derived seed at the beginning can also be encountered at a chain endpoint in the mirrored pass.

A stronger, still-unproven two-pass model is:
1. traverse one copy of the table/chain in its ordinary direction;
2. traverse the duplicated/mirrored copy in reverse line or state order.

That would place the same seed at opposite ends of the two passes. This is a useful structural hypothesis, not proof that the final WIF literally contains the raw state twice. The masked example's star positions must not be treated as a fully specified key layout without further confirmation.

## 3. Exact grey O-pair data

The canonical 21×50 table contains 20 grey pairs whose letter is O. The O-pair positions are one-based pair positions within each physical row:

| Row | O-pair position | Grey digit |
|---:|---:|---:|
| 1 | 8 | 1 |
| 2 | 9 | 0 |
| 3 | 10 | 2 |
| 4 | 11 | 1 |
| 5 | 12 | 9 |
| 6 | 13 | 6 |
| 7 | 14 | 7 |
| 8 | 15 | 5 |
| 9 | 16 | 3 |
| 10 | 17 | 1 |
| 11 | 18 | 4 |
| 12 | 19 | 3 |
| 13 | 20 | 9 |
| 14 | 21 | 2 |
| 15 | 22 | 2 |
| 16 | 23 | 9 |
| 17 | 24 | 0 |
| 18 | 25 | 3 |
| 19 | — | — |
| 20 | 1 | 1 |
| 21 | 2 | 4 |

The grey-digit stream, in physical row order with the row lacking O omitted, is:

~~~text
10219675314392290314
~~~

The O-pair positions advance 8 through 25, then wrap to 1 and 2. Row 19 has no O pair. These are not arbitrary colour decorations: the location of each O pair and its attached digit form two aligned pieces of information.

## 4. Relation to the O-started 20-line segmentation

UPD-23 established that cutting the flattened source table at each letter O produces 20 O-started blocks: 19 blocks of 52 characters and a final 48-character tail. Each block begins with O followed by its grey digit.

The new caption now gives a direct reason to revisit this segmentation as a **map**:
- each O-started block is a logical line;
- its attached grey digit is a candidate selector for a character within that line;
- the O-pair's original row/column position may encode the order in which the selected characters should be read;
- the missing O in physical row 19 and the 25→1 wrap must be handled explicitly, not silently filled.

The simplest literal interpretations (using the grey digit as a raw character or pair offset from the beginning of each O-started block) do not immediately reveal a readable string. That is not a rejection of the map clue: the selector convention and reading order are not yet established.

## 5. What to test next — without adding arbitrary arithmetic

Keep these candidate operations distinct and test them against all 20 grey pairs:

1. **Line direction:** forward versus reverse traversal of the 20 O-started blocks.
2. **Within-line direction:** selecting from the left or right edge of each 52-character block.
3. **Selector convention:** whether a grey digit is a zero-based or one-based position, a pair index, or a skip count; treat zero separately rather than silently converting it to ten.
4. **Ordering:** physical row order versus the order induced by the O-pair column positions (8…25, wrap to 1,2).
5. **Two-pass mirror:** ordinary traversal followed by reversed traversal, checking whether the duplicated seed occurs at opposite ends as the Jan-2 mask suggests.

A proposed rule is acceptable only if it is stated before testing, handles the row-19 gap and wrap consistently, and works unchanged across all grey pairs. Do not select a convention merely because one output looks promising.

## Conclusion

The new image should not be treated as “just another mirror hint.” It ties the mirror instruction to the grey O-pair channel and explicitly describes that channel as a map for character selection and order. The position of 9VW04 at the head of the original chain, its movement to the tail under reverse traversal, and the author's two-occurrence mask make reverse chain order a serious candidate.

No H/R construction or valid WIF has yet been recovered.
