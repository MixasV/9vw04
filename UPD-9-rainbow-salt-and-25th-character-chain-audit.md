# 9vw04 — UPD 9: rainbow-table context, the 25th-character stream, and the remaining WIF gap

**Date:** 2026-12-10  
**Status:** Unsolved. No candidate passes compressed-WIF validation and the published public-key check.

This update continues the early UPD-1/2 direction rather than replacing it. The user's direct author feedback remains important: the author rated the work at about 75% when solver1998 was about 80%, and later said, “You are on the right track. Once the pieces fall into place you’ll see it 😊”. These statements support retaining the early extraction as a strong lead; they do not validate any specific candidate string.

## 1. Correct context for the author's “Bingo” reply

The author’s GIF reply was to the question:

> “0 meaning maybe 1 decimal base58 char, but how 9vw04 appear in the WIF since there isnt lower case in the grid.”

It is therefore evidence for the **zero / Base58 representation** idea, not confirmation of the repeated-jump-vector theory.

The useful numerical conversion is:

`9VW04` interpreted as Base36 is **16,604,356** decimal, which is **`2U6u1`** in Bitcoin Base58.

The final Base58 symbol `1` is the representation of the zero remainder in this conversion. It explains how the literal zero can contribute to one legal Base58 character without inserting the forbidden character `0` into a WIF. The exact place of `2U6u1` in the final derivation is still unproven.

## 2. Important correction: the Stanford image sits in a “Cryptographic Salts” section

The author's “good starting place” image is the three-chain / seven-node diagram on **slide 33** of Stanford CS45 Lecture 14, *Cryptography*:

https://web.stanford.edu/class/archive/cs/cs45/cs45.1234/lectures/14-cryptography.pdf#page=33

The adjacent slides add useful context that was missing from our earlier interpretation:

- Slide 32 defines a cryptographic salt as random data added as input to a hashing function.
- Slide 33 shows three rainbow chains, each with seven values and the alternating operations `H, R1, H, R2, H, R3`.
- Slide 34 illustrates repeated password hashes **before** salting.
- Slide 36 explicitly says a salt helps prevent a rainbow-table attack because different salts make the hashes different.

So the image is not merely a generic “three chains” illustration. It is embedded in a lesson about **rainbow tables and salts**. That makes a salt-related final operation a serious clue. It does not tell us the hash function or the reduction functions, and it does not prove that the two `9vw04` occurrences are literally the salt concatenated to a password.

## 3. New fixed-skip extraction: every 25th character

The original grid is 21 visual rows × 50 characters = 1,050 characters. Reading the flattened stream at zero-based positions

`0, 25, 50, 75, ...`

(i.e. every 25th character) yields exactly 42 characters, or 21 two-character items:

```
T0 S3 I9 G3 F4 E6 D2
C1 A0 P2 N0 Q5 X5 L1
H0 K5 J3 M9 B6 O2 R1
```

This is a new, directly reproducible extraction from the author's fixed-interval hint. Each item consists of the first character of one 50-character visual row and the character at its midpoint. The 21 items form a natural 3 × 7 arrangement, matching the layout of the Stanford diagram.

The 21 first characters are:

`T S I G F E D | C A P N Q X L | H K J M B O R`

They follow 21 consecutive positions of the custom alphabet `TUVWYZROBMJKHLXQNPACDEFGIS` read backwards, beginning at `T` and wrapping to `S`. Thus this extraction is not an arbitrary sample of unrelated cells.

## 4. Base36-to-Base58 block test against the January mask

Each two-character item is a Base36 number. Every value here fits into exactly two Base58 characters.

| Base36 pair | Decimal | Base58 |
|---|---:|---|
| T0 | 1044 | K1 |
| S3 | 1011 | JS |
| I9 | 657 | CL |
| G3 | 579 | Az |
| F4 | 544 | AP |
| E6 | 510 | 9o |
| D2 | 470 | 97 |
| C1 | 433 | 8U |
| A0 | 360 | 7D |
| P2 | 902 | GZ |
| N0 | 828 | FH |
| Q5 | 941 | HE |
| X5 | 1193 | Ma |
| L1 | 757 | E4 |
| H0 | 612 | BZ |
| K5 | 725 | DW |
| J3 | 687 | Cr |
| M9 | 801 | Ep |
| B6 | 402 | 7w |
| O2 | 866 | Fw |
| R1 | 973 | Hn |

This gives exactly 42 Base58 characters. Two Base36-to-Base58 conversions of `9vw04` add ten more:

`21 × 2 + 2 × 5 = 52`.

That is an exact length fit to compressed WIF and is more directly connected to the every-25th-character instruction than the earlier use of the central letter-pairs.

### A revealing but incomplete prefix

The lowercase `w` is Base58 digit index **54**. Adding that value to the first Base36 pair gives:

`T0₃₆ = 1044; 1044 + 54 = 1098 = Kw₅₈`.

Applying the same +54 offset to all 21 pair-values, converting each to two Base58 characters, and inserting two `2U6u1` blocks at the positions suggested by the displayed mask creates a 52-character candidate whose Base58 decoding begins with the correct mainnet WIF version byte **`0x80`**.

This is the most interesting new arithmetic alignment in this pass. However, the offset +54 is only a candidate interpretation of the `w` character's Base58 index; it is not yet a derived reduction rule.

**Validation result: rejected as a WIF.** The candidate's compression marker is `0xa6`, not `0x01`; its Base58Check checksum fails; and the scalar extracted from it derives a compressed public key beginning `0385fbcf...`, not the target `039d7ce8...`. The correct version byte and `Kw` prefix are therefore only a partial match, not a solution.

Natural row-major, column-major, reversed and serpentine traversals of the 3 × 7 pair table were also checked under this block construction. None produced a valid compressed WIF.

## 5. Salt tests tied to the early 75% extraction

The corrected 52-letter sequence immediately preceding the 52 true digit-zero cells is:

```
YHSOXUHWBPIKFVMSLTJEYXUMPVKIRQUJFZHIKAVLIOXTJAWHIBXT
```

It was tested as a direct salted hash input using `9vw04` as prefix, suffix, and both prefix and suffix, with uppercase/lowercase and reversed forms. SHA-256, double-SHA-256, and SHA-512-derived 32-byte outputs did not derive the target public key.

The 42-character every-25th stream was also tested as a direct hash input, as were 52-character strings formed by inserting the two literal `9vw04` tokens or the two Base58 forms `2U6u1` into the mask positions. The tested salted SHA-256/double-SHA-256 forms did not match the target public key.

Finally, straightforward salted hash transitions between the proposed seven-node states (MD5, SHA-1, SHA-256, and double-SHA-256 with common prefix/suffix salt forms and short Base36/Base58/hex projections) did not reproduce the proposed H nodes.

These are negative results for the tested direct constructions only. They do not rule out a clue-derived input normalization or a different H/R procedure.

## 6. What this pass establishes

**Supported observations:**
- The author's “Bingo” reply concerns the zero-to-Base58-character idea.
- The Stanford image is specifically a rainbow-table diagram inside a lesson on cryptographic salts.
- Sampling every 25th character of the 1,050-character grid produces 21 pairs arranged naturally as 3 × 7.
- Those pairs, interpreted individually as Base36 values, produce 42 Base58 characters.
- Two Base36-to-Base58 conversions of `9vw04` add five characters each, giving 52.
- A +54 offset derived from the Base58 index of `w` yields the expected mainnet version byte `0x80` in one natural assembly.

**Not established:**
- That the 36-character mask is position-exact for the full 52-character WIF; its 16 trailing placeholders are inferred.
- That +54 is the intended salt or reduction.
- That the 21 sampled pairs are literal WIF characters rather than chain labels or inputs.
- The actual hash function H and the three reduction functions R1/R2/R3.
- A valid compression marker, checksum, private scalar, or target public-key match.

## 7. Next test — stay on this combined path

The next step should not be another unrelated encoding. It should determine how the 3 × 7 chain values and the 21 every-25th-character pairs interact under the Stanford H/R structure, while accounting for the slide's salt context and the two `9vw04` occurrences. The 3 digit channels in the mirror-extracted five-character states remain available as potential control data for the three reductions, but no exact rule has been established.

Do not revive Brainwallet as an assumed answer, do not treat the +54 candidate as solved, and do not accept any WIF-looking string without Base58Check, compression-marker, public-key, and address verification.
