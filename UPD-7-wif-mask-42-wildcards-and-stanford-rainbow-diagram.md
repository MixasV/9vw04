# 9vw04 — UPD 7: WIF mask, 21 letter-pairs, and the rainbow-table source

**Date:** 2026-12-09  
**Status:** Unsolved. No WIF passes Base58Check and public-key validation.

## Executive summary

A new arithmetic fit deserves serious attention:

- The author’s January 2 masked example contains two copies of the five-character motif 9vw04.
- If each asterisk marks one unknown WIF character, the two motifs occupy positions 7–11 and 32–36 of the 36-character displayed fragment.
- A compressed WIF is 52 characters. Extending the displayed fragment by 16 trailing unknown positions would make a 52-character template.
- The resulting template has 42 unknown positions: 6 before the first motif, 20 between motifs, and 16 after the second.
- The mirror extraction from the 21 visual rows yields 21 two-letter pairs = 42 letters.

Thus **21 pairs × 2 characters + 2 copies of 9vw04 × 5 characters = 52 characters**, exactly the length of a compressed WIF.

This is a strong structural coincidence and a useful working hypothesis. It is not yet a WIF construction: filling the 42 wildcard positions directly with the extracted pairs, under several natural orderings and simple mappings, does not pass WIF validation.

A second development raises the priority of the 3×7 extraction: the author’s new rainbow-table image reproduces the exact three-chain/seven-node diagram from Stanford CS45 Lecture 14, page 33. The image is a teaching example, not bespoke puzzle data, but its structure is now independently confirmed as intentional context.

## 1. The mask as a 52-character WIF template

The author’s January 2 example is exactly:

    ******9vw04********************9vw04

It is 36 characters long:
- 6 asterisks before the first motif;
- 5 visible characters 9vw04;
- 20 asterisks between motifs;
- another 5 visible characters 9vw04;
- no trailing asterisks in the displayed text.

The author said all five characters appear twice in the private-key example. The archive correctly notes that the displayed mask is only 36 characters, while a mainnet WIF is 51 characters uncompressed or 52 characters compressed. Therefore the asterisks cannot automatically be treated as a complete literal mask of the full WIF.

However, if the displayed fragment is the first 36 characters of a 52-character compressed WIF, the natural completion is 16 further unknown characters:

    ******9vw04********************9vw04****************

That produces a 52-character template. Its 42 wildcard positions split into:
- 6 before the first 9vw04;
- 20 between the two occurrences;
- 16 after the second occurrence.

The two motif starts are at 1-based positions 7 and 32, a separation of 25 characters.

**Important qualification:** the 16 trailing stars are inferred solely to complete the 52-character WIF length. They were not shown by the author. The 36-character original may simply be an illustrative redaction, not a position-exact template.

## 2. The 21 extracted letter-pairs

Applying the established mirror mask to each of the 21 physical image rows gives these 21 five-character states:

    9VW04  0UV32  1TU45  2ST20  6IS15  7GI83  5FG46
    8EF57  2DE63  6CD24  4AC61  6PA43  3NP12  4QN72
    0XQ43  0LX87  1HL58  5KH73  2JK51  1MJ36  6BM17

Taking the two central letters from each state gives 21 pairs:

    VW UV TU ST IS GI FG
    EF DE CD AC PA NP QN
    XQ LX HL KH JK MJ BM

This is exactly 42 characters. Adding two five-character motifs gives 52.

The pair sequence has another confirmed property: it is one continuous run of adjacent pairs in reverse order through the custom 26-letter cycle:

    TUVWYZROBMJKHLXQNPACDEFGIS

The 21 observed pairs are:

    WV, VU, UT, TS, SI, IG, GF, FE, ED, DC, CA, AP, PN, NQ, QX, XL, LH, HK, KJ, JM, MB

The five missing adjacent pairs needed to complete the cycle are:

    BO, OR, RZ, ZY, YW

(When written in the pair orientation used by the extracted states, these are OB, RO, ZR, YZ, WY.)

This means the 42 letters are not random-looking WIF characters; they encode a contiguous walk through the custom alphabet. That may be a deliberate ordering clue, or it may show that the letters are labels that need transformation before they can become WIF characters.

## 3. Direct WIF construction tests

A compressed mainnet WIF must:
- be 52 Base58 characters;
- begin with K or L;
- decode to version byte 0x80;
- contain the compressed-key marker 0x01 before the checksum;
- pass the four-byte double-SHA256 checksum;
- derive the published compressed public key and target address.

The literal motif 9vw04 cannot occur in Base58 because 0 is excluded. We therefore tested the obvious decimal replacements 1 through 9, including 0 → 1 as the natural Base58 zero-symbol interpretation, and the visible upper/lower-case variants of vw.

### Tests performed

1. Filled the 42 wildcard positions with the 21 extracted letter-pairs in row-major order, reversed order, column-major order, reverse column order, snake traversals, and diagonal traversals.
2. Tested rotations of the 21-pair sequence, including the only natural rotations whose first character is K or L.
3. Tested reversing each pair as well as reversing the pair sequence.
4. Tested the two motif letters in lower- and upper-case variants and decimal replacements 1–9 for the zero.
5. Tested simple custom-alphabet/A–Z index-to-Base58 mappings.
6. Tested simple digit-controlled additive/subtractive shifts of the letter indices using the three digit channels in each five-character state.
7. Tested simple parity-driven case rules using the three digit channels.

**Result:** no candidate passed the Base58Check checksum and compressed-WIF structural checks. The direct pair-concatenation model is therefore not a solution as currently specified.

The two rotations that begin with K or L under the untransformed pair stream are especially instructive: their Base58 decodings do not even produce the required 0x80 version byte. So the pairs cannot simply be rotated and pasted into the WIF template.

This does not falsify the 42-character count. It means the 21 pairs must either be reordered by a clue-derived rule, transformed using the digits, or treated as labels/states rather than literal WIF characters.

## 4. The new author image is the Stanford rainbow-table diagram

The new image posted by the author is the same diagram as **Stanford CS45, Lecture 14: Cryptography, page 33**:

https://web.stanford.edu/class/archive/cs/cs45/cs45.1234/lectures/14-cryptography.pdf#page=33

The slide explicitly shows:
- three horizontal rainbow chains;
- seven nodes per chain;
- alternating hash operations H and reduction operations R1, R2, R3;
- vertical dotted alignments between corresponding chain columns;
- start and end points, with intermediate password/hash values.

This is an exact match to the structure of the 21 extracted states arranged as 3 × 7. It independently confirms that the three-chain/seven-node model deserves high priority again.

The slide’s sample strings (wikipedia, secret, jimbo, rootroot, abcdefgh, bernie, zurich, myname, passwd, culture, crypto, linux23, and the short hash examples) are standard teaching examples. They should **not** be treated as literal puzzle plaintexts unless another clue independently connects them.

The key algorithmic implication is that the 21 extracted five-character states may be arranged as:

    P0, h1, P1, h2, P2, h3, P3

for each of three chains. The 3×7 layout is no longer merely a numerical coincidence; the author has now pointed directly to this exact pedagogical structure.

## 5. How the mask and 3×7 table might fit together

The most economical combined hypothesis is:

1. The 21 rows yield 21 five-character states by one mirror rule.
2. Each state contains a two-letter pair plus three digits.
3. The 21 letter-pairs provide 42 positions/characters associated with the WIF mask.
4. The two occurrences of 9vw04 provide the remaining 10 visible positions in the 52-character WIF template.
5. The three digits in each state, the colour markers, or the three column-dependent reduction functions determine how the 42 pair-characters are ordered, transformed, or case-normalized.
6. The rainbow-table process identifies the relevant preimage/chain position; the resulting WIF must still pass Base58Check and derive the published public key.

This is a hypothesis, not a demonstrated algorithm. In particular:
- 9vw04 has not been proven to be a hash node rather than a password/start-state/marker.
- The two-letter portions have not been proven to be literal WIF characters.
- The digits have not been assigned a validated role.
- The 36-character displayed mask does not establish exact full-WIF positions unless the asterisks are literal one-character placeholders.

## 6. What this changes in the research priorities

The priorities should now be:

1. **Keep the 3×7 rainbow-table structure high priority.** The author's latest diagram is the same Stanford teaching diagram, and the 21 extracted states fit its node count exactly.
2. **Test the 42-wildcard hypothesis.** It is the first arithmetic relationship that explains both the repeated five-character clue and the 52-character WIF length.
3. **Do not paste the 21 letter-pairs directly into the mask.** Direct candidates fail WIF validation.
4. **Determine what the three digits in each state do.** They may select reduction columns, character case, offsets, or a mapping from the letter-pair labels to Base58 characters.
5. **Recover the exact role of 9vw04.** In a rainbow table, a target hash is not itself the password; the matching chain must be reconstructed to find the preimage.
6. **Keep the Base58 zero contradiction explicit.** 0 is not a legal Base58 character. Replacing it by 1 is a sensible test of the Base58 digit-zero idea, but it did not by itself produce a valid WIF.

## Current conclusion

The strongest new synthesis is:

- The January 2 mask may be a partial WIF template with two five-character motifs.
- The 21 mirror-extracted states yield 21 letter-pairs, exactly 42 characters.
- The two motifs contribute 10 more characters, giving 52.
- The author's new image independently confirms the 3-chain × 7-node rainbow-table model.
- Direct pair-to-WIF concatenation and several simple mappings have been tested and rejected.

The next useful step is not a wider blind brute force. It is to derive one deterministic rule from the 3×7 H/R layout and the three digits in each state that maps the 42 pair-symbols into the 42 unknown WIF positions. Only a candidate that passes Base58Check, the compressed-key marker, the public key, and the address counts as a solution.
