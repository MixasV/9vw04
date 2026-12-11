# 9vw04 — UPD 61: repeated 9VW04 paths select two V-started WIF-width windows and O/M/N/G states

**Date:** 2026-12-11  
**Status:** Source-driven alignment across the repeated jump path, 52-character windows, special-colour channels, and the 3×7 table. This is a structural reconstruction, not a recovered WIF or a proven H/R implementation.

## 1. The source path, not the WIF mask

Use the canonical 1,050-character row-major grid from UPD-23, with letter O kept distinct from digit 0.

Under the same cell-type-aware forward search as UPD-3/UPD-60, with each jump at most 50 characters, the only repeated jump vector for 9VW04 is:

```text
[11, 2, 21, 28]
```

Its two paths are:

| Path | 1-based source positions | Physical 21×50 coordinates |
|---|---|---|
| A | 306, 317, 319, 340, 368 | (7,6), (7,17), (7,19), (7,40), (8,18) |
| B | 774, 785, 787, 808, 836 | (16,24), (16,35), (16,37), (17,8), (17,36) |

The two starts differ by 468 = 9×52. In the 52-wide rewrap, each path has the same five columns and the second is nine rows below the first.

The important refinement is that the V selected by each path begins a complete 52-character window ending at the path's final 4:

- Path A window: source characters 317–368;
- Path B window: source characters 785–836.

Each window is exactly 52 characters = 26 letter-digit pairs. The preceding 9 is 11 characters before the window's initial V.

## 2. The two 52-character windows

With O preserved as a letter, the windows are:

```text
V3W5Y1Z9R2O7B4M6J3K1H8L0X2Q5N9P7A4C8D6E3F1G5I2S7T0U4
V0W2Y6Z3R5O9B2M4J1K7H3L0X5Q6N8P1A9C4D2E7F3G6I0S5T1U4
```

Both contain the same 26 letters in exactly the same order:

```text
VWYZROBMJKHLXQNPACDEFGISTU
```

They differ only in the 26 paired digits:

| Pair channel | Window A | Window B |
|---|---|---|
| Digits | 35192746318025974863152704 | 02635924173056819427360514 |

This repeated letter skeleton is expected from the source's 26-letter cycle: the two V-start positions differ by 234 letter-digit pairs, and 234 is a multiple of 26. The numeric payload differs.

## 3. The four special-colour positions recover the O/M/N/G tuple

Starting from V, the 26-letter sequence runs:

```text
V W Y Z R O B M J K H L X Q N P A C D E F G I S T U
```

The special letters occur at zero-based pair offsets:

- O at 5;
- M at 7;
- N at 14;
- G at 21.

In every 52-character window, take the digit paired with O, then M, then N, then G. Applying this same rule to **all 20 complete V-started windows** gives:

```text
1688  0893  2732  1344  9183  6087  7695
5758  3894  1042  4715  3659  9534  2942
2125  9486  0567  3685  1296  4355
```

This matches all 20 O/M/N/G tuples in UPD-23, in the same source order, with **20/20 exact matches**. This is an equivalent resegmentation of the same canonical grid, not independent cryptographic evidence. It does show precisely how a 52-character window and the four coloured channels give the already established 20-state stream.

## 4. Where the two repeated paths land in the 3×7 table

The repeated paths select V-started window numbers 7 and 16:

| Repeated path | V-window | O/M/N/G tuple | Existing 3×7 role |
|---|---:|---|---|
| A: positions 306–368 | 7 | 7695 | Chain 2, P0 |
| B: positions 774–836 | 16 | 9486 | Chain 3, P1 |

Thus the two appearances of the jump motif do not just occur in the image. Under one consistent, clue-motivated 52-character window rule, they select two existing rainbow-table states: the start of chain 2 and the first reduced plaintext state of chain 3.

The forward jump vector is now explicit inside the 52-character construction:

- 9 is the preceding character, 11 positions before the V-window;
- V is the first letter of the 26-pair window;
- W is the next letter, 2 characters after V;
- the selected 0 is the digit paired with L, at window character offset 23;
- the selected 4 is the digit paired with U, at window character offset 51.

So the selected offsets within the combined 63-character path window are exactly:

```text
9: 0
V: 11
W: 13
0 (the digit after L): 34
4 (the digit after U): 62
```

The corresponding gaps are [11,2,21,28]. The 52-character window accounts for the suffix V…U; the 11-character prefix accounts for the initial jump from 9 to V.

## 5. How this connects the clues

This construction brings several author hints into one source-derived reading:

- **Repeated 9vw04:** the forward motif occurs twice as a variable-jump path in the full grid.
- **Mirror:** reversing the character order gives repeated 40WV9 paths as documented in UPD-60.
- **WIF length:** each selected V…U window is exactly 52 characters, the compressed mainnet WIF length.
- **Rainbow table:** each window contains 26 pairs, one complete pass through the custom letter cycle; sampling the four special-colour channels gives the O/M/N/G state tuple.
- **Three chains / three reductions:** the 20 tuples are already arranged as the non-seed states of the 3×7 P/H table. The two repeated paths select Chain 2 P0 and Chain 3 P1.
- **Shanks:** UPD-60 separately records that the forward path's 63-character inclusive span equals the older candidate BSGS baby coordinate, while the long repeated reverse path spans 143, the BSGS width under that same provisional model.

The 63/143 BSGS alignment remains conditional on the older candidate field parameters. The 52-window / O/M/N/G selection, by contrast, is an exact transformation of the canonical source grid.

## 6. What remains unresolved

This provides a precise bridge from the repeated path to two actual 3×7 table states. It still does **not** give the hash function H or the reduction functions R1/R2/R3. In particular:

- 7695 and 9486 are identified as table states, but no one common source-defined H/R operation has been shown to transform them through the required chain edges;
- direct Base36/Base58 pair encodings of the two 52-character windows do not produce a valid target WIF;
- the p=101,054,563, g=5 Shanks construction is still a hypothesis, even though its 63/143 dimensions now align with the source paths;
- no 32-byte private scalar or checksum-valid WIF has been recovered.

The next acceptable step is to use the 52-window-derived 7695 and 9486 states, along with the other 18 tuple states, to derive one common H/R rule that satisfies all three chains. The rule must be fixed from the source clues before testing and must ultimately reconstruct a WIF that passes Base58Check and matches the published compressed public key and address.
