# 9vw04 — UPD 35: new Block 138,725 hint, Len Sassaman, and the 26-row boundary question

**Date:** 2026-12-11  
**Status:** New author-referenced material and structural cross-checks. No WIF solution.

## 1. New author-referenced sources

The author's recent profile activity contains two relevant references:
- `Block 138,725 ifykyk`.
- A post describing an external page as a “good starting place”: [Agntn 9vw04 collection](https://puzzles.agntn.dev/collections/9vw04).

The Agntn page is a third-party archive, not an author-authored source. It consolidates the puzzle's original image, post text, rainbow/Shanks references, and a chronology of public hints. It records the image dimensions as 1155×1224 and observes that the last visible row touches the lower image edge with no lower margin; it suggests that the grid might continue beyond the crop. This is an observation to investigate, **not proof** that additional rows exist.

## 2. What Block 138,725 points to

Block 138,725 is known for an on-chain memorial to cryptographer **Len Sassaman**. The memorial is encoded through Bitcoin output data, using 20-byte P2PKH hash fields as message payloads; see [Written in Bitcoin — Len Sassaman](https://writteninbitcoin.com/en/stories/len-sassaman) and [BitcoinBazis — A portrait that cannot be spent](https://bitcoinbazis.hu/bbm/exhibits/a-portrait-that-cannot-be-spent).

This is relevant to the puzzle's existing 20-byte layer:
- The published target is a P2WPKH address whose witness program is the 20-byte HASH160 `1d370807509edbc004b999aad16f0665bc071e3f`.
- The canonical grid has 20 O-started blocks.
- The O/M/N/G channels each have 20 digits and form 20 four-digit tuples.

The block reference therefore supports treating the target HASH160 and the O-aligned structure as **20-byte/message-sized data**, not only as a large integer. It does not by itself specify how to decode those bytes.

The name itself also gives a compact structural check:
- `Len` has 3 letters.
- `Sassaman` has 8 letters.
- Together they have 11 letters, excluding the space.

These values echo the established 3-chain layout, target seed `N8), and target DLP residue `x mod 17 = 11`. This is a clue-compatible correspondence, not an independent key derivation. “Len” may additionally be a literal instruction to examine lengths in the original post.

## 3. Original-post length signatures become more significant

The five sentence-ending words are `special / now / it / all / message`. Their lengths are `7,3,2,3,7`; their initials in normal sentence order are `SNIAM`, which reverse to `MAINS`.

Using the already-established zero-based custom cycle

```
TUVWYZROBMJKHLXQNPACDEFGIS
```

to map the length values gives:

```
7, 3, 2, 3, 7  →  O W V W O
```

This reads `OWVWO): the central adjacent pair is `VW), exactly the pair in the seed `9VW04), bracketed by two O anchors. The reversed initials `MAINS` are compatible with a mainnet instruction; the required WIF version byte remains `0x80`.

The five sentence token counts `7,8,4,20,11` also now have a plausible connection to the Len Sassaman reference:
- 3 = `Len` length / number of rainbow chains;
- 8 = `Sassaman` length / target seed `N8`;
- 11 = total name length / target `x mod 17);
- 20 = HASH160 byte length / number of O blocks;
- 7 = number of nodes per chain.

This makes the sentence-level text structure look more deliberate, while still not selecting a unique H/R construction.


## 3A. A literal LEN hidden at the first mask window

A direct “mirror” reading of the original 50-token paragraph is to take the final character of every token (punctuation is kept only when it is itself the token, as with `≈`). At token positions 7–9:

```
7  special  → L
8  I’ve     → E
9  been     → N
             LEN
```

This `LEN` appears at the start of the first mask window, whose positions are 7–11. The block reference independently points to Len Sassaman. The alignment therefore ties together three separate author clues/data layers: “look in mirror” (word-final characters), the first `9vw04` mask position (7), and Block 138,725 (Len Sassaman). The next two word-final characters in that same window are `N,N`, giving `LENNN` across positions 7–11; no further decoding of those two Ns is assumed.

This is stronger than treating “Len” merely as a generic length pun. It does not by itself reveal the WIF, but it does provide a concrete explanation for why the author chose the Len Sassaman block reference.


## 3B. The 20-word sentence yields a 20-character mirrored payload

Sentence 4 (the sentence containing the amount and the `≈` symbol) has exactly 20 tokens, matching the 20-byte size of HASH160 and the memorial block's P2PKH payload fields. Taking the final character of each token gives this 20-code-point stream:

```
Itoeuleeon2n≈0tfkoul
```

The only non-ASCII character is `≈`. Replacing it with the ASCII approximation sign `~` yields a 20-byte UTF-8/ASCII candidate:

```
Itoeuleeon2n~0tfkoul
```

This is a much tighter candidate input than hashing the entire paragraph without spaces: it is selected by the mirror/word-final rule, has exactly 20 tokens, and is the same byte width as the target HASH160. It must still be treated as a candidate, not an answer. The normalization of `≈` to `~` is plausible but not yet author-confirmed; preserve the original Unicode form as a separate test case.

## 4. Re-audit of the 21-row boundary

The 21 visible rows have 50 characters each. Their first letters, in order, are:

```
T S I G F E D C A P N Q X L H K J M B O R
```

A property that was not previously stated this way: each row contains 25 of the 26 letters in the custom cycle, omitting exactly one letter; the omitted letter is the first letter of the next visible row. For example:
- row 1 starts T and omits S; row 2 starts S;
- row 2 omits I; row 3 starts I;
- …
- row 20 omits R; row 21 starts R;
- row 21 omits Z.

If the same carry-forward rule continued, the next five row starts would be:

```
Z Y W V U
```

Those five rows would complete a 26-row cycle. The digits in any hypothetical extra rows are **not** derivable from the letter progression alone.

There are two competing interpretations:
1. **21 rows are intentional:** 21 = 3×7, and the video notes independently describe 21 lines and 25 number-pairs per line. This supports the visible 3-chain ×7-state data set.
2. **The displayed image is a crop:** the 26-letter carry-forward cycle and the third-party observation about the bottom edge leave open the possibility of five further rows.

No extra row should be added to the canonical data until the original image/source or another author clue confirms it. All earlier computations over the 1050 visible characters remain valid for that visible fragment, but claims that depend on the stream being complete need this caveat.

## 5. Exploratory modular check from the block height

The block height has the exact factorization:

```
138725 = 25 × 31 × 179
```

The first two factors have direct mask geometry:
- 25 = distance between the two `9vw04` starts;
- 31 = number of character positions before the second mask start at position 32.
- 179 is the remaining prime factor.

For a bounded cross-check, apply these three moduli to the already-recorded p-reduced values from UPD-26:
- target HASH160 branch: `100106468`;
- double-SHA256 original-post branch: `23099249`;
- UPD-19 WIF-shaped intermediate's HASH160 branch: `34207794`.

| Branch | mod 25 | mod 31 | mod 179 |
|---|---:|---:|---:|
| Target HASH160 | 18 | 28 | 2 |
| Original-post hash | 24 | 2 | 15 |
| UPD-19 intermediate | 19 | 7 | 178 |

The signed target-minus-text differences are `(-6, +26, -13)): 6 edges per 7-node chain, the 26-letter cycle, and half of that cycle. The target-minus-intermediate differences, interpreted in the respective modular groups, are `(-1, +21, +3)): one step, 21 visible states, and 3 chains.

There is also a state-domain projection after reducing the same p-reduced values modulo 138725 and then modulo 260 (26 custom letters ×10 digits):
- target: `100106468 mod 138725 = 85743`; `85743 mod 260 = 203 = D3`;
- original-post hash: `23099249 mod 138725 = 70899`; `70899 mod 260 = 179 = P9`;
- UPD-19 intermediate: `34207794 mod 138725 = 81444`; `81444 mod 260 = 64 = R4`.

`D3` is present in the mask-derived 3×7 view (chain 1, fourth node/H2). In the custom cycle, `P9 → D3` is a +3 letter shift and −6 digit shift, echoing the 3 chains and 6 within-chain edges.

This is a promising numerical cross-check, **not a validated reduction function**. It uses the clue-derived p-reduction model and a newly referenced block height; the factorization/residue pattern could still be post-hoc. It must not be used to claim that the three rainbow reductions have been recovered. A next test must derive the same operations from the source grid and reproduce them for all three branches, not just these selected values.


The decimal digits of the block height also sum to 26:

```
1 + 3 + 8 + 7 + 2 + 5 = 26
```

This matches the 26-letter custom cycle and gives a second possible use for the block number beyond the Len Sassaman identification. It is not proof of a 26-row image: the 21-row 3×7 interpretation remains equally viable until the original image bounds or another clue resolves the five-row question.

## 6. Consequences and next tests

The new material does not invalidate the canonical 21×50 visible grid, but it adds two specific audit questions:
1. Is the lower edge deliberately the end of a 21-row 3×7 table, or is the source image cropped from a 26-row cyclic table?
2. Does the Len Sassaman/block clue mean to use the 20-byte hash fields as message-sized data, and can the 25/31/179 modular coordinates be derived as the three position-specific reductions R1/R2/R3?

The next useful work is to test those two questions against the original image and all three existing hash branches. Do not re-open the previously rejected generic cipher, Caesar, brute-force, or direct brainwallet families.

**Status:** New source clue and structural correspondences recorded. The target WIF remains unknown; no candidate has passed Base58Check and reproduced the target compressed public key and P2WPKH address.
