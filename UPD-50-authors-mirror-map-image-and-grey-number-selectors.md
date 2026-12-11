# 9vw04 — UPD 50: author's mirror/map image and the grey-number selectors

**Date:** 2026-12-11  
**Status:** New source-hint analysis. No WIF recovered.

## 1. What the image actually says

The supplied image shows the same 21-row alphanumeric table twice, in the same readable left-to-right orientation. The right-hand panel is not a horizontally reversed copy of the left. The two panels appear to repeat the same table; they do not supply two visibly different grids to compare.

The caption printed vertically beside the mirror reads:

> “Those grey numbers aren't just instructions — they're a map. They'll tell you which character to look for in each line and in what order.”

This is the actionable part of the image. It explicitly directs attention to the grey numeric cells as selection/order information. It does **not** explicitly instruct the solver to reverse every row.

## 2. Source-table structure

The panels match the canonical source grid recorded in UPD-23:

- 21 rows × 50 characters;
- 25 alternating letter/digit pairs per row;
- letter cells follow the custom cycle `TUVWYZROBMJKHLXQNPACDEFGIS`;
- the source distinguishes 20 letter-`O` cells from 52 true digit-`0` cells.

Do not collapse letter O and digit 0. The image's wording says “grey numbers”; the exact subset/role of grey numeric cells still needs to be established from the original colour coding and row structure rather than assumed.

## 3. Reassess the mirror operation before adding another one

The earlier mirror extraction in UPD-4/UPD-23 selects pair positions **1, 3, 4, 5, 7**, whose gaps are **[2, 1, 1, 2]**. That is already a direct, palindromic mirror pattern and yields the 3×7 states:

```text
9VW04 0UV32 1TU45 2ST20 6IS15 7GI83 5FG46
8EF57 2DE63 6CD24 4AC61 6PA43 3NP12 4QN72
0XQ43 0LX87 1HL58 5KH73 2JK51 1MJ36 6BM17
```

This is a more economical mirror interpretation than blindly reversing all 50 characters in each row. Row-wise reversal remains a testable alternative, but the new image does not establish it. The next test should ask what the grey digits select and how they order the selected characters, while preserving the original 25-pair structure.

## 4. The 75% chronology is a hard constraint on our priorities

As recorded in UPD-8 and UPD-38, the author's approximately 75% assessment came after UPD-1/2, before the later finite-field and BSGS branches. Therefore those later calculations cannot explain why the author assessed the early work as close.

The primary track should remain the early, source-visible sequence:
1. mirror-based selection from the 21×50 grid;
2. the exact distinction between digit zero and letter O;
3. the 52-character predecessor-of-true-zero stream;
4. the three-stage/jump or fixed-skip rule, now reconsidered in light of the caption about grey-number selectors.

## 5. Status of the 92,404 transaction clue

The 92,404-sat change output remains an interesting and potentially intentional clue. UPD-49 records its relation to the provisional Base58/BSGS model. However, that model was developed after the 75% feedback and is not yet a demonstrated part of the original extraction. Keep it as a secondary cross-check; do not use it to invent extra transformations of the 21×50 table.

## Conclusion

The image strengthens the case for treating the grey digits as a **map of character selection and reading order**. It does not justify reversing every row by itself. The next falsifiable step is to derive one simple selector/order rule from those digits and test it unchanged on all 21 rows and all three chains.

No valid WIF has been recovered.
