# 9vw04 — UPD 38: method reset and chronology of the 75% feedback

**Date:** 2026-12-11  
**Status:** Reweighting of existing evidence. No new key claim and no WIF solution.

## 1. The chronology changes the evidential weight

UPD-8 records that the author's approximately 75% assessment was given after UPD-1/2, before the later finite-field and BSGS constructions (UPD-16 onward), the O-aligned channels (UPD-12/13/23), and the later multi-view state graph.

Therefore those later constructions cannot explain why the author rated the work at 75% at that time. They may be useful checks, but they must not be retroactively treated as what earned the original assessment.

The user's additional direct author message is:

> “You are on the right track. Once the pieces fall into place you’ll see it 😊”

This is qualitative confirmation of direction, not confirmation of any specific modulus, generator, DLP residue, state label or WIF candidate.

## 2. Restore the early extraction as the primary track

The work already present by UPD-1/2, as reconstructed in UPD-4 and UPD-8, was concentrated on:

1. the mirror-like selection from each 50-character source row that produces the 21 five-character states and the 3×7 layout;
2. the fixed 26-letter custom cycle beginning with T;
3. the 52 actual digit-zero cells, distinguished from the 20 grey letter-O cells;
4. the 52-letter row-major stream formed by taking the letter immediately preceding each true digit zero;
5. the attempt to map that 52-letter stream into the 52-character WIF domain.

The canonical corrected predecessor-letter stream is:

```text
YHSOXUHWBPIKFVMSLTJEYXUMPVKIRQUJFZHIKAVLIOXTJAWHIBXT
```

This is the historical early path and should be the main object of the next analysis. Do not silently substitute the later O-aligned four-digit tuples or the candidate 26,000-state space for it.

## 3. What the early WIF-shaped conversion did and did not show

The earlier A1Z26 plus-53 conversion produced:

```text
L3EAKG3JwB461H8E7F5zLKG8BH64DCG51M346vH74AKF5vJ34wKF
```

It is 52 characters and Base58-decodes to 38 bytes with mainnet version byte `0x80`. But the byte after the 32-byte scalar is `0xc6), not the compressed-WIF marker `0x01`; the checksum also fails. The candidate's scalar does not derive the target public key, and the bounded small-offset test did not repair it.

The result therefore provides no key. Its evidential value is narrower: the 52-character predecessor-letter stream can be made WIF-shaped by a simple numerical mapping, but the choice of +53 was not independently derived. Do not continue adjusting arbitrary global shifts until one happens to fit.

## 4. Keep the three-reduction clue, but do not assume the jump numbers are the functions

The repeated `9VW04` source paths and the author's three-chain rainbow diagram make three position-specific operations R1/R2/R3 a sensible model. UPD-8 records the candidate gap vector `[11,2,21,28]`, with the first 11 acting as the initial displacement and the remaining values proposed as three jumps.

However:
- the repeated vector depends on a maximum-gap-50 search constraint;
- the values 2, 21 and 28 have not been shown to transform the early 52-letter sequence;
- direct additive and straightforward Josephus interpretations have already failed in the tested forms;
- the rainbow diagram requires three different reductions at fixed stages, not necessarily literal character skips of those sizes.

The next useful question is not “which arithmetic coincidence can be found for 2, 21 and 28?” It is “what precise, source-derived sequence operation takes the 52 letters through three different stages and predicts the same output in all three chains?”

## 5. Demote later mathematical branches to secondary cross-checks

Keep the following results in the record, but do not make them the starting assumptions for the main extraction:

- candidate `p=Base58(9vw14)`, `g=5`, Pohlig–Hellman and BSGS;
- target HASH160 selecting M9 and the paragraph hash yielding R1;
- O/M/N/G digit channels and their selected tuples;
- mask-transpose 3×7 table and the five-state overlap;
- 26,000-state five-character encoding and its bounded tests;
- Block 138,725 / Len Sassaman interpretation.

Their arithmetic or source extraction may be reproducible, but their intended role in the author's solution has not been confirmed. Several of the most attractive number matches were discovered after the 75% feedback and can be post-hoc.

## 6. Practical reset rules

1. Preserve the canonical 21×50 source transcription with `O` and `0` distinct.
2. Keep the 52 predecessor-letter string intact as the primary 52-position object.
3. For each proposed operation, write down its exact input, selected positions, output and predicted WIF property before calculating.
4. Require the same three R-stage rules to work across all three chains; no per-chain tuning.
5. Apply the single-symbol `0→1` Base58 interpretation only at the exact step where the hypothesis requires it. Do not replace every zero globally.
6. Defer BSGS until a finite candidate domain and the H/R mappings are independently established.
7. Do not accept any candidate until Base58Check, the compressed marker, the published compressed public key and the target address all validate.

## Conclusion

The new working priority is a deliberate return to the early 75% path: mirror extraction, custom alphabet, the exact 52-zero predecessor-letter stream, and the three-stage sequence operation. The later finite-field/BSGS and O-channel work remains supporting material, not the foundation. The author's “right track” message justifies staying with the broad extraction direction; it does not license treating any of our speculative formulas as confirmed.

No valid WIF has been recovered.
