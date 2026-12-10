# 9vw04 — UPD 17: HASH160 selects the M9/H2 cell and points to the repeated N8 fragment

**Date:** 2026-12-10
**Status:** Unsolved. This records two cross-checks for the UPD-16 finite-field candidate. Neither establishes the final private key.

## 1. Corrected BSGS arithmetic

The candidate from UPD-16 is p = 9vw14 in Base58 = 101,054,563 (prime), g = 5 (a primitive root), and h = HASH160 mod p = 100,106,468.

The exact logarithm is x = 14,998,805 modulo 101,054,562, verified by 5^14,998,805 mod 101,054,563 = 100,106,468.

Correction carried into UPD-16: (p−1)/20,219 = 4998. The earlier draft's 4995 was a transcription/arithmetic typo; the previously shown subgroup values correspond to 4998.

## 2. The exponent selects the special M9 cell in the 3×7 every-25th table

The exponent residues include x mod 3 = 2, x mod 7 = 3, and x mod 21 = 17.

Using zero-based row/column coordinates for the 3×7 table, row 2 is the third chain and column 3 is the fourth node. Flat index 17 is the 18th item.

The exact every-25th-character table is:

    T0 S3 I9 G3 F4 E6 D2
    C1 A0 P2 N0 Q5 X5 L1
    H0 K5 J3 M9 B6 O2 R1

The selected cell is M9 (third chain, fourth node). This is not an arbitrary cell: the fourth column is the special-letter channel across all three chains: G3, N0, M9.

Under the Stanford-style alternating roles P0, H1, P1, H2, P2, H3, P3, the fourth node is H2. Its preceding P1 candidate is J3 in the third chain:

    H0 → K5 → J3 → M9 → B6 → O2 → R1

This is the kind of position a rainbow-table lookup would identify: a matching H-column node, then the preceding P-column candidate. It is clue-consistent, not proof that the table's H/R functions have been reconstructed.

## 3. The same coordinate in the mirror 5-character extraction

At third chain / fourth node, the mirror-derived 5-character table has 5KH73. Its preceding P1 node is 1HL58.

So both independent 3×7 readings identify a same-coordinate H2 node: every-25th pair table M9 with predecessor J3; mirror 5-character table 5KH73 with predecessor 1HL58.

This is a useful cross-check of the row/column selection. It does not yet tell us how J3 and 1HL58 combine, or which one is the actual rainbow-table preimage.

## 4. The reduced HASH160 also ends in the repeated N8 fragment

The finite-field target h = 100,106,468 is 1NLMN8 in Base36. Its low-order two Base36 digits are h mod 36² = 836 = N8.

The original grid contains the repeated six-pair fragment N8P1A9C4D2E7. It appears at pair-stream positions 121 and 407. The starts are separated by 286 pairs = 572 characters = 11 × 52.

Thus the low two Base36 digits of the reduced P2WPKH HASH160 identify the exact two-character prefix of a fragment that occurs twice in the source grid. This is a second, separate link between the P2WPKH target and the repeated-source clue.

Caution: 36² is a natural modulus because the puzzle's letter-digit pairs are Base36 symbols, but the author has not confirmed that this is the intended reduction. Treat the N8 match as supporting evidence, not proof.

## 5. What follows, and what remains missing

The most economical working chain now looks like this:

1. BINGO's one-symbol zero interpretation gives the legal Base58 token 9vw14.
2. Interpreting it as a Base58 integer supplies candidate prime modulus p.
3. The five colour categories suggest candidate generator g = 5.
4. Reducing the known P2WPKH HASH160 modulo p and solving the finite-field DLP gives x = 14,998,805.
5. The residues of x select the third chain / fourth node, M9 = H2.
6. The preceding node is J3; the parallel mirror extraction gives 1HL58 as the corresponding P1 state.
7. Separately, the reduced hash's Base36 suffix N8 points to the duplicated source fragment.

This is more coherent than pasting the extracted pairs into a WIF. It connects the Base58-zero hint, five colours, P2WPKH HASH160, Shanks/BSGS, three chains, seven nodes, the special G/N/M column, the mirror table, and the repeated N8 fragment.

Still unsolved:
- No common H/R1/R2/R3 transition rule has been derived for the three displayed chains.
- No proof shows whether J3, 1HL58, or the N8 fragment is the preimage/seed for the next stage.
- Directly treating x as a secp256k1 private scalar fails the published public-key check.
- No candidate has passed WIF Base58Check, the compressed marker, public-key derivation, and address verification.

The next step is a narrow reconstruction of the transition from the selected H2 node M9 / 5KH73 back to its P1 state and then through the remaining clue-derived reduction. Do not treat the finite-field exponent itself as the WIF.