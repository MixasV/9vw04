# 9vw04 — UPD 22: consolidated hypothesis status and author-clue map

**Date:** 2026-12-10  
**Status:** UNSOLVED. This is a navigation document that consolidates the useful conclusions through UPD-21. It separates confirmed facts from promising structures, exploratory mathematics, and rejected constructions.

## Executive position

The objective remains one valid **compressed 52-character Bitcoin WIF** that derives the published compressed public key and target P2WPKH address. No candidate has passed all validation checks.

The strongest working framework is a layered rainbow-table interpretation of the original post and grid:
- the author repeatedly points to rainbow tables, hashes, three chains, and three position-specific reductions;
- the grid supports an independently motivated 3×7 mirror extraction and a second O-aligned 3×7 view;
- the fixed-interval hint and the two-token mask make the 25-character spacing important;
- the BINGO reply endorses a one-symbol Base58-zero interpretation, but not conversion of the whole token;
- the every-25 extraction, mask, and proposed reductions produce a 52-character Base58 string with the expected WIF version and compression-marker bytes.

The missing part is decisive: **the actual H and R1/R2/R3 transformations have not been derived**. The WIF-shaped string fails checksum and target-public-key verification. It is an intermediate construction, not a recovered or nearly recovered key.

---

# PART I — Confidence ranking

> **Canonical source correction:** [UPD-23 — O-preserving 21×50 table and exact O-aligned resegmentation](UPD-23-canonical-o-preserving-grid-and-o-aligned-stream.md). Use this as the source transcription going forward: uppercase O and numeric 0 are preserved as distinct symbols.

## Tier 0 — Confirmed constraints and source facts

These are not hypotheses.

### Target and output
- Address: bc1qr5mssp6snmduqp9enx4dzmcxvk7qw83lceyy2v.
- Compressed public key: 039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b.
- Target HASH160 / P2WPKH witness program: 1d370807509edbc004b999aad16f0665bc071e3f.
- The author explicitly confirmed WIF as the answer format.
- Since the known public key is compressed, the expected mainnet WIF is 52 Base58 characters and normally begins K or L.
- A valid solution must pass Base58Check, derive the published compressed key, and reproduce the address.

### Grid
- The source image has 21 rows × 50 characters = 1,050 characters = 525 letter-digit pairs.
- The letters follow the fixed 26-character order TUVWYZROBMJKHLXQNPACDEFGIS.
- The letter sequence is deterministic from position; the paired digits carry the free numeric information.
- Five colour classes are present. The image audit finds the colouring deterministic by letter identity: O grey, M/G blue, N lavender, other letters white with pink digits.
- The independent glyph audit reports no transcription errors, hidden lowercase, or marked cells.
- Grey O is a letter O drawn as a grey glyph; it must not be conflated with actual digit zeroes.

### Author's explicit clue families
- Everything required is in the original post/message.
- The target format is WIF.
- Repeated rainbow references matter; the author confirmed the rainbow GIF as a hint and referred to the utility of repeated rainbow hints.
- “Every word is a clue”; “look in the mirror”.
- “Brian” is unusual; the author separately stated that spelling is incorrect on purpose.
- Daniel Shanks / Baby-Step Giant-Step is “very important”.
- The author suggested that every Nth character / a fixed-interval skip cipher may be hidden in the sequence.
- The five characters of 9vw04 appear twice in the Jan-2 private-key example: ******9vw04********************9vw04.
- A BINGO reply endorsed a one-symbol interpretation of zero as one Base58 digit.
- The author later said not to take everything at face value and that some statements may be technically incorrect.
- The author supplied the familiar three-chain / three-reduction educational rainbow-table diagram.
- The author replied “Rainbow table my friend” when asked about the exact mask positions or the zero's final/intermediate role; this redirects toward the mechanism but does not answer either question.

**Boundary:** a confirmed clue direction does not confirm a particular formula, string position, target hash, or encoding.

---

## Tier 1 — Strong structural hypotheses

These structures are the best foundation for further work. They fit the author's clue families and are reproducible from the grid, but no complete cryptographic transition rule has been demonstrated.

### 1.1 Rainbow-table architecture
**Confidence: high for the framework; unknown for the actual functions.**

The author's diagram is the standard architecture:

    P0 → H1 → R1 → H2 → R2 → H3 → R3 → P3

Its defining properties are multiple chains, alternating hash and reduction operations, and position-specific reductions. A real rainbow lookup extends a target hash through the remaining columns to see whether it reaches a stored endpoint, then regenerates the chain from the matching start to recover the preimage.

The diagram's example words are educational illustrations, not established puzzle plaintext. H is generic; the diagram does not identify MD5 or SHA-256.

### 1.2 Mirror extraction: 21 five-character states in 3×7
**Confidence: high for the extraction and geometry; medium for the rainbow-role assignment.**

The mirror clue points to the same pair positions in every visual row: positions 1, 3, 4, 5, and 7 (one-based). Their gaps are 2,1,1,2, a palindromic pattern. Applying those positions row-by-row gives:

    Chain 1: 9VW04 0UV32 1TU45 2ST20 6IS15 7GI83 5FG46
    Chain 2: 8EF57 2DE63 6CD24 4AC61 6PA43 3NP12 4QN72
    Chain 3: 0XQ43 0LX87 1HL58 5KH73 2JK51 1MJ36 6BM17

This is a clean 3×7 extraction: 21 equal-length states, matching the number and shape of positions in the author's diagram.

Not proven: that adjacent states satisfy a genuine hash/reduction transition. Calling these rows chains is a structural working label, not a cryptographic validation.

### 1.3 O-alignment independently cross-checks the special-colour endpoints
**Confidence: high for the cross-extraction relationship; lower for its cryptographic role.**

Starting from each grey O gives the cycle:

    OBMJKHLXQNPACDEFGISTUVWYZR

The special letter positions are O=0, M=2, N=9, G=16. Their paired digits form four 20-digit streams. The O/M/N/G tuples, preceded by the initial 9VW04, produce another 21-item / 3×7 arrangement:

    P0: 9VW04 | 7695 | 2942
    H1: 1688  | 5758 | 2125
    P1: 0893  | 3894 | 9486
    H2: 2732  | 1042 | 0567
    P2: 1344  | 4715 | 3685
    H3: 9183  | 3659 | 1296
    P3: 6087  | 9534 | 4355

The final two nodes of each mirror-derived chain carry a special marker:
- chain 1: G in 7GI83 and 5FG46;
- chain 2: N in 3NP12 and 4QN72;
- chain 3: M in 1MJ36 and 6BM17.

The O-aligned channels restore the digits paired with these markers. Marker order G,N,M is mirrored relative to O-aligned channel order M,N,G.

This is strong evidence that the mirror and O-aligned views are related. It does **not** prove that G/N/M are R1/R2/R3. Chain identity (three horizontal rows) and reduction-stage identity (three vertical columns) must remain separate.

### 1.4 Every-25 extraction matches two clue dimensions
**Confidence: high for the extraction; medium for its role in the WIF assembly.**

The Jan-2 mask's two visible token starts are 25 positions apart. The source rows are 50 characters wide, and the author explicitly mentions an every-Nth skip. Sampling the flattened grid at offsets 0,25,50,... gives:

    T0 S3 I9 G3 F4 E6 D2
    C1 A0 P2 N0 Q5 X5 L1
    H0 K5 J3 M9 B6 O2 R1

This is a second 3×7 view, distinct from both the mirror states and the O-aligned tuples.

Under the exact UPD-19 candidate transform, phase zero is the only one of the 25 tested step-25 phases that gives both WIF structural bytes 0x80 and 0x01. This is a useful finite clue-constrained result, not proof that the proposed transform is correct.

### 1.5 Repeated 9VW04 path
**Confidence: medium as a conditional source observation; lower as an intended rule.**

Under a cell-type-aware forward search with every gap constrained to at most 50 characters, the only repeated gap vector found for 9VW04 is:

    [11, 2, 21, 28]

The two paths are exact translations in the flattened source. The result depends on the imposed maximum-gap-50 model, which the author has not confirmed. It is not the same as the 25-character separation in the mask.

The last three gaps have a tempting structural decomposition:
- 2 = O→M in the O-aligned cycle;
- 21 = 3 chains × 7 positions;
- 28 = 4 special O/M/N/G columns × 7 positions;
- 2+21+28 = 51 = 52−1, the span between the first and last characters of a 52-character WIF.

Retain this as a possible interpretation, not an author-confirmed R1/R2/R3 rule.

---

## Tier 2 — Strongest current WIF-shaped construction, but NOT the answer

### 2.1 UPD-19 candidate
**Confidence: medium as an interesting construction; no confidence as a valid key until verification succeeds.**

Candidate:

    KwKNBE9vw14BvpxAjgZ9Q89FTGDwoNW9vw14kWCVESBkFkmWGspE

Recorded construction:
1. Take the 21 every-25 pairs.
2. Interpret each pair as a Base36 integer.
3. Add 54 (the Bitcoin Base58 index of lowercase w) and encode as two Base58 characters.
4. Apply backward Base58 rotations of 2, 21, and 28 to P1, P2, and P3 positions, respectively, in each seven-state row.
5. Insert 9vw14 twice at mask positions 7–11 and 32–36.

Why retain it:
- length exactly 52;
- Base58 decoding gives 38 bytes;
- version byte is 0x80;
- compressed-key marker is 0x01;
- phase zero is unique among the tested step-25 phases under this exact construction.

Why it is not the answer:
- embedded checksum is c2531123;
- required checksum is 2ab5620d;
- its checksum-corrected scalar derives public key 02a2d1c9b1caa06d62cfd484746c4ae97f3d63ee3a9ea04c9551a7b4087bb82ac8, not the target;
- it does not produce the published address.

Do not call this a recovered or nearly correct private key. It is a useful intermediate construction because it fits the WIF structure unusually well. The +54 offset and three rotations remain proposed operations, not author-confirmed rules.

### 2.2 Mask interpretation
**Confidence: high that it signals two repetitions; medium that 25 spacing matters; low that positions are literal in the final WIF.**

Confirmed: the example has 36 displayed characters, two five-character token occurrences, and their starts are 25 positions apart.

Unconfirmed: that it is an exact positional template for the final 52-character WIF; that 16 more wildcard positions should follow it; or that the literal five characters occur in the final Base58 string.

The author's “Rainbow table my friend” reply is not a yes/no confirmation of exact mask positions.

---

## Tier 3 — Finite-field / Shanks-BSGS candidate: exact arithmetic, uncertain puzzle semantics

### 3.1 The 9vw14 finite-field construction
**Confidence: high in the arithmetic conditional on p and g; low/medium that these choices are intended.**

The BINGO reply was made to the idea that the single zero represents one Base58 digit. In Bitcoin Base58, the zero-valued digit is represented by character 1. Thus the one-symbol replacement is:

    9vw04 → 9vw14

This does not confirm conversion of the entire token.

If 9vw14 is interpreted as a Base58 integer:
- p = 101,054,563, which is prime;
- the five colour classes suggest candidate generator g=5;
- 5 is a primitive root modulo p;
- p−1 factors as 2 × 3 × 7² × 17 × 20,219.

Using the published P2WPKH HASH160 reduced modulo p gives h=100,106,468 and the exact discrete log x=14,998,805. The residues x mod 3=2 and x mod 7=3 select zero-based row 2, column 3: M9 in the every-25 3×7 table. It is provisionally labelled H2, with predecessor J3; the corresponding mirror state is 5KH73 with predecessor 1HL58.

For the factor 20,219, Shanks BSGS uses 143 baby steps and returns subgroup log 16,526.

All of that arithmetic is reproducible. The semantic choices are not confirmed:
- p need not be the integer value of 9vw14;
- the number of colours need not be the generator;
- the intended lookup target may be a post-text hash rather than Bitcoin HASH160;
- the exponent is not the Bitcoin private scalar.

Directly using x as a secp256k1 private scalar fails the published key check. Bounded EC tests also reject simple small-range interpretations of x.

### 3.2 Candidate/target HASH160 bridge
**Confidence: low/medium; retain as a cross-check, not proof.**

The UPD-19 intermediate scalar derives its own compressed public key and HASH160. Feeding that HASH160 through the same candidate finite-field calculation selects N0 (chain 2, fourth position); the published target HASH160 selects M9 (chain 3, fourth position). Both have x mod 7=3, so they share the fourth position.

Apply the one-symbol mapping N0→N1. In Base36:

    N1 = 829
    M9 = 801
    829 − 801 = 28

This is a local N1−28=M9 relation matching the proposed third jump. It is intriguing but currently a single pairwise fit; it does not establish a universal R3 function.

The two HASH160 values' BSGS coordinates in the order-20,219 subgroup are:
- candidate: giant 54, baby 71;
- target: giant 115, baby 81;
- differences: (61,10).

The identities 61=50+11, 10=2×5, and 143=11×13 are exact but may be post-hoc. Do not elevate them to established rules.

### 3.3 9vw04 as a short rainbow-table state
**Confidence: medium that the visual/role resemblance matters; low that it is a direct H output.**

The textbook diagram uses short alphanumeric-looking intermediate states such as a04kd, 9kpmw, 1vn6s, dlcm4, re3xes, and 1tik0. The token 9vw04 has the same general shape and may be:
- a P-state / chain input;
- a reduced hash state R(H(x));
- another short chain identifier.

The diagram's H is generic; it does not specify MD5. Direct MD5 of example words does not reproduce the diagram's labels. The finite UPD-21 audit of 6,939 clue-derived strings against MD5, SHA-1, SHA-256, SHA3-256, BLAKE2s, CRCs, Adler/FNV/DJB2/SDBM/Java hash and simple Base36/24-bit projections found no direct 9vw04 match. Simple MD5 on the nine proposed P→H transitions also failed.

Keep “short rainbow state” as a useful interpretation of the token's role and format, but do not claim MD5 is the intended H or that 9vw04 is a direct digest.

---

## Tier 3.4 — More precise source role for 9VW04: P0, not necessarily H

UPD-23 preserves the user's corrected source table with uppercase O separate from digit 0. The mirror extraction from the first source row produces `9VW04` exactly, and the 3×7 role assignment puts it at the **first chain's P0 start state**. That is a more grounded role than calling it a hash output simply because it resembles the short H labels in the textbook diagram.

The O-aligned numeric layout independently starts with `P0=9VW04`; its first H1 candidate is `1688`. The two other starts/H1 pairs are `7695→5758` and `2942→2125`. Simple direct hash tests on these three starts did not produce the H1 values under the tested standard/simple hash projections. The real H remains unknown.

Working interpretation: keep `9vw04` as a likely chain-start/candidate state in the source extraction. Its repeated appearance in the mask may reflect its role in the WIF construction, but the mask's exact positional meaning remains unresolved. Do not insist that `9vw04` itself must be H(s).

## Tier 4 — Weak, incomplete, or unresolved interpretations

### 4.1 O-aligned intervals 2,7,7,10
These are exact geometric intervals O→M=2, M→N=7, N→G=7, G→next O=10. They fit the special marker channels, but are not yet a reduction formula. Do not conflate them with 2/21/28.

### 4.2 G/N/M as literal R1/R2/R3
The marker/channel cross-check is strong. The further claim that G, N, and M are the three reduction functions is weak and probably confuses chain identity with reduction-stage identity.

### 4.3 Whole-token Base36→Base58 conversion
The arithmetic 9vw04 base36 = 16,604,356 = 2U6u1 base58 is correct. The author's BINGO reply endorsed only a one-symbol zero mapping, not this full-token conversion. The direct UPD-15 assembly using 2U6u1 failed the compression-marker and checksum tests.

### 4.4 Which hash is the lookup target?
The author said “you got it” in response to a question offering two choices: hash of text extracted from the post, or Bitcoin address/public-key hash. This strongly endorses hash lookup but does not select between the two. P2WPKH HASH160 is the most natural known target, but the post-text branch remains open.

### 4.5 Brian→brain
This is a natural pun and may point to human-scale reasoning or a brainwallet-like step. Direct brainwallet candidates were tested without matching the public key. Retain the wordplay as a clue, not as the main construction.

### 4.6 Deliberate spelling errors
The January wording includes “a imagine” and “is a hit”; the author explicitly says spelling is wrong on purpose. The intended selection or operation remains unidentified. Do not assign each typo to a reduction without one rule working across all chains.

### 4.7 Bottom-edge cropping
An early source description raised the possibility that the image was cropped. Later source/image audits use the 21×50 visible grid and report a complete internally consistent 21-row tableau. A hidden continuation is not established.

---

## Tier 5 — Rejected or specifically falsified paths

“Rejected” means the specified construction was tested and failed; it does not prove that every imaginable method in the broad family is impossible.

1. Treating the finite-field log x as the Bitcoin private scalar: it does not derive the published secp256k1 public key. The 1051 toy modulus based on visible grid size is weaker and may depend on cropping.
2. Direct SHA/MD5/double-SHA of obvious post phrases, token, or extracted strings as the private scalar: tested examples do not match the target public key.
3. Direct ordinary hashes plus obvious 4- or 5-character truncation/encoding on the proposed chain states: no one rule reproduces all transitions.
4. Simple Caesar/additive Base36 reductions by 2/21/28 applied directly to H-state strings: none of the nine H→P transitions matches. This rejects the naive implementation, not the rainbow framework.
5. The UPD-15 unshifted +54/Base36 assembly with 2U6u1 mask motifs: non-WIF compression marker and bad checksum.
6. Literal 9vw04 inside a final Base58 WIF: impossible because Base58 excludes digit 0. Preserve zero in intermediate material and let the intended conversion explain the final output.
7. Wildcard filling of simple grid streams/mask skeletons: millions of variants produced no valid Base58Check WIF. Repeating more of the same will not recover the missing rule.
8. Simple raw grid reads, basic skip-N streams, colour-only streams, spirals, mirrors, and common brainwallet/hash variants: audited in earlier UPDs with no checksum or public-key match.
9. Treating [11,2,21,28] as the complete three-reduction definition: it is a conditional repeated-path observation with four gaps, not a derived rainbow function.
10. Treating the example words in the textbook diagram as puzzle plaintext: there is no evidence that wikipedia, secret, jimbo, rootroot, and similar words belong in this key.
11. Treating the Jan-2 mask as a fully specified 52-character positional template: it is a 36-character example; exact final-WIF positions were not confirmed.

---

# PART II — Which coherent hypothesis groups fit the author's clues?

This section groups mechanisms by how well they work **together**, rather than listing isolated coincidences.

## Group A — Best integrated model: rainbow lookup + mirror 3×7 + 25-step grid view

**Overall fit: strongest working model. Still incomplete; no valid WIF.**

| Author clue | Proposed reading in Group A | Status |
|---|---|---|
| Everything is in the post | Use text and image as one linked data source; do not import arbitrary dictionary words | Plausible; exact extraction missing |
| WIF | Final result must be valid compressed WIF matching the known public key | Hard constraint |
| Repeated rainbow hints, rainbow GIF, rainbow table with # | Real rainbow-table lookup with H and position-specific R1/R2/R3; # reinforces hashing | Strong conceptual fit |
| Three-chain / three-reduction diagram | Three horizontal chains, seven positions each, alternating P/H/R positions | Strong structural fit |
| Mirror | Symmetric pair-position selection 1,3,4,5,7 and mirrored endpoint markers cross-check O-alignment | Strong structural fit |
| Every Nth / fixed skip | Step-25 extraction; 25 is also the mask start spacing and half the 50-character row width | Strong arithmetic fit; exact role unproven |
| 9vw04 twice | Repeated token/mask material; potentially a short P-state or reduced state | Strong clue fit; role unknown |
| BINGO / zero | Map only the zero-valued Base58 digit to its character 1 in the relevant single-symbol conversion | Confirmed limited interpretation |
| Not face value / technically incorrect wording | Keep 0 as intermediate material; do not force literal 0 into final Base58 WIF | Plausible fit |
| Shanks / BSGS | Small educational finite-field log may identify chain coordinate or lookup position | Strong candidate arithmetic; semantic link unproven |
| Five colours / G,N,M,O | Five classes may supply a small parameter; O/M/N/G form independent marker channels | Source structure strong; g=5 speculative |
| Brian / no software | Intended reasoning may be human-scale; brain/wordplay may be secondary | Partial fit; mapping unknown |
| Deliberate spelling errors | May encode missing/extra letters or operation/index hints for R1/R2/R3 | Unresolved |
| 75% vs 80% / “one person close” | Supports retaining the current structural direction rather than restarting unrelated brute force | Qualitative only |

### What Group A still needs
A single, consistent H/R1/R2/R3 rule that:
1. acts on the extracted states using a source-defined representation;
2. explains the two appearances of 9vw04;
3. reproduces the observed relations across all three chains, not just one selected pair;
4. yields the correct 52-character WIF or its 32-byte scalar;
5. passes Base58Check and matches the published compressed public key.

Group A is our best research framework, not a solved method.

## Group B — Secondary mathematical layer: finite-field DLP + BSGS

**Overall fit: plausible add-on to Group A; lower confidence than the structural extraction.**

It can potentially explain BINGO / the one-symbol Base58-zero mapping, five colour classes as a candidate generator, the Shanks hint, the M9/H2 coordinate, and why the target P2WPKH HASH160 may be the lookup target.

But it requires unconfirmed choices p=int_base58(9vw14) and g=5, and it does not provide the WIF. Use it only as a possible indexing layer for Group A, never as a replacement for the grid-derived construction.

## Group C — Token as a short rainbow-table state

**Overall fit: useful interpretation, but H and R remain unknown.**

It explains why 9vw04 resembles the short alphanumeric intermediate states in the diagram and why the token may occur twice as a P-state or reduced state. It avoids forcing an illegal literal zero into the final Base58 WIF.

It does not explain how a word or string becomes exactly 9vw04. Direct MD5/SHA/simple-hash checks did not find it. Any next test must derive the same transformation on multiple known states, not search arbitrary words for a coincidental match.

## Group D — Isolated clue readings: do not promote without cross-checks

These cover only part of the clues:
- generic Brian/brain brainwallet;
- whole-token Base36→Base58 conversion to 2U6u1;
- G/N/M directly treated as R1/R2/R3;
- a one-off use of [11,2,21,28] as the complete reduction rule;
- literal MD5 of one likely word;
- treating the textbook diagram's example words as puzzle values.

None has a demonstrated rule satisfying the complete clue set.

## Group E — Rejected constructions

All paths in Tier 5. Their specific variants should not be repeated unless a new source clue changes the assumptions.

---

# PART III — Guardrails: do not conflate these objects

1. **Three different triples:** the three horizontal chains; the three vertical reduction stages R1/R2/R3; and the three chain-marker letters G/N/M. They may be related, but no proof identifies them as the same objects.
2. **Three different step patterns:** mirror extraction gaps 2,1,1,2; repeated flattened 9VW04 path gaps 11,2,21,28 (conditional on max-gap 50); O-aligned cycle intervals 2,7,7,10. They come from different geometries.
3. **BINGO scope:** it supports one-symbol zero→Base58-digit interpretation, not whole-token conversion to 2U6u1.
4. **No literal zero in final Base58:** Base58 excludes 0. The author may be describing an intermediate state or using “WIF” imprecisely at that point.
5. **UPD-19 is not a near-key:** checksum and public-key tests fail decisively.
6. **Finite-field exponent is not the Bitcoin private scalar:** it is a candidate table index under unconfirmed p/g assumptions.
7. **Do not select MD5 just because the token looks like a short hash:** the example diagram has generic H labels. A proposed H must reproduce multiple transitions under one consistent encoding.
8. **Do not use the example diagram's plaintext words without independent evidence.**
9. **Do not restart broad brute force:** the missing element is the intended transformation rule, not compute capacity.

---

# PART IV — Most useful detailed updates

Use this summary as the starting point; open the individual notes only for derivations:

- [UPD-4 — 75% assessment and mirror 3×7 extraction](UPD-4-reassessment-75-percent-and-3x7.md)
- [UPD-10 — 75% vs 80% and rainbow-chain reconciliation](UPD-10-75-vs-80-and-rainbow-chain-reconciliation.md)
- [UPD-11 — exact BINGO scope and unresolved target hash](UPD-11-correction-bingo-and-rainbow-lookup-target.md)
- [UPD-12 — O-aligned cycle and special colour channels](UPD-12-O-aligned-cycles-and-three-colour-channels.md)
- [UPD-13 — mirror/O-aligned endpoint cross-check](UPD-13-mirror-state-and-O-aligned-chain-crosscheck.md)
- [UPD-14 — chain roles and competing 2/21/28 geometry](UPD-14-chain-roles-and-three-reduction-geometry.md)
- [UPD-15 — mask and every-25 extraction](UPD-15-mask-alignment-and-25th-character-candidate.md)
- [UPD-16 — candidate finite-field DLP](UPD-16-finite-field-dlog-from-base58-zero-and-p2wpkh-hash160.md)
- [UPD-17 — M9 and repeated N8 cross-check](UPD-17-hash160-residue-selects-M9-and-repeated-N8.md)
- [UPD-18 — BSGS and bounded secp256k1 tests](UPD-18-bsgs-residues-repeated-source-coordinates-and-ec-audit.md)
- [UPD-19 — current WIF-shaped assembly and exact validation](UPD-19-corrected-every25-and-wif-shaped-assembly.md)
- [UPD-20 — candidate HASH160 N0→M9 local relation](UPD-20-candidate-hash160-N0-to-M9-reduction-and-20x52-audit.md)
- [UPD-21 — short-hash/MD5 audit for 9vw04](UPD-21-9vw04-short-hash-state-and-md5-audit.md)

**One-sentence working position:** continue from the mirror 3×7, every-25, and O-aligned grid structures and retain the UPD-19 WIF-shaped intermediate; the missing step is the actual H and the three column-specific reductions that satisfy the repeated rainbow, mirror, skip, zero, and Shanks clues together.

## Tier 5 — New proper-name branch: Brian's Brain (open / weak)

UPD-31 records a bounded test of the literal proper-name interpretation of the deliberate `Brian` spelling. The standard three-state Brian's Brain automaton was applied to the canonical 21×25 letter-pair colour map, with blue M/G as ON, lavender N as DYING and remaining cells OFF. Only a doubly wrapped 21×25 torus produced a 21-period, three-cell travelling pattern; finite and single-axis-wrap versions died out. A 3×7 down-sampling does not reproduce the established chain tables, and 24 direct SHA/double-SHA scalar constructions failed the target-public-key check. This branch is therefore **open but weak**: the author never names the automaton, the torus boundary is unsupported, and the colour-state mapping is not uniquely fixed. Do not treat the travelling pattern as a key derivation.

Full record: [UPD-31](UPD-31-brians-brain-cellular-automaton-hypothesis.md).