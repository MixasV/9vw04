# 9vw04 — UPD 30: exact five-state overlap between the two 3×7 table views

**Date:** 2026-12-10  
**Status:** New cross-view structural result. It does not establish the H/R functions or recover a WIF.

## 1. The two source-derived 3×7 tables

Old every-25 table (UPD-25):

    Chain 1: T0 S3 I9 G3 F4 E6 D2
    Chain 2: C1 A0 P2 N0 Q5 X5 L1
    Chain 3: H0 K5 J3 M9 B6 O2 R1

New mask-transpose table (UPD-24 §17):

    Chain 1: G1 F2 E6 D3 C5 A9 P2
    Chain 2: N8 Q5 X2 L7 H4 K1 J3
    Chain 3: M9 B1 O5 R7 Z8 Y2 W6

Both are built from the same canonical grid but use different, clue-selected views: the old table uses the every-25/mirror extraction; the new table uses transpose columns 7,32,57, custom-ORDER mirroring and the 0→1 single-symbol mapping.

## 2. Exact intersection

The intersection of the two 21-state sets contains exactly five distinct letter-digit pairs:

    E6, P2, Q5, J3, M9

No other state occurs in both 3×7 tables. Their chain coordinates and provisional roles are:

| Shared state | Old table coordinate/role | New table coordinate/role |
|---|---|---|
| E6 | Chain 1, node 6 = H3 | Chain 1, node 3 = P1 |
| P2 | Chain 2, node 3 = P1 | Chain 1, node 7 = P3 |
| Q5 | Chain 2, node 5 = P2 | Chain 2, node 2 = H1 |
| J3 | Chain 3, node 3 = P1 | Chain 2, node 7 = P3 |
| M9 | Chain 3, node 4 = H2 | Chain 3, node 1 = P0 |

These are exact pair-string intersections, not approximate numeric matches.

## 3. The important connected path

The last two shared states give a particularly specific bridge:

    New chain 2: ... → J3 (P3 endpoint)
                         │ same state
    Old chain 3:         J3 (P1) → M9 (H2) → B6 (P2) → O2 (H3) → R1 (P3)
                                                       
Three independent source observations meet here:

1. The new mask-derived table ends chain 2 at J3.
2. The old every-25 table places J3 immediately before M9 in chain 3.
3. The original post's token positions 41–48 select row 14, columns 41–48 = O2 B6 M9 J3; reversing intact pair order gives J3 M9 B6 O2, exactly the old chain-3 segment P1→H2→P2→H3 (UPD-24 §15).

The target HASH160's finite-field/BSGS hypothesis selects M9/H2. The paragraph-hash branch's mirrored BSGS baby index gives R1, the old chain-3 P3 endpoint (UPD-27). Thus the overlap network supplies a plausible table path from an independently derived endpoint J3 through the target hit M9 toward R1.

## 4. What the five overlaps may mean

The five shared states are consistent with a collision network between two different rainbow-table views rather than two unrelated extractions. Some equal states occur at different chain positions and even in different provisional P/H roles, which is possible when a rainbow table reuses a short candidate/hash-state representation and position-specific reductions.

The overlap count of five is numerically equal to the five visible colour classes, but that count alone is not proof of a colour assignment. The stronger evidence is the ordered J3→M9 bridge, which is independently reproduced by the mirrored row-14 text window and the HASH160 lookup coordinate.

## 5. What this does not establish

- It does not prove that the provisional P/H labels are the author's exact labels.
- It does not define H, R1, R2 or R3.
- It does not prove that J3 is a cryptographic predecessor of M9; it proves that the same pair appears as the endpoint of one extracted view and the predecessor of the other, while the row-14 mirror window reproduces that ordered edge.
- It does not generate a private scalar or valid WIF.

## Conclusion

The old and new 3×7 extractions intersect in exactly five states: E6, P2, Q5, J3 and M9. The most useful overlap is new-chain-2 endpoint J3 → old-chain-3 P1 J3 → H2 M9. The source-text mirror window reproduces J3→M9 uniquely, the target HASH160 lookup selects M9, and the text-hash BSGS branch identifies the old chain-3 endpoint R1. This is the strongest current cross-view route through the rainbow-table model. The actual H/R reconstruction and final WIF remain unsolved.
## 6. Exhaustive uniqueness scan for the row-14 mirror segment

A complete exact-match control was run over the canonical grid:

- all 21 source rows;
- every possible four-pair window in each row (22 windows per row, 462 total);
- both direct and reversed pair-order readings;
- all four-pair contiguous segments in each of the six old/new 3×7 chains.

Result:

- **0** forward-order matches;
- **exactly 1** mirror-order match;
- the unique match is row 14, character columns 41–48: O2 B6 M9 J3;
- reversing pair order gives J3 M9 B6 O2, exactly old chain 3 nodes P1→H2→P2→H3.

So the phrase-to-grid mapping is not merely one visually appealing window selected after the fact. Among all 462 possible same-row windows of the same length, only this one reproduces a four-node chain segment, and it does so only under the explicitly hinted mirror operation. The scan is finite and reproducible; it does not prove the actual hash/reduction formula, but it materially strengthens the source-text-to-chain alignment.

## 7. Reverse-lookup interpretation at the state-table level

The independently derived endpoints and lookup node now form a complete suffix check:

    target HASH160 → finite-field DLP residues → H2 = M9
    source-grid suffix after H2:       P2 = B6 → H3 = O2 → P3 = R1
    paragraph-hash BSGS baby index:   63 (Base36 1R) → mirror → R1

The grid therefore extends the target hit M9 forward to R1, and the paragraph-hash branch independently supplies that same endpoint. This is the reverse rainbow-lookup pattern at the **table-state** level: find the target at an internal H node, walk the remaining reductions/hashes to a stored endpoint, then regenerate the chain from its start. The H/R functions are still not derived, and the pair-state chain does not by itself reveal the 32-byte private scalar.
## 8. The merged 11-state path N8 → R1

UPD-24 §17 gives the mask-derived second chain:

    N8 → Q5 → X2 → L7 → H4 → K1 → J3

The old every-25 table gives the third-chain suffix:

    J3 → M9 → B6 → O2 → R1

Joining at the shared state J3 produces one 11-state merged path:

    N8 → Q5 → X2 → L7 → H4 → K1 → J3 → M9 → B6 → O2 → R1

The custom ORDER indices of its letters are:

    N  Q  X  L  H  K  J  M  B  O  R
    16 15 14 13 12 11 10  9  8  7  6

They form an exact uninterrupted descending run from ORDER index 16 down to 6. This is not a guessed Caesar shift; it is the literal custom alphabet order across the two source-derived chain fragments.

Three separate finite-field/BSGS outputs now land on this path:

1. Target reduced HASH160 modulo 36²: 100,106,468 mod 1,296 = 836 = Base36 `N8`, the start of the mask-derived chain 2.
2. Target DLP small residues: x mod 3 = 2 and x mod 7 = 3 select chain 3 / node 4 = `M9`, the eighth state in the merged path.
3. Target DLP x mod 17 = 11 equals the number of states in the complete merged path.

The original paragraph hash supplies the endpoint independently. Its BSGS baby index is 63 = Base36 `1R`; the mirror instruction reverses that to `R1`, exactly the final state of the old chain-3 suffix.

Thus the proposed lookup/reconstruction relation is:

    target HASH160
      ├─ mod 36² → N8 (start)
      ├─ DLP mod 3×7 → M9 (internal hit, state 8 of 11)
      └─ DLP mod 17 → 11 (path length)

    paragraph SHA256d
      └─ BSGS baby index 63 → Base36 1R → mirror R1 (endpoint)

The 11-state path joins a seven-state source chain to the suffix of another seven-state chain at their shared J3 node. In rainbow-table terms, this is a plausible chain merge/collision: one chain reaches J3, then follows the same tail J3→M9→B6→O2→R1. The target hash lands at M9 within that shared tail, while the paragraph-hash branch identifies its endpoint R1.

**Important limit:** all these facts identify source states and a coherent table path. They do not prove the actual hash H or reductions R1/R2/R3, nor that the tentative modulus/generator are author-intended. A valid WIF still requires a reproducible 32-byte scalar and full Base58Check/public-key/address validation.