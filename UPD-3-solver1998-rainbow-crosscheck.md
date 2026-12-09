# 9vw04 — UPD 3: solver1998 public theory and repeated-path cross-check

**Date:** 2026-12-09  
**Status:** Puzzle unsolved. This update records a source-based review and reproducible path counts. It does not claim a recovered key or identify the intended hash/reduction functions.

## 1. Did we find a GitHub repository by solver1998?

No public GitHub repository under the exact handle `solver1998` was found in the repository/code searches made on 2026-12-09. Public posts under `@solver1998` are visible through the Sotwe mirror:

- https://www.sotwe.com/solver1998
- https://www.sotwe.com/solver1998?lang=en

Two other substantial public investigations were found, but neither is attributable to `@solver1998`:

- https://github.com/Jeesseldn1/BaHeyDi — owner is `Jeesseldn1`.
- https://github.com/deadbuglabs/gem-finder-9vw04-dossier — the README identifies the author as Trevor / `@deadbuglabz`.

Do not conflate these researchers with solver1998.

## 2. What solver1998 publicly proposes

The public posts show a working theory, not a finished derivation:

1. Find two occurrences of `9vw04` in a sequence.
2. The extraction is not one fixed skip interval. In a post, solver1998 interprets three apparent missing `n` letters in author wording as a clue for three types of jumps.
3. The uppercase/lowercase pattern remains unresolved.
4. The zero in `9vw04` may need to be replaced by a decimal digit/value.
5. He asked the author whether the sequence `9vw04wy28` was promising.
6. In another post he asked whether the task was to find the correct jump sequence that makes `9vw04` occur twice.

Sources (public mirror; post text may be translated or rendered approximately by the mirror):
- https://www.sotwe.com/solver1998?lang=en

The author's BINGO GIF reply to solver1998's question about finding the repeated motif is a meaningful indication that the *repeated-occurrence direction* is worth pursuing. It does not, by itself, confirm the proposed `9vw04wy28` string or the missing-`n` explanation.

## 3. Corrected handling of the 52 true zero digits

The source grid is 21 rows × 50 cells = 1,050 characters. The transcription in `clues/grid_chars.txt` uses the glyph `0` for both:
- actual digit zeroes in digit cells; and
- grey letter `O` cells that visually resemble zeroes.

There are **52 actual digit zeroes** and **20 grey letter-O glyphs**. They must not be conflated. The 52-character preceding-symbol extraction, after normalizing grey O glyphs to the letter O, is:

```text
YHSOXUHWBPIKFVMSLTJEYXUMPVKIRQUJFZHIKAVLIOXTJAWHIBXT
```

For the specific mapping A=0 … Z=25, then +53 (mod 58), and Base58 encoding by digit index, the result is:

```text
L3EAKG3JwB461H8E7F5zLKG8BH64DCG51M346vH74AKF5vJ34wKF
```

Base58 decoding gives 38 bytes. The leading version byte is `0x80`, but the final byte of the 34-byte payload is `0xc6`, not the compressed-WIF marker `0x01`. The decoded checksum is `cdc6f532`; the expected double-SHA256 checksum is `8a265d4e`. So this is **not a valid compressed WIF**.

This supersedes earlier rough transcriptions of the 52-letter string in UPD 1/2. The simple “preceding letter → A1Z26 → +53 → Base58” construction remains falsified; the exact corrected input does not rescue it.

## 4. Repeated `9VW04` path: exact row-major result

Method:
- Read `clues/grid_chars.txt` in row-major order, preserving the 21 × 50 grid.
- Treat letter cells and digit cells according to their alternating positions.
- For `9VW04`, accept only digit 9 / letter V / letter W / digit 0 / digit 4 in their corresponding cell types.
- Search strictly forward, allowing each successive selected cell to be at most 50 positions after the previous selected cell. The bound 50 is motivated by the grid's 50-character row width; it remains a modelling choice, not an author-confirmed jump rule.

Result:
- 234 forward paths spell `9VW04`.
- They have 233 distinct four-jump vectors.
- Exactly one jump vector occurs twice: **[11, 2, 21, 28]**.

The two paths are:

| Position (1-based) | Grid coordinate | Character |
|---:|---|---|
| 306 | R7C6 | 9 |
| 317 | R7C17 | V |
| 319 | R7C19 | W |
| 340 | R7C40 | 0 |
| 368 | R8C18 | 4 |

and

| Position (1-based) | Grid coordinate | Character |
|---:|---|---|
| 774 | R16C24 | 9 |
| 785 | R16C35 | V |
| 787 | R16C37 | W |
| 808 | R17C8 | 0 |
| 836 | R17C36 | 4 |

Both produce the exact same gap vector **[11, 2, 21, 28]**. Their flattened positions differ by **468 = 9 × 50 + 18**; geometrically, the second path is the first translated by 9 rows and 18 columns with column wrap.

This is a nontrivial, reproducible repeated-path observation. It is not proof that the author intended the 50-position bound, nor does it identify how the gaps should be used.

## 5. Checking solver1998's proposed `9VW04WY28`

Under the same forward, cell-type-aware, maximum-gap-50 model:
- `9VW04WY28` has 1,250 paths.
- All 1,250 paths have different complete jump vectors.
- When restricted to the two special `9VW04` paths above (the repeated prefix vector [11,2,21,28]), there are still 12 possible completions: six from each prefix.

Therefore, the text `9VW04WY28` does **not** uniquely specify a path under this model. It may rely on another rule that is not yet known, or it may be a tentative candidate rather than a unique extraction.

A related result worth retaining: `9VW04WY32` has 1,908 paths under the same model, with 1,907 distinct full jump vectors. The one repeated vector is **[11, 2, 21, 28, 3, 2, 41, 6]**, and its two paths are:

- [306, 317, 319, 340, 368, 371, 373, 414, 420]
- [774, 785, 787, 808, 836, 839, 841, 882, 888]

Both spell `9VW04WY32`. This is an exploratory signal only; it is not a reason to replace solver1998's proposal with `9VW04WY32` without author evidence.

## 6. The three-jump idea and the rainbow-table diagram

The author's rainbow-table diagram has the form:

```text
P0 → H → R1 → H → R2 → H → R3 → P3
```

A rainbow chain uses different reduction functions `R1`, `R2`, `R3` at different columns. A reduction function is not simply a fixed skip length: it maps a hash value back into the candidate-password/key space. Thus solver1998's “three types of jumps” is structurally compatible with the diagram's three reduction columns, but the missing-`n` explanation does not yet derive the actual functions.

The author has recently repeated the direct phrase “Rainbow table my friend” and described the utility of repeated rainbow hints:
- https://www.sotwe.com/gemfinderofx?lang=en
- https://www.sotwe.com/GemfinderOfX

The independent `Jeesseldn1/BaHeyDi` repository includes an exploratory forward-chain test:
- https://github.com/Jeesseldn1/BaHeyDi/blob/main/tools/pass_rainbow_depth16.py
- https://github.com/Jeesseldn1/BaHeyDi/blob/main/clues/pass_rainbow_depth16.json

That test tried SHA-256 and double-SHA-256 with five ad hoc reduction families, 18 starts and six-step forward chains (180 chains total). It reports 4,176 unique elliptic-curve scalar checks and no hit. This rejects only those specific test constructions. It does **not** rule out the intended rainbow-table algorithm: the hash function and actual reductions are unknown, and a complete endpoint/reverse lookup was not established by that script.

## 7. Current assessment and next useful test

**Supported:**
- solver1998's public working theory really does emphasize two `9vw04` occurrences, variable jumps, case, and the zero replacement.
- A cell-type-aware search finds one repeated `9VW04` gap vector [11,2,21,28] at two positions.
- The author's rainbow-table clue naturally introduces three distinct reduction functions.

**Not established:**
- that the 50-cell maximum jump is intended;
- that the three missing-`n` observations specify `R1/R2/R3`;
- that `9VW04WY28` is the intended extended sequence;
- the intended hash function or the reduction formulas;
- any valid WIF.

The next useful step is to derive actual column-specific reductions from the puzzle's repeated material/ordering clues, rather than brute-forcing more arbitrary skip vectors. The exact image attached to solver1998's post asking about the repeated sequence was not retrievable through the public mirror used here, so its contents have not been independently inspected.
