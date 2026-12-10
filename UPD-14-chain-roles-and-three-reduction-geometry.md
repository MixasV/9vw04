# 9vw04 — UPD 14: chain roles, three reduction stages, and the 2 / 7 / 7 geometry

**Date:** 2026-12-10  
**Status:** Unsolved. This update refines the combined 3×7 model and records direct cryptographic tests that did not validate the proposed transitions.

## 1. The O-aligned 3×7 table with correct alternating roles

The O-aligned extraction contains 20 four-digit tuples in O/M/N/G order. Prepending the initial mirror token `9VW04` gives 21 ordered items and the following 3×7 arrangement:

| Role | Chain 1 | Chain 2 | Chain 3 |
|---|---|---|---|
| P0 | `9VW04` | `7695` | `2942` |
| H1 | `1688` | `5758` | `2125` |
| P1 | `0893` | `3894` | `9486` |
| H2 | `2732` | `1042` | `0567` |
| P2 | `1344` | `4715` | `3685` |
| H3 | `9183` | `3659` | `1296` |
| P3 | `6087` | `9534` | `4355` |

This alternation is the one shown in the Stanford diagram:

`P0 → H1 → P1 → H2 → P2 → H3 → P3`.

It is a structural assignment. We have not proved that H1/H2/H3 are cryptographic hashes of the preceding P states or that P1/P2/P3 are the outputs of the corresponding reductions.

## 2. The old mirror table and new O-aligned table share the same chain boundaries

The old mirror extraction gives:

```
Chain 1: 9VW04 0UV32 1TU45 2ST20 6IS15 7GI83 5FG46
Chain 2: 8EF57 2DE63 6CD24 4AC61 6PA43 3NP12 4QN72
Chain 3: 0XQ43 0LX87 1HL58 5KH73 2JK51 1MJ36 6BM17
```

The last two nodes of each mirror chain contain the same special colour letter:
- Chain 1: G in `7GI83` and `5FG46`.
- Chain 2: N in `3NP12` and `4QN72`.
- Chain 3: M in `1MJ36` and `6BM17`.

The O-aligned table restores the digits paired with those marker letters at the corresponding final H3/P3 positions:

| Chain | Marker | H3 marker digit | P3 marker digit | Combined decimal value | Base58 digit |
|---|---|---:|---:|---:|---|
| 1 | G | 3 | 7 | 37 | `e` |
| 2 | N | 5 | 3 | 53 | `v` |
| 3 | M | 2 | 3 | 23 | `Q` |

The conversion in the last column uses the zero-based Bitcoin Base58 alphabet. The three values are all below 58.

The marker sequence G→N→M in the mirror chains is the reverse of the O-aligned colour-channel order M→N→G. This is consistent with the mirror instruction. The Base58 characters `e,v,Q` are an arithmetic consequence of the digit pairs, but they are **not yet validated WIF characters**.

## 3. The four special columns define three internal intervals and one wrap interval

In the O-started custom alphabet:

`OBMJKHLXQNPACDEFGISTUVWYZR`

the special letters occupy:

| Letter | Zero-based position |
|---|---:|
| O (grey anchor) | 0 |
| M (blue) | 2 |
| N (lavender) | 9 |
| G (blue) | 16 |
| Next O | 26 |

The forward intervals are:

`O → M = 2; M → N = 7; N → G = 7; G → next O = 10.`

This matters for interpreting the diagram's three reductions:
- There are **three internal transitions** after the O anchor: 2, 7, and 7.
- The final 10 is the wrap/return interval from G to the next O, not a fourth reduction.
- M, N, and G provide three distinct colour-coded digit channels; their positions are 2, 9, and 16 relative to O.

A candidate mapping is therefore:
- `R1`: move from O to M (2 positions);
- `R2`: move from M to N (7 positions);
- `R3`: move from N to G (7 positions);
- then close the cycle with the 10-position G→O interval.

This gives a clue-based geometric interpretation of three reductions. It does **not** yet specify how a hash value is converted into the next table candidate.

## 4. How this may connect to the repeated jump vector

Under the previously documented forward search model (cell-type-aware path with each gap ≤50 characters), the only jump vector found twice for `9VW04` is:

`[11, 2, 21, 28]`.

The first 11 is the initial displacement from 9 to V. The remaining three gaps are 2, 21, and 28, and:

- `2` is the O→M interval;
- `21 = 3×7`, using the three-chain count and the seven-node chain width;
- `28 = 4×7`, using the four special O/M/N/G columns and the seven-node width.

Also:

`2 + 21 + 28 = 51 = 52 − 1`.

This is a plausible cross-scale connection between the repeated path, the 3×7 table, and the four special columns. It is not proof that the rainbow reductions are literally the skip distances 2,21,28: the repeated-vector result depends on the earlier maximum-gap-50 search model, and the factors 3 and 4 are structural counts, not a derived hash-to-candidate formula.

## 5. Direct transition tests: no simple H rule has been recovered

The O-aligned chain has explicit candidate H→P pairs:

| Reduction stage | Chain 1 | Chain 2 | Chain 3 |
|---|---|---|---|
| R1 | `1688 → 0893` | `5758 → 3894` | `2125 → 9486` |
| R2 | `2732 → 1344` | `1042 → 4715` | `0567 → 3685` |
| R3 | `9183 → 6087` | `3659 → 9534` | `1296 → 4355` |

The following simple direct interpretations were tested against the nine H nodes:
- SHA-256, double-SHA-256, SHA-1, MD5, SHA3-256, BLAKE2, and Bitcoin HASH160;
- literal, lowercase, reversed, decimal, and Base36 input forms of the preceding P values;
- `9vw04` as a prefix/suffix and the O/M/N/G digit streams as simple salt strings;
- common digest projections to four decimal digits, hexadecimal digits, Base36 and Base58 prefixes/suffixes, and modular values.

No one common rule reproduced the nine proposed H nodes.

This rejects only these direct hash encodings. It does not reject a reduction/lookup procedure that first maps the source material into a different candidate representation.

## 6. Direct WIF-encoding checks also remain negative

Two direct encodings from the O-aligned data were checked:

1. Concatenating the 20 O/M/N/G tuples as 80 hexadecimal digits and testing 76-digit WIF-length windows. One window begins with version byte `0x80`, but its compression marker is `0x68`, not `0x01`; checksum and public-key checks fail. The other natural channel orders and reversals also produced no valid compressed WIF.
2. Converting the paired digits associated with each of the 21 mirror-selected letter pairs into fixed-width two-character Base58 values, then filling the inferred 52-character mask. Natural row, reverse, chain-reversal, column and snake orders, with the single zero in the motif replaced by decimal digits 1–9, produced no valid compressed WIF.

These negative results argue against directly concatenating the current extracted values into the final WIF.

## 7. Current quality assessment

**Strong structural result:**
- both extractions produce 3×7 arrangements;
- the O-aligned table can be read in the P/H alternating pattern from the Stanford diagram;
- the old mirror table's final two nodes in each chain carry G/N/M markers;
- O-aligned channels restore the corresponding marker digits at exactly those endpoints;
- the M/N/G channel order reverses to G/N/M in the mirror table;
- the four special column positions give three internal intervals 2,7,7 and a 10-position wrap.

**Still missing:**
- a single H function that maps P0/P1/P2 to H1/H2/H3;
- the actual lookup/reduction rule that maps each H node to the next P node;
- which hash is the rainbow-table target (post-derived text hash or the Bitcoin address/public-key hash raised in the author's reply);
- the final private scalar and WIF.

## Conclusion

The 3×7 correspondence is more than a bare count: the O-aligned streams restore the special digits at the final two states of all three mirror chains, and the marker order reverses exactly as the mirror clue suggests. The new geometric reading makes the three internal skip intervals 2,7,7, with 10 as the cycle wrap. The repeated-path vector 11,2,21,28 can be related to these dimensions as 11 plus 2,3×7,4×7, but that relationship remains a working interpretation.

No cryptographic transition has yet been validated, and no WIF has been recovered.
