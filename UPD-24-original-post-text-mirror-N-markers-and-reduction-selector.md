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


## 9. Mirror the N-marked words a second time: the text selects the M channel

For each of the seven N-ending tokens, reverse the whole word and take its first two letters. The results are:

| Position | Original token | Reversed prefix | Ordinary A–Z Atbash |
|---:|---|---|---|
| 9 | been | `ne` | `MV` |
| 10 | in | `ni` | `MR` |
| 11 | Bitcoin | `ni` | `MR` |
| 29 | win | `ni` | `MR` |
| 31 | bitcoin | `ni` | `MR` |
| 45 | can | `na` | `MZ` |
| 48 | within | `ni` | `MR` |

This gives the three source-text clusters:

- positions 9–11: `MV, MR, MR`;
- positions 29,31: `MR, MR`;
- positions 45,48: `MZ, MR`.

The robust part is that the mirrored words all begin with `N`, and ordinary alphabet reflection (Atbash, A↔Z) maps that `N` to **M**. This points to the blue M channel rather than the lavender N channel. It joins three already known facts: the author says to look in the mirror; the source words produce seven N-markers; and M is one of the four special colour letters in the grid.

There is a second, more tentative geometric reading. In the custom grid order `TUVWYZROBMJKHLXQNPACDEFGIS`, the zero-based positions are M=9, V=2, R=6, Z=5. The backward distances from M to the Atbash suffixes are therefore:

- M→V = 7;
- M→R = 3;
- M→Z = 4.

Those values are exactly the three dimensions that recur throughout the puzzle: seven nodes per chain, three chains, and four special colour channels. The suffix interpretation depends on using ordinary A–Z Atbash before measuring positions in the custom cycle; reflecting the custom cycle itself gives different suffix letters. Accordingly, **N→M is the robust channel clue; the V/R/Z and 7/3/4 correspondence is a strong but not yet confirmed interpretation.**

## 10. Use the N-word positions to index the 20-block M stream

UPD-23 established a 20-entry M digit channel:

```text
68731067807659145623
```

The original text positions, wrapped into this 20-entry channel, are:

```text
9, 10, 11, 9, 11, 5, 8
```

Reading those positions in order gives **`8,0,7,8,7,1,7`**, grouped by the three text clusters as:

```text
807 | 87 | 17
```

Reading the matching four-colour tuples in M,N,G,O order gives:

```text
8943, 0421, 7154 | 8943, 7154 | 1839, 7585
```

These are not new values: they select existing O-aligned blocks 9,10,11,9,11,5,8 from UPD-23. Their state roles are more revealing:

| Text cluster | O-aligned block(s) | Existing 3×7 role |
|---|---|---|
| 9,10,11 | 9,10,11 | Chain 2: P1, H2, P2 |
| 29,31 | 9,11 | Chain 2: P1, P2 |
| 45,48 | 5,8 | Chain 1: H3, Chain 2: H1 |

Thus the first text cluster selects a complete **P1→H2→P2** segment in chain 2; the second selects its P-state endpoints; and the final cluster selects two H-states at the ends of two different chains. This is a much more specific integration of the original text with the existing rainbow-table roles than simply treating the N-ending words as an arbitrary salt.

The 50-slot reading is also supported by the final pair: positions 45 and 48 select H3 and H1. If `≈` is discarded and the paragraph is instead forced to 49 lexical words, those positions shift to 44 and 47; modulo 20 they select blocks 4 and 7, which are P2 in chain 1 and P0 in chain 2. That loses the H/H ending and also breaks the exact token-32 / mask-position-32 alignment. This does not prove that punctuation is data, but it is a useful internal reason to preserve `≈` as slot 32.

## 11. The text mirror independently supports the existing N0→M9 HASH160 bridge

UPD-16–20 contain the candidate finite-field calculation. Its arithmetic gives:

| HASH160 source | DLP exponent | mod 3 | mod 7 | Selected 3×7 cell |
|---|---:|---:|---:|---|
| UPD-19 WIF-shaped intermediate's HASH160 | 101,021,917 | 1 | 3 | Chain 2, position 4: N0 |
| Published target HASH160 | 14,998,805 | 2 | 3 | Chain 3, position 4: M9 |

Both select the same fourth position of a seven-node chain; the target moves one chain row forward. In the flattened 3×7 numbering, that is exactly one seven-state step. The letter label changes **N→M**, the same transformation independently suggested by mirroring the seven N-ending words in the original text.

The local numeric transition already recorded in UPD-20 is:

```text
N0  --author's single-symbol zero mapping--> N1
N1 = 829 (Base36)
M9 = 801 (Base36)
829 - 801 = 28
```

This makes `R3=28` a materially stronger candidate than it was before: it links the author's zero/Base58 hint, the candidate/target HASH160 table coordinates, the N→M mirror, and the third observed grid jump. It is still a **local** transition: the same reduction has not yet been proved across all three chains, and the finite-field modulus/generator interpretation remains a hypothesis rather than an author-confirmed formula.

## 12. Reassessing the repeated path as R1/R2/R3 geometry

The two exact row-major paths for `9VW04` recorded in UPD-3 have the same four successive gaps:

```text
[11, 2, 21, 28]
```

The first gap, 11, lands at the end of the first five-character mask motif (positions 7–11 in the author's example; the original text's token 11 is `Bitcoin`). The remaining three gaps have independent structural readings:

- **2** = O→M separation in the O-started 26-letter cycle;
- **21** = 3 chains × 7 states;
- **28** = 4 special colour channels × 7 states.

The ordinary-Atbash suffix distances from the preceding section independently expose the factors **7, 3, 4**. This is the first source-text route that makes the post-initial path gaps `2,21,28` fit the three rainbow reductions in their observed order. It also dovetails with the local `N1−28=M9` relation above.

This raises the confidence of the repeated-path / three-reduction hypothesis, but it does not yet prove that the three R functions are literal character jumps. The earlier UPD-19 interpretation as constant Base58 Caesar rotations has been exhaustively falsified in section 8. The more promising interpretation is that `2,21,28` describe **positions or transitions in the source/table state space**, and that the actual hash-to-candidate reduction still has to be derived.

## 13. Integrated model and remaining constraint

The most coherent current model is now:

1. The 50 whitespace-delimited tokens of the original paragraph align with the 50 grid columns; token slots 7 and 32 align with the two repeated mask motifs.
2. The seven words ending in N, when reversed and mirrored, point to M and select the blue M channel.
3. Their positions modulo the 20 O-aligned blocks pick an existing chain-2 P1→H2→P2 segment, its P endpoints, and two H states in the final group.
4. The published target HASH160's candidate DLP coordinate is M9; the WIF-shaped intermediate's coordinate is N0. The N→M shift agrees with the text mirror, and the local Base36 reduction N1−28=M9 matches the final path gap.
5. The three remaining path gaps `2,21,28` have independent readings from the O/M spacing and the 3×7×4 grid dimensions.

This is a coherent, clue-connected **rainbow lookup and reduction geometry**, not yet a WIF derivation. The next step is to derive actual R1/R2/R3 functions from these source-defined transitions and apply the target HASH160 lookup/reconstruction. Do not repair UPD-19 by trying more constant Caesar shifts. The final candidate still has to pass Base58Check, derive the published compressed public key, and reproduce the target address.


## 14. The direct N=14 → mirror M → M9 lookup anchor

The March 1 hint says “Every Nth character”. Treating the literal letter **N** as its ordinary English alphabet index gives **N=14**. The January 4 mirror instruction then maps N to M under ordinary alphabet reflection (Atbash, A↔Z).

Take the 14th character of the 20-entry O-aligned M channel:

```text
M channel: 68731067807659145623
14th character: 9
```

This returns **M9**. It is the same H2 cell selected independently by the published target HASH160 in the finite-field/Shanks calculation (UPD-16–18): x mod 3 = 2 selects the third chain, x mod 7 = 3 selects the fourth node, and the every-25 state at that coordinate is M9.

The raw source grid gives an even more direct coordinate check. The 14th O-started block begins at **row 14, column 41** and starts:

```text
O2 B6 M9 J3 K7 H0 ...
```

Its third pair is literally **M9**, at **row 14, columns 45–46**. This is the only adjacent `M9` pair in the entire canonical 21×50 source grid. The original post's 45th whitespace token is `can`, one of the N-ending words; its token position therefore points to column 45, precisely the M of this physical M9 pair.

This gives a four-way convergence:

1. **N=14** from the literal N in “Every Nth character”;
2. **N→M** from the mirror instruction;
3. **14th M-channel digit = 9**, and the physical M9 glyph is at row 14, columns 45–46;
4. **target HASH160 → BSGS → M9/H2**, third chain / fourth node.

The 14th O-aligned four-digit tuple is `2942`, but under the existing 21-item / 3×7 grouping (prepend `9VW04`, then partition into three blocks of seven) it is **chain 2 / P3**, not chain 3 / P0. It is not valid to call `2942` the chain-3 seed. Its M-channel component is still 9, so it remains a channel cross-check for the literal M9 pair. The O-aligned tuple and the two-character every-25 state are different projections; do not conflate their chain roles.

The stronger chain-role connection is established by the original paragraph's token positions 41–48: `for the private key can be found within`. At row 14, those columns contain:

```text
O2 B6 M9 J3
```

Reversing the order of the four intact letter-digit pairs (the mirror operation) gives:

```text
J3 M9 B6 O2
```

These are exactly chain 3's P1 → H2 → P2 → H3 states in the every-25 3×7 table. The target HASH160 independently selects M9/H2, and the paragraph-hash BSGS branch points to chain 3's P3 endpoint R1 (UPD-27). This is the meaningful cross-view connection; the O-aligned tuple 2942 is a separate four-channel reading of the same source block.

The remaining missing operation is still the actual hash/reduction rule that takes the chain-3 states through H/R transitions and reconstructs the WIF. The row-14 mirror window identifies a precise internal segment, but does not yet generate the 32-byte scalar or a valid 52-character WIF. The (p=101,054,563), (g=5) finite-field interpretation remains a highly clue-connected hypothesis, not an author-confirmed formula.


## 15. The final N-cluster recovers one exact P→H edge under pairwise mirroring

The two N-ending word positions in the final text cluster are **45** (`can`) and **48** (`within`). On row 14, the inclusive grid window from column 45 to column 48 is:

```text
row 14, columns 45–48: M9J3
```

Keeping each two-character letter/digit pair intact but reversing the *pair order* gives:

```text
M9 | J3   --mirror pair order-->   J3 | M9
H2          P1                    P1    H2
```

That is exactly the third-chain **P1→H2** edge in the every-25 pair table:
```text
H0 → K5 → J3 → M9 → B6 → O2 → R1
```

A bounded uniqueness check was made across all 21 possible source rows. For each row, columns 45–48 were split into two adjacent letter/digit pairs, and both forward and reversed pair orders were compared with all nine P→H edges in the three 3×7 chains (P0→H1, P1→H2, P2→H3 for each chain). **Exactly one match occurs in the entire 21-row test:** row 14, reversed, `J3→M9`. No other row/window matches any of the nine P→H transitions.

This is stronger than merely observing that M9 occurs in row 14. The two endpoints supplied by the N-word positions 45 and 48 bracket an exact four-character source window which, after the instructed mirror operation at pair level, reproduces one complete, correctly ordered rainbow-table hash edge, including the predecessor P1 already selected independently by the HASH160 lookup.

The interpretation does not yet reveal the internal hash function H: it establishes the identity/order of the P1 and H2 states in the source representation. But it ties together the original post, the mirror instruction, the fixed N=14 row, the text-derived endpoint columns, the M9 target lookup, and the rainbow chain roles with one unique match.


## 16. Literal fixed-N extraction from the 1,050-character grid

A separate literal test of “Every Nth character” uses the **14th character as the first sample**, then positions 14, 28, 42, …, 1050. The grid length is exactly divisible by 14:

`1050 / 14 = 75`

Because 14 characters equal seven letter-digit pairs, each step advances seven pair columns in the flattened source. The 75 selected characters are all digits. Grouping them into three blocks of 25 gives:

```text
Band 1: 4335446896892519570087114
Band 2: 7894213726072541334253467
Band 3: 3466682632283452715773556
```

Pairing each sampled digit with the immediately preceding letter yields three 25-state streams:

```text
Band 1:
R4 L3 D3 U5 B4 Q4 F6 W8 J9 P6 I8 Z9 H2 C5 T1 O9 X5 E7 V0 M0 N8 G7 Y1 K1 A4

Band 2:
S7 R8 L9 D4 U2 B1 Q3 F7 W2 J6 P0 I7 Z2 H5 C4 T1 O3 X3 E4 V2 M5 N3 G4 Y6 K7

Band 3:
A3 S4 R6 L6 D6 U8 B2 Q6 F3 W2 J2 P8 I3 Z4 H5 C2 T7 O1 X5 E7 V7 M3 N5 G5 Y6
```

The pair-column visited at sample (k) is (7k mod 25) (with the first sample at pair-column 7). The 25 columns appear in this exact order:

```text
7,14,21,3,10,17,24,6,13,20,2,9,16,23,5,12,19,1,8,15,22,4,11,18,25
```

Since (gcd(7,25)=1), this visits all 25 pair columns once. After 25 samples the next sample begins at the same pair-column seven physical rows later. Thus the three 25-state bands cover source rows **1–7**, **8–14**, and **15–21**, respectively. This is a precise 3 × 25 skip-path view that can coexist with the separate 3 × 7 mirror-state view; it should not be confused with the latter's seven P/H nodes.

The letter labels in the three bands follow the custom alphabet ORDER with a +7 cycle step. Each band therefore contains 25 of the 26 cycle letters and omits one: Band 1 omits S, Band 2 omits A, Band 3 omits K. Those omissions follow deterministically from the chosen starting phase and the +7 step; do not treat `SAK` as a decoded word without independent evidence.

The three 25-digit outputs are a real fixed-N extraction, but direct reading does not produce a WIF, and no consistent hash/reduction map from these 25 two-character states to the established P/H states has yet been found. Its current value is structural: it gives a concrete 3-band path through the 21×50 source, while the independent mirrored N-word window at row14 columns45–48 recovers the unique P1→H2 edge `J3→M9` recorded in section 15. Under this phase-14 path, row14's sampled digit positions are columns 8, 22, 36 and 50; the `M9J3` window at columns45–48 lies in the skipped part of that row, which is compatible with (but does not prove) using the mirror view to inspect material omitted by the fixed-N path.

The letter-only phase starting at character 1 is not informative: it simply traverses the known custom ORDER by +7 and repeats after 26 samples. The other six digit phases are alternative offsets of the same seven-pair stride; phase 14 is singled out here because it is the literal “14th, 28th, …” reading of N=14, not because the other phases have been exhaustively ruled out.


## 17. The mask anchors select a second 3×7 candidate-chain tableau

The 14×75 transpose from section 16 gives a new use for the January 2 mask positions. A transpose column contains 14 consecutive source characters, i.e. seven letter-digit pairs. The two mask motif starts are at columns **7** and **32**; the three-chain interpretation with a 25-column separation predicts a third corresponding column **57**.

The three exact 14-character source windows are:

| Transpose column | Raw source positions | Physical grid location | Raw seven pairs |
|---:|---:|---|---|
| 7 | 85–98 | row 2, columns 35–48 | `N9 P1 A5 C7 D8 E2 F6` |
| 32 | 435–448 | row 9, columns 35–48 | `M8 J5 K2 H7 L4 X0 Q3` |
| 57 | 785–798 | row 16, columns 35–48 | `V0 W2 Y6 Z3 R5 O9 B2` |

These are three same-position slices from the three seven-row bands: rows **2, 9, 16**, always physical columns35–48. The 25-column transpose spacing corresponds to 350 raw characters, exactly seven 50-character image rows.

Now apply a literal mirror to the **puzzle's custom alphabet**, not the ordinary A–Z alphabet:
`ORDER = TUVWYZROBMJKHLXQNPACDEFGIS`
and
`mirror(letter) = ORDER[25 - ORDER.index(letter)]`.

Keep the digit, except apply the author's BINGO-confirmed single-symbol Base58-zero representation `0 → 1`. The resulting three seven-state sequences are:

```text
From column 7:
M9 B1 O5 R7 Z8 Y2 W6

From column 32:
N8 Q5 X2 L7 H4 K1 J3

From column 57:
G1 F2 E6 D3 C5 A9 P2
```

Read in reverse band order, as the mirror instruction suggests, the candidate 3×7 chain table is:

```text
Chain 1 (from column 57): G1 F2 E6 D3 C5 A9 P2
Chain 2 (from column 32): N8 Q5 X2 L7 H4 K1 J3
Chain 3 (from column 7):  M9 B1 O5 R7 Z8 Y2 W6
```

This has several independent structural properties:

1. Each chain contains exactly seven two-character states.
2. The letter labels in the three chains are consecutive descending runs in the custom ORDER: indices 23→17, 16→10, and 9→3. Together they form one uninterrupted 21-letter run, G down to W.
3. The chain-start letters are **G, N, M**, exactly the three special-colour marker letters that appear at the ends of the earlier mirror-derived chains (UPD-13).
4. The start states are **G1, N8, M9**. N8 is the suffix of the target HASH160's Base36 reduction `1NLMN8` and the beginning of the repeated source fragment `N8P1A9C4D2E7`; M9 is the unique adjacent M9 glyph in the source grid and the cell selected by the target HASH160 DLP; G1 is the result of mirroring V0 and applying the single-symbol zero mapping.
5. The final state of chain 2 is J3; the initial state of chain 3 is M9. The earlier, independently unique mirrored source window at row14 columns45–48 gives exactly the ordered edge `J3 → M9` (UPD-24 §15). This is a useful cross-view link, although it is not proof that the two rows are consecutive steps of one and the same rainbow chain.

The column offset is not an arbitrary free parameter. A bounded check of all 25 possible transpose-column residues j (using columns j, j+25, j+50) found **only j=7** gives the mirrored chain-start marker set `{G,N,M}`. Thus the January mask's start positions 7 and 32, extended by the three-chain 25-step rhythm to 57, uniquely select this G/N/M tableau among the 25 possible offsets under the stated rule.

### What this does not establish

- The three sequences are a strong **candidate source extraction** for the three rainbow chains; the exact P/H phase has not yet been proved.
- A narrow common-hash test on the nine putative P→H transitions (positions1→2, 3→4, 5→6 in each chain) did not find a shared direct MD5, SHA-1, SHA-256, double-SHA256, SHA3-256, BLAKE2s or HASH160 mapping into the 260-state `ORDER × 0…9` domain. This rejects those direct hash/projection variants only; a reduction or a different H representation may intervene.
- Concatenating the 21 mirrored pairs and inserting two literal `9vw14` motifs at mask positions7 and32 is not a valid direct Base58 WIF: the sequence contains the excluded letter `O`, and the tested direct/Base36-to-Base58 pair encodings do not pass the WIF version, compression marker and checksum.
- The table is not a new recovered key and does not replace the earlier mirror-5-character or every-25 pair views. It is a new, source-anchored 3×7 candidate-chain view that now cross-checks their G/N/M markers, the N8 fragment, the M9 target lookup, and the J3→M9 edge.

The strongest integrated interpretation is therefore that the original mask identifies two 25-spaced columns in a 14×75 transpose; the three-chain rainbow clue supplies the third; custom-alphabet mirroring reverses the band order and produces three seven-state chains beginning G1, N8, M9. The missing ingredient remains the precise H/reduction rule and the reconstruction from the target lookup to a checksum-valid 52-character compressed WIF.


## 18. The first N-cluster and the mask table are two aligned phases of the same 3×7 letter run

The first N-ending cluster selects transpose columns 9,10,11. After custom-ORDER mirroring and the single-symbol digit-zero mapping, its three seven-state bands are:

```text
N-cluster columns 9,10,11:
E5 D3 C6 A2 P1 N7 Q9
X4 L1 H5 K2 J8 M3 B6
O1 R4 Z7 Y9 W5 V2 U8
```

The mask-anchored table from columns 7,32,57 is:

```text
Mask columns 7,32,57:
G1 F2 E6 D3 C5 A9 P2
N8 Q5 X2 L7 H4 K1 J3
M9 B1 O5 R7 Z8 Y2 W6
```

Flatten the letter labels row by row. The first table gives:

`EDCAPNQXLHKJMBORZYWVU`

The mask table gives:

`GFEDCAPNQXLHKJMBORZYW`

For every one of the 21 corresponding cells, the mask-table letter is exactly **two positions forward in the custom ORDER** from the N-cluster-table letter:

`ORDER.index(maskLetter) = ORDER.index(NClusterLetter) + 2 (mod 26)`

The shift vector across all 21 cells is exactly:

```text
2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2
```

This is the cleanest source-derived support yet for interpreting **R1=2** as a custom-alphabet letter-coordinate shift. It also explains why the repeated-path first reduction candidate is 2 (the O→M interval is independently 2). The digit coordinates do **not** follow one constant shift: their differences vary across the 21 states. So this is not a complete R1 formula; it identifies a consistent letter component while leaving the numeric component to be derived.

The relation is structurally expected from how the two sets of seven-character windows sit on the same cyclic letter stream, so the constant +2 is not independent cryptographic evidence. Its value is that the **mask anchors and the original N-word positions select these two specific phases**, and their phase difference is exactly the already proposed R1 value.

## 19. The target HASH160 reduction has an exact N8 seed in the new table

The finite-field/Shanks hypothesis already records:

```text
p = 101,054,563
h_target = HASH160 mod p = 100,106,468
x_target = log_5(h_target) mod p-1 = 14,998,805
```

A separate two-character Base36 projection of the reduced target hash gives:

```text
h_target mod 36^2 = 100,106,468 mod 1,296 = 836
836 in Base36 = N8
```

**N8 is the P0/start state of chain 2 in the new mask-anchored 3×7 table.** This is a more precise formulation than merely observing that the Base36 representation of `h_target` ends in N8: it is exactly the remainder modulo the 1,296-state two-character Base36 space.

The same target's discrete-log exponent selects **M9/H2** in the earlier every-25 table (x mod3=2, x mod7=3). Thus two different, explicitly stated projections of the same reduced target hash land on two states already present in the two source-derived 3×7 views:

- `h_target mod 36² → N8` = chain 2 / P0 in the mask-derived table;
- `x_target mod 21 → M9` = chain 3 / H2 in the every-25 table.

The new chain 2 also ends at **J3**, and the earlier unique mirror edge is `J3→M9`. This yields a compact integrated route:

```text
published HASH160
  → mod p
  → mod 36² = N8 (new chain-2 start)
  → chain-2 states ... → J3
  → unique mirrored source edge J3→M9
  ← BSGS lookup selects M9/H2
```

The arrows from N8 through the intermediate states to J3 are the candidate rainbow-chain reconstruction; the exact H/R functions have not been established, so this is not yet a demonstrated cryptographic path. Importantly, the two projections use different operations (modulo 36² versus a discrete logarithm modulo p−1); neither should be substituted for the other.

## 20. Relationship to the earlier every-25 table: a three-state phase displacement

The old every-25 3×7 table's row-major letter labels are:

`TSIGFEDCAPNQXLHKJMBOR`

The new mask-derived table's row-major letter labels are:

`GFEDCAPNQXLHKJMBORZYW`

The second sequence is exactly the first sequence with its first three labels removed and the next three labels of the reverse custom cycle appended:

`newLetters = oldLetters[3:] + ZYW`

This is a deterministic phase displacement of **three letter states** in the 26-letter cycle, not an independent random permutation. It aligns with the Jan-2 mask's six-character prefix before the first `9vw04` motif: six characters equal three letter-digit pairs. The new 21-state window begins at G, immediately after the old stream's initial T,S,I states.

The shift does **not** mean the first six characters of the final WIF are literally `T0S3I9`; direct insertion and direct WIF assembly remain unproved and have failed simpler validation attempts. The point is narrower: the mask's first motif starts after three pairs, and the mask-derived 3×7 alphabet window starts after exactly those first three labels in the old every-25 view.

Together, §§17–20 give a coherent source-data alignment:
- the Jan-2 mask chooses the 25-spaced transpose columns 7,32,57;
- the fixed-N text cluster 9,10,11 supplies the same 21-letter window shifted +2 in custom ORDER, a candidate R1 letter transform;
- the target HASH160 modulo 36² selects N8, the new chain-2 start;
- the target DLP exponent selects M9/H2 in the older view;
- the source's unique mirrored edge connects J3 to M9;
- the old and new alphabet windows differ by the exact three-state offset described by the mask's six-character prefix.

This is strong structural convergence, but it still leaves the decisive part unsolved: derive a common numeric/H/R rule that maps the 21 two-character states through the chain and reconstructs a checksum-valid 52-character compressed WIF.
