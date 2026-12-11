# 9vw04 — UPD 36: integrated state graph and mirrored-text controls

**Date:** 2026-12-11  
**Status:** Consolidated working model and bounded negative controls. The puzzle remains unsolved; no WIF candidate passes all validation.

## 1. Validation standard

A solution is accepted only if one 52-character compressed mainnet WIF passes Base58Check, decodes to a 32-byte scalar with compression marker `01`, derives the published compressed public key `039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b`, and reproduces P2WPKH address `bc1qr5mssp6snmduqp9enx4dzmcxvk7qw83lceyy2v`. No current candidate meets these conditions.

## 2. Source-derived 3×7 tables

### 2.1 Fixed-14 phase table

The literal letter N in “Every Nth character” is the 14th English letter. A 14-character stride advances seven letter-digit pairs. Applying the seven phases separately to the three seven-row bands gives 25 samples per phase. Each phase omits one custom-order letter; the omitted letter and the source-row character-26 digit reconstruct the missing state.

The six non-seed columns are recovered as H1=`S3/A0/K5`, P1=`I9/P2/J3`, H2=`G3/N0/M9`, P2=`F4/Q5/B6`, H3=`E6/X5/O2`, P3=`D2/L1/R1`.

The fully phase-consistent table, using phase-start pairs as P0, is:

```text
Chain 1: T9 S3 I9 G3 F4 E6 D2
Chain 2: C8 A0 P2 N0 Q5 X5 L1
Chain 3: H0 K5 J3 M9 B6 O2 R1
```

### 2.2 P0 ambiguity — preserve both versions

The separate every-25 extraction gives `T0/C1/H0` as P0; the fixed-14 phase-start reading gives `T9/C8/H0`. The mirror P0 tokens `9VW04 / 8EF57 / 0XQ43` have leading digits `9/8/0`, agreeing with the fixed-14 starts.

The UPD-19 `+54` Base36-to-Base58 transform instead makes `T0` produce `Kw` and `T9` produce `L6`. The former is compatible with the expected version/compression bytes in that speculative assembly; the latter is not. But `+54` is unconfirmed and the WIF-shaped result still fails checksum and target-public-key validation.

**Working rule:** use `T9/C8/H0` for the coherent fixed-14 phase table, and retain `T0/C1/H0` as the distinct every-25/WIF-shape alternative. Do not mix the two. The target-relevant chain 3 is unchanged.

### 2.3 Mask-transpose table

The second source view from UPD-24 §17 is:

```text
Chain 1: G1 F2 E6 D3 C5 A9 P2
Chain 2: N8 Q5 X2 L7 H4 K1 J3
Chain 3: M9 B1 O5 R7 Z8 Y2 W6
```

The two 21-state views intersect in exactly five letter-digit pairs:

| State | Fixed-14/every-25 view | Mask-transpose view |
|---|---|---|
| E6 | chain 1, H3 | chain 1, P1 |
| P2 | chain 2, P1 | chain 1, P3 |
| Q5 | chain 2, P2 | chain 2, H1 |
| J3 | chain 3, P1 | chain 2, P3 |
| M9 | chain 3, H2 | chain 3, P0 |

The state strings are exact overlaps; their role labels differ by view and must remain distinct.

## 3. Strongest source-state graph

Mask-transpose chain 2 gives:

```text
N8 → Q5 → X2 → L7 → H4 → K1 → J3
```

The fixed-14/every-25 chain-3 suffix gives:

```text
J3 → M9 → B6 → O2 → R1
```

At the source-state graph level these join into an 11-state sequence:

```text
N8 → Q5 → X2 → L7 → H4 → K1 → J3 → M9 → B6 → O2 → R1
```

Its letters descend consecutively through custom ORDER indices 16 to 6. A separate mirror check finds the unique four-pair match among all 462 same-row windows: row 14, columns 41–48 are `O2 B6 M9 J3`; reversing intact pair order gives `J3 M9 B6 O2`, exactly the fixed-14 chain-3 P1→H2→P2→H3 segment.

**Critical limitation:** `J3` is P3 in mask-transpose chain 2 but P1 in fixed-14 chain 3. The same state at different positions does not automatically imply a valid rainbow continuation because reductions are column-specific. This is a source-state graph, not yet one proven cryptographic rainbow chain.

## 4. Candidate Shanks/BSGS coordinate layer

The candidate arithmetic uses `p = Base58(9vw14) = 101054563`, `g = 5`, largest subgroup order `q = 20219`, and BSGS width `m = 143`. The primality/order arithmetic is exact conditional on these choices; the intended puzzle meaning of this modulus and generator remains unconfirmed.

### 4.1 Published target HASH160

```text
HASH160 mod p = 100106468
DLP x = 14998805
x mod 3 = 2; x mod 7 = 3; x mod 17 = 11
BSGS: giant i = 115; baby j = 81; q-log = 16526
```

The small residues select chain 3 / node 4 = `M9` / H2. Base36 gives `115 = 37` and `81 = 29`: `37` matches the G marker's paired digits `3,7`, while token 29 (`win`) is one of the source paragraph's N-ending words. Separately, `100106468 mod 1296 = 836 = Base36(N8)`, selecting the mask-transpose chain-2 start. These are compatible coordinates, not proof of the H/R functions.

### 4.2 Original-post SHA256d branch

The exact 50-token announcement text, concatenated without whitespace while preserving case, punctuation, curly apostrophe and `≈`, gives:

```text
SHA256d mod p = 23099249
DLP x = 28222442
x mod 3 = 2; x mod 7 = 3; x mod 17 = 11
BSGS: giant i = 118; baby j = 63; q-log = 16937
```

This shares the target's small DLP residues and selects the same `M9` coordinate. Its BSGS indices differ from the target branch by `+3` giant steps and `−18` baby steps. Base36 gives `118 = 3A` and `63 = 1R`; mirroring the baby index gives `1R → R1`, the fixed-14 chain-3 P3 endpoint. Mirroring `3A` gives `A3`, whose precise role remains unresolved.

This is the strongest current lookup/endpoint interpretation: target HASH160 selects internal node `M9`; the paragraph-hash branch points to endpoint `R1`. The transitions from `M9` to `R1` have not been derived.

## 5. Corrected mirrored word-final stream

The archived primary transcript has 50 whitespace-delimited tokens in the announcement. Taking the final alphanumeric character of each token, while retaining the standalone symbol `≈` as its own token, gives a **50-code-point** stream:

```text
yIdooglennnryswdedtItoeuleeon2n≈0tfkoulgreeynednse
```

This is 52 UTF-8 bytes because `≈` occupies three bytes. Replacing only `≈` with `~` or `=` gives a 50-byte ASCII candidate.

The 39-character prefix `yIdooglennnryswdedtItoeuleeon2n≈0tfkoul` contains only tokens 1–39 (sentences 1–4); it is not the full 50-token stream. Sentence 5 contributes the final 11 characters `greeynednse`. Keep the 39-character prefix and the 50-character stream distinct.

The 20-token fourth sentence separately gives `Itoeuleeon2n≈0tfkoul`; ASCII candidates tested were `Itoeuleeon2n~0tfkoul` and `Itoeuleeon2n=0tfkoul`.

## 6. New bounded mirror-hash controls

The six mirrored inputs below were projected through the same candidate p/g DLP using SHA-256, double-SHA256 and HASH160. The target reference residues are `(2,3,11)` for `(x mod 3, x mod 7, x mod 17)`.

| Mirrored input | Normalization | SHA256d DLP x | Residues `(mod 3,7,17)` | BSGS `(i,j)` |
|---|---|---:|---|---|
| 20-token sentence | original `≈` | 9547863 | `(0,3,0)` | `(31,62)` |
| 20-token sentence | `≈` → `~` | 43681510 | `(1,5,10)` | `(59,33)` |
| 20-token sentence | `≈` → `=` | 73155869 | `(2,3,7)` | `(24,95)` |
| 50-token word-final stream | original `≈` | 88821205 | `(1,4,13)` | `(135,52)` |
| 50-token word-final stream | `≈` → `~` | 8148188 | `(2,6,3)` | `(140,130)` |
| 50-token word-final stream | `≈` → `=` | 71561735 | `(2,0,14)` | `(46,116)` |

None reproduces the target triple `(2,3,11)`. SHA-256 and HASH160 controls for the same six representations also produce no exact target-triple match.

This rejects the simple claim that either the 20-character fourth-sentence mirror or the complete 50-character word-final stream, directly hashed in one of these standard ways, is the target's BSGS input under the candidate p/g model. It does **not** reject these strings as selectors, salts, intermediate material, or inputs to a still-unknown stage-specific construction.

## 7. Established vs. missing

**Reproducible source structure**
- O and numeric zero remain distinct in the canonical 21×50 transcription.
- The fixed-14 omission phases reconstruct all six non-seed columns of the 3×7 table.
- The mask-transpose view intersects the first view in exactly five states.
- The mirrored row-14 window uniquely reproduces `J3→M9→B6→O2`.
- Target HASH160 and no-space announcement SHA256d share the small DLP residues under the candidate p/g model.
- Their BSGS indices point to the source G/N markers and the mirrored `R1` endpoint.

**Still hypotheses**
- `p = Base58(9vw14)` and `g = 5` are intended puzzle parameters.
- HASH160 and paragraph SHA256d are the intended lookup values.
- `N8`, `M9` and `R1` have the proposed start/hit/endpoint meanings.
- The cross-view `J3` overlap is part of the author's intended collision mechanism.
- Mirrored text outputs are selectors or salts rather than direct hashes.

**Missing decisive mechanism**

No single `H` and position-specific `R1/R2/R3` family has been found that reproduces every transition and converts the target lookup into the 32-byte private scalar. UPD-33's bounded direct-hash tests found no common H among the simple tested serializations. The UPD-19 WIF-shaped string still fails Base58Check; correcting its checksum gives a different public key.

## 8. Next discriminating work

Do not repeat direct brainwallet, generic Caesar, arbitrary skip, or wildcard-fill searches already recorded in UPD-22/32/33. The next viable step is to derive a candidate transition rule from the **position-specific text selectors and fixed-14 omission phases**, then require it to predict all three chains and both hash branches without changing parameters between cases.

Until that succeeds, the state graph is a strong structural reconstruction, not a recovered rainbow table and not a private key.


## 9. Bounded digit-coordinate test for the +2 letter shift

UPD-24 §18 compares the 21 seven-pair states selected by the N-word clusters with the 21 mask-transpose states. Flattened in the recorded chain-major order, every letter coordinate advances by exactly +2 in the custom ORDER. The digit coordinates do not share a constant shift.

For reproducibility, the two digit vectors are:

```text
N-cluster: 5,3,6,2,1,7,9,4,1,5,2,8,3,6,1,4,7,9,5,2,8
Mask:      1,2,6,3,5,9,2,8,5,2,7,4,1,3,9,1,5,7,8,2,6
Difference (mask - N-cluster mod 10):
           6,9,0,1,4,2,3,4,4,7,5,6,8,7,8,7,8,8,3,0,8
```

Two bounded digit-rule controls were applied:

1. A single affine map (d_{mask}=a d_{N}+b \\pmod{10}), shared by all 21 cells, matches at most **5/21** positions (three tied parameter pairs: (a,b)=(9,6), (4,1), and (1,8)).
2. The 21-entry difference vector was compared against each 20-digit O, M, N and G channel under every cyclic offset, both forward and reversed. Best exact matches were O: **5/21**, M: **6/21**, N: **6/21**, G: **6/21**. No channel alignment reproduces the vector.

This supports a split-coordinate reading only at the structural level: the letter part of the selected view has a uniform +2 displacement, while its digit part needs another position-dependent rule. It does not yet identify that rule or prove that +2 is the cryptographic reduction R1. The source-window phase relation itself can explain the letter offset, so it is not independent evidence for a complete reduction function.


## 10. Independent arithmetic replication of the candidate BSGS layer

The candidate number theory was recalculated independently from the archived text and target bytes.

- Base58 decoding of `9vw14` gives `p=101054563`.
- `p` is prime, `p−1=2×3×7²×17×20219`, and `g=5` is a primitive root modulo `p`.
- Thus the full discrete-log exponent is unique modulo `p−1), conditional on this candidate p/g choice.

For the target HASH160:

```text
h_target mod p = 100106468
x_target       = 14998805
5^x_target mod p = 100106468  [verified]
x_target mod (3,7,17) = (2,3,11)
h_target mod 1296 = 836 = Base36 N8
```

For the archived 50-token announcement paragraph, all whitespace was removed while preserving exact case, punctuation, curly apostrophe and the standalone `≈` symbol. The resulting UTF-8 input is 206 Unicode code points / 212 bytes. Its independently recomputed double-SHA256 digest is:

```text
9d0114570e1c7659440b00fdee564bbbdfc78b466892e0e95238fbea2b434e8c
SHA256d mod p = 23099249
x_text       = 28222442
5^x_text mod p = 23099249  [verified]
x_text mod (3,7,17) = (2,3,11)
```

The large-subgroup projection was also checked directly. With `q=20219), `m=143), and `g_q=5^4998 mod p=69033307`:

| Branch | Projected target `h^4998 mod p` | q-log | BSGS decomposition | Check |
|---|---:|---:|---|---|
| Target HASH160 | 60167832 | 16526 | `115×143 + 81` | exact |
| Paragraph SHA256d | 41970324 | 16937 | `118×143 + 63` | exact |

Both q-log exponentiations reproduce their projected targets. These checks independently confirm the arithmetic behind the already recorded G/N/M and R1 correspondences. They do not independently confirm that the puzzle intended the candidate modulus, generator, or these two lookup branches.

The text tokenizer was also rerun against the archived transcript: exactly 50 whitespace-delimited tokens, with sentence counts `7,8,4,20,11`; the seven N-ending tokens are at positions `9,10,11,29,31,45,48`. The complete word-final stream is 50 code points:

```text
yIdooglennnryswdedtItoeuleeon2n≈0tfkoulgreeynednse
```

The 39-character prefix in older notes covers only tokens 1–39; the final 11 characters `greeynednse` come from sentence 5. This confirms the correction in §5 and prevents the truncated prefix from being mistaken for the complete text stream.


## 11. Audit of the seven N-marker O/M/N/G tuple selections

The tuple extraction in UPD-24 §10 was rechecked against the raw channels in UPD-23 §4. There is no transcription or block-index error; the apparent order change is deliberate:

- UPD-23 stores each block as `O,M,N,G`.
- UPD-24 reorders the same four digits as `M,N,G,O` before listing selected tuples.

The seven N-ending token positions select 1-based O-blocks by reducing each position modulo 20:

| Text token | Token position | O-block | Raw UPD-23 tuple (O,M,N,G) | Reordered (M,N,G,O) | State selected in the 3×7 view |
|---|---:|---:|---|---|---|
| been | 9 | 9 | 3894 | 8943 | Chain 2, P1 |
| in | 10 | 10 | 1042 | 0421 | Chain 2, H2 |
| Bitcoin | 11 | 11 | 4715 | 7154 | Chain 2, P2 |
| win | 29 | 9 | 3894 | 8943 | Chain 2, P1 |
| bitcoin | 31 | 11 | 4715 | 7154 | Chain 2, P2 |
| can | 45 | 5 | 9183 | 1839 | Chain 1, H3 |
| within | 48 | 8 | 5758 | 7585 | Chain 2, H1 |

Thus the selected tuple stream is exactly:

```text
8943, 0421, 7154 | 8943, 7154 | 1839, 7585
```

Its M-channel digits are `8,0,7,8,7,1,7`, matching the seven M-channel positions selected by the same modulo-20 indexing. This validates the text-to-channel lookup and its node labels. It does not show how the tuple digits transform a state or hash value; they remain selector/salt material until a common rule predicts outputs for all three chains.
