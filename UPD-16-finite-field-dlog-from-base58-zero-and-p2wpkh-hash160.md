# 9vw04 — UPD 16: candidate finite-field discrete log from 9vw14, five colours, and P2WPKH HASH160

**Date:** 2026-12-10  
**Status:** Unsolved. This is a reproducible mathematical candidate, not a recovered WIF or a confirmed author-intended construction.

## 1. Start from the P2WPKH target, not a guessed WIF fragment

The published address is P2WPKH. Its published compressed public key is:

`039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b`

The corresponding 20-byte witness program is its HASH160:

`1d370807509edbc004b999aad16f0665bc071e3f`

The HASH160 is already known, so a rainbow-table preimage of this value is the public key, not the private scalar. A further transformation is required to recover a WIF. For this note, HASH160 is treated as the finite-field target that may feed a small educational discrete-log step.

## 2. A prime modulus from the one-symbol Base58 zero interpretation

The author's BINGO reply was specifically to the suggestion that the zero corresponds to one Base58 digit. In the Bitcoin Base58 alphabet the zero-valued digit is represented by the character `1`. Replacing only the literal zero in the five-character motif gives:

`9vw04 → 9vw14`

Interpreting the resulting legal Base58 string as an integer gives:

`p = 9vw14₅₈ = 101,054,563`

This integer is prime. Its multiplicative-group order factors as:

`p − 1 = 101,054,562 = 2 × 3 × 7² × 17 × 20,219`

The factor 3 and the factor 7² are structurally interesting beside the author's three-chain / seven-node rainbow-table diagram. The factors 17 and 20,219 do not yet have a grounded interpretation.

## 3. Candidate generator from the five colour classes

The image has five colour categories. A simple candidate is therefore:

`g = 5`

This is an inference from the image, not an author-confirmed generator. It is a primitive root modulo p: its order is exactly p−1. For each distinct prime divisor q of p−1, the check `g^((p−1)/q) mod p ≠ 1` succeeds.

Reduce the known P2WPKH HASH160 modulo p:

`h = int(HASH160, 16) mod p = 100,106,468`

The resulting candidate discrete-log problem is:

`5^x ≡ 100,106,468 (mod 101,054,563)`

## 4. Pohlig–Hellman + BSGS calculation

Because p−1 is smooth apart from the prime factor 20,219, the logarithm can be split into prime-power subgroups. The residues are:

| Subgroup order | x modulo subgroup order |
|---:|---:|
| 2 | 1 |
| 3 | 2 |
| 49 | 3 |
| 17 | 11 |
| 20,219 | 16,526 |

For the largest subgroup, the generator and target are:

`G = 5^4995 mod p = 69,033,307`  
`T = h^4995 mod p = 60,167,832`

Here `4998 = (p−1)/20219`. BSGS uses `m = ceil(sqrt(20219)) = 143`. The match is:

`G^81 mod p = 87,554,707`  
`T × (G^143)^(-115) mod p = 87,554,707`

Thus the large-factor logarithm is:

`x ≡ 115 × 143 + 81 = 16,526 (mod 20,219)`

Combining all five congruences with the Chinese remainder theorem gives:

`x = 14,998,805 (mod 101,054,562)`

Direct verification:

`5^14,998,805 mod 101,054,563 = 100,106,468`

Representations of the exponent:
- Base36: `8XH5H`
- Base58: `2Ksd6`

The five-character Base36 representation is notable beside the puzzle's repeated five-character motif and five-character source states. It is not, by itself, a private key or a valid WIF.

## 5. What this does and does not establish

**Established arithmetic**
- `9vw14` interpreted as a Base58 integer equals the prime 101,054,563.
- `5` is a primitive root modulo that prime.
- The P2WPKH HASH160 reduced modulo p is 100,106,468.
- The discrete logarithm is exactly 14,998,805, with the subgroup residues shown above.
- The largest BSGS table is only 143 entries, within the scale of a deliberately small educational exercise.

**Still hypotheses**
- That BINGO is meant to turn the zero into the Base58 zero digit and then use the whole result `9vw14` as a modulus.
- That the five colour classes select generator `g=5`.
- That the P2WPKH HASH160 is the intended finite-field target, rather than a hash of text extracted from the post.
- That the resulting `8XH5H` / `2Ksd6` is a rainbow-table password, chain input, reduction value, or key fragment. No rule linking it to the 3×7 extracted states or to the final WIF has been recovered.

Direct tests of the exponent itself as the secp256k1 private scalar, and SHA-256/double-SHA-256 of the obvious five-character/salted forms, do not derive the published compressed public key. Thus `14,998,805` is not the final Bitcoin private scalar.

## 6. A weaker alternative: 1051 from the visible image size

The visible image has 21 × 50 = 1,050 characters. Since 1051 is prime and 7 has order 1050 modulo 1051, one can also solve:

`7^946 ≡ HASH160 mod 1051`

where `HASH160 mod 1051 = 1004`. BSGS needs only 33 baby steps and returns x=946. This is mathematically valid, but the choice `p=1050+1` is not directly confirmed by an author hint. More importantly, the archive warns that the bottom edge may be cropped and the grid could continue beyond the visible image. So 1051 is retained only as a secondary toy-model comparison, not the primary candidate modulus.

## Conclusion

The `9vw14` finite-field route is a more clue-connected candidate than simply taking 1050+1: it starts from the BINGO/Base58-zero clue, uses the five visible colour classes as a possible generator, and has a group-order factorization containing 3 and 7² alongside a manageable BSGS component. The exact logarithm is reproducible.

However, no deterministic step yet maps `8XH5H` (or `2Ksd6`) through the three rainbow chains to a valid 52-character compressed WIF. The puzzle remains unsolved until a candidate passes Base58Check and derives the published compressed public key and P2WPKH address.

### Primary sources
- [Puzzle record and author hints](https://puzzles.agntn.dev/collections/9vw04)
- [Original puzzle image](https://puzzles.agntn.dev/assets/9vw04/puzzle.jpg)
- [Stanford CS45 Lecture 14, slide 33 (rainbow-table diagram)](https://web.stanford.edu/class/archive/cs/cs45/cs45.1234/lectures/14-cryptography.pdf#page=33)
