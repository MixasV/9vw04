# 9vw04 — UPD 40: exhaustive N=25 phase audit and selection of the source-aligned phase

**Date:** 2026-12-11  
**Status:** Reproducible phase comparison. The preferred N=25 phase is identified structurally; H/R and WIF remain unresolved.

## 1. Exact test definition

Use the canonical 21×50 transcription from UPD-23, preserving letter `O` and digit `0` as distinct characters. Flatten the 1,050 characters in row-major order.

For every possible starting phase p = 1,…,25, take:

`p, p+25, p+50, …`

This yields exactly 42 selected characters. Group consecutive selected characters into 21 pairs, then group seven consecutive pairs per chain:

- Chain 1: pairs 1–7;
- Chain 2: pairs 8–14;
- Chain 3: pairs 15–21.

Assign the seven positions provisionally as P0,H1,P1,H2,P2,H3,P3. For even p, the pair orientation is digit-letter; do not silently reverse it.

This tests all 25 phases under the same rule. It does not impose any additional filtering, deletion, or character normalization.

## 2. Important correction: the reverse-cycle property does not select a phase

For every one of the 25 phases, the selected letter labels are 21 consecutive letters in reverse order through the custom alphabet:

`TUVWYZROBMJKHLXQNPACDEFGIS`

This happens because each phase selects a fixed letter column from each physical row, and the source's letter at any fixed column advances by one step backwards in the custom cycle from row to row.

Therefore the fact that the phase-1 letters read `TSIGFEDCAPNQXLHKJMBOR` is correct, but **not unique to phase 1**. The earlier UPD-39 presentation overstated this as a phase discriminator. It is a property shared by all phases.

## 3. Exhaustive special-colour marker test

The four exceptional letter markers are G, N, M and O. A phase passes this test only if:
1. all four markers appear among its 21 selected letters; and
2. every selected marker falls in one of the three H positions (H1, H2, H3), never P0/P1/P2/P3.

Exactly **two** of the 25 phases pass:

### Phase 1 — starts at character 1

Selected pairs:

```
Chain 1: T0 S3 I9 G3 F4 E6 D2
Chain 2: C1 A0 P2 N0 Q5 X5 L1
Chain 3: H0 K5 J3 M9 B6 O2 R1
```

Special markers:
- G3: chain 1, H2;
- N0: chain 2, H2;
- M9: chain 3, H2;
- O2: chain 3, H3.

### Phase 24 — starts at character 24

Selected pairs:

```
Chain 1: 7I 1G 7F 0E 9D 1C 9A
Chain 2: 3P 9N 5Q 4X 1L 8H 7K
Chain 3: 2J 9M 7B 5O 2R 3Z 8Y
```

Special markers:
- G: chain 1, H1;
- N: chain 2, H1;
- M: chain 3, H1;
- O: chain 3, H2.

Thus the marker-only test does not distinguish the two. The previous note called this the "phase 23" alternative because it counted the zero-based offset 23. In 1-based source-character notation, it is **phase 24 / start character 24**.

## 4. Independent tie-break: the fixed-14 reconstruction

UPD-25 independently reconstructed the six non-seed columns H1 through P3 using the author's literal "N" hint interpreted as the 14th letter and a 14-character / seven-pair sweep over three seven-row bands.

That reconstruction is:

```
Chain 1: S3 I9 G3 F4 E6 D2
Chain 2: A0 P2 N0 Q5 X5 L1
Chain 3: K5 J3 M9 B6 O2 R1
```

Compare these 18 entries with the two surviving N=25 phases:

| N=25 phase | Exact matching non-seed states |
|---|---:|
| Phase 1 / start character 1 | **18 / 18** |
| Phase 24 / start character 24 | **0 / 18** |

Phase 1 therefore wins the independent cross-check decisively. It reproduces every non-seed state from the fixed-14 missing-letter reconstruction, not just the four coloured markers.

The only unresolved seed issue is unchanged:
- phase-1 N=25 gives P0 = T0 / C1 / H0;
- UPD-25's alternate phase-start interpretation gives T9 / C8 / H0;
- chain 3 remains H0 in both.

Do not claim that the full 21-state table is resolved until the chain-1 and chain-2 P0 digits are settled. UPD-25 §9 records that the unconfirmed +54 Base36→Base58 candidate structurally favoured T0/C1, while the mirror P0 leading digits 9/8 favoured T9/C8. Neither is decisive.

## 5. What the phase-1 table says about the three reductions

Across all three chains, the letter in each H→next-P step moves back by exactly one place in the custom alphabet:

- H1→P1: S→I, A→P, K→J;
- H2→P2: G→F, N→Q, M→B;
- H3→P3: E→D, X→L, O→R.

These are all `−1 mod 26` in the custom order. This is a genuine regularity in the reconstructed table, but it is not an independent proof of a cryptographic R function: the fixed-14 phases themselves move their omitted-letter labels backwards one place at a time.

A narrow digit-only control was also run. For each stage separately, no single affine map `d_out = a*d_in + b (mod 10)` fits the three chain transitions:
- R1 digit samples: 3→9, 0→2, 5→3;
- R2 digit samples: 3→4, 0→5, 9→6;
- R3 digit samples: 6→2, 5→1, 2→1.

This rejects only the simplest one-digit affine reduction model. It does not test a reduction that uses the full hash/state, the mirror-selected three-digit payload, or a clue-defined salt. Direct common-hash and bounded H/R variants already tested in UPD-14, UPD-33 and UPD-37 are not repeated here.

## 6. Working conclusion

The phase decision is now much firmer:

- N=25 is grounded by the 25-character spacing of the two `9vw04` motifs in the January mask and the later fixed-interval hint.
- The exhaustive 25-phase scan leaves two candidates under the special-colour/H-position test.
- The independent fixed-14 reconstruction selects phase 1 uniquely: 18/18 non-seed states match, versus 0/18 for phase 24.
- The reverse custom-cycle property is shared by all phases and must not be used as a unique proof.
- P0 digits T0/C1 versus T9/C8 remain unresolved for chains 1 and 2.
- The letter part of the three H→P transitions has a simple −1 custom-cycle progression; digit reductions and the common H function remain unknown.

The next useful task is to interpret the remaining digit information using only explicit source clues, rather than inventing new offsets or hash families. No WIF candidate has been validated.
