# 9vw04 — UPD 33: bounded H-function and 20-byte O-channel alignment controls

**Date:** 2026-12-11  
**Status:** New bounded controls. No common H function or WIF recovered.

## 1. Direct H test on the old 3×7 pair-state chains

The old every-25 table is provisionally labelled P0,H1,P1,H2,P2,H3,P3. Its nine candidate P→H edges were tested under one consistent rule:

- Input encodings: ASCII state; two bytes [ORDER-index, digit]; one-byte packed value (10×ORDER-index+digit); uint16 BE/LE; and decimal ASCII of ORDER-index followed by digit.
- Hashes: SHA-256, double-SHA-256, and Bitcoin HASH160.
- Digest integer interpretations: big-endian and little-endian, reduced modulo p=101,054,563.
- Apply the same candidate Shanks DLP base g=5, then project x mod260 to ORDER×digit and compare with the expected H state.

Total: **324** P→H comparisons. Exactly one isolated match occurred: B6→O2 using HASH160 of the decimal-ASCII representation of B6's ORDER index plus digit, interpreted little-endian before the p/g DLP. The other eight transitions did not match under that same transform.

This lone hit is not evidence for a common H function: with 324 attempted projections over a 260-state output space, about 1.25 accidental matches are expected under a uniform null. The observed one is consistent with chance. No consistent transition rule emerged.

## 2. Direct hash-output projections on the five-character mirror states

The nine candidate P→H edges in the 21 five-character mirror-state table were also tested directly. For each P state, inputs were as-is, lowercase, reversed, and reversed-lowercase. Hashes were MD5, SHA-1, SHA-256, double-SHA-256, SHA3-256, BLAKE2s, and the first/last 32 bytes of SHA-512.

Base36 output comparisons:
- digest integer modulo 36^5, padded to five characters;
- full digest interpreted Base36, first five characters;
- first and last five hexadecimal characters.

Result: **1,152** Base36/hex comparisons, zero exact matches.

A separate Base58 projection tested the same states and string variants under MD5, SHA-1, SHA-256, double-SHA-256, SHA3-256, BLAKE2s, SHA-512 first/last 32 bytes, and HASH160, using both digest byte orders. For each digest, the five-character Base58 output was compared as modulo 58^5, full-encoding prefix, and full-encoding suffix.

Result: 648 digests / **1,944** Base58 projection comparisons, zero exact matches.

These are direct-hash controls only; they do not reject a compound H/R rainbow construction.

## 3. Use the 20 target HASH160 bytes as O-block selectors

The published target HASH160 has exactly 20 bytes. The canonical O-aligned view has exactly 20 O-started blocks, each yielding one four-digit tuple in O,M,N,G order:

    1688 0893 2732 1344 9183 6087 7695 5758 3894 1042
    4715 3659 9534 2942 2125 9486 0567 3685 1296 4355

A natural indexed lookup is to use each target byte modulo 20 as a block index. This produces the index path:

    9,15,8,7,0,18,19,12,4,5,13,10,9,11,6,1,8,7,10,3

Reading the four channels at those selected blocks gives:

    O: 19351149962413703541
    M: 04876235109706688773
    N: 48958953884145999514
    G: 26488654372529534854

Direct SHA-256, double-SHA-256, and HASH160 scalar interpretations (BE/LE), both forward and reversed, yielded **48 checks and zero target-pubkey matches**.

The four selected channel strings were also hashed and fed through the candidate p/g BSGS projection. Seven of 48 projected states happened to lie in the union of the old/new 3×7 tables. The uniform expectation is 48×42/260 ≈ 7.75, so this is exactly chance-level, not a lookup signal.

Finally, the selected four-digit tuples were interleaved into an 80-digit decimal string and mirrored. Direct decimal-mod-n, low-256-bit, SHA-256 and double-SHA-256 scalar interpretations (BE/LE) gave 12 checks and zero target matches.

## 4. Word-length → grid-column row selection control

Because the original announcement has 50 whitespace-delimited tokens and the grid has 50 glyph columns, a bounded column-aligned selector was checked: each word chooses a grid row by its character length; the selected character at that word's column is retained. The seven N-ending word positions and standalone ≈ position (8 columns total) were omitted, leaving 42 characters, then the two `9vw14` motifs were inserted at WIF mask positions 7 and 32.

Sixteen variants were checked: character-count vs letter-count row index, adjacent 0/1 row offset, forward/reversed fill, custom-ORDER mirror on letters, and the single-symbol zero mapping. They all produced 52-character strings but **none were Base58-alphabet-valid** (remaining forbidden O/I/0 characters). This closes only the simple word-length row-selector construction; it does not establish that the 50-token/50-column alignment is accidental.

## Conclusion

No common direct H rule was found for either the two-character pair states or the five-character mirror states. The 20-byte HASH160 → 20 O-block lookup is a natural dimensional match, but its direct and BSGS-projected outputs are no better than chance. The 50-word/50-column word-length selector also fails the Base58 alphabet check. The remaining live problem is a source-defined reduction/H composition that explains the rainbow chains and the text/hash cross-links without arbitrary post-hoc encoding choices.