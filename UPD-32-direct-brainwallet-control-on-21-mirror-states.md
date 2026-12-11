# 9vw04 — UPD 32: direct brainwallet control on the 21 mirror states

**Date:** 2026-12-11  
**Status:** Bounded direct-hash test; no target-key match. This closes only the stated brainwallet family.

## 1. Input states

The exact 21 five-character states from the established mirror extraction were used, chain-major:

    Chain 1: 9VW04 0UV32 1TU45 2ST20 6IS15 7GI83 5FG46
    Chain 2: 8EF57 2DE63 6CD24 4AC61 6PA43 3NP12 4QN72
    Chain 3: 0XQ43 0LX87 1HL58 5KH73 2JK51 1MJ36 6BM17

## 2. Bounded phrase constructions

For each state, the following four direct spellings were tested: original, lowercase, reversed, reversed-lowercase. Each spelling was also tested:

- by itself;
- prefixed by `9vw04` or `9vw14`;
- suffixed by `9vw04` or `9vw14`;
- prefixed/suffixed with a literal `|` separator.

Each input was hashed by SHA-256 and double-SHA256. Each 32-byte digest was interpreted as a big-endian and little-endian integer modulo the secp256k1 group order. Every resulting scalar was converted to a compressed public key and compared to the published target.

## 3. Result

| Measure | Count |
|---|---:|
| Mirror states | 21 |
| State spellings | 4 per state |
| Marker/position forms | 5 per spelling and marker |
| Distinct input strings | 840 |
| Scalar/public-key checks | 3,360 |
| Target compressed-pubkey matches | **0** |

No direct brainwallet interpretation of one mirror state, with either token marker as the specified prefix/suffix, produces the published public key under these hash/encoding choices.

## 4. Scope of rejection

This rejects only the specific direct construction above. It does **not** reject:
- the mirror 3×7 extraction as a structural clue;
- using a mirror state inside a proper rainbow-table H/R chain;
- a different, source-defined composition of multiple states;
- the finite-field / BSGS index hypotheses (which are not direct private scalars).

The 21 states should therefore remain in the chain model, but they are not themselves brainwallet passphrases under the tested straightforward transformations.