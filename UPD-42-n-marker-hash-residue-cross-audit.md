# 9vw04 — UPD 42: mirrored N-marker positions match finite-field hash residues

**Date:** 2026-12-11  
**Status:** New exact index cross-check under the candidate p/g model. No reduction function or WIF recovered.

## 1. Question tested

UPD-24 established seven N-ending word positions in the original 50-token announcement paragraph:

- cluster 1: **9, 10, 11**
- cluster 2: **29, 31**
- cluster 3: **45, 48**

The mirror instruction means the source-selected positions should also be checked in reverse order. Since the O-aligned view has 20 blocks, reducing the seven token positions modulo 20 gives:

| Source cluster | Positions modulo 20 | Mirrored order |
|---|---|---|
| R1 | 9, 10, 11 | **11, 10, 9** |
| R2 | 9, 11 | **11, 9** |
| R3 | 5, 8 | **8, 5** |

This audit asks whether the existing post-text SHA256d and target HASH160 calculations select those exact indices through already-motivated moduli, without fitting new coefficients.

## 2. Inputs and exact candidate-field arithmetic

This calculation inherits the explicitly provisional construction from UPD-16 and UPD-26:

- p = Base58(9vw14) = **101,054,563** (prime);
- g = **5** (the proposed generator associated with the five colour classes);
- group order p−1 = **2 × 3 × 7² × 17 × 20,219**.

For the exact first announcement paragraph, concatenate the 50 whitespace-delimited tokens without whitespace, preserving case, punctuation, curly apostrophes, and the standalone ≈ symbol. Its UTF-8 length is 212 bytes. Double-SHA256 gives:

~~~text
9d0114570e1c7659440b00fdee564bbbdfc78b466892e0e95238fbea2b434e8c
~~~

Reducing the digest integer modulo p and solving the candidate discrete logarithm gives:

~~~text
h_text = 23,099,249
5^x_text ≡ h_text (mod p)
x_text = 28,222,442
~~~

For the published compressed public-key HASH160:

~~~text
1d370807509edbc004b999aad16f0665bc071e3f
~~~

the same calculation gives:

~~~text
h_target = 100,106,468
5^x_target ≡ h_target (mod p)
x_target = 14,998,805
~~~

Both logarithms were recomputed with Pohlig–Hellman and BSGS and verified by direct exponentiation modulo p. These values reproduce UPD-26.

## 3. Exact match to the mirrored selector clusters

The source-grounded moduli are:

- **20**: the number of O-started blocks and the byte length of HASH160;
- **14**: the literal alphabetic index of N, as used in the fixed-14 skip analysis;
- **17**: a prime factor of the candidate group order p−1.

The post-text branch yields:

| Projection | Result | Mirrored source positions |
|---|---:|---|
| h_text mod 20 | **9** | rightmost R1 marker |
| x_text mod 14 | **10** | middle R1 marker |
| x_text mod 17 | **11** | leftmost R1 marker |

Read in the source's mirror direction, these are exactly:

~~~text
x_text mod 17, x_text mod 14, h_text mod 20
             11,             10,             9
~~~

That is the R1 cluster **11 → 10 → 9**, with no fitted offset or coefficient.

R2 is the endpoint subset of R1. Its two mirrored positions are **11 → 9**, and the same two projections give:

~~~text
x_text mod 17 = 11
h_text mod 20 = 9
~~~

The target HASH160 branch supplies the last cluster:

| Projection | Result | Mirrored R3 position |
|---|---:|---|
| h_target mod 20 | **8** | first |
| x_target mod 20 | **5** | second |

Thus:

~~~text
h_target mod 20, x_target mod 20
              8,               5
~~~

matches the mirrored R3 cluster **8 → 5** exactly.

This makes the complete source/hash alignment:

~~~text
Original N clusters:       9,10,11 | 9,11 | 5,8
Modulo-20 block indices:   9,10,11 | 9,11 | 5,8
Mirror reading:           11,10,9 | 11,9 | 8,5

Post-text SHA256d:        x mod17, x mod14, h mod20
                          11,     10,     9
Target HASH160:           h mod20, x mod20
                          8,      5
~~~

The correspondence also selects concrete O/M/N/G packets. In the mirrored order:

| Cluster | Block order | O/M/N/G tuples | Existing 3×7 roles |
|---|---|---|---|
| R1 | 11, 10, 9 | 4715, 1042, 3894 | Chain 2: P2 → H2 → P1 |
| R2 | 11, 9 | 4715, 3894 | Chain 2: P2 → P1 |
| R3 | 8, 5 | 5758, 9183 | Chain 2 H1, then Chain 1 H3 |

The tuples are the original O/M/N/G order from UPD-23. R1 and R2 are nested views of the same chain-2 segment, not independent confirmations. R3 reaches two H nodes in different chains.

## 4. Bounded normalization and target controls

The text signature was recomputed for 11 natural variants, solving the same candidate DLP each time. The signature is (digest integer mod p mod 20, x mod 14, x mod 17):

| Text normalization | Signature | Exact R1 match? |
|---|---:|---|
| Original paragraph, no whitespace | **(9, 10, 11)** | **Yes** |
| Lowercase | (1, 10, 15) | No |
| Uppercase | (14, 7, 2) | No |
| Curly apostrophes changed to ASCII | (12, 6, 15) | No |
| Remove ≈ | (17, 11, 6) | No |
| Alphanumeric characters only | (3, 5, 6) | No |
| Reverse all characters | (6, 12, 12) | No |
| Reverse token order | (12, 13, 14) | No |
| Reverse each token | (1, 10, 9) | No |
| Sort tokens | (17, 3, 2) | No |
| Change original have to give | (17, 5, 12) | No |

Only the exact original wording and normalization reproduces the R1 indices. This is consistent with UPD-26's wider normalization audit, which found the same exact paragraph uniquely preserving the target-relevant mod-3, mod-7, and mod-17 residues among its tested variants.

The competing displayed-address-string branch was also checked. Double-SHA256 of the ASCII Bech32 address gives:

~~~text
h_address = 9,091,008
x_address = 61,778,712
(h_address mod 20, x_address mod 20) = (8, 12)
~~~

It shares the first R3 index 8 but does **not** give the second index 5. Its DLP residues also fail the M9/H2 coordinate already checked in UPD-41. This bounded comparison favours the published HASH160 over SHA256d of the displayed address string; it does not exhaust every conceivable meaning of “address hash”.

## 5. Interpretation and limits

This is a new cross-view consistency result: the N-marker clusters are not only selectors into the 20 O-aligned blocks; in mirrored order they are reproduced by modular projections of the exact post-text SHA256d and the target HASH160.

Three parts of the construction have independent clue-based motivation: 20 blocks / 20 HASH160 bytes, N=14, and the factor 17 in p−1. The source's mirror instruction supplies the reverse reading. No new modulus, generator, coefficient, or offset was fitted for this audit.

The result nevertheless depends on the provisional choices p = Base58(9vw14) and g = 5. The author has not confirmed that finite-field construction. Also, h and x are mathematically linked by the discrete logarithm, and R2 repeats two endpoints of R1; the matches must not be presented as five statistically independent coincidences.

Most importantly, this does **not** define H or R1/R2/R3. It identifies exactly which source blocks the candidate hash calculations point to. The numeric transformation from those blocks through all three chains is still missing, and no WIF candidate is validated.

## 6. Next falsifiable constraint

Any proposed reduction mechanism should preserve this source-defined correspondence while explaining the numeric contents of the selected packets:

- R1: 4715 → 1042 → 3894 in mirrored source order;
- R2: 4715 → 3894;
- R3: 5758 → 9183.

It must work consistently across the complete three-chain table, not just these selected examples, and ultimately produce a Base58Check-valid 52-character compressed WIF whose derived public key and address exactly match the published target. Do not treat the modular-index match itself as the missing reduction function.
