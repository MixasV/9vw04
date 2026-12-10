# 9vw04 — UPD 27: the Shanks BSGS indices decode the G/N/M chain markers

**Date:** 2026-12-10  
**Status:** New clue-to-algorithm cross-check. This substantially strengthens the proposed finite-field / rainbow-table interpretation, but does not yet produce the WIF.

## 1. Target HASH160: recover G, N, and M from three independent BSGS outputs

The target HASH160 is reduced modulo the candidate prime p=101,054,563, and the discrete logarithm is solved with g=5. The largest Pohlig–Hellman subgroup has order q=20,219. Shanks BSGS uses m=143.

For the target hash, the verified match is:

    giant index i = 115
    baby index  j = 81
    q-log = 115×143 + 81 = 16,526

The puzzle's source language and chain markers give these exact interpretations when the two BSGS indices are written in Base36:

| BSGS result | Decimal | Base36 | Source correspondence |
|---|---:|---|---|
| Giant index i | 115 | 37 | G chain marker's paired digits are 3,7 |
| Baby index j | 81 | 29 | Word 29 in the original 50-token paragraph is "win", one of the seven N-ending words |
| Small DLP residues | x mod 3 = 2; x mod 7 = 3 | (2,3) | Third chain, fourth node: M9 / H2 |

This is a three-way cross-check from one target-hash calculation:
- Base36 giant index 37 points to the G marker value 37.
- Base36 baby index 29 points to the original post's 29th token, "win", which ends in N and belongs to the N-marker list.
- The small-subgroup residues independently select M9, the M-marked H2 state of chain 3.

The order is exactly the source marker order **G → N → M**. The G marker digits 3,7 were already independently obtained from the two G-coloured terminal states; the N marker is independently identified by the mirrored N-ending word positions; and M9 was independently selected by the target HASH160 residues.

The Base36 conversions are exact:
- 115 = 3×36 + 7 = "37";
- 81 = 2×36 + 9 = "29".

This is much more specific than merely observing that the target logarithm selects M9. It ties the internal giant/baby coordinates of Shanks BSGS to the source's G and N markers, while the small residues recover M.

## 2. Original-post hash branch: a full 3×7 displacement

The first 50-token paragraph, with whitespace removed and exact case/punctuation retained, has its own double-SHA256 hash. Its discrete log gives:

    giant index i_text = 118
    baby index  j_text = 63
    q-log_text = 118×143 + 63 = 16,937

The Base36 forms are:
- 118 = 3×36 + 10 = "3A";
- 63 = 1×36 + 27 = "1R".

Compared with the target HASH160 BSGS coordinates:
- giant index difference: 118 − 115 = **3**;
- baby index difference: 81 − 63 = **18**;
- 18 = **3×6**, i.e. three chains, each with six transitions between seven nodes.

The q-log difference is 16,937 − 16,526 = 411. It also satisfies:

    411 mod (7×58) = 5
    411 mod (11×26) = 125 = 5×25

Here 7×58 is the seven-node/Base58 domain, 5 is the number of grid colour classes, and 25 is the number of pairs per visual row. These exact differences make the two hash branches compatible with a traversal across the three-chain / seven-node table rather than unrelated computations.

Both hashes also share the same small residues x mod 3=2, x mod 7=3, and x mod 17=11, so they select the same M9/H2 coordinate and the same 11-index clue. The post-text and Bitcoin HASH160 branches therefore meet at the same table node while their BSGS coordinates differ by the exact three-chain/six-transition dimensions.

## 3. Combined interpretation

The strongest current integrated interpretation is:

1. The original 50-token paragraph is a source-derived hash input.
2. The published P2WPKH HASH160 is the target lookup value.
3. Replacing the one literal zero in 9vw04 by the Base58 zero-symbol representation gives 9vw14; interpreted as a Base58 integer it supplies candidate modulus p.
4. The five visible colour classes suggest g=5.
5. The target HASH160's Shanks/BSGS calculation reveals:
   - G from giant index 115 → Base36 37;
   - N from baby index 81 → Base36 29 / original word 29;
   - M from x mod3/mod7 → chain 3, node 4, M9/H2.
6. The original paragraph's own hash reaches the same M9/H2 node, with its BSGS coordinates displaced by three giant steps and eighteen baby steps — the exact 3×6 transition count of a 3×7 table.

This is strong evidence that the rainbow-table, mirror, fixed-N, colour-marker and Shanks clues are intended to be used together. It also suggests that the BSGS indices should be interpreted in Base36, not only as decimal loop counters.

## 4. What is still missing

This still does **not** give the private scalar or final WIF. The p/g construction remains clue-derived but not author-confirmed, and the three values G/N/M are chain markers; they must not automatically be relabelled as R1/R2/R3.

The remaining task is to derive actual H and R1/R2/R3 transitions that:
- reproduce the seven-node states in all three chains;
- take the target HASH160 through the correct rainbow lookup and chain reconstruction;
- use the text-hash branch consistently;
- output one 32-byte scalar whose compressed secp256k1 public key matches the published key.

A final WIF must pass Base58Check and reproduce the target P2WPKH address. No candidate has yet met those requirements.


## 2.1. Mirror the text branch's BSGS coordinates

The original-post hash branch has BSGS indices:

    giant = 118
    baby  = 63

Written in Base36:

    118 = 3A
     63 = 1R

Applying the explicitly supplied mirror operation to each two-character value reverses them:

    3A → A3
    1R → R1

The second result, **R1**, is not an arbitrary pair: it is exactly the P3 endpoint of chain 3 in the reconstructed every-25 table:

    Chain 3: H0 → K5 → J3 → M9 → B6 → O2 → R1
       roles: P0   H1   P1   H2   P2   H3   P3

The first result, A3, also occurs in the raw canonical grid (rows 6, 15, and 20). Thus the mirrored Base36 BSGS coordinates from the paragraph-hash branch produce two source-valid letter-digit pairs, one of which is the terminal P3 state of the same chain where the target HASH160 selects H2=M9.

This is a plausible rainbow-table endpoint/lookup relation:
- paragraph SHA256d branch → mirrored BSGS baby coordinate R1 = chain-3 P3 endpoint;
- target HASH160 branch → M9 = chain-3 H2 internal node;
- standard rainbow lookup would extend a matching H-node through the remaining reductions/hashes to the stored chain endpoint, then regenerate the chain from P0 to recover the preimage.

This interpretation uses all the relevant clue operations in the correct order: hash the original paragraph, perform Shanks BSGS, write the indices in Base36, then mirror them. It is still a hypothesis: the actual R2/H3/R3 transition from M9 to R1 has not been demonstrated, and A3's precise role is unknown.
