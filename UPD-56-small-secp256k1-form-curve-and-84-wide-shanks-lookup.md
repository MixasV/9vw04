# 9vw04 — UPD 56: a small secp256k1-form curve gives an 84-wide Shanks lookup

**Date:** 2026-12-11  
**Status:** New, highly structured elliptic-curve hypothesis. Exact arithmetic is verified; the source-to-curve map is still a hypothesis. No WIF recovered.

## 1. Why revisit the meaning of the new author posts

The author's recent public profile shows a standalone post containing `21,000,001` and an image captioned “Art this is art.” The image contrasts:

- Bitcoin's curve form: `y² = x³ + 7`;
- NIST P-256's form: `y² = x³ − 3x + b`.

Sources:
- [Author's 21,000,001 post](https://x.com/GemfinderOfX/status/2131194763277942921)
- [Author's curve comparison image](https://pbs.twimg.com/media/HZMiZBracAEVh1D.jpg)

These posts are not explicitly labelled as 9vw04 hints. Nevertheless, they motivate testing the curve equation itself, rather than automatically treating the displayed (+7) as a multiplicative generator (g=7), as in UPD-45.

Factor the standalone number:

```text
21,000,001 = 11 × 1,909,091
```

The quotient p = 1,909,091 is prime and is the candidate small field modulus used below. The factor 11 is also present in the earlier candidate source-gap vector, but that gap interpretation is not independently established. Thus the choice of p remains a clue-derived hypothesis.

## 2. The small curve and its group order

Take the same curve form as the Bitcoin side of the image, but over the candidate field:

```text
E / F_p: y² = x³ + 7 (mod p)
p = 1,909,091
```

Here p ≡ 2 (mod 3), so x ↦ x³ permutes F_p. The quadratic-character sum over `x³ + 7` is therefore the same as the sum over every field element, which is zero. Hence the exact curve order is p + 1:

```text
#E(F_p) = p + 1 = 1,909,092
         = 4 × 3 × 23 × 6,917
```

The largest prime factor is:

```text
q = 6,917
m = ceil(sqrt(q)) = 84
84 = 3 × 7 × 4
```

The BSGS width is exactly the product of the rainbow-table dimensions suggested by the source: **3 chains × 7 nodes per chain × 4 special O/M/N/G channels**. This is a much tighter dimensional fit than the m = 437 multiplicative-group model in UPD-45.

## 3. A candidate base point from the corrected seed

The BINGO/zero correction gives the valid Base58 token `9vw14`. Its Bitcoin Base58 integer is:

```text
Base58(9vw14) = 101,054,563
101,054,563 mod 1,909,091 = 1,781,831
```

Use this residue as the x-coordinate on the small curve. The two y-roots are 1,114,647 and 794,444. The published compressed public key begins with `03`, which denotes an odd-y compressed point, so choose:

```text
G0 = (1,781,831, 1,114,647)
order(G0) = 954,546 = 138 × 6,917
```

Project into the prime-order subgroup using the curve cofactor:

```text
G = [276]G0 = (1,749,543, 108,765)
order(G) = 6,917
```

The order checks are explicit: `[954,546]G0 = O`, while `[954,546/r]G0 ≠ O` for each prime factor `r ∈ {2,3,23,6,917}`. Thus the exact order of `G0` is `954,546 = 138 × 6,917`. The projected point satisfies `[6,917]G = O` and is not the identity, so its order is exactly 6,917.

This defines the candidate Shanks base point. The use of `9vw14` as an x-coordinate and the odd-root choice are source-motivated, but are not explicitly prescribed by the author.

## 4. A deterministic try-and-increment lift for hash inputs

For a byte string d, use this simple candidate hash-to-curve map:

1. Set x0 = int(d) mod p.
2. Increase x by the smallest nonnegative t until x³ + 7 is a quadratic residue modulo p.
3. Choose the y-root whose parity equals the low bit of the final digest byte.
4. Apply the author's mirror instruction by reflecting the point: (x, y) → (x, −y mod p).
5. Multiply the resulting point by 276 to project it into the subgroup of order q = 6,917.

This is a simple, reproducible try-and-increment map, not a claim that the author specified a modern standard hash-to-curve suite. Its exact sign convention remains one of the model's assumptions.

## 5. The two author-raised lookup candidates

### Target public-key HASH160

The published P2WPKH HASH160 is:

```text
1d370807509edbc004b999aad16f0665bc071e3f
```

The calculation is:

```text
x0 = HASH160 mod p = 1,645,736
x0 is not liftable; x = x0 + 1 = 1,645,737 is liftable
root selected by digest low bit: y = 702,395
mirrored point Q = (1,645,737, 1,206,696)
[276]Q = (9,874, 545,881)
```

Shanks BSGS relative to G gives:

```text
log_G([276]Q) = 264
264 = 3 × 84 + 12
(giant, baby) = (3, 12)
```

The two BSGS coordinates have direct source readings:
- 3 = the three rainbow chains;
- 12 = 3 × 4, i.e. the three chains crossed with the four O/M/N/G marker channels.

The scalar also factors as 264 = 11 × 24. In the custom alphabet, ORDER.index(I) = 24; 11 is the factor removed from 21,000,001 to obtain p. This factorisation is secondary to the direct (3,12) coordinate match.

### SHA256d of the first announcement paragraph

Use the first prose paragraph only, preserving case, punctuation, curly apostrophes, and the standalone `≈`, while removing whitespace. Its SHA256d is:

```text
9d0114570e1c7659440b00fdee564bbbdfc78b466892e0e95238fbea2b434e8c
```

Then:

```text
x0 = SHA256d(paragraph) mod p = 1,823,267
x0 is not liftable; x = x0 + 1 = 1,823,268 is liftable
root selected by digest low bit: y = 1,866,328
mirrored point Q = (1,823,268, 42,763)
[276]Q = (1,623,712, 1,736,012)
```

The BSGS result is:

```text
log_G([276]Q) = 2,898
2,898 = 34 × 84 + 42
(giant, baby) = (34, 42)
```

The coordinate pair again has two specific source readings:
- 34 = 2 × 17: the two visible `9vw04` motifs and the one-based position 17 of G in the O-started custom cycle;
- 42 = 52 − 2 × 5: the 52-character compressed WIF length minus the two five-character motif slots.

Also, 2,898 = 21 × 138, where 21 is the number of grid rows and 138 = 2 × 3 × 23 is the cofactor in the selected base-point order.

**This is the strongest result in this update:** both author-raised candidates produce a prime-order elliptic-curve DLP whose BSGS giant/baby coordinates can be read directly from puzzle dimensions, using the same p, curve, base point, lift rule, subgroup, and width.

## 6. Full-post hash control and sign sensitivity

As a control, hash the entire post text, including the proof-of-funds line and address, with whitespace removed. The SHA256d digest is:

```text
e2531c28c79aa26dd72de1ac71ec252112263a4ac523a29707d332b45b1ad1ae
```

It gives x0 = 502,861, requires two increments to x = 502,863, and under the same mirrored lift yields:

```text
log_G([276]Q_full_post) = 5,941 = 70 × 84 + 61
```

This does not show the same clean coordinate fit as the first-paragraph hash. It weakly favours hashing the 50-token announcement paragraph rather than the full post, but does not prove that choice.

The sign convention matters. If the mirror reflection is omitted, each DLP result is negated modulo q:
- target HASH160: 6,653 instead of 264;
- first-paragraph SHA256d: 4,019 instead of 2,898;
- full-post SHA256d: 976 instead of 5,941.

The unmirrored full-post result decomposes as 976 = 11 × 84 + 52, which is another superficially clue-shaped pair. Do not use this as a second confirmation: it demonstrates that both input selection and sign orientation must be fixed by source evidence, not chosen after inspecting the numbers. The author's mirror hint is the reason the mirrored branch is currently preferred.

## 7. Comparison with the multiplicative p/g model

UPD-45 treated p = 1,909,091 and g = 7 as a multiplicative-group DLP. UPD-46 found no common direct P→H rule under that model. The new image makes a different reading more natural:

- +7 is the curve coefficient b in y² = x³ + 7;
- the relevant group is the elliptic-curve group E(F_p), not the multiplicative group F_p*;
- the useful prime subgroup order is 6,917, not 190,909;
- the BSGS width is 84, exactly 3 × 7 × 4.

This does not mathematically disprove the multiplicative interpretation, but the elliptic-curve reading has a much cleaner fit to the newly posted curve image and the source's 3×7×4 structure.

## 8. What remains unproved

This is a candidate small-curve lookup, not a recovered Bitcoin key. The important assumptions still needing independent support are:

- that 21,000,001 is intended as a puzzle parameter and that division by 11 is the intended way to obtain p;
- that the author's curve image is a puzzle hint rather than an unrelated Bitcoin post;
- that `9vw14` should be interpreted as a Base58 x-coordinate modulo p;
- that the digest should be lifted by try-and-increment and that the digest low bit controls y parity;
- that “look in the mirror” means reflecting the lifted point;
- how the resulting DLP coordinates feed the three rainbow chains and their H/R1/R2/R3 transformations.

No valid 52-character compressed mainnet WIF has been produced. Final acceptance still requires Base58Check validation, the correct compression marker and checksum, and derivation of the exact published compressed public key and address.

## Conclusion

The new curve image makes the elliptic-curve interpretation of +7 preferable to automatically using g = 7. Under the candidate field p=1,909,091, the curve has a 6,917-order subgroup whose BSGS width is exactly 84=3×7×4. With the corrected seed `9vw14` as the base-point x-coordinate and one explicit mirrored try-and-increment map, the target HASH160 gives BSGS coordinates (3,12), while the first-paragraph SHA256d gives (34,42). These coordinates line up with several independently visible puzzle dimensions.

This is a strong new lead, but the lift/sign convention and the missing rainbow reductions still need confirmation. The puzzle remains unsolved.
