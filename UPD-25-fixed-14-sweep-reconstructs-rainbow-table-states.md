# 9vw04 — UPD 25: fixed-14 sweep reconstructs the six non-seed rainbow states

**Date:** 2026-12-10  
**Status:** New reproducible extraction and source-role correction. No WIF solution claimed.

## 1. The 14-character sweep

The author wrote: “Every Nth character has something to say … there could be a fixed interval skip cipher hidden in the sequence.” The literal letter N is the 14th letter of the English alphabet. Since the source alternates letter/digit pairs, a 14-character stride is a seven-pair stride.

Split the canonical 21×50 grid (UPD-23) into three consecutive seven-row bands: rows 1–7, 8–14, and 15–21. Each band has 350 characters = 175 pairs. For each start position s in {2,4,6,8,10,12,14} (1-based character position within a band), take the adjacent letter/digit pair ending at character s, then advance exactly 14 characters. Each phase yields 25 pairs per band.

## 2. Why each sample omits exactly one letter

Flatten a band into 175 pairs. Let n be the zero-based pair index, r=floor(n/25) the row within the band, and c=n mod 25 the pair column. The canonical letter order is ORDER[(c-r) mod 26]. Since n=25r+c, we have (c-r) ≡ n (mod 26). Thus the letter at flattened pair index n is ORDER[n mod 26].

Advancing 14 characters advances seven pairs, so the sampled letter advances by +7 positions in the 26-letter ORDER. Because gcd(7,26)=1, 25 samples contain 25 distinct letters and omit exactly one of the 26 letters. The seven possible starting offsets partition the 175 pairs of each band.

## 3. Seven phases and their missing-letter triples

| Start character | First pair, bands 1/2/3 | Missing letter, bands 1/2/3 |
|---:|---|---|
| 2 | T9 / C8 / H0 | C / H / Z |
| 4 | U3 / D6 / L5 | D / L / R |
| 6 | V8 / E3 / X2 | E / X / O |
| 8 | W2 / F1 / Q1 | F / Q / B |
| 10 | Y0 / G5 / N4 | G / N / M |
| 12 | Z5 / I2 / P8 | I / P / J |
| 14 | R4 / S7 / A3 | S / A / K |

The six triples from start positions 4–14 are exactly the six non-seed columns of the existing 3×7 table, in reverse column order:

| Start | Missing letters | Rainbow-table node | Pair recovered from the source row |
|---:|---|---|---|
| 14 | S / A / K | H1 | S3 / A0 / K5 |
| 12 | I / P / J | P1 | I9 / P2 / J3 |
| 10 | G / N / M | H2 | G3 / N0 / M9 |
| 8 | F / Q / B | P2 | F4 / Q5 / B6 |
| 6 | E / X / O | H3 | E6 / X5 / O2 |
| 4 | D / L / R | P3 | D2 / L1 / R1 |

To recover each two-character state, find the row in its seven-row band whose first character is the missing letter. Pair that first character with the digit at character 26 of the same row. This reproduces the exact state shown.

The role order reads:

    P0 → H1 → P1 → H2 → P2 → H3 → P3
          14    12    10     8     6     4

The start-10 phase is especially diagnostic. It begins at character 10 of the first row in each band. In the five-character mirror P0 tokens 9VW04, 8EF57, and 0XQ43, that source character is the central digit (0, 5, and 4). This phase omits G, N, and M, and the corresponding source-row digits restore G3, N0, M9 — exactly the special H2 column already identified by the O-aligned and mirror cross-checks.

## 4. Important P0 distinction — do not replace the old seed pairs

The start-2 phase begins with the adjacent source pairs T9, C8, and H0. These are the first pairs in rows 1, 8, and 15, and their digits happen to match the first digits of the five-character mirror P0 tokens (9, 8, 0). But the missing letters for this phase are C, H, and Z, not a column of the 3×7 rainbow table. Therefore these start pairs are phase-start/boundary data, not a demonstrated replacement for P0.

The existing P0 extraction remains the original 25-offset construction: take the first letter of each chain band's first row and pair it with that row's character-26 digit. This gives P0 values T0, C1, and H0. Combining these with the six independently re-derived columns gives the same established table:

    Chain 1: T0 S3 I9 G3 F4 E6 D2
    Chain 2: C1 A0 P2 N0 Q5 X5 L1
    Chain 3: H0 K5 J3 M9 B6 O2 R1

This corrects a tempting but premature interpretation of the start-2 pairs as new P0 states. T9/C8/H0 should remain recorded as phase-start anchors only.

## 5. Full start-10 sample (the H2 exclusion)

For reproducibility, the 25 sampled pairs at start character 10 are:

    Chain 1:
    Y0 K7 A4 S0 R7 L2 D8 U0 B1 Q8 F5 W0 J6 P0 I0 Z6 H3 C4 T5 O6 X1 E2 V3 M6 N9

    Chain 2:
    G5 Y3 K6 A2 S1 R6 L4 D8 U0 B3 Q7 F1 W3 J3 P8 I0 Z4 H4 C6 T5 O9 X8 E6 V5 M9

    Chain 3:
    N4 G2 Y7 K0 A0 S7 R5 L0 D2 U4 B9 Q3 F4 W8 J0 P7 I9 Z3 H0 C2 T8 O4 X0 E6 V2

No list contains the H2 state for its chain:
- chain 1 omits G3;
- chain 2 omits N0;
- chain 3 omits M9.

The omission is by letter for all 25 samples; the digit is restored from the row's character-26 cell. This directly links the 14-character skip to the three-chain H2 marker.

## 6. Cross-checks and limits

The fixed-14 extraction independently validates the six H/P columns of the 3×7 rainbow table. In particular:
- the H2 omission is G/N/M, matching the three chain-specific coloured markers;
- chain 3 H2 is M9, the cell selected by the existing target-HASH160 finite-field/BSGS hypothesis (x mod 3 = 2, x mod 7 = 3);
- the start-10 character is the centre digit of each mirror P0 token;
- the earlier O-aligned table restores the same digits for the special markers.

The BSGS arithmetic remains a hypothesis about the author's intended lookup target, modulus and generator. It is not a derivation of the Bitcoin private scalar.

A bounded Brian-to-brainwallet control was also run over the 525 literal letter-digit cells. It tested the cells in forward, reversed, lower-case and reversed-lower-case forms, with simple prefixes/suffixes from 9vw04, 9vw14, brain, Brian, and GemFinder, using SHA-256 and double-SHA-256 as brainwallet derivations. None produced the published compressed public key or HASH160. This rejects only those direct two-character brainwallet constructions; it does not rule out using the extracted states inside a rainbow lookup.

The old UPD-19 WIF-shaped string remains not a solution: its Base58Check checksum fails, and repairing its checksum yields a different compressed public key. The fixed-14 result reconstructs the table structure, but it does not yet supply the actual H/R reductions or the final WIF.

## 7. Separate arithmetic documentation correction

During this audit, UPD-16 was found to state G = 5^4995 mod p = 69,033,307. The exponent was a typo. The correct relation is:

    G = 5^4998 mod p = 69,033,307

because (p−1)/20,219 = 4,998. The corresponding target value T = h^4998 mod p = 60,167,832 and the BSGS match (giant step 115, baby step 81) are unchanged. UPD-16 was corrected accordingly.

## Conclusion

The new result is a reproducible extraction, not a key: a seven-pair / 14-character skip over each seven-row band yields 25-candidate sequences whose single omitted letter reconstructs every non-seed node of the existing 3×7 rainbow table. The phase starting at character 10 omits exactly G/N/M, restoring H2=G3/N0/M9. The original P0 values remain T0/C1/H0; the phase-2 adjacent pairs T9/C8/H0 are boundary anchors and must not be substituted.

The next missing piece is still one consistent set of H and R1/R2/R3 transformations that works through the reconstructed chains and yields a checksum-valid 52-character compressed WIF matching the published public key and address.

## 8. Reconsidering P0: the phase-2 start pairs are the natural chain seeds

The earlier note in §4 was too conservative in treating the phase-2 first pairs T9/C8/H0 as boundary data only. The seven 14-character phases naturally correspond to the seven columns of the 3×7 rainbow tableau:

- phase 2 supplies the **first sampled pair** in each seven-row band, hence the chain start P0;
- phases 14,12,10,8,6,4 recover the six remaining H/P nodes by their unique omitted-letter rows.

The resulting *alternate P0 interpretation* would be:

    Chain 1: T9 S3 I9 G3 F4 E6 D2
    Chain 2: C8 A0 P2 N0 Q5 X5 L1
    Chain 3: H0 K5 J3 M9 B6 O2 R1

This is identical to the earlier every-25 table in all 18 non-seed positions and in chain-3 P0; only chain-1 and chain-2 P0 digits differ (T0→T9 and C1→C8).

The corrected seeds have a direct independent mirror cross-check. The five-character mirror P0 states are:

    9VW04   8EF57   0XQ43

Their first digits are **9,8,0**, exactly the digit characters in the fixed-14 phase-2 start pairs:

    T9   C8   H0

The letters T/C/H are the first letters of the first rows of the three seven-row bands; the digits 9/8/0 are the leading digits of the independently mirror-derived P0 tokens. This makes T9/C8/H0 a much stronger P0 seed interpretation than T0/C1/H0, which came from pairing the first letter with character 26 of each first row in a separate every-25 view.

Thus the most clue-consistent role assignment from the fixed-14 sweep is:

    P0 → H1 → P1 → H2 → P2 → H3 → P3
    T9   S3   I9   G3   F4   E6   D2
    C8   A0   P2   N0   Q5   X5   L1
    H0   K5   J3   M9   B6   O2   R1

**Status correction:** keep the every-25 values T0/C1 as a separate extraction result, but do not use them as the preferred P0 seeds in the 14-step rainbow chain. The fixed-14 chain has all seven columns derived by one consistent phase system, and its P0 starts independently agree with the mirror P0 leading digits. This correction does not change the target hit M9/H2, its predecessor J3, or the text-derived endpoint R1.
## 9. P0 ambiguity control: the existing WIF-shaped construction favours T0/C1

The alternate seed interpretation in §8 changes only chain-1 and chain-2 P0:

- every-25 P0: T0 / C1 / H0;
- fixed-14 phase-start P0: T9 / C8 / H0.

A useful control is to apply the already recorded UPD-19 pair transform (Base36 integer +54, then two-character Base58 encoding) to both variants. The chain-1 first block is:

| P0 choice | Base36 value + 54 | Two-character Base58 block |
|---|---:|---|
| T0 | 1098 | Kw |
| T9 | 1107 | L6 |

With T0/C1/H0 and the UPD-19 reductions/mask, the candidate begins Kw and decodes to a 38-byte payload with mainnet version 0x80 and compression marker 0x01 (checksum and target public key still fail). With T9/C8/H0, the otherwise identical assembly begins L6 and decodes to version 0x81 and final marker 0x7b; it is not even structurally a compressed mainnet WIF.

This is **not proof** that T0/C1 are the intended seeds, because the +54 Base36→Base58 transform has not been author-confirmed and the resulting WIF-shaped candidate is invalid. It is, however, an important counterweight to the mirror-digit alignment that suggested T9/C8. The defensible position is:

- H1/P1/H2/P2/H3/P3 are robustly reconstructed by the fixed-14 omission phases;
- chain-3 P0=H0 is unchanged and remains the target chain;
- chain-1 and chain-2 P0 are ambiguous between the every-25 and fixed-14 start-pair readings;
- do not treat either pair set as a final key input until one complete H/R construction resolves the ambiguity.

### Arithmetic correction to §9

The displayed **Base36 value +54** figures above are corrected: standard Base36 gives `T0 = 1044` and `T9 = 1053`, so the values after adding 54 are **1098** and **1107**, respectively. Their fixed-width Base58 encodings are still `Kw` and `L6`. This was a documentation arithmetic error only; it does not change either assembled string or the previously reported decoded payload checks.
