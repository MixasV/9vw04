# 9vw04 — UPD 8: Rechecking the early 75% path and the three-jump geometry

**Date:** 2026-12-10  
**Status:** Puzzle unsolved. No WIF recovered. This update deliberately reweights the work using the author's estimate that our investigation was already about 75% close after UPD 1/2.

## 1. Why the chronology matters

The author's “about 75%” assessment was given after UPD 1 or UPD 2, not after the later 3×7, 42-wildcard, or Stanford-diagram investigations. Therefore the strongest prior should remain the early extraction work:

- the mirror-like selection that produces `9VW04`;
- the custom 26-letter cycle;
- the 52 actual digit-zero markers and the letters immediately preceding them;
- the attempted conversion of that 52-letter sequence toward WIF.

The later rainbow-table and mask interpretations are still useful clues, but the author's estimate does not validate those later constructions. It should not be used to justify adding unsupported layers.

## 2. Source transcription check and correction

The source is 21 physical rows × 50 characters = 1,050 characters, or 525 alternating letter/digit pairs. In the independent transcription, the glyph `0` is used both for true digit zeroes and for the grey letter `O`; they must be distinguished by cell type.

There are **52 true digit-zero cells** and **20 grey letter-O cells**. Taking the letter immediately preceding each true digit zero, in row-major order, while normalizing a letter-cell `0` to `O`, produces:

```text
YHSOXUHWBPIKFVMSLTJEYXUMPVKIRQUJFZHIKAVLIOXTJAWHIBXT
```

The disputed final state in the third 3×7 group is resolved by the original image as **`0XQ43`**, not `0XQ48`: the seventh pair contributes digit 3; the 8 belongs to the sixth pair. This corrects the unresolved note in UPD 2.

## 3. New geometric interpretation of the repeated `9VW04` path

The two repeated forward paths found in UPD 3 are:

- positions 306, 317, 319, 340, 368;
- positions 774, 785, 787, 808, 836.

Both have the exact same gap vector:

```text
[11, 2, 21, 28]
```

The start positions differ by **468 = 9 × 52**. When the 1,050-character stream is regrouped into logical rows of 52 characters, the two paths occupy the same columns, nine logical rows apart:

```text
(6,46)  9  -> (7,5)   V -> (7,7)  W -> (7,28)  0 -> (8,4)   4
(15,46) 9  -> (16,5)  V -> (16,7) W -> (16,28) 0 -> (17,4)  4
```

This makes the first gap, 11, a row-boundary transition from column 46 to column 5. The remaining three gaps are **2, 21, 28**, and:

```text
2 + 21 + 28 = 51 = 52 - 1
```

Thus V at column 5 and 4 at column 4 of the next logical row delimit a 52-character window, inclusive. The three later jumps span that full 52-character traversal. This is a substantially more specific relationship to the WIF length than simply noting that the grid contains 52 zeroes.

The two exact 52-character windows beginning at V and ending at 4 are:

```text
V3W5Y1Z9R207B4M6J3K1H8L0X2Q5N9P7A4C8D6E3F1G5I2S7T0U4
V0W2Y6Z3R509B2M4J1K7H3L0X5Q6N8P1A9C4D2E7F3G6I0S5T1U4
```

They are source windows, not WIF candidates: they contain Base58-forbidden glyphs (`0`, `O`, or `I`) and begin with V rather than K/L. Their significance is the repeated 52-wide geometry, not direct key validity.

## 4. Re-audit of the early Base58 candidate

The earlier proposed map A=0,…,Z=25 followed by a uniform +53 shift modulo 58 gives:

```text
L3EAKG3JwB461H8E7F5zLKG8BH64DCG51M346vH74AKF5vJ34wKF
```

Base58 decoding gives 38 bytes and the correct mainnet WIF version byte `0x80`, but it is **not** a valid compressed WIF:

- the byte after the 32-byte scalar is `0xc6`, not the required compression marker `0x01`;
- decoded checksum: `cdc6f532`;
- required double-SHA256 checksum: `8a265d4e`.

The 32-byte scalar portion of this failed candidate was also tested as a possible near-key. Let `k0` be that scalar and `Q` the published public key. A BSGS search of both signs of `Q - k0G` found no offset with magnitude below `2^32`. So the result is not repaired by a small additive correction in that range. This does not rule out a different transformation of the 52 letters.

Additional constrained tests also failed to produce a valid WIF:
- all 58 constant Base58 shifts and affine digit maps `a*x+b mod 58` (with `a` invertible modulo 58) on the forward/reversed zero-letter sequence;
- cyclic rotations of that sequence under the same affine family;
- Josephus-style elimination of the 52 letters using the three jump lengths 2, 21, 28, testing all six jump orders, both common skip/count conventions, all 52 starting positions, and Base58 shifts.

These are negative results for the tested simple models only. They do not disprove a clue-driven rule involving a different input sequence, case handling, or a more specific deletion rule.

## 5. Current priority

The best-supported next direction is now the **52-character logical-row / three-jump structure**, tied back to the early 52-zero extraction. In particular, determine what the three jumps 2, 21, 28 operate on and whether the selected characters are removed before the next jump. The solver1998 question about deletion-before-jumping is worth treating as a real methodological clue, but the straightforward Josephus permutations tested here did not produce WIF.

Do not promote the 42-wildcard count or the failed scalar candidate to a solution. A candidate is accepted only after Base58Check validation, the compressed marker, public-key derivation, and address verification all pass.
