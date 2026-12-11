# 9vw04 — UPD 39: source-post re-read and the N=25 / 7×3 extraction

**Date:** 2026-12-11  
**Status:** Source-grounded structural result. No H/R functions or WIF recovered.

## 1. Re-read of the original post

The original 21 December 2024 message consists of the announcement paragraph, the line `Address⬇️ showing proof of funds. 9vw04`, the target address, and the 21×50 coloured grid. The author says everything for the private key is in this message. Therefore the text, address, marker and image should be treated as one source object, not as separate puzzle branches.

Exact original announcement text (capitalization and wording retained):

> Today I wanted to do something special. I’ve been in Bitcoin for many years now. And I’ve loved it. I want to have you all the chance to win 0.02 bitcoin ≈ $2,000.00 best of luck to you all. Everything for the private key can be found within this message.

The next line is:

> Address⬇️ showing proof of funds. 9vw04

Primary reading copies:
- Original post screenshot: https://puzzles.agntn.dev/assets/sources/9vw04/gemfinderofx-2024-12-21.png
- Original grid image: https://puzzles.agntn.dev/assets/9vw04/puzzle.jpg
- Original X post: https://x.com/GemfinderOfX/status/1870319691295764655

## 2. A clue-derived candidate for the fixed interval: N=25

The 2 January 2025 mask is:

`******9vw04********************9vw04`

The two motif starts are at 1-based positions 7 and 32. Their separation is exactly:

`32 - 7 = 25`

The author later wrote on 1 March 2026:

> Every Nth character has something to say there could be a fixed interval skip cipher hidden in the sequence

This makes **25 the best source-anchored candidate for N**. It is not proven that the 36-character mask is a literal full-WIF positional template; a compressed WIF is 52 characters. The useful evidence here is the spacing of the two motifs, not an assumption that all asterisks mark exact final-key positions.

Source screenshots:
- 2 January mask: https://puzzles.agntn.dev/assets/sources/9vw04/gemfinderofx-2025-01-02.png
- 1 March fixed-interval hint: https://puzzles.agntn.dev/assets/sources/9vw04/gemfinderofx-2026-03-01.png

## 3. Phase-zero sampling of the original 1,050-character grid

Use the visible image in row-major order, with no removal or normalization of characters. Start at the first character and advance by 25:

- 1-based positions: 1, 26, 51, 76, …, 1026;
- 1,050 / 25 = 42 selected characters;
- because the step is odd and the grid alternates letter/digit, the samples alternate letter, digit;
- pairing consecutive samples gives 21 two-character states.

For this phase the pair from each physical row is simply its first character and its 26th character. Grouping the 21 row-pairs as three consecutive seven-state chains gives:

| Chain position | Chain 1 | Chain 2 | Chain 3 |
|---|---|---|---|
| P0 | `T0` | `C1` | `H0` |
| H1 | `S3` | `A0` | `K5` |
| P1 | `I9` | `P2` | `J3` |
| H2 | `G3` | `N0` | `M9` |
| P2 | `F4` | `Q5` | `B6` |
| H3 | `E6` | `X5` | `O2` |
| P3 | `D2` | `L1` | `R1` |

This is a distinct extraction from the earlier five-character mirror-selected states in UPD-4. Keep both data sets separate; do not combine their entries as if they were the same states.

## 4. Two independent structure checks on the phase-zero view

### 4.1 The reverse-cycle property is shared by all phases

The first letter of each of the 21 source rows is:

`TSIGFEDCAPNQXLHKJMBOR`

This is the first 21 symbols of the custom order read backwards, starting at T. However, an exhaustive scan shows that **every one of the 25 stride-25 phases** also selects 21 consecutive letters in reverse order through the same custom cycle. Each phase samples a fixed letter column from each physical row, and every fixed column follows that row-wise alphabet progression.

Therefore the reverse-cycle property is real but does **not** uniquely select phase zero. The exhaustive comparison and the actual phase discriminator are documented in [UPD-40](UPD-40-exhaustive-N25-phase-audit-and-selection.md).

### 4.2 All exceptional letter colours land on H rows

The original image uses the ordinary white-letter/pink-digit pair for most symbols, with G and M blue, N lavender, and O grey. In the 7×3 phase-zero table:

- G3, N0 and M9 align together on H2, one in each chain;
- O2 appears on H3 in chain 3;
- no other selected letter has one of the exceptional letter colours.

This is a useful internal check: the four specially coloured letters in the sampled view occur at the hash-labelled rows H2/H3 of the provisional rainbow layout. It supports the phase-zero / seven-node arrangement, but does not prove that the two-character items are actual cryptographic hash outputs.

## 5. Why phase zero is the working origin — and the remaining caveat

A stride of 25 has 25 possible starting phases. Phase zero is the least arbitrary forward origin because it starts at the first visible character, preserves the source row starts, and gives the reverse-custom-cycle sequence above.

A bounded scan of all 25 phases found one important caveat: phase 24 (zero-based offset 23; 1-based positions 24, 49, 74, 99, …) also places all four exceptional letters G/N/M/O on H-labelled rows, but in digit-letter order. Its 7×3 view is:

| Chain position | Chain 1 | Chain 2 | Chain 3 |
|---|---|---|---|
| P0 | `7I` | `3P` | `2J` |
| H1 | `1G` | `9N` | `9M` |
| P1 | `7F` | `5Q` | `7B` |
| H2 | `0E` | `4X` | `5O` |
| P2 | `9D` | `1L` | `2R` |
| H3 | `1C` | `8H` | `3Z` |
| P3 | `9A` | `7K` | `8Y` |

Phase zero puts G/N/M together at H2 and O at H3; phase 23 puts G/N/M together at H1 and O at H2. Thus phase zero remains the natural first-character reading, while phase 24 is a genuine competing offset worth retaining because of the mirror instruction. Neither is confirmed as the intended origin yet. Other phases can move markers to P positions or omit one of the exceptional letters.

The marker-only test leaves two phases, but UPD-40 supplies an independent tie-break: phase zero matches all 18 non-seed states reconstructed by the fixed-14 sweep in UPD-25; phase 24 matches none. Phase zero is therefore the preferred N=25 phase. The chain-1/chain-2 P0 digit ambiguity (T0/C1 versus T9/C8) remains open.

## 6. What this does and does not establish

**Established from the source and a deterministic extraction:**
- the mask motif starts are 25 positions apart;
- N=25 is a natural fixed-skip candidate;
- phase-zero stride-25 sampling yields 42 characters / 21 pairs;
- those 21 pairs form a 7-position × 3-chain table;
- the selected letters read as a contiguous segment of the reverse custom alphabet (a property shared by all 25 phases);
- G/N/M occur together at H2 and O at H3 in phase zero; phase 24 is the only alternate that also puts all four exceptional letters on H nodes, but it fails the independent fixed-14 state comparison.

**Not established:**
- that the mask is a literal positional WIF template;
- that H1/H2/H3 are outputs of one particular cryptographic hash;
- the three reduction functions R1/R2/R3;
- that `9vw04` is a salt, a password, a hash state, or a WIF substring without transformation;
- any valid WIF.

Prior direct Base36→Base58 assemblies and simple salted/direct hash tests are recorded in UPD-7, UPD-9, UPD-19 and UPD-33; they failed WIF/public-key validation. Do not revive a global arbitrary shift or direct concatenation as a solution.

## 7. Narrow next step

Keep this phase-zero 7×3 table as the primary source-grounded candidate for the rainbow diagram. The next test should use the original-post text and the already recorded three deliberate N-related wording anomalies only to define/check one common H and three column-specific reductions. Require each R-stage rule to work in all three chains. Do not add a new modulus, generator, colour arithmetic or per-chain tuning unless a direct source clue first specifies it.

A WIF candidate is accepted only after Base58Check, compressed marker `0x01`, the published compressed public key and target address all match.
