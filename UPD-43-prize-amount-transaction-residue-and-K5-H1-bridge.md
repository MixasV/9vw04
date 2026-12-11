# 9vw04 — UPD 43: the 2,020,760-sat residue and the pre-puzzle transaction

**Date:** 2026-12-11  
**Status:** New transaction-provenance clue and exact DLP cross-view. The p/g construction remains provisional; no WIF recovered.

## 1. Why the displayed prize is not exactly 0.02 BTC

The announcement says "0.02 bitcoin ≈ $2,000.00", but the proof-of-funds address contains 2,020,760 sat (0.02020760 BTC), i.e. 20,760 sat more than 2,000,000.

The amount is not a single output created for the puzzle. The address has an older transaction history:

- 2021-01-05: received 0.02547616 BTC.
- 2021-10-20: the 0.02547616 BTC UTXO was spent; the transaction had outputs 0.02032356 BTC and 0.00513532 BTC, with a fee of 0.00001728 BTC.
- 2021-11-03: received another 0.01928356 BTC.
- 2024-11-28: the 0.00513532 BTC output was spent. The transaction paid 0.0042 BTC externally and returned 0.00092404 BTC as change; fee 0.00001128 BTC.

The final amount is the sum of the untouched 2021 output and the 2024 change:

~~~text
0.01928356 BTC + 0.00092404 BTC = 0.02020760 BTC
1,928,356 sat + 92,404 sat = 2,020,760 sat
~~~

Thus, 2,020,760 sat is a residual from prior wallet history, not a specially created single prize output. It could still be a deliberately selected proof-of-funds address or an intentional clue, but the transaction history does not prove that by itself.

Sources:
- [Puzzle archive: all four address transactions and exact dates/amounts](https://puzzles.agntn.dev/collections/9vw04)
- [2024-11-28 transaction 67dbb243…78984a21: input, fee and outputs](https://writteninbitcoin.com/en/tx/67dbb2436ed6d064b96b5854c31f74856e86152a11a4ea8224bbd3ba78984a21)
- [2021-10-20 transaction 82702e8a…84146cb0: 0.00513532 BTC output later spent in 2024](https://writteninbitcoin.com/en/tx/82702e8a59babe3ad12ac5c7246f9ea98ad384860c9bbb119a6aeaf184146cb0)

## 2. The 2024 transaction contains three puzzle-shaped quantities

The 2024-11-28 transaction, 23 days before the 2024-12-21 announcement, has:

| Transaction field | Amount | Exact arithmetic / possible clue |
|---|---:|---|
| Input | 513,532 sat | One old UTXO from 2021 |
| External output | **420,000 sat** | **42 × 10,000** |
| Change output | **92,404 sat** | Decimal digits **92404**, visually echoing 9vw04 but not yet decoding v,w |
| Fee | **1,128 sat** | 141 vB × 8 sat/vB; also spells the date pattern 11/28 |

The 42 is especially worth preserving: a compressed WIF is 52 characters, and the two five-character motifs account for 10 positions, leaving 42 other characters. Therefore the outgoing 0.0042 BTC is exactly 42 × 10,000 sat, matching the number of non-motif WIF positions.

The change amount 92,404 sat is also notable because its decimal representation is 92404, sharing the five-character shape 9 _ _ 0 4. The proposed substitutions v=2, w=4 are only a visual possibility; no rule deriving them has been established.

The 1,128-sat fee is not an independent arbitrary number: it is exactly 141 virtual bytes at 8 sat/vB. Its resemblance to the transaction date (Nov 28) is therefore recorded only as a secondary observation, not as proof.

## 3. New bounded calculation: the exact prize amount maps to K5/H1

UPD-16/26 use the provisional finite-field construction:

- p = Base58(9vw14) = **101,054,563**;
- g = **5**, the candidate generator suggested by the five colour classes.

The new test uses the exact displayed proof-of-funds amount in satoshis as the field target **without hashing it**:

~~~text
h_balance = 2,020,760
5^x_balance ≡ 2,020,760 (mod 101,054,563)
x_balance = 22,280,840
~~~

Direct verification succeeds:

~~~text
5^22,280,840 mod 101,054,563 = 2,020,760
~~~

The subgroup coordinates are:

| Input | DLP x | x mod 3 | x mod 7 | x mod 17 | x mod 357 | BSGS (giant, baby) in q=20,219 |
|---|---:|---:|---:|---:|---:|---:|
| Raw prize amount, 2,020,760 sat | 22,280,840 | 2 | **1** | 11 | **113** | (137, 130) |
| Original paragraph SHA256d | 28,222,442 | 2 | **3** | 11 | **164** | (118, 63) |
| Target public-key HASH160 | 14,998,805 | 2 | **3** | 11 | **164** | (115, 81) |

The chain coordinates have a direct reading in the old mirror-derived table:

- x mod 3 = 2 selects Chain 3 for all three inputs.
- x_balance mod 7 = 1 selects Chain 3 / H1 = **K5**.
- x_text mod 7 = x_target mod 7 = 3 selects Chain 3 / H2 = **M9**.
- All three share x mod 17 = 11.

Therefore the raw prize amount selects the H1 node K5, while the two independently clue-derived hash inputs select the later H2 node M9. The source table contains exactly:

~~~text
Chain 3: H0 → K5 → J3 → M9 → B6 → O2 → R1
              H1    P1    H2
~~~

The two hash endpoints are two chain positions after the amount-derived H1 state: **K5 → J3 → M9**.

There is a second exact index identity:

~~~text
x_balance mod 357 = 113
x_text    mod 357 = 164
x_target  mod 357 = 164

164 − 113 = 51
51 = 2 + 21 + 28
~~~

The three terms 2, 21 and 28 are the already-recorded post-initial gaps in the repeated 9VW04 source path (UPD-14/24). Equivalently, the raw amount, text hash and target HASH160 agree on the chain coordinate (mod 3), the factor-17 coordinate, and differ by exactly +2 in the seven-node coordinate. The combined residue difference modulo 357 is 51.

This is the most interesting numerical result from the non-round prize amount so far: it places the amount-derived state exactly two table positions before the H2 lookup selected by the text and target hashes, and the combined residue gap equals the three known jump distances.

## 4. Controls: the excess and the round 0.02 BTC do not reproduce the bridge

The same direct raw-integer test was applied to the two obvious alternatives:

| Raw input | DLP x | x mod 3 | x mod 7 | x mod 17 | x mod 357 |
|---|---:|---:|---:|---:|---:|
| Round prize, 2,000,000 sat | 67,433,337 | 0 | 6 | 15 | 321 |
| Excess over 2,000,000, 20,760 sat | 23,295,497 | 2 | 1 | 6 | 176 |
| Exact address amount, 2,020,760 sat | 22,280,840 | 2 | 1 | **11** | **113** |

Neither the round 2,000,000 nor the excess 20,760 reproduces the exact amount's shared (mod 3, mod 7, mod 17) coordinate = (2,1,11). This means the candidate bridge belongs to the **full 2,020,760-sat amount**, not merely the 20,760-sat excess.

## 5. What can and cannot be concluded

There are now two connected but distinct observations:

1. The pre-puzzle transaction has clue-shaped arithmetic: 420,000 sat = 42 × 10,000, a 92,404-sat change output whose digits resemble 9vw04, and a 1,128-sat fee on Nov 28.
2. Feeding the exact total 2,020,760 sat directly into the provisional p/g discrete-log model selects Chain 3 / H1 = K5. The source-text SHA256d and target HASH160 select Chain 3 / H2 = M9, two states later; their index difference is exactly 51 = 2+21+28 modulo 357.

This is promising enough to keep as a first-class clue branch. It is not proof that the author deliberately designed the transaction amounts. The balance is a historical residual, the p/g construction remains unconfirmed, and the raw-satoshi-as-field-target step is a hypothesis. The 42 and 92404 patterns also need a deterministic explanation rather than visual resemblance.

No H or reduction function has yet been recovered, and no WIF is validated.

## 6. Next falsifiable step

Test the transaction's source-derived values as a small, fixed family—not an open-ended search—against the existing Chain 3 segment:

- raw amount 2,020,760 → K5/H1;
- change 92,404 and payment 420,000 as the two explicit transaction outputs;
- text SHA256d / target HASH160 → M9/H2.

A viable explanation must derive the states and transitions K5 → J3 → M9 and explain why the 42-position mask and the 92404 change occur in the same setup transaction. It must not merely observe that their digits look similar. Ultimately all three rainbow chains and the final WIF/address validation must agree.
