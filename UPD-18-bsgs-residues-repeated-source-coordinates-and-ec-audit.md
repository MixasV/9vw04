# 9vw04 — UPD 18: BSGS residues, repeated-source coordinates, and bounded EC audit

**Date:** 2026-12-10  
**Status:** Puzzle remains unsolved. This update records a stronger, reproducible indexing hypothesis; it does not claim a recovered private key or WIF.

## 1. Candidate finite-field construction

The author's BINGO clarification supports treating the single character `0` as a Base58-zero digit represented by `1`. Replacing only that character gives the legal Base58 token:

```
9vw04  ->  9vw14
```

Interpreting the entire corrected token as a Base58 integer gives:

```
p = 9vw14 (base58) = 101,054,563
```

This number is prime. The whole-token-as-modulus step is still a hypothesis: the author's BINGO reply confirms the zero interpretation, not explicitly the use of the five-character token as a modulus.

The image has five colour categories. Taking their count as the generator gives `g = 5`. Modulo `p`, 5 is a primitive root, so its order is:

```
p - 1 = 101,054,562
      = 2 × 3 × 7² × 17 × 20,219
```

The P2WPKH witness program is the HASH160 of the known compressed public key:

```
h = 1d370807509edbc004b999aad16f0665bc071e3f
h mod p = 100,106,468
```

The discrete logarithm equation

```
5^x ≡ 100,106,468 (mod 101,054,563)
```

has the reproducible solution:

```
x = 14,998,805  (mod 101,054,562)
```

This is a finite-field index candidate, **not** the Bitcoin private scalar.

## 2. Small subgroup projections select M9 without a large search

The most useful part is that the table coordinate does not require the full Pohlig–Hellman calculation or a large BSGS table.

For subgroup order 3:

```
A3 = 5^((p-1)/3) mod p = 72,929,782
T3 = h^((p-1)/3) mod p = 28,124,780 = A3²
therefore x ≡ 2 (mod 3)
```

For subgroup order 7:

```
A7 = 5^((p-1)/7) mod p = 7,526,126
T7 = h^((p-1)/7) mod p = 84,041,557 = A7³
therefore x ≡ 3 (mod 7)
```

Together:

```
x ≡ 17 (mod 21)
```

That is zero-based position 17 in the 3×7 every-25th-character table: **third chain, fourth position, M9**.

The same coordinate cross-checks against the other two extractions:

| View | Selected H2 candidate | Previous P1 candidate |
|---|---|---|
| Every-25th pair table | `M9` | `J3` |
| Mirror 5-character table | `5KH73` | `1HL58` |
| O-aligned table | `0567` | `9486` |

This correspondence depends on the provisional `P0 → H1 → P1 → H2 → P2 → H3 → P3` role assignment. It is a structural lookup match, not yet a demonstrated H/R chain.

A further small projection gives:

```
x ≡ 11 (mod 17)
```

and the order-49 projection gives `x ≡ 3 (mod 49)`. The residues 2, 3, and 11 are exact modular results, not estimates.

## 3. The large BSGS component also points back into the source grid

For the remaining prime factor `q = 20,219`, the Pohlig–Hellman subproblem reduces to a discrete log in a group of order 20,219. Baby-Step Giant-Step uses only:

```
m = ceil(sqrt(20,219)) = 143
```

The reduced generator and target are:

```
G = 5^4,998 mod p = 69,033,307
T = h^4,998 mod p = 60,167,832
```

The BSGS match is giant-step `115`, baby-step `81`:

```
G^81 = T × (G^143)^(-115)  (mod p)
x_q = 115 × 143 + 81 = 16,526  (mod 20,219)
```

The number `16,526` has several non-random-looking reductions to existing grid coordinates:

| Calculation | Exact result | Existing source structure |
|---|---:|---|
| `16,526 mod (20×26)` | `406` | 20 complete O-aligned cycles × 26-letter alphabet; pair index 406 is the second `N8P1A9C4D2E7` occurrence |
| `16,526 mod (7×58)` | `286` | 7 nodes × 58 Base58 symbols; the two `N8P1A9C4D2E7` occurrences are 286 letter-digit pairs apart |
| `286 / 26` | `11` | 11 complete 26-letter cycles; this is also the first jump in the repeated `9VW04` path |

Equivalently:

```
16,526 = 31×520 + 406
16,526 = 40×406 + 286
286    = 11×26
```

These are candidate reduction relations suggested by the source dimensions. They are **not yet author-confirmed definitions** of `R1`, `R2`, and `R3`.

There is a second independent alignment in the target hash itself:

- `h = 100,106,468`, so `h mod 1000 = 468).
- The repeated `9VW04` skip-path starts are at row-major character offsets 305 and 773.
- Their separation is exactly `468 = 9×52`, nine compressed-WIF character lengths.

The repeated contiguous fragment `N8P1A9C4D2E7` occurs at character offsets 240 and 812 (pair indices 120 and 406). The separation is 572 characters, or `286 = 11×26` letter-digit pairs. Its Base36 suffix link is also exact: `100,106,468` in Base36 is `1NLMN8`, ending in `N8`.

The two `9VW04` paths use the same gap vector:

```
[11, 2, 21, 28]
```

Their five sampled character positions are:

```
first path:  305, 316, 318, 339, 367
second path: 773, 784, 786, 807, 835
```

The start-to-start separation is `468 = 9×52`. From the last character of the first path to the start of the second is `406 = 7×58`. The three gaps after the initial 11 sum to:

```
2 + 21 + 28 = 51 = 52 - 1
```

This is a notably coherent fit to the 52-character WIF length, 58-symbol Base58 alphabet, 26-letter cycle, and seven-node chain. It still does not by itself specify how to turn the selected predecessor into a private key.

## 4. BSGS internal indices: suggestive, not proof

The BSGS parameters factor as:

```
m = 143 = 11 × 13
giant index = 115 = 5 × 23
baby index = 81 = 9²
```

These numbers can be associated with existing clues (11-jump, five colours, 9 seed, and letter/index values), but this is a post-calculation observation. It should not be used as proof unless a direct rule is found.

## 5. Falsification checks

### The finite-field exponent is not the Bitcoin scalar

The actual compressed public key is known, so a separate secp256k1 BSGS check can test whether the small-looking values are themselves the private scalar. No match was found for the published point in any of these bounded intervals:

- `0 ≤ k < 20,219`
- `0 ≤ k < 14,998,805`
- `0 ≤ k < 101,054,563`

Therefore `x = 14,998,805` and `x_q = 16,526` must not be presented as the private scalar. Their plausible role is lookup/indexing, if this construction is intended.

### Alternative obvious text hashes

A narrow comparison was made against HASH160 of the repeated text fragment, the corrected token, and the earlier 52-letter extraction. Their small-subgroup residues do not select the same `M9` cell and 11-jump coordinate. Among these tested interpretations, the published P2WPKH HASH160 is the one that aligns with both.

This does not rule out every possible post-derived text hash; it only weakens the most immediate candidates.

### Direct WIF assembly still fails

The natural direct Base36-pair-to-Base58 assembly using the every-25th extraction and two `9vw14` tokens does not pass Base58Check. One ordering happens to put `0x01` at the compressed-key marker position, but the version byte is `0x79` rather than `0x80` and the checksum fails. This is not a candidate WIF.

The earlier `1051` modulus idea is demoted: the archive warns that the bottom of the source image may be cropped, so `1050 + 1` is not a well-grounded modulus.

## 6. Current assessment and next required step

The strongest current working hypothesis is:

1. Correct the single zero in `9vw04` to the Base58-zero representation `1`.
2. Interpret `9vw14` as a candidate prime modulus.
3. Use the five colour categories as the candidate generator `g=5`.
4. Reduce the published P2WPKH HASH160 modulo that prime and solve the small finite-field DLP.
5. Use the small residues to select `M9/H2`; use the large BSGS component to locate the duplicated `N8` fragment and its 11-cycle separation.

This is now a substantially better-supported indexing hypothesis than the earlier arbitrary Base58 offsets or the `1051` construction. The remaining unresolved point is decisive: **derive one consistent, simple set of H/R transformations that connects the selected P1 state to a valid 52-character compressed WIF**. Until a candidate passes Base58Check, derives the published compressed public key, and reproduces the address, the puzzle remains unsolved.


## 7. A direct three-view composite-state test was also rejected

At the M9/H2 coordinate, three independently extracted views are available:
- every-25 pair: `M9`;
- mirror state: `5KH73`;
- O-aligned state: `0567`.

This suggests forming an 11-character composite state by concatenating the two-character, five-character, and four-digit views in that order. The same construction gives 20 ordinary 11-character cells; the initial seed cell is exceptional because its O-aligned value is the five-character `9VW04`.

For each chain, the provisional P→H pairs at columns 1→2, 3→4, and 5→6 were tested by hashing the composite P-state and reducing the digest to an 11-character Base36 value. The narrow test covered MD5, SHA-1, SHA-256, double-SHA-256, SHA3-256 and HASH160. It also tried the four clue-derived salt spellings `9vw04`, `9VW04`, `9vw14`, and `9VW14` as both prefix and suffix.

No tested digest/salt combination reproduced any of the nine expected composite H-states exactly.

This rejects the simplest “concatenate the three projections, then hash” interpretation. It does **not** reject the possibility that the three views are separate inputs to a nontrivial but clue-defined reduction. It is also a useful guard against assuming that their visual alignment alone is the missing H function.


## 8. The selected predecessor's three-view composite is not itself the key

At the selected M9/H2 coordinate, the three prior-state projections are:
- every-25 stream: `J3`;
- mirror stream: `1HL58`;
- O-aligned stream: `9486`.

Concatenating them in extraction order gives the natural 11-character candidate `J31HL589486`. Direct SHA-256-to-secp256k1 derivation was checked for this string, its lowercase form, and the reversed concatenation `94861HL58J3`. None produces the published compressed public key.

Therefore this 11-character composite is not, under the straightforward SHA-256 brainwallet interpretation, the private-key preimage. Its value is only as a possible rainbow-table candidate/chain state; no extra password variants were searched.


## 9. Why the candidate modulus may be intentional: its group-order factors echo the grid

The prime modulus is not only numerically manageable. Its multiplicative-group order has the exact factorization:

```
p - 1 = 2 × 3 × 7² × 17 × 20,219
```

Several factors map naturally to already observed puzzle structure:

| Factor | Candidate source meaning | Strength |
|---:|---|---|
| 3 | Three rainbow chains | Strong: the extracted table is 3×7 |
| 7² | Seven positions per chain, with the repeated special-letter crossings separated by seven O-cycles | Plausible; the square's second factor is not independently explained |
| 17 | G is the 17th symbol in the O-started alphabet when counted from 1 (zero-based position 16) | Direct positional match |
| 20,219 | The source dimensions/anchor written as 20 | 21 | 9: twenty complete O-cycles, 21 visible rows, and the token's leading 9 | Strong-looking but still a proposed reading of the digits |
| 2 | The O→M interval in the special-letter cycle | Direct numerical match, though not yet assigned to a specific group operation |

The small-order logarithm residues are equally structured:
- `x mod 3 = 2` selects the third chain using zero-based row numbering;
- `x mod 7 = 3` selects the fourth position;
- together they select the M9 cell already identified by the fixed-25 extraction and the mirror/O-aligned cross-checks;
- `x mod 17 = 11` reproduces the 11-cycle/skip value found between the duplicated N8 fragments and as the initial displacement in the repeated 9VW04 path.

This factorization pattern materially raises the plausibility that `p = 9vw14₅₈` and `g = 5` are intentional. It is not a formal proof: some readings (especially the `7²` and `20|21|9` interpretations) could still be post-hoc. The key distinction is that the prime, factorization, subgroup residues, and DLP are exact arithmetic; the semantic labels attached to some factors remain hypotheses.


## 10. Candidate interpretation of the three rainbow reductions

The two repeated `9VW04` subsequences follow the same sampled positions with jump vector:

```
[11, 2, 21, 28]
```

The first 11 is the initial displacement to the first V. The remaining three jumps are the natural candidates for the three reduction stages in the author's diagram:

| Candidate reduction | Jump | Existing structural meaning |
|---|---:|---|
| R1 | 2 | O→M interval in the O-started special-letter cycle |
| R2 | 21 | 3 chains × 7 positions |
| R3 | 28 | 4 special channels (O/M/N/G) × 7 positions |

The values satisfy:

```
2 + 21 + 28 = 51 = 52 - 1
```

so the three reductions span the 51-character distance from the first to the last position of a 52-character compressed WIF. Separately, the finite-field log gives `x mod 17 = 11`, matching the initial displacement, and the target residue `h mod 1000 = 468` matches the separation between the two repeated-path starts (`468 = 9×52`).

This is currently the best clue-based assignment for the three `R1/R2/R3` stages. It is not yet a complete definition of the reduction functions: the jump values explain the observed repeated path, but we have not shown how a general hash output is transformed into those jumps or how the resulting chain yields the WIF.



## 11. Source transcription correction (UPD-19)

The original image was rechecked after UPD-18. The third pair in the every-25 extraction is `T9`, not `I9`. The corrected matrix is:

```
T0 S3 T9 G3 F4 E6 D2
C1 A0 P2 N0 Q5 X5 L1
H0 K5 J3 M9 B6 O2 R1
```

The M9 coordinate and its predecessor J3 in the third chain are unchanged, but any full-stream arithmetic based on `I9` is superseded. See [UPD-19](UPD-19-corrected-every25-and-wif-shaped-assembly.md) for the corrected 52-character construction, structural validation, failed checksum, and public-key mismatch.
