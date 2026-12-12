# 9vw04 — UPD 70: exhaustive six-way colour-state audit of the Brian's Brain branch

**Date:** 2026-12-12  
**Status:** Bounded falsification / ambiguity audit. No H/R rule or WIF recovered.

## 1. Why revisit the branch

The author's deliberate spelling “Brian” permits the proper-name reading **Brian's Brain**, a three-state cellular automaton. UPD-31 tested the most natural colour assignment and one reversed assignment. This update exhausts all six ways to assign the three highlighted pair-colour groups to the automaton's states, while keeping ordinary white/pink pairs OFF.

The source matrix is the canonical 21×25 pair grid. Its highlighted groups are:
- blue M/G pairs: 40 cells;
- lavender N pairs: 20 cells;
- grey O pairs: 20 cells.

The automaton is standard Brian's Brain: OFF cells become ON when exactly two of their eight Moore neighbours are ON; ON becomes DYING; DYING becomes OFF. No rule parameters are fitted.

## 2. All six assignments on a 21×25 torus

Notation below lists the initial states assigned to **(Blue M/G, Lavender N, Grey O)**. Ordinary pairs remain OFF.

| Blue | Lavender | Grey | Transient μ | Period | Cells at cycle state |
|---|---|---|---:|---:|---:|
| OFF | ON | DYING | 75 | 21 | 4 ON + 4 DYING |
| OFF | DYING | ON | 21 | 1 | extinction |
| ON | OFF | DYING | 21 | 21 | 3 ON + 3 DYING |
| ON | DYING | OFF | 21 | 21 | 3 ON + 3 DYING |
| DYING | OFF | ON | 21 | 1 | extinction |
| DYING | ON | OFF | 75 | 21 | 4 ON + 4 DYING |

Thus the previously highlighted three-cell travelling pattern is **not unique to the original blue-ON / lavender-DYING / grey-OFF assignment**. A second assignment—blue ON, lavender OFF, grey O DYING—produces the same 21-period orbit after the same 21-generation transient.

For both three-cell assignments, the state at generation 21 is identical (1-based row, pair-column coordinates):

- ON: (1,23), (3,24), (3,25)
- DYING: (2,24), (2,25), (21,23)

The subsequent orbit is therefore identical; the cycle itself cannot distinguish whether N or O was initially DYING.

## 3. Finite-boundary control

All six assignments were also run with an outside-OFF boundary (no wrap). Every run goes to extinction:
- the two 4+4 toroidal branches die by generation 13;
- the other four assignments die by generation 20 or earlier.

The persistent 21-period orbit therefore depends on the toroidal boundary assumption. UPD-31 separately checked the four natural boundary combinations for the original blue-ON / lavender-DYING / grey-OFF mapping; wrapping only one axis also led to extinction.

## 4. Relationship to the rainbow scaffold

The seven-state tracks previously extracted by sampling the 3-cell orbit every three generations remain:

```text
Track 1: W2 R5 M9 H5 Q1 A9 E6
Track 2: Y9 O3 K3 L4 N1 C7 F8
Track 3: W5 R1 M9 H7 Q5 A3 E6
```

These tracks are the same for the two assignments that share the 3+3 attractor. They contain isolated overlaps with the existing mirror/fixed-interval tables (including M9, E6, Q5 and R1), but they do not reproduce the nine P→H transitions or a complete P/H/R sequence.

The CA branch therefore supplies no independent way to choose the 3×7 rainbow table, define H, or define R1/R2/R3. Its visually attractive 21-period pattern is conditional on a torus and is not unique to one colour-state assignment.

## 5. Conclusion

- The six-way state-mapping search is now exhaustive for the three highlighted colour groups, with ordinary pairs fixed OFF.
- Two distinct mappings produce the same 3-cell, 21-period travelling orbit.
- All six mappings extinguish under finite boundaries.
- The extracted tracks still do not reproduce the main rainbow-chain states.
- This remains a possible interpretation of the “Brian” spelling, but it is not a validated part of the key-recovery chain.

Do not use the toroidal CA output as a WIF fragment or as proof of the intended colour semantics. The main unresolved requirement remains one source-derived H and three consistent reduction functions that predict all chains and ultimately pass the published WIF/public-key/address checks.
