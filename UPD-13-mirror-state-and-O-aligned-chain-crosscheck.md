# 9vw04 — UPD 13: exact cross-check between the mirror states and the O-aligned colour channels

**Date:** 2026-12-10  
**Status:** Unsolved. This update establishes a strong structural correspondence between two extractions from the grid. It does not establish the hash/reduction functions or recover a valid WIF.

## 1. The key result

The earlier mirror extraction produces 21 five-character states, grouped into three rows of seven:

```
Chain 1:
9VW04  0UV32  1TU45  2ST20  6IS15  7GI83  5FG46

Chain 2:
8EF57  2DE63  6CD24  4AC61  6PA43  3NP12  4QN72

Chain 3:
0XQ43  0LX87  1HL58  5KH73  2JK51  1MJ36  6BM17
```

The user's O-alignment produces 20 complete O-started cycles, each with a four-digit tuple read from the special columns in the order O,M,N,G. Prepending the initial mirror token `9VW04` gives 21 items, which also partition naturally into three groups of seven:

```
Chain 1:
9VW04  1688  0893  2732  1344  9183  6087

Chain 2:
7695  5758  3894  1042  4715  3659  9534

Chain 3:
2942  2125  9486  0567  3685  1296  4355
```

The important result is not merely that both lists contain 21 items. **The final two nodes of each mirror-derived chain are tagged by one special letter, and the corresponding O-aligned tuples contain exactly the digits paired with that letter.**

## 2. Exact endpoint cross-check

| Mirror chain | Node 6 | Node 7 | Marker | O-blocks | Marker-channel digits | Matching O/M/N/G tuples |
|---|---|---|---|---|---|---|
| 1 | `7GI83` | `5FG46` | G (blue) | 4, 5 | `3, 7` | `9183, 6087` |
| 2 | `3NP12` | `4QN72` | N (lavender) | 11, 12 | `5, 3` | `3659, 9534` |
| 3 | `1MJ36` | `6BM17` | M (blue) | 18, 19 | `2, 3` | `1296, 4355` |

For each chain:
- The unique special letter G, N, or M is absent from that chain's first five mirror states.
- It appears in both the sixth and seventh states.
- In the source grid, the digit paired with that letter is not selected as one of the two middle letters in the mirror token. The O-aligned table restores that paired digit in its corresponding colour channel.
- The two restored digits are exactly the relevant digits in the two O-aligned tuples.

The colour-channel positions are:
- G is the fourth digit of each O/M/N/G tuple;
- N is the third digit;
- M is the second digit.

Thus the chain markers G, N, M are read in the reverse order of the O-aligned colour columns M, N, G. This is a concrete and useful connection to the author's mirror instruction.

## 3. Why the block numbers are not arbitrary

The O-started cycle is:

`O B M J K H L X Q N P A C D E F G I S T U V W Y Z R`

Its special columns are:

| Letter | Zero-based cycle position |
|---|---:|
| O | 0 |
| M | 2 |
| N | 9 |
| G | 16 |

The two letter positions selected by the mirror extraction move one position backwards on every successive O-cycle. This happens because each visual row has 25 pairs while the alphabet cycle has 26 pairs.

The two selected-letter tracks therefore cross the special columns at these cycle indices:

- G: O-blocks 4 and 5;
- N: O-blocks 11 and 12;
- M: O-blocks 18 and 19.

The three pairs of block indices begin at 4, 11, and 18: **each pair begins exactly seven cycles after the previous one**. These six intersections are precisely the final two states of the three seven-node mirror chains.

The corresponding cycle gaps between special columns, moving forward from O, are:

`O → M = 2; M → N = 7; N → G = 7; G → next O = 10.`

There are three distinct interval lengths: **2, 7, and 10**. These are grounded in the actual O-aligned alphabet and should be kept separate from the earlier flattened-stream vector `[11,2,21,28]`, whose uniqueness depended on an imposed maximum-gap-50 search model.

## 4. What this tells us about the rainbow-table diagram

This comparison supports a stronger interpretation than “21 happens to equal 3×7”:

1. The three groups of seven in the mirror extraction behave like the three chains shown in the author's diagram.
2. Each chain has its own colour-coded terminal marker: G, N, or M.
3. The O-aligned table independently supplies the digits associated with those terminal markers.
4. The marker order is mirrored: O-aligned channel order M,N,G; mirror-chain order G,N,M.
5. The same seven-cycle spacing that defines the chain boundaries is visible in the special-letter crossings.

A useful correction to UPD-12: the M/N/G channels are now better supported as **three chain-specific marker/data channels**, not automatically as the three reduction functions R1/R2/R3. The diagram has two different dimensions:
- three horizontal chains (potentially identified by G/N/M);
- three reduction stages R1/R2/R3 within each chain.

We should not confuse chain identity with reduction-stage identity. The three distinct cycle gaps 2,7,10 are possible candidates for the three jump/reduction types, but no transition has yet proved that assignment.

## 5. A cautious Base58 consequence

The paired marker digits are:

- G: `3,7` → decimal 37;
- N: `5,3` → decimal 53;
- M: `2,3` → decimal 23.

All three are valid zero-based indices in the Bitcoin Base58 alphabet:

| Chain marker | Decimal pair | Base58 index character |
|---|---:|---|
| G | 37 | `e` |
| N | 53 | `v` |
| M | 23 | `Q` |

In mirror-chain order G,N,M this gives `evQ`; in forward O-aligned channel order M,N,G it gives `Qve`.

This is interesting in light of the user's BINGO exchange: the author endorsed the idea that a decimal value can map to one Base58 character, and the values here produce lowercase characters even though the grid's letters are uppercase. The N-channel result 53 → `v` also reproduces one lowercase character in `9vw04`.

**But this three-character result is not yet a WIF fragment proven by the puzzle.** The fact that all three selected two-digit values fall between 0 and 57 is a useful check, not enough evidence to assert that this is the intended output. Do not insert `evQ` or `Qve` into a WIF template without an independently derived position/rule.

## 6. Quality assessment

This is stronger than a loose numerical coincidence because several independent-looking features line up simultaneously:
- both extractions produce 3×7 structures in the same order;
- each mirror chain's final two nodes contain the same unique special letter;
- the corresponding paired digits are recovered from the matching O-aligned colour stream;
- the six block positions form three consecutive pairs spaced by seven;
- the chain marker order is the reverse of the O-aligned channel order.

However, both extractions are derived from the same original grid. This is a cross-validation of the grid's geometry and the intended chain layout, **not an independent cryptographic validation**. In particular, we have not demonstrated:
- that a specific H function maps P0/P1/P2 to H1/H2/H3;
- that R1/R2/R3 map the hash nodes to the next candidate nodes;
- which hash the table is meant to look up (post-derived text hash or Bitcoin address/public-key hash);
- how a matching chain yields the required private scalar/WIF.

## 7. Next test

The most constrained next task is to reconstruct the rainbow-table operations using:
- the three chain rows of mirror states;
- G/N/M as chain identifiers and their two paired-digit values at the terminal nodes;
- the O stream as the common anchor/control channel;
- the three distinct O-cycle intervals 2, 7, and 10 as candidate reduction/jump lengths;
- the two competing target-hash branches raised in the author's reply to the other participant.

A candidate H/R rule must work consistently across all three chains. It is not enough to fit only the terminal pairs or one chain.

## Conclusion

**Assessment: a strong structural result, not a solved cryptographic chain.** The O-aligned table does more than repeat the same 3×7 count: it explains the special-letter markers at the end of each mirror chain and restores their associated digits. This is the best evidence so far that the early mirror extraction and the later O-aligned interpretation are two views of the same intended three-chain construction.

The actual final operation remains unknown. No valid WIF has been generated or verified.
