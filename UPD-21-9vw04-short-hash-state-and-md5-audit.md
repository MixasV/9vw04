# 9vw04 — UPD 21: is the token a short hash/rainbow state? MD5 and simple-H audit

**Date:** 2026-12-10  
**Status:** No direct H(s)=9vw04 match found among clue-derived source strings under the tested standard/simple hash families. The WIF-shaped assembly from UPD-19 remains the main construction; this audit does not replace it.

## 1. Keep the actual target in view

The objective remains one compressed mainnet WIF (52 Base58 characters) whose scalar derives the published compressed public key:

```
039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b
```

The strongest intermediate from the every-25 extraction and the mask remains:

```
KwKNBE9vw14BvpxAjgZ9Q89FTGDwoNW9vw14kWCVESBkFkmWGspE
```

Its Base58 decoding is exactly 38 bytes:
- version `0x80`;
- 32-byte scalar `02e8bf4d30cd72c85fff84173bbaa24bd7d3a48c9f880c58fa994c7a44be7d09`;
- compressed marker `0x01`;
- embedded checksum `c2531123`, while the required double-SHA256 checksum is `2ab5620d`.

So this is WIF-shaped but not Base58Check-valid. The checksum-corrected form derives public key `02a2d1c9b1caa06d62cfd484746c4ae97f3d63ee3a9ea04c9551a7b4087bb82ac8`, not the puzzle key. Do not call it a recovered key or a near-correct scalar. See UPD-19 for the exact extraction and UPD-20 for the candidate/target HASH160 table-coordinate hypothesis.

## 2. Why the visual resemblance is plausible

The author's recent three-chain diagram reproduces a textbook rainbow-table illustration. Its intermediate hash-like labels include:

```
a04kd   9kpmw   v0d$x
1vn6s   kolscx  8ntpy
dlcm4   re3xes  1tik0
```

These have the same general *visual type* as `9vw04`: short alphanumeric-looking states, not full SHA/MD5 hexadecimal digests. The diagram labels each hash operation only as `H` and each reduction as `R1`, `R2`, or `R3`; it does not specify MD5 or any concrete H algorithm. The source explanation defines H generically as a hash function and R as a mapping back into the candidate-password space. Thus the image supports the idea that `9vw04` might be a chain state, but it does not identify the hash algorithm.

Reference: Stanford CS45 Lecture 14, p. 33; Wikipedia's rainbow-table explanation and example:
- https://web.stanford.edu/class/archive/cs/cs45/cs45.1234/lectures/14-cryptography.pdf#page=33
- https://en.wikipedia.org/wiki/Rainbow_table#Precomputed_hash_chains

## 3. Direct MD5 test on the diagram's own example words

For the three plaintext starts in the diagram:

| Plaintext | Diagram's next H-state | MD5 hex | MD5 integer reduced to 5 Base36 chars |
|---|---|---|---|
| `wikipedia` | `a04kd` | `12672e79b01e9ca7018105efb0ef871c` | `gtel8` |
| `abcdefgh` | `1vn6s` | `e8dc4081b13434b45189a720b77b6818` | `ax3x4` |
| `passwd` | `dlcm4` | `76a2173be6393254e72ffa4d6df1030a` | `vjwne` |

This natural short-output representation is not the diagram's output. Raw MD5 hex cannot itself contain `v` or `w`; an extra encoding/reduction is necessary before MD5 could yield the token.

## 4. Search for a direct short-hash origin of `9vw04`

The numeric value of the token in Base36 is:

```
9vw04₃₆ = 16,604,356 = 0xFD5CC4
```

This fits in 24 bits, so two natural candidate H formats are:
- full digest interpreted as an integer, reduced modulo `36^5`, then written as exactly five Base36 digits;
- a 24-bit digest fragment (first three bytes, last three bytes, or low 24 bits), then represented in Base36.

A finite clue-derived input set of 6,939 distinct strings was checked. It included:
- the example-table words and their hash-state labels;
- words and 2–6-word phrases from the author's original announcement;
- the full post, normalized variants, word-initial/word-final and word-length streams;
- the 21 five-character mirror states;
- every-25 pair states, O-aligned states, all grid cell pairs;
- 5-character windows from the row strings, flattened grid stream, letter stream and digit stream;
- row, column and per-letter digit streams, ORDER/omitted-letter material, and token variants.

Tested hash families:
- MD5, SHA-1, SHA-256, SHA3-256, BLAKE2s;
- CRC-24/OpenPGP, CRC32, Adler32;
- FNV-1a 32/64, DJB2, SDBM, Java `String.hashCode`;
- polynomial rolling hashes with bases 31 and 33, plus weighted-sum and XOR controls.

For the cryptographic digests, checked Base36 modulo-`36^5`, first/last 24-bit fragments, low 24 bits, and modulo the candidate prime `101054563`. Also checked selected clue words/table states with MD5 prefixed/suffixed by the likely salts `9vw04`, `9vwo4`, `9vw14`, `GemFinder`, `rainbow`, `mirror`, `Shanks`, `Brian`, and `brain`.

**Result: zero exact `9vw04` outputs.** The same MD5→Base36 rule also failed all nine direct P→H transitions in the 3×7 mirror-state chains (P0/P1/P2 to H1/H2/H3), including uppercase, lowercase and reversed input forms.

This is not a proof against every custom H or every R_i. It rejects the simplest direct-hash reading for the natural source strings and states.

## 5. What follows — and what does not

The resemblance to the rainbow-table labels should be retained as a real clue about **representation and role**:
- `9vw04` may be a short chain state in a lowercase-alphanumeric search space;
- it may be a reduction result `R_i(H(s))), not the raw output of H;
- it may be a P-state (candidate plaintext) rather than an H-state.

The direct hypothesis “one obvious word/row has MD5 equal to `9vw04`” did not survive the checks above. The copied textbook diagram supplies no specific H algorithm, so selecting MD5 without another clue would be arbitrary.

Next useful step: keep the UPD-19 WIF-shaped assembly intact and derive a candidate H/R rule that acts consistently on the existing extracted P/H states. Do not replace the assembly with another unrelated hash of the whole grid, and do not start a broad password or hash brute force.


## 6. Check the three candidate reductions against the 3×7 mirror chains

The current 3×7 role hypothesis reads each chain as `P0,H1,P1,H2,P2,H3,P3`. A minimal R test was therefore made on the nine H→P transitions, using the proposed jumps as the three column-specific offsets:
- `R1 = 2` on H1;
- `R2 = 21` on H2;
- `R3 = 28` on H3.

Two natural Base36 reductions were checked for each transition:
1. rotate every character of the five-character H-state by ±R_i in the Base36 alphabet;
2. interpret the H-state as a Base36 integer, add/subtract R_i modulo `36^5`, and encode it back to five Base36 characters.

**None of the nine H→P transitions matched** under either representation or sign. This only rejects the naive Caesar/additive interpretation of R_i on these five-character table states; it does not reject the rainbow-table interpretation itself.

Together with the MD5→Base36 P→H failure, this says the short-table-state resemblance remains a role/format clue, not yet a demonstrated H/R formula.


A separate check of each of the 62 ASCII letters/digits as a one-character input under MD5, SHA-1, SHA-256, CRC32, Adler32, FNV-1a, DJB2, SDBM, and Java `String.hashCode` also produced no `9vw04` under the five-character Base36 reduction.
