# 9vw04 — UPD 60: repeated forward/reverse paths, 52-wide alignment, and the 63/143 Shanks bridge

**Date:** 2026-12-11  
**Status:** New source-path result and a cross-check against the older \(p/g\) BSGS candidate. This strengthens the repeated-motif interpretation, but it does not recover H/R or a WIF.

## 1. The question being tested

The January mask is not treated as a literal 52-character WIF template here. The test is narrower:

- Does the canonical 21×50 source grid contain two repeated paths spelling `9VW04`, without requiring the characters to be adjacent?
- Does the author’s mirror clue produce a corresponding repeated reverse-order path?
- Do the paths line up with the source-derived 52-character WIF dimension and the Shanks BSGS dimensions?

Use the corrected UPD-23 transcription, preserving letter O separately from digit 0. Flatten the 21 physical rows in row-major order. Search ordered subsequences with each individual jump in the range 1–50, where 50 is the physical row width. This is a defined grid-geometry bound, not an author-confirmed jump rule.

## 2. Forward path: two exact `9VW04` occurrences

Searching for the ordered characters `9 → V → W → 0 → 4` gives:

- 234 admissible forward paths;
- 233 distinct four-jump vectors;
- exactly one duplicated vector: **[11, 2, 21, 28]**;
- that vector occurs exactly twice.

The two paths, with 1-based positions, are:

| Path | Positions | Physical 21×50 coordinates |
|---|---|---|
| A | 306, 317, 319, 340, 368 | (7,6), (7,17), (7,19), (7,40), (8,18) |
| B | 774, 785, 787, 808, 836 | (16,24), (16,35), (16,37), (17,8), (17,36) |

Both read exactly:

```text
9 → V → W → 0 → 4
```

The start positions differ by:

```text
774 − 306 = 468 = 9 × 52
```

This means the two paths are nine logical 52-character rows apart if the same row-major character stream is rewrapped at the compressed-WIF width.

## 3. What the 52-character rewrap shows

The rewrap is a coordinate view only; no source characters are added, deleted, or reordered. Since 1,050 is 20×52 + 10, it produces 20 full rows and a 10-character tail.

In this 52-wide view, the two forward paths occupy exactly the same columns:

| Path | Logical 52-wide coordinates |
|---|---|
| A | (6,46), (7,5), (7,7), (7,28), (8,4) |
| B | (15,46), (16,5), (16,7), (16,28), (17,4) |

Every coordinate in B is exactly nine rows below the corresponding coordinate in A. The repeated motif is therefore not only the same jump vector: it is the same five-column path, translated by nine 52-character rows.

The span from the first selected character to the last, counting both endpoints, is:

```text
368 − 306 + 1 = 63
```

This exact 63 is the baby-step coordinate of the first-paragraph SHA256d branch under the older candidate BSGS construction in UPD-26/49. That model gives the source paragraph’s large-subgroup logarithm as 16,937 = 118×143 + 63. The match is a cross-view check; it does not by itself prove that the path span is intended to be the BSGS baby-step count.

## 4. Reverse order: the mirror clue gives repeated `40WV9` paths too

Now reverse the motif order, as a literal mirror test:

```text
9VW04  →  40WV9
```

Using the same row-major stream and the same maximum jump of 50 gives:

- 234 admissible paths;
- 232 distinct four-jump vectors;
- two duplicated vectors, each occurring exactly twice.

### The long reverse path

The first repeated vector is **[48, 37, 50, 7]**:

| Copy | Positions | Physical 21×50 coordinates |
|---|---|---|
| A | 598, 646, 683, 733, 740 | (12,48), (13,46), (14,33), (15,33), (15,40) |
| B | 858, 906, 943, 993, 1000 | (18,8), (19,6), (19,43), (20,43), (20,50) |

Both read `4 → 0 → W → V → 9`. Their starting positions differ by:

```text
858 − 598 = 260 = 5 × 52
```

In the 52-wide view they again occupy identical columns, translated by five rows:

| Copy | Logical 52-wide coordinates |
|---|---|
| A | (12,26), (13,22), (14,7), (15,5), (15,12) |
| B | (17,26), (18,22), (19,7), (20,5), (20,12) |

The inclusive span is:

```text
740 − 598 + 1 = 143
```

That is exactly the BSGS width m=ceil(sqrt(20,219))=143 in the older candidate p=101,054,563, g=5 model.

### The shorter reverse path

The second repeated vector is **[10, 37, 50, 7]**:

| Copy | Positions | Physical 21×50 coordinates |
|---|---|---|
| A | 636, 646, 683, 733, 740 | (13,36), (13,46), (14,33), (15,33), (15,40) |
| B | 896, 906, 943, 993, 1000 | (18,46), (19,6), (19,43), (20,43), (20,50) |

These paths share their final four selected positions with the long reverse paths. Their inclusive span is:

```text
740 − 636 + 1 = 105 = 21 × 5
```

The 105-span route is therefore a real competing start into the same repeated reverse suffix. The 143-span route is the one that matches the older BSGS width; that preference is a hypothesis, not a uniqueness proof.

## 5. Rechecking the older Shanks model against the path lengths

The older candidate construction is:

```text
9vw04 --single-symbol zero/Base58 interpretation--> 9vw14
p = Base58 integer(9vw14) = 101,054,563
g = 5
p − 1 = 2 × 3 × 7² × 17 × 20,219
m = ceil(sqrt(20,219)) = 143
```

The arithmetic was independently rechecked:

| Input | Reduced target | DLP x | q-subgroup log | BSGS (giant, baby) |
|---|---:|---:|---:|---:|
| Exact 50-token announcement paragraph, no whitespace, SHA256d | 23,099,249 | 28,222,442 | 16,937 | (118, **63**) |
| Published compressed-public-key HASH160 | 100,106,468 | 14,998,805 | 16,526 | (115, 81) |

Both exponentiations verify directly modulo p. The first-paragraph BSGS baby coordinate **63** equals the inclusive span of each forward `9VW04` path. The BSGS width **143** equals the inclusive span of each long reverse `40WV9` path.

The target-HASH160 BSGS coordinates also have source-compatible encodings already recorded in UPD-27:

- giant index 115 is Base36 `37`, matching the G-colour marker’s paired digits 3/7;
- baby index 81 is Base36 `29`, matching the 29th original-post token `win`, one of the N-ending words;
- the small DLP residues x mod 3=2 and x mod 7=3 select chain 3 / node 4, `M9`.

For the two hash inputs, the residues modulo 3, 7 and 17 agree at (2,3,11), selecting the same M9/H2 coordinate under this candidate model. These are exact calculations conditional on p and g; neither p nor g has been confirmed by the author.

## 6. The 21,000,001 / 11 alternative is not interchangeable

The later candidate p=1,909,091, g=7 in UPD-45/46 uses a different large subgroup and BSGS width m=437. It maps the paragraph hash, a 2021 transaction output, and target HASH160 to the three H2 **pair labels** ST, AC, and KH, respectively. However:

- the numeric payloads do not equal the source H2 states;
- direct common-H tests do not reproduce the nine complete transitions;
- its BSGS width 437 is not one of the repeated-path spans above.

This model remains a competing interpretation of the author’s later number/curve posts. It does not replace the exact 63/143 alignment in the older p/g model. Neither model supplies the missing common H/R rule.

## 7. Base36-to-Base58 interpretation of the repeated motif

A separate natural reading of “not taking things at face value” is to treat `9VW04` as a Base36 integer, then encode that integer in Bitcoin Base58:

```text
9VW04 (Base36) = 16,604,356 (decimal) = 2U6u1 (Base58)
```

Because the same source path yields `9VW04` twice, applying that same deterministic conversion to each occurrence gives `2U6u1` twice. This also produces lowercase `u` without requiring lowercase letters in the source grid.

The reverse-order token has a different conversion:

```text
40WV9 (Base36) = 6,761,061 (decimal) = beq2 (Base58)
```

This is an exact numeric transformation and a plausible answer to the lowercase/zero clue, but the author has not confirmed that the entire five-character token should be converted from Base36 to Base58. The earlier UPD-11 caution remains: the BINGO reply certainly concerns the zero/Base58 issue, but its exact scope is ambiguous. Direct SHA-256/SHA256d brainwallet checks of `2U6u1`, `2U6u12U6u1`, `9VW049VW04`, and their obvious reverse forms do not derive the published public key or HASH160. So this conversion is a candidate representation, not a key derivation.

## 8. What this establishes—and what it does not

**New reproducible source results**

- The source contains exactly two repeated forward paths for `9VW04` under the 50-character jump bound, both with vector [11,2,21,28].
- The two forward paths occupy the same columns in a 52-wide rewrap, nine rows apart.
- The reverse-order search `40WV9` also has repeated paths: two copies each of [48,37,50,7] and [10,37,50,7].
- The long reverse path’s inclusive span is 143; the shorter one’s is 105.
- The 63 and 143 spans match the baby-step coordinate and BSGS width in the older p/g candidate model.

**Still not established**

- That a 52-wide rewrap is the author’s intended primary layout; it is motivated by WIF length but not stated as a rule.
- That the repeated source paths are literally the two WIF occurrences. They are jump paths through the image, not contiguous WIF substrings.
- That the 143-span reverse path is the intended mirror path rather than one of two repeated reverse starts.
- That the older p/g construction is author-intended.
- The actual H, R1, R2 and R3 functions, the 32-byte private scalar, and a valid WIF.

The next acceptable step is a single source-defined H/R rule that reproduces every required chain transition and then reconstructs a WIF passing Base58Check and the published compressed-public-key/address test. No new modulus or isolated number match should be promoted without that end-to-end check.
