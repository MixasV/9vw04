# 9vw04 — UPD 59: mask exactness, N=14 reduction-table test, and WIF validation reset

**Date:** 2026-12-11  
**Status:** Bounded falsification pass. No WIF recovered. This note records what the repeated mask means, what was tested from the N=14 extraction, and which direct routes fail cryptographic validation.

## 1. README history correction

The original README commit is `9292ee0361e2976214e306dc7c7b308ae1a1d3cd`. Its README blob was `468e37c31c31dda2ed7c756475aeb460e23e2933`.

That same blob persisted through the narrow initial-README-to-UPD-2 transition because UPD-2 was added as a separate file. It did **not** remain unchanged throughout the repository history. Comparing the initial commit with the current main-branch README commit `d8eb5e2a0094033dc3c7f79cc5064c294f7f77c7` gives 210 commits ahead; the README is modified, with 244 additions and no deletions. The current README blob is `2c49a00b5f7ae064ce10f768b8e8cdfefc5da42d`.

The earlier statement that the README had not changed since the first commit was an overgeneralisation and is withdrawn.

## 2. What the repeated mask does—and does not—mean

The author's displayed mask is:

```text
******9vw04********************9vw04
```

It is 36 characters long. With 1-based positions, the motifs occupy 7–11 and 32–36, with 20 asterisks between. The author described the five symbols as appearing twice in a private-key example, but did not confirm that the 36-character mask is the complete 52-character compressed WIF or that the asterisks specify all exact key positions.

Three distinct results must not be conflated:

1. **Mask geometry:** the two motif starts are 25 positions apart. This is exact in the example and is one reason the N=25 extraction is source-motivated.
2. **Repeated source-grid path:** under a row-major, cell-type-aware search with each gap constrained to at most 50 characters (the physical row width), `9→V→W→0→4` occurs twice with the same gap vector `[11, 2, 21, 28]`. This is not a contiguous occurrence of the motif in a 52-character key; it is a variable-jump path in the image. The ≤50 bound is a modelling choice, not an author-confirmed rule.
3. **52-character candidate construction:** two `9vw14` tokens can be inserted at positions 7 and 32 into a 42-character chain-state stream. The resulting string still has to be derived by the actual H/R process and pass the WIF checks; length and motif placement alone do not validate it.

The original token includes a literal `0`, which is forbidden in Bitcoin Base58. The author's BINGO response supports the single-symbol interpretation of a zero-valued Base58 digit as `1`; it does not authorise globally changing every zero or replacing the whole five-character token by a Base36 integer.

## 3. Direct WIF checks of the two natural 52-character assemblies

### UPD-19 every-25 assembly

The proposed string is:

```text
KwKNBE9vw14BvpxAjgZ9Q89FTGDwoNW9vw14kWCVESBkFkmWGspE
```

It is 52 characters and decodes to 38 bytes with mainnet version `0x80` and compressed marker `0x01`. Its included checksum `c2531123` does not equal the required double-SHA256 checksum `2ab5620d`; the decoded scalar also derives a different compressed public key.

A bounded one-character repair was tested at every position, substituting every other Base58 character: 52 × 57 = 2,964 candidates. None passed Base58Check. This rejects the idea that the displayed construction is one output-character typo away from the target.

### Mask-transpose chain assembly

The mirrored mask-derived 3×7 table is:

```text
G1 F2 E6 D3 C5 A9 P2
N8 Q5 X2 L7 H4 K1 J3
M9 B1 O5 R7 Z8 Y2 W6
```

Inserting two `9vw14` motifs after the first three and next ten pairs gives:

```text
G1F2E69vw14D3C5A9P2N8Q5X2L7H4K19vw14J3M9B1O5R7Z8Y2W6
```

This string contains the forbidden letter `O`. Replacing that one symbol with each of the 58 Base58 characters still never gives a mainnet WIF: every resulting decode starts with version byte `0x65`, not `0x80`. The table therefore cannot be accepted as a direct WIF fill.

## 4. N=14: test the three 25-entry bands as actual reduction tables

The literal every-14th-character extraction from the 1,050-character source selects 75 digits. In three consecutive 25-digit bands:

```text
4335446896892519570087114
7894213726072541334253467
3466682632283452715773556
```

A direct scalar reading was tested over all six band orders, all eight independent band-reversal patterns, and both concatenated and position-wise interleaved forms: 96 source arrangements. None derived the published compressed public key, either as a direct decimal scalar or through the tested standard digest-to-scalar conversions (SHA-256, double-SHA256, SHA-512 halves, SHA3-256 and BLAKE2s).

A more relevant rainbow-table test treated the three 25-state bands as candidate lookup tables for R1/R2/R3:

```text
candidate P -- H --> digest -- (digest index mod 25) --> selected state
```

Using the nine P→H candidate edges in the N=25 3×7 table, standard hashes (MD5, SHA-1, SHA-256, double-SHA256, SHA-512 and HASH160), source-derived salt candidates, both digest byte orders and forward/reverse band lookup produced **zero of nine** expected H→next-P matches. This falsifies the simplest “hash then index one of the three 25-entry bands” interpretation. It does not show that the N=14 streams are irrelevant; it shows that this obvious use does not implement the reductions.

## 5. Direct H and brainwallet controls

The old N=25 table and the mask-transpose 3×7 table were tested for a single common direct H rule across their nine P→H transitions. The finite family included standard hash functions, natural case/reversal and pair encodings, and salts taken from the original text, the 52 letters preceding true zeroes, O/M/N/G channels, grey-map outputs, and the short seed forms. No common rule reproduced the nine expected transitions. The best isolated score was only 2/9 and came from one particular salt/encoding choice; the hits did not extend to the other edges and are not accepted as a rule.

A separate direct-brainwallet control generated 53 source-derived strings from the two 3×7 views, their joined path, the grey selector output, and the 52-letter predecessor stream. Upper/lower/reversed forms, source-derived prefixes/suffixes, SHA-256, double-SHA256, SHA-512 halves, BLAKE2s, SHA3-256 and HMAC-SHA256 yielded 61,446 scalar checks. **None** derived the published compressed public key.

These are finite negative controls, not proofs that every possible hash, encoding or salt is impossible. They do mean that another arbitrary salt or another direct hash of a visually attractive string is not a justified next step.

## 6. Current conclusion and acceptance rule

- The mask positions 7–11 and 32–36 are exact in the author's example; they support the 25-column separation, but do not by themselves define a complete WIF template.
- The repeated `9VW04` source-grid path is real under the stated ≤50 jump model, but it is not the literal repeated mask fragment and does not provide key characters directly.
- The N=14 75-digit stream is reproducible, but neither a direct scalar nor a simple three-band modulo-25 reduction-table reading works.
- Neither the old nor the mask-transpose state tables currently have a common, source-defined H/R implementation.
- No WIF has been recovered.

A candidate is accepted only if it is a 52-character compressed mainnet WIF, passes Base58Check, derives the published compressed public key `039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b`, and reproduces the published address. A correct-looking prefix, 52-character length, mask alignment, or isolated hash hit is insufficient.
