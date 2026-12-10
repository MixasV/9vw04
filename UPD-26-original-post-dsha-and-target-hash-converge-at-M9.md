# 9vw04 — UPD 26: the original announcement text and target HASH160 converge at M9

**Date:** 2026-12-10  
**Status:** New text-hash branch with an exact modular cross-check. Strong clue-connected hypothesis, not a recovered WIF.

## 1. Candidate text input

The archived December 21 source transcript contains a 50-token announcement paragraph. Removing all whitespace while preserving:
- the original letter case;
- punctuation;
- the curly apostrophes;
- the standalone approximately symbol ≈;
- the dollar amount and its punctuation;

produces a 206-character Unicode string (212 UTF-8 bytes).

The source transcript is preserved here:
[Original post text and provenance](https://github.com/agntn/puzzles/blob/main/assets/sources/9vw04/gemfinderofx-2024-12-21.md).

The normalization is simply concatenation of the 50 whitespace-delimited tokens in their published order. No word is dropped, reordered, lower-cased, or punctuation-stripped.

## 2. Double-SHA256 and the same finite-field construction

Apply SHA-256 twice to the UTF-8 bytes of that no-whitespace paragraph:

    SHA256d =
    9d0114570e1c7659440b00fdee564bbbdfc78b466892e0e95238fbea2b434e8c

Using the previously proposed modulus and generator:
- p = Base58 integer value of 9vw14 = 101,054,563;
- g = 5;
- h_text = int(SHA256d, big-endian) mod p = 23,099,249;

the discrete-log equation is:

    5^x_text ≡ 23,099,249 (mod 101,054,563)

Its exact solution is:

    x_text = 28,222,442

The independent subgroup residues are:

| Modulus | x_text |
|---:|---:|
| 2 | 0 |
| 3 | 2 |
| 49 | 10 |
| 17 | 11 |
| 20,219 | 16,937 |

For the large subgroup 20,219, the same BSGS width m=143 gives:
- reduced generator G = 69,033,307;
- reduced text target T_text = 41,970,324;
- giant-step index 118;
- baby-step index 63;
- subgroup logarithm 118 × 143 + 63 = 16,937.

The equation was checked directly.

## 3. Compare with the published Bitcoin HASH160

The target public-key HASH160 is:

    1d370807509edbc004b999aad16f0665bc071e3f

Under the same p and g construction, the existing target calculation gives:

    h_target = 100,106,468
    x_target = 14,998,805

Its subgroup residues are:

| Modulus | x_target |
|---:|---:|
| 2 | 1 |
| 3 | 2 |
| 49 | 3 |
| 17 | 11 |
| 20,219 | 16,526 |

The key cross-check is:

    x_text mod 3  = 2 = x_target mod 3
    x_text mod 7  = 3 = x_target mod 7
    x_text mod 17 = 11 = x_target mod 17

Equivalently:

    x_text mod 357 = 164 = x_target mod 357
    where 357 = 3 × 7 × 17.

The first two residues select the third chain and fourth node in the reconstructed 3×7 table: **M9 / H2**. The shared residue 11 also matches the initial displacement in the two repeated 9VW04 paths. Thus the hash of the exact original announcement text and the published target HASH160 independently land on the same M9/H2 lookup coordinate and the same 11-index clue.

There is one further structured difference:

    x_text mod 49 = 10
    x_target mod 49 = 3
    difference = 7

Because 49 = 7², the two logs are one seven-step increment apart inside this subgroup coordinate. This could be a one-node/one-cycle displacement in the seven-position structure, but that interpretation is not yet demonstrated.

For the large BSGS subgroup, the coordinate pairs are:
- text: (giant 118, baby 63);
- target: (giant 115, baby 81).

Their differences are +3 giant steps and −18 baby steps. These values may be relevant to the three-chain geometry, but no R1/R2/R3 assignment is claimed from them.

## 4. Normalization controls

This was not obtained by blindly trying arbitrary strings. A bounded comparison tested 14 natural text normalizations (exact no-whitespace text, lower/upper case, apostrophe normalization, removing ≈, alphanumeric-only forms, punctuation removal, character reversal, word-order reversal, word reversal, word sorting, and sentence-order reversal) with SHA-256, double-SHA256, and HASH160.

Within that finite test set, only the exact case- and punctuation-preserving no-whitespace paragraph with double-SHA256 reproduced all three target residues modulo 3, 7, and 17. In particular:
- keeping ≈ matters;
- keeping the original curly apostrophes and punctuation matters;
- preserving the original case matters;
- keeping the 50 words in their published order matters.

This is not proof that the author intended this exact normalization. It is, however, a much more specific result than a generic hash coincidence because the transformation uses the whole original paragraph and reproduces three independently clue-relevant residues.

## 5. How this fits the rainbow-table model

A coherent candidate interpretation is now:

1. The original post paragraph is one hash input.
2. The published P2WPKH HASH160 is the lookup target.
3. Both values are reduced through the same candidate finite-field/BSGS construction.
4. Both arrive at M9/H2 in chain 3, with shared x mod 17 = 11.
5. The 3×7 source table and the fixed-14 sweep provide the chain/H/P geometry needed for the subsequent rainbow lookup and reconstruction.

This could explain why the author responded positively to a question contrasting a hash of text from the post with a hash of the Bitcoin address/public key: the text hash may be a second endpoint/input in the same rainbow-table path rather than an alternative unrelated puzzle.

The critical limitation remains: p=101,054,563 and g=5 are clue-connected hypotheses, not author-confirmed parameters; the common residue does not yet identify the actual H or R1/R2/R3 functions. No scalar or WIF follows directly from either logarithm.

## Conclusion

The exact no-whitespace, double-SHA256 hash of the original announcement paragraph produces a finite-field logarithm whose residues modulo 3, 7, and 17 exactly match those of the target HASH160. Both select the same M9/H2 location and the same 11-index clue. This makes the original text a serious candidate for the second hash endpoint in the rainbow-table model.

It is not a private key and does not complete the chain. The final result must still be a 52-character compressed WIF that passes Base58Check, derives the published compressed public key, and reproduces the target address.


## 3.1. A BSGS-coordinate echo of the 3×7 geometry

The two large-subgroup logarithms decompose as:

| Input | Giant index | Baby index | Subgroup log |
|---|---:|---:|---:|
| No-space post-text SHA256d | 118 | 63 | 16,937 |
| Target HASH160 | 115 | 81 | 16,526 |
| Text minus target | **+3** | **−18** | **+411** |

The coordinate difference is therefore (+3,−18), and 18 = 3 × (7−1): three chains, each with six transitions between seven nodes. This is an exact arithmetic identity. It is suggestive that the post-text hash and target HASH160 may be separated by a traversal involving the whole 3×7 table, but it does not specify the direction or define any reduction function.

The small subgroup also differs by exactly one seven-step at order 49:

- text log: 10 = 3 + 7;
- target log: 3.

This leaves the mod-7 coordinate equal to 3 (the fourth node / M9) while shifting the larger mod-49 coordinate by one seven-element block. Treat this as a possible rainbow-chain displacement, not as proof.


There are two further exact decompositions of the subgroup-log difference:

    16,937 − 16,526 = 411
    411 = 3 × 143 − 18
    18 = 3 × 6
    411 = 7 × 58 + 5

The first reading is especially suggestive for a rainbow table: three chains, each with seven nodes and six transitions, give 3×6=18 transitions; the BSGS giant coordinate differs by exactly three. The second reading uses seven nodes, the 58-symbol Base58 alphabet, and five colour classes. These are exact arithmetic identities, but the semantic assignment is still a hypothesis and should not be used as a reduction formula until it works on all chain states.
