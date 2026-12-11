# 9vw04 — UPD 48: Brainwallet P→H transition control under the new p/g model

**Date:** 2026-12-11  
**Status:** Bounded Brainwallet-chain falsification. No WIF recovered.

## 1. Why this test was necessary

The author intentionally wrote “Brian” and separately highlighted Daniel Shanks / Baby-Step Giant-Step. The current model also treats the mirror-selected five-character strings as candidate plaintext states P0/P1/P2 and uses the new finite-field DLP projection to encode H states.

A natural combined interpretation is:

```text
P text
  → SHA256 or SHA256d as a Brainwallet scalar
  → secp256k1 compressed public key
  → HASH160
  → p/g discrete-log projection
  → 26,000-state code
```

This tests a complete Brainwallet-to-rainbow-H pipeline, not merely a hash of the five-character string.

## 2. Fixed source transitions

The nine expected P→H edges are:

| Chain | P0 → H1 | P1 → H2 | P2 → H3 |
|---|---|---|---|
| 1 | 9VW04 → 0UV32 | 1TU45 → 2ST20 | 6IS15 → 7GI83 |
| 2 | 8EF57 → 2DE63 | 6CD24 → 4AC61 | 6PA43 → 3NP12 |
| 3 | 0XQ43 → 0LX87 | 1HL58 → 5KH73 | 2JK51 → 1MJ36 |

The p/g parameters are the provisional new model:

```text
p = 1,909,091
g = 7
```

The HASH160 output is interpreted as a big-endian integer, reduced modulo p, solved as a DLP base 7, and encoded with the established 26,000-state mapping.

## 3. Bounded input variants

For each of the nine P strings, the following six natural forms were checked:

1. exact case as printed;
2. lowercase;
3. reversed;
4. reversed and lowercase;
5. the author's single-character zero mapping 0→1;
6. zero→1 and lowercase.

For each form, both SHA256 and SHA256d were used as the Brainwallet scalar derivation. The digest integer was reduced modulo the secp256k1 curve order, the compressed public key was derived, HASH160 was computed, and the result passed through the same p/g DLP projection.

That gives 9 source edges × 6 string forms × 2 scalar hashes = **108 complete Brainwallet-to-DLP checks**.

## 4. Result

**Zero of 108 checks reproduced the expected complete five-character H state.**

The number of pair-only overlaps was small and inconsistent:

| Scalar derivation | Input form | Exact H states | Pair-only hits |
|---|---|---:|---:|
| SHA256 | exact | 0/9 | 1/9 |
| SHA256 | lowercase | 0/9 | 1/9 |
| SHA256 | reversed | 0/9 | 0/9 |
| SHA256 | reversed + lowercase | 0/9 | 2/9 |
| SHA256 | 0→1 | 0/9 | 1/9 |
| SHA256 | 0→1 + lowercase | 0/9 | 0/9 |
| SHA256d | exact | 0/9 | 1/9 |
| SHA256d | lowercase | 0/9 | 0/9 |
| SHA256d | reversed | 0/9 | 2/9 |
| SHA256d | reversed + lowercase | 0/9 | 1/9 |
| SHA256d | 0→1 | 0/9 | 1/9 |
| SHA256d | 0→1 + lowercase | 0/9 | 0/9 |

Examples of the isolated pair-only overlaps:
- SHA256 of lowercase `9vw04` projects to `9UV77`, sharing UV with expected `0UV32`, but neither the leading digit nor the trailing payload matches.
- SHA256 of exact `6CD24` projects to `5AC90`, sharing AC with expected `4AC61`.
- SHA256d of exact `6PA43` projects to `8NP60`, sharing NP with expected `3NP12`.

No single transform reproduces those pair overlaps consistently across all three chains. Pair-only hits are not a successful H transition.

## 5. Conclusion

This rejects the simple Brainwallet composition in which each visible five-character P state is used directly as a passphrase, converted by SHA256/SHA256d into a secp256k1 scalar, then mapped via HASH160 and the new p/g DLP to the next visible H state.

The “Brian” clue may still refer to Brian's Brain, to a different phrase-level input, or to another role in the puzzle. This test does not reject all possible Brainwallet constructions; it rejects the directly source-derived P-string family above.

No common H function, no complete three-chain reduction system, and no checksum-valid WIF have been found.
