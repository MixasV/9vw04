# 9vw04 — UPD 31: Brian's Brain cellular-automaton interpretation (exploratory)

**Date:** 2026-12-11  
**Status:** New proper-name hypothesis; exact CA behaviour reproduced, but the mapping/boundary rule is not established by the author. No WIF solution.

## 1. Why this is a distinct reading of “Brian”

The author wrote “Nope just your Brian and everything in the post” and later explicitly said the spelling was incorrect on purpose. The ordinary reading is “brain” / brainwallet, which has already received extensive direct-hash testing. A separate literal proper-name reading is **Brian's Brain**, the three-state cellular automaton devised by Brian Silverman.

Brian's Brain has three states: off, on/firing, and dying/refractory. An off cell becomes on when exactly two of its eight Moore-neighbours are on; an on cell becomes dying; a dying cell becomes off. See the [NetLogo Models Library description](https://ccl.northwestern.edu/netlogo/models/Brian%27sBrain) and [cellular-automata exercise](https://www.dpi.inpe.br/gilberto/cursos/cst-317-2014/exercise-cellular-automata.pdf#page=2).

This is a genuine new interpretation of the deliberate “Brian” spelling, not a claim that the author intended a cellular automaton.

## 2. Most natural grid-state mapping tested

Use the canonical 21×25 letter-pair matrix (UPD-23), and its image-audited special-letter colours:

- blue M/G pairs → ON/firing (40 cells);
- lavender N pairs → DYING/refractory (20 cells);
- grey O pairs plus all ordinary white letters → OFF (the digit slots are not part of this letter-cell CA).

The CA rule is fixed to standard Brian's Brain B2/S/C3. No custom birth/survival rule is used.

Two boundary conditions were compared:

1. **Finite / outside-off boundary:** all activity dies out by generation 19. There is no persistent pattern.
2. **Toroidal 21×25 boundary:** after a 21-generation transient, the configuration enters a cycle of period 21. In the first cycle state (generation 21), there are exactly 3 ON and 3 DYING cells:

       ON:    (row 1, pair-col 23), (row 3, pair-col 24), (row 3, pair-col 25)
       DYING: (row 2, pair-col 24), (row 2, pair-col 25), (row 21, pair-col 23)

At each subsequent generation the entire six-cell pattern translates exactly **one row downward**, with columns fixed. After 21 steps it returns to the same state. This is a three-cell travelling pattern on the 21-row torus.

That exact 21-step cycle and three-cell travelling pattern are the interesting observation. They align numerically with the 21-row grid and the three-chain clue, but the toroidal boundary is an extra assumption; the finite-boundary run instead dies out.

## 3. Mapping ambiguity

The colour-to-state mapping is not uniquely fixed by the author. A control that reverses the blue/lavender roles (lavender ON, blue DYING, others OFF) also produces a 21-period travelling pattern on the torus, but only after a 75-generation transient and with **4 ON + 4 DYING** cells. Making grey O the ON state instead produces extinction. Therefore the three-colour pattern alone does not determine the intended state assignment.

The blue-ON / lavender-DYING mapping is the most economical candidate because M/G share blue and N is lavender, matching the existing special-channel partition; it is still a hypothesis.

## 4. A first, bounded extraction from the travelling pattern

In the blue-ON run, the three ON trajectories occupy pair-columns 23, 24, and 25. Sampling each trajectory every three generations gives 7 states per track (21 states total):

    Track 1: F2 C5 N9 L5 J0 O9 Y6
    Track 2: E9 A3 Q3 H4 M1 R7 W8
    Track 3: F5 C1 N9 L7 J5 O3 Y6

Applying the puzzle's custom-ORDER mirror and the already established single-symbol 0→1 intermediate mapping gives:

    Track 1: W2 R5 M9 H5 Q1 A9 E6
    Track 2: Y9 O3 K3 L4 N1 C7 F8
    Track 3: W5 R1 M9 H7 Q5 A3 E6

These are **not** the existing old every-25 or mask-transpose 3×7 tables. They share a few states with them (notably M9, E6, Q5 and R1), but no complete chain or P/H sequence has been identified. Sampling every third generation is a possible 21→3×7 grouping, not yet author-confirmed.

## 5. Direct scalar controls

A bounded direct-key test was run on the most natural blue-ON / lavender-DYING mapping. SHA-256 and double-SHA256 were applied to:

- the initial 525-cell trit array;
- the state after the 21-generation transient;
- the complete 21-state cycle (one byte per trit);
- the cycle encoded as ASCII trits;
- the ordered ON/DYING trajectory cell indices (16-bit BE and LE).

Each digest was interpreted as a scalar modulo the secp256k1 order, in both big- and little-endian order, then checked against the published compressed public key. **24 direct constructions were tested; none matched.** This only rejects those direct scalar encodings, not a possible use of the CA as a selector or rainbow-table reduction.

## 6. Assessment and next discriminating condition

This is worth retaining because it gives a source-grounded algorithm for the intentional “Brian” spelling, uses the 21×25 pair grid and the three special colour classes, and produces an exact 3-cell travelling pattern with a 21-step period under toroidal wrapping.

It is not yet a strong solution mechanism because:

- the author never names Brian's Brain or a cellular automaton;
- toroidal wrapping is not explicitly stated and the finite-boundary version dies;
- the state-colour assignment is ambiguous;
- the seven-state sampled tracks do not reproduce the already-established 3×7 chains;
- no direct scalar/WIF has been recovered.

The next useful test must be independently fixed by another clue: e.g. a text-derived rule that chooses the boundary condition, the ON/DYING colours, or the generation phase. Do not search arbitrary CA rules or arbitrary phases. The CA remains an **open HYP-005 proper-name branch**, not an explanation accepted into the main chain model.
## 7. Boundary-condition control and reproducibility details

The same blue-ON / lavender-DYING initial state was rerun with all four natural boundary choices:

| Vertical wrap | Horizontal wrap | Result |
|---|---|---|
| No | No | Extinction by generation 19 |
| Yes | No | Extinction by generation 19 |
| No | Yes | Extinction by generation 19 |
| Yes | Yes | 21-step transient, then 21-period travelling pattern |

Thus the persistent three-cell traveller is **specific to wrapping both axes**. A one-axis wrap is not enough. This is a material weakness: the puzzle grid does have a cyclic letter order, but it does not explicitly say that the 21×25 physical pair matrix is a torus in both directions. The row/column boundary rule must be justified independently before the CA result is promoted.

The three seven-state tracks in §4 are also only one natural down-sampling (every 3 generations) of the 21-step cycle. Their letter coordinates progress by +3 in custom ORDER after mirroring, but their pairs do not reproduce the old every-25 or mask-transpose 3×7 states. Do not treat the resulting streams as recovered rainbow chains.