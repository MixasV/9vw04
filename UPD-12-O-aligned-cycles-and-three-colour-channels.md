# 9vw04 — UPD 12: O-aligned cycles, the three coloured digit channels, and a second 3×7 structure

**Date:** 2026-12-10  
**Status:** Unsolved. This update records a new structural extraction from the user's O-aligned transcription. It does not claim a recovered hash function, reduction function, WIF, or private key.

## 1. What the user's re-alignment does

The original 525 letter-digit pairs follow the 26-symbol order:

`TUVWYZROBMJKHLXQNPACDEFGIS`

The first seven pairs before the first O are:

`T9 U3 V8 W2 Y0 Z5 R4`

The same mirror selection as before — digit from pair 1, letters from pairs 3 and 4, digits from pairs 5 and 7 — gives:

`9VW04`

After this initial seven-pair prefix, every occurrence of the grey letter O begins the next 26-pair cycle. Reading the stream from each O to just before the next O gives:

- 19 complete blocks of 26 pairs (52 characters each);
- one final partial block of 24 pairs (48 characters).

Together with the initial seven-pair prefix:

`7 + 19×26 + 24 = 525` pairs.

This is a re-segmentation of the same stream, not a new transcription and not an insertion/deletion.

## 2. Special columns become fixed after O-alignment

The 26-letter cycle starting at O is:

`OBMJKHLXQNPACDEFGISTUVWYZR`

The four special letter identities occupy fixed zero-based positions:

| Letter | Colour | Position in O-aligned cycle |
|---|---|---:|
| O | Grey | 0 |
| M | Blue | 2 |
| N | Lavender | 9 |
| G | Blue | 16 |

The cyclic distances are:

- O → M = 2
- M → N = 7
- N → G = 7
- G → next O = 10

There are exactly three distinct interval sizes: **2, 7, 10**. The first three markers M/N/G occur at positions 2, 9, 16, an arithmetic progression with step 7 after the O anchor.

This is a particularly clean geometric connection to the author's hints about three different jumps/reductions and the three reduction columns R1, R2, R3 in the rainbow-table diagram. It is still a candidate correspondence, not a validated formula.

## 3. Digit streams at the four special letters

For each of the 20 O-aligned blocks, record the digit paired with O, M, N, and G. The resulting 20-digit streams are:

```
O (grey):     10219675314392290314
M (blue):     68731067807659145623
N (lavender): 89348895941534286895
G (blue):     83243758425942567565
```

The O stream is the previously identified grey-O sequence. The M, N, and G streams are three independent parallel digit channels. Zipping their digits row by row gives 20 three-digit values:

```
688 893 732 344 183 087 695 758 894 042
715 659 534 942 125 486 567 685 296 355
```

This offers a concrete candidate interpretation:
- O is the grey anchor/control stream;
- M, N, and G are three separate coloured channels, potentially corresponding to R1, R2, and R3.

No specific reduction rule is established yet. The numbers might be reduction parameters, indices, or parts of candidate states; the extraction alone does not determine which.

## 4. A second 3×7 arrangement

There are 20 O-aligned blocks. Add the initial mirror-derived token `9VW04`, and we have 21 ordered items.

If each O-aligned block is represented by its four special-column digits in the order O-M-N-G, the 20 four-digit states are:

```
1688 0893 2732 1344 9183 6087 7695
5758 3894 1042 4715 3659 9534 2942
2125 9486 0567 3685 1296 4355
```

Putting the initial `9VW04` before these 20 values and partitioning the ordered 21 items into three groups of seven gives:

| Chain | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| 1 | `9VW04` | `1688` | `0893` | `2732` | `1344` | `9183` | `6087` |
| 2 | `7695` | `5758` | `3894` | `1042` | `4715` | `3659` | `9534` |
| 3 | `2942` | `2125` | `9486` | `0567` | `3685` | `1296` | `4355` |

If the grey O digit is kept separate and only the three coloured digits M/N/G are zipped, the analogous 3×7 layout is:

```
9VW04 | 688 | 893 | 732 | 344 | 183 | 087
695   | 758 | 894 | 042 | 715 | 659 | 534
942   | 125 | 486 | 567 | 685 | 296 | 355
```

Both are exact partitions of 21 ordered items. They are **candidate layouts**, not proof that the resulting rows are valid rainbow chains. The four-digit version retains all four marker digits; the three-digit version isolates the three coloured channels and leaves the grey O stream separate.

## 5. Relation to the previous mirror-derived 3×7 table

This is a second, independent 3×7 construction:

- Earlier table: 21 five-character states, one from each physical image row, extracted by the mirror positions 1,3,4,5,7.
- New table: one initial `9VW04` seed plus 20 O-aligned cycle summaries, with digits taken from the fixed O/M/N/G columns.

They should not be conflated. The earlier table is the cleaner direct match to the seven-node rainbow-chain diagram because all 21 states are five characters long. The new O-aligned table gives potentially useful column-specific data for constructing or indexing reductions.

The most promising synthesis to test is:
1. keep the old 21 five-character mirror states as candidate chain nodes;
2. use the new O/M/N/G streams as the control/parameter material for the three column-specific reductions;
3. examine whether M/N/G correspond to R1/R2/R3, with O as the anchor stream;
4. require one consistent rule to work on all three chains and across all positions.

## 6. What this does and does not add

**New supported observations:**
- The user's O-alignment is a deterministic re-segmentation into 19 complete 52-character cycles plus a 48-character tail, preceded by the seven-pair prefix containing `9VW04`.
- The special letters O/M/N/G land at fixed positions 0/2/9/16.
- The three distinct cyclic gaps are 2, 7, and 10 (with 7 occurring twice).
- Four exact 20-digit marker streams can be extracted, and M/N/G produce 20 three-digit tuples.
- The initial token plus 20 tuples makes another 21-item / 3×7 arrangement.

**Still unproven:**
- That each O-aligned block is a rainbow-chain state.
- That M/N/G are literally the R1/R2/R3 functions or parameters.
- That 2, 7, and 10 are the actual skip amounts rather than just column distances.
- How the O stream participates in the hash lookup.
- Which target hash the table is intended to look up.
- Any valid compressed WIF or match to the published public key.

The BINGO correction from UPD-11 remains unchanged: the author endorsed the single-symbol Base58-zero idea, not a Base36 conversion of the whole token `9vw04`.

## Conclusion

The new arrangement does add a meaningful structural connection. It exposes three parallel coloured digit channels at fixed positions, with exactly three distinct cyclic spacings, and produces a second 3×7 set when the initial `9VW04` seed is included.

This is now a concrete bridge between the early mirror/skip work and the rainbow-table hint. The next verification must determine whether the three streams can define consistent column-specific reductions over the earlier 21 mirror states. Until that is demonstrated, the 3×7 arrangement is promising structure, not a solved chain.
