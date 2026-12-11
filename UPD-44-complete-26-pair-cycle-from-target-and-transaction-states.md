# 9vw04 — UPD 44: complete the 26-pair alphabet cycle with target-hash and transaction states

**Date:** 2026-12-11  
**Status:** New cross-source state-cycle reconstruction. The finite-field parameters remain provisional; no WIF recovered.

## 1. The 21 visible mirror states cover 21 of the 26 adjacent-letter edges

UPD-37 defined the natural state domain from the five-character mirror format:

```text
state = d + X Y + a b
```

where X,Y are adjacent letters in the custom alphabet:

```text
ORDER = TUVWYZROBMJKHLXQNPACDEFGIS
```

There are 26 adjacent directed pairs in this cyclic order and 1,000 possible three-digit payloads `d a b`, so the domain contains 26,000 states.

For an integer v in [0,25999], the existing encoding is:

```text
i       = floor(v / 1000)
payload = v mod 1000
state   = digit(payload, hundreds)
          + ORDER[i] + ORDER[(i+1) mod 26]
          + last_two_digits(payload)
```

Equivalently, if payload is formatted as three decimal digits `d a b`, the result is `dXYab`.

The 21 source-derived mirror states occupy these 21 distinct adjacent-letter pairs:

```text
TU UV VW BM MJ JK KH HL LX XQ QN NP PA AC CD DE EF FG GI IS ST
```

The five missing pairs are not scattered. They are one contiguous segment of the custom alphabet cycle:

```text
VW → WY → YZ → ZR → RO → OB → BM
      ^    ^    ^    ^    ^
      five absent edges in the visible 21-state extraction
```

Thus the source extraction gives 21 of the 26 edge labels, with precisely the five-edge gap **WY, YZ, ZR, RO, OB**.

## 2. Five independently derived values fill the five missing edge labels

The candidate p/g construction already used in UPD-16/26 is retained unchanged:

- `p = Base58(9vw14) = 101,054,563`, prime;
- `g = 5`, primitive root modulo p;
- for a transaction amount A, compute `x = log_g(A mod p)`, then project `x mod 26,000` through the established 26,000-state encoding.

The five missing pairs are filled exactly as follows:

| Missing pair | Input and operation | Exact integer | Mod 26,000 | Reconstructed state |
|---|---|---:|---:|---|
| WY | Published target HASH160 as a 160-bit integer, direct mod 26,000 | HASH160 | 3,695 | **6WY95** |
| YZ | DLP of 2024-11-28 change, 92,404 sat | 30,242,829 | 4,829 | **8YZ29** |
| ZR | DLP of 2021-10-20 outgoing amount, 2,032,356 sat | 67,969,143 | 5,143 | **1ZR43** |
| RO | Target HASH160 reduced mod p, then mod 26,000 | 100,106,468 | 6,468 | **4RO68** |
| OB | DLP of 2021-11-03 incoming amount, 1,928,356 sat | 60,795,118 | 7,118 | **1OB18** |

All five state labels follow from the index quotient in the 26,000-state domain; the three digits follow from its remainder. No letter-pair label was manually assigned.

The two target-hash states are two natural projections of the same published HASH160:
- raw HASH160 modulo 26,000 gives WY;
- HASH160 modulo p, then modulo 26,000, gives RO.

The other three are DLP projections of the three transaction values that cross the address history:
- the 2024 change output 92,404 sat;
- the 2021 October outgoing amount 2,032,356 sat;
- the 2021 November incoming amount 1,928,356 sat.

## 3. Transaction-history controls

The archive lists the four funding/decrease/increase events for this address; the 2024 transaction page gives the exact input, outputs and fee. Applying the same DLP-to-26,000-state rule to the other directly relevant transaction amounts gives:

| Historical amount | DLP x under p/g | State projection | Pair label status |
|---|---:|---|---|
| 2021-01-05 funding, 2,547,616 sat | 87,825,175 | 1GI75 | GI is already present |
| 2021-10-20 outgoing amount, 2,032,356 sat | 67,969,143 | 1ZR43 | **ZR is missing; fills it** |
| 2021-10-20 change UTXO, 513,532 sat | 98,588,730 | 7FG30 | FG is already present |
| 2021-11-03 incoming amount, 1,928,356 sat | 60,795,118 | 1OB18 | **OB is missing; fills it** |
| 2024-11-28 external output, 420,000 sat | 80,147,557 | 5QN57 | QN is already present |
| 2024-11-28 change output, 92,404 sat | 30,242,829 | 8YZ29 | **YZ is missing; fills it** |
| 2024-11-28 fee, 1,128 sat | 31,446,379 | 3HL79 | HL is already present |

The final 2,020,760-sat balance is not a transaction output; applying the same operation to it gives `x=22,280,840` and state `8IS40`, whose pair IS is already present.

This is a useful control: the three historically important transaction values fill the three missing transaction-derived edge labels, while the other transaction amounts land on pair labels already represented in the source extraction. The result is not obtained by changing the modulus/generator for each transaction.

Sources:
- [Puzzle archive, transaction chronology and amounts](https://puzzles.agntn.dev/collections/9vw04)
- [2024-11-28 transaction: 513,532 sat input, 420,000 sat output, 92,404 sat change, 1,128 sat fee](https://writteninbitcoin.com/en/tx/67dbb2436ed6d064b96b5854c31f74856e86152a11a4ea8224bbd3ba78984a21)
- [2021-10-20 transaction: 2,547,616 sat input and 2,032,356 / 513,532 sat outputs](https://writteninbitcoin.com/en/tx/82702e8a59babe3ad12ac5c7246f9ea98ad384860c9bbb119a6aeaf184146cb0)

## 4. The completed 26-state cycle

In the custom ORDER direction, the resulting full cycle is:

```text
1TU45 → 0UV32 → 9VW04 → 6WY95 → 8YZ29 → 1ZR43 → 4RO68 → 1OB18
→ 6BM17 → 1MJ36 → 2JK51 → 5KH73 → 1HL58 → 0LX87 → 0XQ43
→ 4QN72 → 3NP12 → 6PA43 → 4AC61 → 6CD24 → 2DE63 → 8EF57
→ 5FG46 → 7GI83 → 6IS15 → 2ST20 → back to 1TU45
```

The 21 source states plus the five derived states now supply exactly one five-character state for each of the 26 adjacent-letter pairs in ORDER. The missing five form one continuous arc between the visible `VW` and `BM` edges.

This is the strongest structural reading of the missing portion so far. It may be relevant to the author's note that the image's bottom edge could be cropped, but it does not prove that the five derived states are literal omitted image rows or that the transaction history was deliberately chosen for this purpose.

## 5. Direct key-assembly controls: the completed cycle is not itself the WIF

Three natural direct constructions were tested and rejected:

1. Concatenate the 26 three-digit payloads in cycle order, interleaved by state, or in three channel-major runs. The resulting 78-digit decimal strings were tested as direct secp256k1 scalars and as SHA-256 / double-SHA-256 brainwallet inputs over all 26 rotations and both cycle directions. No candidate derived the published compressed public key.
2. Pack each of the 26 payloads as a fixed-width 10-bit integer. This gives 260 bits. All five ways to remove four bits (front/back split), all 26 cyclic starts, and both directions were tested: 260 variants, zero target public-key matches.
3. Encode each payload, or each full 26,000-state index, as a two-character Base58 block. Across both cycle directions and every rotation, no resulting 52-character string had the required WIF version byte 0x80 and compressed marker 0x01. The same test with positions 7–11 and 32–36 overwritten by the clue-derived legal Base58 motif `9vw14` also produced zero structural WIF candidates.

Therefore, the 26-state cycle is a **state-space reconstruction**, not a direct 52-character key assembly. Do not concatenate its payloads or claim the puzzle solved.

## 6. Fresh author-profile posts: unclassified, not yet puzzle-confirmed

A public profile capture on December 11 shows two newer posts by GemfinderOfX:
- a standalone number `21,000,001`;
- an image captioned “Art this is art”, comparing the Bitcoin curve `y² = x³ + 7` with the NIST P-256 curve.

Under the current state encoding:
- raw `21,000,001 mod 26,000 = 18,001` gives `0AC01` (pair AC, already present);
- under the candidate p/g model, `log_5(21,000,001) = 91,221,995`; modulo 26,000 gives `9LX95` (pair LX, already present).

This number does not fill one of the five missing edges and does not reproduce the target's `(mod 3, mod 7, mod 17) = (2,3,11)` coordinate. Treat it as an unclassified fresh post, not a confirmed puzzle hint. The curve image reiterates the standard secp256k1 equation; no additional operation is determined by the image alone.

Profile capture and image:
- https://www.sotwe.com/GemfinderOfX
- https://pbs.twimg.com/media/HZMiZBracAEVh1D.jpg

## 7. What this establishes and what remains missing

Established conditionally on the candidate p/g model:
- all 21 source mirror states correspond to 21 distinct adjacent pairs in the custom 26-letter cycle;
- the five absent pairs are one contiguous arc, `WY,YZ,ZR,RO,OB`;
- two target-HASH160 projections and three historical transaction DLPs produce exact five-character states for those five missing pairs;
- all seven directly relevant transaction amounts tested use the same p/g and 26,000-state projection;
- direct assembly of these 26 states does not produce the target WIF.

Still missing:
- proof that `p = Base58(9vw14)` and `g=5` are the intended parameters;
- the actual common H function and stage-specific R1/R2/R3 transformations;
- the rule connecting the completed 26-state ring to a 52-character compressed WIF.

A valid final answer must still pass Base58Check, derive the published compressed public key, and reproduce the target P2WPKH address.


### Bounded checks of the new number and the curve's +7

The image's `+7` is the coefficient `b` in the secp256k1 curve equation, not automatically a multiplicative-group generator. To check the distinction, the alternative `g=7` was tested under the same candidate prime `p=101,054,563`:

- `ord_p(7) = 33,684,854`, not `p−1 = 101,054,562`;
- the target HASH160 residue, the exact announcement-text SHA256d residue, and the 2,020,760-sat balance are not in the subgroup generated by 7;
- therefore `g=7` cannot replace `g=5` in the finite-field lookup that produced M9/K5.

The standalone `21,000,001` post was also checked without treating it as confirmed puzzle data:

- factorisation: `21,000,001 = 11 × 1,909,091`; it is not prime, so it is not a replacement prime modulus;
- as a raw 26,000-domain projection it gives `0AC01` (pair AC, already present);
- under the candidate `p/g=101,054,563/5` DLP it gives `x=91,221,995`, hence `9LX95` (pair LX, already present);
- it therefore does not fill the five missing edge labels;
- as an x-coordinate on secp256k1, (x^3+7) is a quadratic non-residue modulo the curve prime, so it is not the x-coordinate of a curve point.

These checks do not prove the two new posts are puzzle hints. They only prevent the most direct readings of `21,000,001` or the displayed `+7` from silently changing the existing model.
