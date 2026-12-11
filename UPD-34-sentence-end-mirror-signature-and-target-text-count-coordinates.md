# 9vw04 — UPD 34: sentence-end mirror signature and text-count coordinates

**Date:** 2026-12-11  
**Status:** New source-text cross-check. It strengthens the text/table alignment but does not derive H/R functions or a WIF.

## 1. Mirror the five sentence endings

The archived primary-source paragraph contains five sentences. Their final words are:

| Sentence | Final word | Initial | Letter count |
|---:|---|---:|---:|
| 1 | special | S | 7 |
| 2 | now | N | 3 |
| 3 | it | I | 2 |
| 4 | all | A | 3 |
| 5 | message | M | 7 |

Reading the initials in normal sentence order gives **SNIAM**. Applying the explicit mirror instruction by reversing that five-letter sequence gives **MAINS**.

The final-word lengths form the exact palindrome:

```
7, 3, 2, 3, 7
```

Using the established zero-based custom letter cycle

```
TUVWYZROBMJKHLXQNPACDEFGIS
```

as an index alphabet turns those lengths into:

```
7, 3, 2, 3, 7  →  O, W, V, W, O  →  OWVWO
```

This is a second, more specific mirror signature: the outer `O` symbols bracket the central `VW`, exactly the adjacent letter pair in the original seed token `9VW04). The source also independently uses `O` as the anchor of the 20-block channel. The mapping is clue-consistent because this same zero-based custom cycle is already used throughout the grid analysis; it is not a standard A–Z or Base36 conversion. It recovers the seed's `VW` letters, not the digits `9,0,4`, so it is a cross-check rather than a complete decoding.

This is unusually compatible with the extracted geometry:
- 7 positions per chain;
- 3 chains;
- the O→M interval is 2 positions;
- the sequence is symmetric under reversal, as the mirror clue requests.

The reverse initial sequence **MAINS** may be a mainnet signal. That reading is compatible with the required mainnet WIF version byte `0x80`, but it is not a key derivation and the final `S` has no uniquely established role. Direct SHA-256 and double-SHA256 brainwallet checks on `MAINS`, `mains`, `MAIN`, `main`, `SNIAM`, and `sniam` did not derive the target compressed public key.

## 2. The five sentence token counts form an ordered structural signature

The sentence token counts, already tabulated in UPD-24, are:

```
7, 8, 4, 20, 11
```

A new ordered comparison with the target-hash lookup gives:

| Sentence count | Existing puzzle quantity | Exact correspondence |
|---:|---|---|
| 7 | Nodes per rainbow chain | Each extracted chain has seven positions, P0 through P3 alternating with H1 through H3. |
| 8 | Target's `N8` state | `h_target mod 36² = 836`; 836 in Base36 is `N8`, the start state of the mask-derived chain 2. |
| 4 | Target's `M9` node position | The target DLP has `x mod 7 = 3`, selecting the fourth (1-based) node; together with `x mod 3 = 2`, this is chain 3 / `M9`. |
| 20 | HASH160/O-cycle dimension | The target is a 20-byte HASH160 and the O-aligned source has 20 O-started blocks. |
| 11 | Target's auxiliary DLP coordinate | The target DLP has `x mod 17 = 11`. |

For reproducibility, the arithmetic uses the same clue-derived candidate parameters already recorded in UPD-16/26:
- `p = Base58(9vw14) = 101,054,563`;
- `g = 5`;
- `h_target = HASH160 = 1d370807509edbc004b999aad16f0665bc071e3f`;
- `h_target mod p = 100,106,468`;
- `100,106,468 mod 1,296 = 836 = Base36("N8")`;
- `x_target = 14,998,805`, with residues `x mod 3 = 2`, `x mod 7 = 3`, and `x mod 17 = 11`.

This makes the original paragraph's ordered count sequence consistent with the target's lookup coordinates, not merely with generic grid dimensions. The token counts themselves are source facts; assigning each count to the corresponding puzzle quantity is a clue interpretation, not author-confirmed.

## 3. How this sits with the existing text-to-target route

The two target-hash projections remain distinct and should not be collapsed:
- modular Base36 remainder: `h_target mod 36² → N8`, the mask-derived chain-2 start;
- finite-field DLP residues: `x mod 3,7 → M9`, the chain-3 / fourth-node hit.

The fixed-N/mirror link remains:
- English `N` is the 14th letter;
- mirroring N to M selects the blue M channel;
- the 14th M-channel digit is `9`;
- this yields the source state `M9`, independently selected by the target DLP.

The original paragraph's own double-SHA256/BSGS branch still reduces to `DR3HT`, which reverses to the stylized `TH3RD`, and its baby-step index `63 = Base36("1R")` mirrors to `R1), the endpoint of the old chain-3 suffix. These are clue-compatible source/table correspondences, not the missing transition function.

## 4. Important guardrail: do not call the cross-view 11-state overlay one proven rainbow chain

The source-derived state overlay

```
N8 → Q5 → X2 → L7 → H4 → K1 → J3 → M9 → B6 → O2 → R1
```

contains 11 distinct states and places M9 eighth. This happens to echo the fifth-sentence count `11` and second-sentence count `8`. However, it joins two different 3×7 views at `J3`: J3 is the endpoint P3 of one view but the predecessor P1 of M9 in the other.

In a standard rainbow table, reductions are position-specific (`R1`, `R2`, `R3`). The same state appearing at different columns does **not** automatically imply that both occurrences have the same continuation. Therefore the 11-state overlay is a useful source-state graph and count cross-check, but it is **not yet a demonstrated single rainbow chain**. It must not be used to claim that the hash/reduction transitions have been reconstructed.

## 5. Bounded direct-key controls

The direct SHA-256/double-SHA256 checks on the `MAINS` mirror string did not match the target. A bounded brainwallet control on the 11-state overlay (case/reversal variants, the two literal motif forms as prefixes/suffixes or inserted at natural state boundaries, SHA-256, double-SHA256, and Base36-integer interpretation) produced 264 scalar checks and no target-public-key match. A direct three-view P0 composite for chain 3, `H00XQ432942`, and its case/reversal variants also failed the direct SHA/double-SHA control.

These negative controls reject only the straightforward direct-brainwallet interpretations. They do not reject using the text signature or state graph to select a rainbow-table lookup/reconstruction.

## 6. Current conclusion

The original post now supplies two compact mirror signatures:
- sentence-ending initials `SNIAM → MAINS`;
- final-word lengths `7,3,2,3,7`, a palindrome matching the 7-node / 3-chain / 2-step geometry.

Its sentence counts `7,8,4,20,11` also line up, in order, with the chain width, target seed `N8`, target hit position `M9), 20-byte HASH160/O-block count, and DLP residue 11.

This is meaningful evidence that the announcement's sentence structure is deliberate data. It still leaves the decisive problem untouched: one consistent H and position-specific R1/R2/R3 construction must turn the target lookup into the actual 32-byte scalar. No 52-character compressed WIF has yet passed Base58Check and reproduced the published compressed public key and P2WPKH address.
