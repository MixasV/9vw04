# 9vw04 — UPD 23: canonical O-preserving grid and exact O-aligned stream

**Date:** 2026-12-10  
**Status:** Source-data correction / canonical transcription. No new key claim.

This note records the user's corrected source table, preserving uppercase letter **O** separately from the digit **0**, and the corresponding O-started resegmentation.

## 1. Canonical 21×50 source table

The following 21 lines are each exactly 50 characters. Each row is 25 alternating letter/digit pairs. In this transcription:
- letter O is written as `O`;
- numeric zero is written as `0`;
- the two are never normalised to the same character.

```
T9U3V8W2Y0Z5R4O1B9M6J2K7H0L3X1Q5N8P7A4C9D3E6F2G8I7
S0T4U5V9W3Y6Z2R7O0B4M8J1K3H6L2X0Q4N9P1A5C7D8E2F6G3
I1S9T7U0V4W8Y5Z3R6O2B1M7J9K4H0L5X2Q8N3P6A1C4D7E9F5
G2I8S3T6U2V7W0Y4Z9R5O1B0M3J6K8H2L1X7Q9N4P0A2C5D3E8
F6G4I0S7T1U9V5W2Y8Z6R3O9B4M1J7K0H3L6X5Q2N8P1A9C4D2
E7F0G3I6S8T5U3V0W4Y7Z2R1O6B5M0J2K9H7L3X1Q4N8P6A3C1
D5E2F9G7I4S0T6U8V3W5Y1Z9R2O7B4M6J3K1H8L0X2Q5N9P7A4
C8D6E3F1G5I2S7T0U4V9W6Y3Z1R8O5B2M7J0K6H3L9X4Q1N5P8
A2C7D4E0F6G8I3S1T5U2V7W9Y0Z4R6O3B1M8J5K2H7L4X0Q3N9
P6A1C5D8E2F7G4I9S6T3U0V5W2Y8Z7R4O1B3M0J6K9H2L5X1Q7
N4P0A8C3D6E5F1G2I7S9T8U4V0W3Y5Z2R6O4B1M7J3K0H5L2X9
Q6N1P8A2C4D7E3F9G5I0S6T1U5V2W8Y7Z4R0O3B9M6J2K1H4L7
X3Q0N5P8A1C6D2E4F7G9I3S8T5U0V2W6Y1Z4R7O9B3M5J0K2H6
L4X8Q1N3P7A5C2D9E6F0G4I7S1T3U8V5W2Y6Z0R4O2B6M9J3K7
H0L5X2Q1N4P8A3C6D5E9F7G2I0S4T8U1V3W5Y7Z9R6O2B4M1J5
K0H3L6X4Q8N2P7A0C3D6E2F9G5I1S7T4U8V0W2Y6Z3R5O9B2M4
J1K7H3L0X5Q6N8P1A9C4D2E7F3G6I0S5T1U4V8W2Y7Z6R3O0B9
M5J2K1H4L7X0Q3N6P8A2C1D5E9F4G7I3S6T0U2V5W8Y1Z4R7O3
B2M6J0K9H5L3X1Q4N8P7A0C2D6E3F1G5I9S4T7U5V2W0Y6Z3R8
O1B4M2J7K3H0L6X5Q1N9P8A3C2D5E7F4G6I0S3T8U1V7W2Y5Z9
R6O4B0M3J1K2H7L4X0Q6N5P8A1C9D3E6F2G5I7S4T0U3V2W8Y6
```

## 2. Structural validation of the canonical table

The table gives:
- 21 rows × 50 characters = 1,050 characters;
- 525 letter-digit pairs;
- 20 letter-O cells (written O);
- 52 digit-zero cells (written 0);
- zero mismatches against the letter rule `ORDER[(column − row) mod 26]`, where `ORDER = TUVWYZROBMJKHLXQNPACDEFGIS`.

Thus the corrected display clarifies the glyph distinction but does not alter the underlying digit payload used by the earlier grid analysis.

## 3. Exact O-aligned resegmentation

The following is not a new reading order that drops or changes cells. It is the same flattened source stream cut at each occurrence of letter O. The leading 14-character prefix precedes the first O; each following full block starts at O and spans 26 letter-digit pairs (52 characters), with a final 24-pair tail.

```
T9U3V8W2Y0Z5R4
O1B9M6J2K7H0L3X1Q5N8P7A4C9D3E6F2G8I7S0T4U5V9W3Y6Z2R7
O0B4M8J1K3H6L2X0Q4N9P1A5C7D8E2F6G3I1S9T7U0V4W8Y5Z3R6
O2B1M7J9K4H0L5X2Q8N3P6A1C4D7E9F5G2I8S3T6U2V7W0Y4Z9R5
O1B0M3J6K8H2L1X7Q9N4P0A2C5D3E8F6G4I0S7T1U9V5W2Y8Z6R3
O9B4M1J7K0H3L6X5Q2N8P1A9C4D2E7F0G3I6S8T5U3V0W4Y7Z2R1
O6B5M0J2K9H7L3X1Q4N8P6A3C1D5E2F9G7I4S0T6U8V3W5Y1Z9R2
O7B4M6J3K1H8L0X2Q5N9P7A4C8D6E3F1G5I2S7T0U4V9W6Y3Z1R8
O5B2M7J0K6H3L9X4Q1N5P8A2C7D4E0F6G8I3S1T5U2V7W9Y0Z4R6
O3B1M8J5K2H7L4X0Q3N9P6A1C5D8E2F7G4I9S6T3U0V5W2Y8Z7R4
O1B3M0J6K9H2L5X1Q7N4P0A8C3D6E5F1G2I7S9T8U4V0W3Y5Z2R6
O4B1M7J3K0H5L2X9Q6N1P8A2C4D7E3F9G5I0S6T1U5V2W8Y7Z4R0
O3B9M6J2K1H4L7X3Q0N5P8A1C6D2E4F7G9I3S8T5U0V2W6Y1Z4R7
O9B3M5J0K2H6L4X8Q1N3P7A5C2D9E6F0G4I7S1T3U8V5W2Y6Z0R4
O2B6M9J3K7H0L5X2Q1N4P8A3C6D5E9F7G2I0S4T8U1V3W5Y7Z9R6
O2B4M1J5K0H3L6X4Q8N2P7A0C3D6E2F9G5I1S7T4U8V0W2Y6Z3R5
O9B2M4J1K7H3L0X5Q6N8P1A9C4D2E7F3G6I0S5T1U4V8W2Y7Z6R3
O0B9M5J2K1H4L7X0Q3N6P8A2C1D5E9F4G7I3S6T0U2V5W8Y1Z4R7
O3B2M6J0K9H5L3X1Q4N8P7A0C2D6E3F1G5I9S4T7U5V2W0Y6Z3R8
O1B4M2J7K3H0L6X5Q1N9P8A3C2D5E7F4G6I0S3T8U1V7W2Y5Z9R6
O4B0M3J1K2H7L4X0Q6N5P8A1C9D3E6F2G5I7S4T0U3V2W8Y6
```

Length check:
- prefix: 14 characters = 7 pairs;
- 19 complete O-started blocks: 19 × 52 = 988 characters;
- final O-started tail: 48 characters = 24 pairs;
- total: 14 + 988 + 48 = 1,050 characters.

Concatenating the prefix and all 20 O-started lines reproduces the 21×50 source table **byte-for-byte**.

## 4. Special O/M/N/G channels (cross-check against UPD-12/13)

In an O-started 26-letter cycle, the fixed positions are:
- O at pair position 0;
- M at position 2;
- N at position 9;
- G at position 16.

Reading the paired digit in O,M,N,G order from each of the 20 O-started blocks gives:

```
1688 0893 2732 1344 9183 6087 7695
5758 3894 1042 4715 3659 9534 2942
2125 9486 0567 3685 1296 4355
```

The three coloured digit channels are:
- M (blue): `68731067807659145623`
- N (lavender): `89348895941534286895`
- G (blue): `83243758425942567565`

The grey O channel is:
- O: `10219675314392290314`

These values reproduce the existing UPD-12/13 O-aligned extraction. The new contribution here is the complete, O-preserving raw stream and proof that the supplied resegmentation is an exact partition of it.

## 5. Mirror 3×7 extraction remains unchanged

Applying the mirror pair positions 1,3,4,5,7 (one-based) to the corrected source rows produces the same 21 states:

```
9VW04 0UV32 1TU45 2ST20 6IS15 7GI83 5FG46
8EF57 2DE63 6CD24 4AC61 6PA43 3NP12 4QN72
0XQ43 0LX87 1HL58 5KH73 2JK51 1MJ36 6BM17
```

The preservation of O as a letter does not change this extraction.

## 6. Important handling rule going forward

Keep two distinct symbols in every source-level calculation:
- `O`: letter identity / grey marker;
- `0`: numeric digit paired with a letter.

Only apply a conversion such as the author's BINGO-endorsed one-symbol zero-to-Base58 mapping at the exact step where the hypothesis requires it. Never globally replace all O and 0 glyphs.


## 7. A useful role distinction for the token 9VW04

The mirror extraction puts `9VW04` at the very first state of chain 1. In the 3×7 rainbow-table role assignment, the first state is naturally labelled `P0`, not `H1`. The token therefore has a direct source-derived interpretation as a **chain-start / candidate plaintext state**:

```
source row 1 --mirror positions 1,3,4,5,7--> 9VW04 = P0
```

This matters because a P-state and an H-state can have the same short alphanumeric appearance in the textbook diagram. A five-character shape alone does not tell us that `9vw04` is a hash output. The mirror extraction specifically places it at P0.

The O-aligned 3×7 numeric view begins with:
- chain 1: P0=`9VW04`, H1=`1688`;
- chain 2: P0=`7695`, H1=`5758`;
- chain 3: P0=`2942`, H1=`2125`.

A focused check of direct standard H(P0) → H1 mappings (MD5, SHA-1, SHA-256, SHA3-256, BLAKE2s, CRC16/CRC32, Adler32, FNV-1a, DJB2, SDBM, Java hash, plus common digest-to-four-decimal projections) did not reproduce all three H1 values. A simple affine Base36-number-to-four-decimal map modulo 10,000 also fails across the three starts.

So the role assignment `9VW04=P0` is supported by the extraction geometry; the hash function that should take P0 to H1 remains unknown. This is a more precise interpretation than assuming that `9vw04` must itself be an H output merely because it resembles the short hash labels in the diagram.


A separate focused control was also applied to the **mirror-chain** first transitions:
- candidate starts P0: `9VW04`, `8EF57`, `0XQ43`;
- proposed H1 states in the same 3×7 mirror table: `0UV32`, `2DE63`, `0LX87`.

MD5, SHA-1, SHA-256, SHA3-256, and BLAKE2s were tested on the exact and lowercase P0 strings, with no salt and with the literal token as simple prefix/suffix. Digest integers were reduced into five-character Base36 and Base58 spaces. No single tested mapping reproduced all three H1 states.

This is a narrow negative test of direct `P0 → H1) hashing. It does not test or reject a full rainbow step where a separately derived reduction/encoding participates, nor does it identify the author's H.
