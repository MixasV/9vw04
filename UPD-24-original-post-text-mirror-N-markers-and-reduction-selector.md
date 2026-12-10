# 9vw04 — UPD 24: original-post text, mirrored N-markers, and a candidate 3-reduction selector

**Date:** 2026-12-10  
**Status:** New source-text structure and bounded tests. No WIF solution claimed.

## 1. Primary text and tokenisation

The archived December 21, 2024 source transcript is:

> Today I wanted to do something special. I’ve been in Bitcoin for many years now. And I’ve loved it. I want to have you all the chance to win 0.02 bitcoin ≈ $2,000.00 best of luck to you all. Everything for the private key can be found within this message.

Primary-source copy: [Gem Finder post transcript](https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2024-12-21.md).

The paragraph before the blank line has exactly **50 whitespace-delimited tokens** when the standalone symbol `≈` is counted as a token and each numeric amount remains one token. This is a token count, not a claim that there are 50 ordinary lexical words. The grid rows have 50 character columns. This makes a token-index → grid-column correspondence plausible, but it is not yet author-confirmed.

The paragraph has five sentences with whitespace-token counts:

| Sentence | Token range | Count |
|---|---:|---:|
| 1 | 1–7 | 7 |
| 2 | 8–15 | 8 |
| 3 | 16–19 | 4 |
| 4 | 20–39 | 20 |
| 5 | 40–50 | 11 |

The counts 7, 4 and 20 echo existing dimensions (seven states per chain, four O/M/N/G channels, and twenty O-aligned blocks), but this is supporting context rather than proof of a designed encoding. Five sentences also happen to match the five visible colour categories; no exact sentence-to-colour assignment has been established.

## 2. Direct positional overlay with the January 2 mask

The January 2 mask is:

```text
******9vw04********************9vw04
```

With 1-based positions, its two `9vw04` occurrences occupy **7–11** and **32–36**, with exactly 20 asterisks at positions 12–31.

Under the 50-slot whitespace tokenisation of the original paragraph, those same positions contain:

| Text position | Original token | Corresponding mask position |
|---:|---|---|
| 7 | `special.` | first character of first `9vw04` |
| 11 | `Bitcoin` | last character of first `9vw04` |
| 31 | `bitcoin` | last asterisk before second `9vw04` |
| 32 | `≈` | first character of second `9vw04` |

This is a particularly strong alignment: the two occurrences of the word Bitcoin are at positions 11 and 31, exactly the end of the first five-character mask token and the end of the 20-character gap before the second token. The standalone `≈` at token 32 aligns with the start of the second mask token. The first occurrence begins at token 7, which is also the seventh word and the end of the first sentence.

The alignment depends on counting `≈` as its own whitespace-delimited slot. If it is excluded as a non-word, the 32-position match disappears. Given that it is an intentionally printed mathematical symbol and the author says not to take everything at face value, it should be retained as a possible data symbol, not silently discarded.

Taking the final alphanumeric character of the five words at positions 7–11 gives **`lennn`** (`LEN` followed by three Ns). The corresponding five-token window at positions 32–36 gives **`≈0tfk`** when the symbol is preserved. The first window therefore places a readable `LEN` immediately before a triple-N marker. This may connect the mirror instruction and three N anomalies to the later author-highlighted Block 138,725 / Len Sassaman clue, but that identity link is not proven. Simple MD5/SHA-family/BLAKE2s hashes of these two five-character mirror-window strings, reduced to five-character Base36 outputs, did not produce `9VW04` or `9vw14`.

This positional overlay is stronger than a generic 50-token/50-column count: it explains why the repeated motif's starts are at 7 and 32 in the author's example. It still does not prove that the mask is a literal final-WIF template; the author has not confirmed that.

## 2. Literal mirror test: final character of every token

Taking the last alphanumeric character of each whitespace token is a direct, reproducible reading of “every word … look in the mirror”. The seven tokens ending in `n` occur at the following 1-based positions:

| Token position | Token | Sentence |
|---:|---|---:|
| 9 | been | 2 |
| 10 | in | 2 |
| 11 | Bitcoin | 2 |
| 29 | win | 4 |
| 31 | bitcoin | 4 |
| 45 | can | 5 |
| 48 | within | 5 |

Thus the N-markers form three clusters in the original paragraph:

- sentence 2: positions **9, 10, 11**;
- sentence 4: positions **29, 31**;
- sentence 5: positions **45, 48**.

The within-cluster intervals are **1, 1; 2; 3**. In particular, the three clusters naturally expose three different interval sizes (1, 2, 3). The gaps between clusters are 18 and 14; they should not be confused with those internal intervals.

This is notable alongside the January 13 wording:
- “I don’t like rainbows is a hit” — `hit` is missing an `n`;
- “And another hit was a imagine of Daniel shanks…” — a second `hit` is missing an `n`, and `a imagine` is an intentional grammatical/spelling anomaly;
- the author separately says spelling is incorrect on purpose.

The simplest integrated hypothesis is that the original paragraph supplies seven N-marked positions and the January wording flags three reduction/jump classes. The three marker clusters could therefore serve as selectors for the three rainbow reductions R1/R2/R3. This is a structural hypothesis only: interval sizes 1/2/3 are not themselves valid rainbow reduction functions, which must map hash values back into the candidate-state domain.

### Tokenisation sensitivity: 49 lexical words

There is one important caveat: `≈` is a mathematical symbol, not an ordinary word. If it is excluded rather than counted as a whitespace token, the paragraph has 49 lexical tokens. The seven N-ending positions then become **9, 10, 11, 29, 31, 44, 47** (the last two shift left by one). The three cluster intervals remain exactly **1, 2 and 3**. Thus the cluster pattern is not dependent on counting `≈`, although the exact final two grid columns are.

Under this 49-word reading, the alternate seven-column row-states are:

```text
Chain 1:
Y0ZXQ6G
W3YLX8F
V4WHL4E
U2VKH2D
T1UJK1C
S8TMJ8A
I4SBM5P

Chain 2:
G5IOB4N
F6GRO4Q
E2FZR2X
D6EYZ0L
C4DWY2H
A1CVW5K
P7AUV6J

Chain 3:
N4PTU2M
Q8NST5B
X5QIS6O
L7XGI1R
H5LFG0Z
K3HEF7Y
J1KDE3W
```

The two even selected columns are now 10 and 44, giving:

```text
06 38 44 22 11 88 45 54 64 22 60 42 15 76 42 85 56 71 50 37 13
```

The same direct 42-character mask-fill test with two `9vw14` tokens decodes to 38 bytes but still fails: version `0x00`, final payload byte `0x4e`, and checksum `55dbfdaa` versus expected `5ee9af6d`. So neither reasonable tokenisation supports a direct WIF fill. The exact column selector remains ambiguous, while the 1/2/3 cluster geometry survives both readings.

## 3. Apply the seven text positions to the 50 grid columns

Under the provisional token-index → character-column correspondence, select columns:

`9, 10, 11, 29, 31, 45, 48`

from each of the 21 canonical grid rows (the O-preserving source in UPD-23). This gives 21 seven-character row-states, still arranged as the existing three groups of seven rows:

```text
Chain 1:
Y0ZXQF8
W3YLXE6
V4WHLD9
U2VKHC3
T1UJKA4
S8TMJP3
I4SBMN7

Chain 2:
G5IOBQ5
F6GROX3
E2FZRL1
D6EYZH2
C4DWYK4
A1CVWJ2
P7AUVM3

Chain 3:
N4PTUB1
Q8NSTO2
X5QISR0
L7XGIZ7
H5LFGY3
K3HEFW5
J1KDEV8
```

This is a new text-derived selector view, not a replacement for the established mirror extraction:

```text
Chain 1: 9VW04 0UV32 1TU45 2ST20 6IS15 7GI83 5FG46
Chain 2: 8EF57 2DE63 6CD24 4AC61 6PA43 3NP12 4QN72
Chain 3: 0XQ43 0LX87 1HL58 5KH73 2JK51 1MJ36 6BM17
```

The five odd-numbered selected character columns contribute letters; the two even-numbered columns (10 and 48) contribute digits. Consequently each new row-state contains five letters and two digits. A conservative way to incorporate this view into the existing model is to treat the three column clusters [9,10,11], [29,31], [45,48] as candidate R-stage selector/salt material applied to the already identified P/H chain states, rather than assuming these seven-character strings are themselves the WIF.

## 4. Direct WIF-fill check — rejected

The two even selected columns give 21 two-digit blocks, one per source row:

```text
08 36 49 23 14 83 47 55 63 21 62 44 12 73 41 82 50 77 53 35 18
```

They contain 42 decimal characters. Since the author's masked example has two five-character `9vw04` occurrences, the arithmetic (42 + 2 × 5 = 52) invites a direct mask-fill test. Inserting `9vw14` twice at the shown starts (positions 7 and 32) and mapping zero digits to `1` gives:

```text
1836499vw14231483475563216244129vw147341825177533518
```

It is 52 characters and Base58-decodes to 38 bytes, but fails immediately:
- version byte is `0x00`, not mainnet WIF `0x80`;
- the payload's final byte is `0xaa`, not compressed marker `0x01`;
- checksum is invalid (decoded `8ff44207`, expected `a91d1d6d`).

Therefore the raw two-digit-column stream cannot simply fill the 42 mask positions. The 42+10 length match is not evidence of a valid key.

## 5. Bounded transition checks

The direct common-hash interpretation of the seven-character text-derived row-states as P→H transitions was tested for MD5, SHA-1, SHA-256, double-SHA-256, SHA3-256 and BLAKE2s, with standard/custom Base36 projections and common case/reversal variants. No tested mapping reproduced the next state.

A second narrow test used each chain's existing mirror P0 together with its corresponding seven-character text-derived row-state as a simple prefix/suffix salt, hashing and projecting to the known mirror H1. The same common hash family and basic case/reversal variants produced no match in all three chains.

These negative results reject only those simple direct-hash constructions. They do not reject a rainbow lookup involving a separately derived reduction rule, a different target hash, or a more precise use of the text-derived columns.

## 6. How this fits the current model

The existing model remains:

1. the mirror-selected 3×7 table supplies the best current P/H candidate states, with `9VW04` at chain 1's P0;
2. the rainbow diagram supplies three reduction stages R1/R2/R3;
3. the original paragraph now supplies a plausible seven-column selector, naturally divided into three clusters with internal intervals 1, 2 and 3;
4. the January spelling anomalies independently point toward three N-related irregularities.

The useful next question is no longer “which random jump sequence should we try?” It is: **can the three text clusters define reproducible, stage-specific transformations of the existing P/H states, and can those transformations also explain the O/M/N/G channels and the repeated 9VW04 motif?** Until one rule passes all three chain transitions and the final WIF/address validation, the model remains incomplete.

## Sources and dependencies

- Original post text and provenance: [agntn/puzzles source transcript](https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2024-12-21.md)
- January 13 spelling hints: [first post](https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2025-01-13-1878634169410203733.md), [spelling confirmation](https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2025-01-13-1878635172754788512.md)
- Canonical O-preserving source grid and existing mirror states: [UPD-23](UPD-23-canonical-o-preserving-grid-and-o-aligned-stream.md)
- Consolidated hypothesis status and guardrails: [UPD-22](UPD-22-consolidated-hypothesis-status-and-author-clue-map.md)


## 7. Exact rowwise relationship to the existing mirror states

The seven text-derived columns are not just a second arbitrary sample. For every one of the 21 canonical rows, the original mirror state has the form:

`d A B d' d''`

where `A,B` are adjacent letters in the custom cycle `ORDER=TUVWYZROBMJKHLXQNPACDEFGIS`. The text-selected columns give exactly:

- **R1 selector (columns 9–11):** `shift(A,+2), d', shift(B,+2)`;
- **R2 selector (columns 29,31):** `shift(A,+12), shift(B,+12)`;
- **R3 selector (columns 45,48):** `shift(A,+20), d'''`.

All letter shifts are modulo 26 in the custom ORDER, not ordinary A–Z Caesar shifts and not Base58 shifts. The R1 middle digit is exactly the fourth character of the existing mirror state in every row.

Examples:
- `9VW04 → Y0Z | XQ | F8`;
- `0UV32 → W3Y | LX | E6`;
- `1TU45 → V4W | HL | D9`.

This identity holds for all 21 rows. It shows that the text-selected columns encode three stage-specific views of the same mirror-state letter pair, with cycle offsets **+2, +12, +20**. It is an exact property of the supplied grid and selected columns; it does not yet prove that the offsets themselves are the rainbow reduction functions. In particular, because the row letters are generated by the known cycle, the cycle relation is not independent cryptographic evidence. The new clue contribution is the original-post text's selection of these three column clusters.

## 8. Bounded falsification of the simple Base58-Caesar WIF assembly

The UPD-19 construction was re-audited with the 21 every-25 pairs, standard Base36 integer conversion, the `+54` offset, two `9vw14` mask insertions at positions 7 and 32, and three global Base58 character rotations applied to blocks 3, 5 and 7 of each seven-block chain.

A complete finite search of all (58^3=195,112) possible stage-rotation triples was run. It found:
- 754 candidates with the 38-byte Base58-decoded length, mainnet WIF version `0x80`, and compressed marker `0x01`;
- **zero** of those 754 passed the Base58Check checksum;
- **zero** derived the published compressed public key.

The text-derived offsets `(+2,+12,+20)` and all their assignments/sign directions were included in the audited constant-rotation family. Therefore the exact UPD-19 assembly cannot be repaired merely by replacing `(2,21,28)` with `(2,12,20)`, or by choosing another fixed Base58 Caesar rotation for each stage.

This falsifies only the simple constant-rotation interpretation of the 21-pair assembly. It does not reject the rainbow-table model, the mask-to-text alignment, the mirror states, or the possibility that the three selected clusters parameterise non-Caesar reduction functions.
