# 9vw04 — UPD 41: numeric cross-view audit and the three candidate rainbow targets

**Date:** 2026-12-11  
**Status:** Bounded cross-view tests. No reduction formula or WIF recovered.

## 1. Compare the N=25 phase-1 pairs with the three mirror digits

For each of the 21 physical rows, keep the two source-derived views separate:

- N=25 phase 1 selects the row's first letter and the digit in character position 26. Call that digit d13 (the digit of pair 13).
- The five-character mirror state is `d1 A B d5 d7`, where the three digits come from pair positions 1, 5 and 7.

Across the 21 rows, the four-digit numeric packet is therefore:

`(d1, d5, d7, d13)`

The exact row-aligned values are:

```
9040 0323 1459 2203 6154 7836 5462
8571 2630 6242 4610 6435 3125 4721
0430 0875 1583 5739 2516 1362 6171
```

The first three digits reproduce the already-known mirror payloads; the fourth is the additional N=25 sample. The data are genuinely aligned row-by-row, but no direct digit rule is apparent.

## 2. Bounded digit-rule checks

The following simple checks were run across all 21 source rows:

- d13 equals one of d1/d5/d7 in only 5 of 21 rows (by channel: 1, 4, 0 matches).
- No exact affine rule of the form `d13 = a·d1 + b·d5 + c·d7 + d·row + e (mod 10)` fits all 21 rows when the coefficients range over 0–9 and `row` is the row index within its seven-row band.
- Comparing the three digits across the nine H→P transitions, no output digit channel is any input digit channel plus a fixed offset modulo 10, consistently across the three chains. Adding d13 as a fourth input channel does not produce such a component-wise rule either.
- A bounded search over a common channel choice, cyclic within-chain position shift and chain permutation found no compelling exact alignment between the d13 stream and one mirror digit stream.

These checks reject only straightforward digit equality, permutation and affine-offset models. They do not reject a reduction that uses the full state, a hash, a source-text selector or multiple digits jointly.

## 3. The letter channels are not independent numeric evidence

For every one of the 21 rows, let L be the letter selected by N=25 phase 1 (the row's first letter), and let A,B be the two letters in the five-character mirror state.

In the custom order

`TUVWYZROBMJKHLXQNPACDEFGIS`

the same exact relationship holds in all 21 rows:

`A = L + 2 (mod 26)`  
`B = L + 3 (mod 26)`

For example, row 1 gives L=T and mirror letters V,W; row 2 gives L=S and U,V. This is a source-grid identity caused by the fixed alphabet progression. It explains why the letter portions of the two views line up, but it is not an independent H/R result.

**Practical consequence:** when looking for the missing rule, the numeric channels deserve more attention than further Caesar/Atbash manipulations of the letter labels. Those letter shifts are already consequences of the grid's construction.

## 4. Recheck the author's December 9 question about the rainbow lookup target

The archived December 9 exchange asks whether the lookup should use a hash of the post text, the address, or the public-key hash. The author does not name which one. This is useful because it explicitly identifies three competing target candidates, but it does not confirm any particular hash normalization.

Under the already-documented *tentative* finite-field model `p=101,054,563, g=5`, the two clue-connected candidates reproduce the same chain coordinate:

| Candidate | Reduction / DLP result | Residues (mod 3, mod 7) | Provisional table cell |
|---|---:|---:|---|
| Target public-key HASH160 | x = 14,998,805 | (2,3) | Chain 3, H2 = M9 |
| Exact first announcement paragraph, whitespace removed, SHA256d | x = 28,222,442 | (2,3) | Chain 3, H2 = M9 |
| Bech32 address string as ASCII, SHA256d | x = 61,778,712 | (0,2) | Chain 1, P1 |

This repeats the target/text convergence already recorded in UPD-26 and adds a bounded address-string comparison. Within this candidate model, the first two select the same H2 node, while hashing the visible address string does not.

Important limitations:
- The modulus and generator are still hypotheses, not confirmed by the author.
- The announcement-text match uses only the first 50-token paragraph with all whitespace removed. Adding the proof-of-funds line or the address was already shown in UPD-26 to break the three-residue match.
- "Address" could mean an address-related hash rather than SHA256d of the displayed Bech32 string. This one normalization does not exhaust that possibility.

So the text/HASH160 convergence remains a useful cross-check, not proof that the finite-field model is intended.

## 5. What this changes

The source-grounded part of the 3×7 extraction is now fairly stable:

1. N=25 phase 1 is preferred by the independent 14-step reconstruction (UPD-40).
2. The letter labels in that view are determined by the same custom cycle as the mirror states.
3. The genuinely additional information is in the numeric digits: three digits per mirror state plus the N=25 digit at pair 13.
4. Simple digit-level mappings do not explain the H→P transitions.
5. The strongest existing candidate lookup cross-check remains the source-paragraph SHA256d and target public-key HASH160 both landing at M9/H2 under the tentative p/g calculation. The address-string SHA256d branch does not.

The next useful test should be source-defined and narrow: determine whether the three N-ending-word clusters (9–11, 29/31, 45/48) select or transform the four-digit row packets in one consistent way across all three chains. Do not fit a new affine map or change p/g to force a match.

No WIF candidate has been validated.
