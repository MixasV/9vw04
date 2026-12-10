# 9vw04 — UPD 28: direct 52-character assembly from the mask-derived chains is not the scalar

**Date:** 2026-12-10  
**Status:** Bounded direct-encoding test. No solution found; the chain/table interpretation remains open.

## 1. The source-derived chain tableau

UPD-24 §17 derives three seven-state sequences from the 14×75 transpose, mask columns 7, 32, 57, custom-ORDER mirroring and the one-symbol zero conversion:

    Chain 1: G1 F2 E6 D3 C5 A9 P2
    Chain 2: N8 Q5 X2 L7 H4 K1 J3
    Chain 3: M9 B1 O5 R7 Z8 Y2 W6

This is a candidate 3×7 source tableau, not a confirmed P/H assignment. Its starts are G1/N8/M9; the exact J3→M9 cross-view edge is documented in UPD-24 §15.

## 2. A natural 52-character mask fill

Concatenate the 21 letter-digit states chain-major. Insert the author's five-character motif after the first three pairs and after the next ten pairs, so the motifs start at positions 7 and 32:

With literal zero:

    G1F2E69vw04D3C5A9P2N8Q5X2L7H4K19vw04J3M9B1O5R7Z8Y2W6

With the BINGO one-symbol mapping 0→1:

    G1F2E69vw14D3C5A9P2N8Q5X2L7H4K19vw14J3M9B1O5R7Z8Y2W6

Both strings are exactly 52 characters. This is a plausible literal assembly test because 21 two-character states supply 42 characters and the two motifs supply the remaining 10.

## 3. Direct scalar interpretations tested

Treat the complete 52-character string as one Base36 integer, then derive a secp256k1 private scalar by:
1. integer modulo curve order n;
2. low 256 bits, then modulo n;
3. SHA-256 of the UTF-8 string, modulo n;
4. double-SHA256 of the UTF-8 string, modulo n.

All resulting scalars can be encoded as syntactically valid compressed mainnet WIFs by adding the correct 0x80 version, 0x01 compression marker and recomputed Base58Check checksum. However, **none** derives the published compressed public key.

For the canonical chain-major order with the one-symbol zero mapping (9vw14), the exact outputs are:

| Scalar transform | WIF (checksum recomputed) | Derived compressed public key |
|---|---|---|
| Base36 integer mod n | L4tEKxxvFpeuwXPQFfgTUw3p5Gz5PiXNgPoXj1VnevhX4iY2D5xj | 0321979c62a9705e7e6fffce9e8433129ed7a4f51b56d76aa314453a0268303bde |
| Low 256 bits mod n | L4tEKxxvFpeuwXPQFfgTUbgUFM8SoEXWVNS31GyUaWX9qkr72QCc | 03f447acb7cba4c048b269bb49b1697cb443f505fed5e85b192bf17855be235a6e |
| SHA-256 mod n | KxF3RTjiTHxsw78NFf27DhDDFTFKRJKuAC7MWck8hnDf2ZMfCE9b | 03139e81dfc5bb999bed70684208705e40236fee0f1ac93c83e13c10d4f0d19a4e |
| Double-SHA256 mod n | Kxc1cv8dU4p4mjYwNogmr6iGCxbkTJC3eReGhhcxPenMy64fRNiF | 03bb6b9ab8613bafac4fa34e7c125599e0a4720be05d1610464aa6385a25c569b9 |

Target compressed public key:

    039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b

No output in the table matches it. The generated WIFs are valid encodings of the tested scalars, but they are **not candidates for the puzzle key**.

## 4. Bounded ordering control

A finite control tested:
- all 6 permutations of the three seven-state chains;
- all 8 choices of independently reversing each chain;
- both motif forms, 9vw04 and 9vw14;
- the four scalar transforms above.

That is 6 × 8 × 2 × 4 = **384** direct scalar constructions. **Zero** derived the target compressed public key.

This test rejects only direct interpretation of the concatenated 52-character mask fill as a Base36 integer/brainwallet input under these natural transformations. It does not reject the three-chain extraction, the rainbow-table model, the BSGS indexing hypothesis, or a method where the chain states are transformed by actual H/R functions before WIF reconstruction.

## Conclusion

The new mask-derived 3×7 tableau fits the source geometry and connects to the unique mirrored J3→M9 edge, but the literal 52-character concatenation is not itself the private key under the tested direct conversions. The remaining task is still to derive the actual H and R1/R2/R3 transformations and reconstruct a checksum-valid 52-character compressed WIF matching the published public key and address.
