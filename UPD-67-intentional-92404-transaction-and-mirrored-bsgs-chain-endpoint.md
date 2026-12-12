# 9vw04 — UPD 67: the intentional 92,404-sat transaction anchors the text-hash BSGS endpoint

**Date:** 2026-12-12  
**Status:** Earlier candidate based on the Base58/p/g branch. The author-intent report remains relevant, but the UUB→118 interpretation is secondary and is not confirmed by the author. UPD-68 provides a more source-direct 52-scaled O-map route to M9 and the fixed-14 chain tail. No H/R implementation or valid WIF has been recovered.

## 1. New author statement changes the priority of the transaction

The researcher reports that, after asking Gem Finder about the final transaction on the puzzle wallet and the amount 92,404, the author replied:

> “I sent it like that for a reason.”

The exact reply permalink was not supplied when this note was written. We therefore preserve this as a researcher-reported direct answer, not as an independently archived public post.

The safest conclusion is that the **2024-11-28 transaction arrangement was deliberate**. The reply does not by itself prove which output, fee field, or encoding is the intended clue. The accounting must remain clear:

```text
input        513,532 sat
payment      420,000 sat
fee            1,128 sat
change        92,404 sat
```

The 92,404-sat amount is the change returned to the puzzle address; 420,000 sat was paid externally.

## 2. The transaction supplies a candidate Shanks giant index

The two transaction values that most directly match the known WIF mask are:

- `420,000 = 42 × 10,000` sat. A 52-character compressed WIF with two five-character `9vw04` motifs has `52 − 5 − 5 = 42` non-motif positions.
- `92,404` sat, whose integer value in Bitcoin Base58 is `UUB`.

In the source-derived custom order

```text
TUVWYZROBMJKHLXQNPACDEFGIS
```

the zero-based positions are `U=1, U=1, B=8`. Reading them in order gives **118**. No case folding, digit substitution, or guessed offset is required.

The earlier p/g candidate is:

```text
p = Base58_integer("9vw14") = 101,054,563
g = 5
p − 1 = 2 × 3 × 7² × 17 × 20,219
q = 20,219
m = ceil(sqrt(q)) = 143
```

Here `9vw14` is only a local Base58-numeral interpretation of the visible motif: Bitcoin Base58 has no glyph `0`, and its zero-valued digit is represented by `1`. This is not a global replacement of grid digit zero or letter O. Neither this p nor g=5 has been confirmed by the author.

For the first announcement paragraph, preserving exact case and punctuation and removing whitespace only, SHA256d gives the q-subgroup logarithm:

```text
x_text mod q = 16,937
16,937 = 118 × 143 + 63
          i       j
```

Thus the transaction-derived 118 is exactly the BSGS **giant index i** for the first-paragraph SHA256d branch. The other coordinate is independently source-sized:

```text
63 = 21 visible grid rows × 3 rainbow chains
```

This alignment is now much more important because the author reportedly confirmed that the transaction was deliberately made that way. It is still conditional on the p/g and text-hash choices.

## 3. Mirror the BSGS coordinates into source pair values

The text-hash BSGS indices, written in Base36, are:

```text
118 = 3A
 63 = 1R
```

Applying the author's mirror instruction to each two-character index reverses the order:

```text
3A → A3
1R → R1
```

A fresh exact scan of the canonical 21×50 grid finds:

| Mirrored pair | Occurrences in the literal source grid |
|---|---|
| `A3` | 3: row 6 / pair 24; row 15 / pair 7; row 20 / pair 12 |
| `R1` | **1: row 6 / pair 12** |

The `R1` result is especially specific: it is both the only literal `R1` pair in the 1,050-character source grid and the **P3 endpoint of Chain 3** in the best-supported N=25 phase-1 scaffold:

```text
Chain 3: H0 → K5 → J3 → M9 → B6 → O2 → R1
         P0    H1   P1   H2   P2   H3   P3
```

The `A3` count of three may be relevant to the three-chain structure, but its exact role is not yet determined. Do not treat the count alone as proof.

## 4. A candidate rainbow lookup route now has a start and an endpoint

The target public-key HASH160 branch in the same provisional p/g model gives BSGS coordinates:

```text
target HASH160: (i,j) = (115,81)
Base36:               (37,29)
small residues:       x mod 3 = 2, x mod 7 = 3, x mod 17 = 11
```

The already recorded marker interpretation is:
- `37` matches the G-channel paired digits 3 and 7;
- `29` points to word 29, “win”, in the 50-token announcement paragraph and its N-ending word group;
- the small residues select Chain 3, H2 = `M9`.

The text-hash branch, now anchored by the intentional transaction, mirrors its baby coordinate to `R1`, the Chain 3 P3 endpoint. That gives a plausible, concrete rainbow-table lookup picture:

```text
target HASH160 → Chain 3 H2 = M9
                       │
                       └─ remaining chain tail:
                          M9 --R2--> B6 --H--> O2 --R3--> R1
                                                     Chain 3 P3
```

This is the most useful way to apply the new clue: the transaction fixes the text-hash giant coordinate; the grid/rainbow dimensions fix the baby coordinate; the mirrored baby coordinate identifies a source pair that is the endpoint of the same chain where the target HASH160 lands at H2.

**The displayed tail is a required candidate route, not a validated calculation.** The actual R2, H, and R3 operations have not been derived. A proper solution must reproduce this tail and all other transitions under one common, clue-defined procedure.

## 5. The displacement between text hash and target HASH160

The two BSGS coordinate pairs are:

```text
first-paragraph SHA256d: (118,63)
target public-key HASH160: (115,81)
difference (target − text): (−3,+18)
```

The corresponding q-log difference is:

```text
16,526 − 16,937 = −411
−411 = −3 × 143 + 18
18 = 3 × 6
```

This has a natural rainbow-table dimension: three chains, each with six transitions between seven nodes. It is a useful cross-check to test against the complete P/H scaffold, not an independently proven transition rule.

## 6. Controls and limits

- Interpreting 118 as the fixed skip interval N and sampling every 118th character of the raw 1,050-character grid does not produce `9VW04` or `40WV9`. A 118-character stride is even and therefore samples only one character parity. The corresponding 59-pair-phase sweep with the existing mirror selector also fails to reproduce a known state. Do not conflate the BSGS giant index 118 with the still-unresolved fixed-skip N clue.
- The 1,128-sat fee is mechanically `141 vB × 8 sat/vB`; the resemblance to 11/28 is not an independent proof. The secondary relation `141 = 143 − 2` may be retained as a check, not as a decoding rule.
- The exact X permalink for the new author reply is still needed for independent archival verification.
- The p/g model, text-hash target, Base36 mirror interpretation, and endpoint use remain hypotheses, despite the unusually specific cross-view matches.

## 7. Next falsifiable task

Do not introduce a new modulus or search arbitrary WIF strings. Fix the following candidate path and test one source-defined H/R mechanism against **all** three chains:

1. target HASH160 selects Chain 3 H2 = `M9`;
2. the remaining tail should be `M9 → B6 → O2 → R1`;
3. mirrored text-hash baby index gives the P3 endpoint `R1`;
4. the transaction supplies giant index 118, while 21×3 gives baby index 63.

The source's 52-zero predecessor stream, O/M/N/G channels, 50-token text, and Stanford salt/rainbow diagram are the permitted candidate inputs. Any proposed H/R rule must be fixed before checking all nine P→H transitions and the three reductions. A final key candidate must pass Base58Check and reproduce the published compressed public key and address exactly.

**No private scalar or valid WIF has been recovered.**


## Superseded priority note (2026-12-12)

Do not read the UUB→118 path in this update as the established interpretation of the author's transaction. The new leading transaction/O-map hypothesis is [UPD-68](UPD-68-92404-base52-o-coordinate-selects-mirror-M9-and-fixed14-chain-tail.md): `92404 = (34,9,0)₅₂` → O0 → N9 → mirror M9. The 118 branch remains an alternative numerical cross-check, pending an independent source rule.
