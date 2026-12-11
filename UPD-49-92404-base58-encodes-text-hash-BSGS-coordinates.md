# 9vw04 — UPD 49: the 92,404-sat change encodes the text-hash BSGS coordinates

**Date:** 2026-12-11  
**Status:** Strong new transaction/text/BSGS cross-link under the earlier p/g candidate. This is not a recovered WIF and does not prove author intent; the parameter model and the final digit-encoding rule remain hypotheses.

## 1. Why the 28 November 2024 transaction deserves priority

The prize address was set up by a transaction on 2024-11-28, only 22 days, 22 hours and 10 minutes before the announcement on 2024-12-21 (23 calendar days).

The transaction spent a 513,532-sat UTXO that had been sitting on the prize address since 2021. Its accounting is exact:

~~~text
input:          513,532 sat
payment:        420,000 sat
fee:              1,128 sat
change:          92,404 sat
                ----------
513,532 − 420,000 − 1,128 = 92,404
~~~

The 92,404-sat change returned to the prize address. Together with the untouched 1,928,356-sat output from November 2021, it formed the 2,020,760-sat prize balance. The prize address has made no later spend.

This makes the 92,404 value much more relevant than an arbitrary historical transaction amount: it is the final change output created shortly before the puzzle was posted, and it remains part of the unspent prize.

Sources:
- [Puzzle archive: announcement, address, transaction history and setup date](https://puzzles.agntn.dev/collections/9vw04)
- [2024-11-28 setup transaction](https://mempool.space/tx/67dbb2436ed6d064b96b5854c31f74856e86152a11a4ea8224bbd3ba78984a21)
- [Prize address and its two unspent outputs](https://mempool.space/address/bc1qr5mssp6snmduqp9enx4dzmcxvk7qw83lceyy2v)

## 2. Two simple amount relationships match the WIF mask

The compressed WIF has 52 Base58 characters. The author's January 2 mask shows the five-character motif `9vw04` twice, accounting for ten positions. That leaves:

~~~text
52 − 5 − 5 = 42
~~~

The external payment in the 2024 transaction was:

~~~text
420,000 sat = 42 × 10,000 sat = 0.0042 BTC
~~~

This is a clean match to the number of WIF positions outside the two five-character motifs.

The change output also has a notable relation to WIF length:

~~~text
92,404 = 52 × 1,777
~~~

So the same transaction gives both **42**, the number of remaining WIF positions, and **52**, the complete compressed-WIF length.

The decimal change string is also `92404`: it preserves the first, fourth and fifth characters of `9vw04`, i.e. the visible pattern `9 _ _ 0 4`. The two middle decimal digits (2 and 4) have not yet been converted to `v` and `w); that visual echo alone is not a complete decoding.

## 3. Base58 of the change output reproduces a Shanks giant-step index

This is the most specific new result.

### 3.1 Encode the satoshi amount in the WIF alphabet

Using the ordinary Bitcoin Base58 alphabet:

~~~text
92,404 (decimal) = UUB (Base58)
~~~

The custom letter cycle recovered from the grid is:

~~~text
ORDER = TUVWYZROBMJKHLXQNPACDEFGIS
~~~

Its zero-based positions for those three letters are:

~~~text
U = 1
U = 1
B = 8
~~~

Reading the three positions in order gives **118**.

### 3.2 Compare it with the original-paragraph hash

The earlier, clue-derived finite-field candidate is:

~~~text
p = Base58(9vw14) = 101,054,563
g = 5
p − 1 = 2 × 3 × 7² × 17 × 20,219
~~~

Here `9vw14` is the candidate formed by the author's confirmed single-zero interpretation; five colour classes motivate `g=5`. These choices remain provisional, not author-confirmed.

For the first announcement paragraph, SHA256d after whitespace removal gives a DLP exponent:

~~~text
x_text = 28,222,442
~~~

Its component in the order-20,219 subgroup is:

~~~text
x_text mod 20,219 = 16,937
~~~

The Shanks BSGS width is:

~~~text
m = ceil(sqrt(20,219)) = 143
~~~

The BSGS decomposition is:

~~~text
16,937 = 118 × 143 + 63
         └─giant─┘ └baby┘
~~~

The number obtained from the 92,404-sat output's Base58/cycle conversion is therefore **exactly the giant-step index 118** for the first-paragraph SHA256d target.

### 3.3 The quotient supplies the remaining BSGS exponent

The change amount divided by the known WIF length gives 1,777. The leading 9 in `9vw04` and the custom-cycle index 8 of B then give:

~~~text
9 × 1,777 + 8 × 118
= 15,993 + 944
= 16,937
~~~

That is exactly the order-20,219 logarithm component of the original-paragraph SHA256d target.

The usual BSGS split then recovers the complete coordinate pair:

~~~text
16,937 ÷ 143 = 118 remainder 63
~~~

Thus the 2024 change amount supplies both BSGS coordinates for the **text-hash branch**:
- giant step 118 is obtained directly from `UUB → (1,1,8) → 118`;
- the quotient 1,777, together with the puzzle's leading 9 and the B-position 8, reconstructs the subgroup logarithm 16,937;
- the baby step follows as the remainder 63.

This uses small integer arithmetic after the text hash and finite-field candidate are known. It does not require guessing a private key or running an unbounded search.

## 4. It discriminates between the three candidate lookup targets

Under this same earlier p/g model, the BSGS coordinates are:

| Candidate lookup target | Order-20,219 log | Giant | Baby |
|---|---:|---:|---:|
| First announcement paragraph SHA256d | **16,937** | **118** | **63** |
| Published target HASH160 | 16,526 | 115 | 81 |
| Raw 92,404-sat integer | 15,424 | 107 | 123 |
| Raw 420,000-sat integer | 19,660 | 137 | 69 |
| Raw 1,128-sat fee | 5,834 | 40 | 114 |
| Raw 2024 setup TXID | 5,119 | 35 | 114 |
| SHA256d of the displayed TXID hex text | 5,845 | 40 | 125 |

The exact 118 match is specific to the **first-paragraph SHA256d** branch. The raw transaction ID does not reproduce it, and the published target HASH160 has giant-step index 115, not 118.

This is why the new calculation is more informative than simply hashing the transaction: it suggests that the transaction amount may encode the Shanks lookup coordinates for a hash of the announcement text.

The full post, including the later proof-of-funds line and address, is a different byte string and does not produce this same BSGS coordinate. The candidate is the original announcement paragraph only, using the normalization recorded in UPD-41/45.

## 5. A second same-model cross-check: the missing YZ edge

The same old p/g candidate was previously used to project raw satoshi values into the 26,000-state domain.

For the 92,404-sat change output:

~~~text
log_5(92,404 mod 101,054,563) = 30,242,829
30,242,829 mod 26,000 = 4,829
encoded state = 8YZ29
~~~

The 21 visible mirror states contain 21 of the 26 custom-cycle letter pairs. One of the five missing pairs is **YZ**. So the same change output has two distinct clue-shaped readings under the same earlier parameter model:

1. As a Base58-encoded number, it yields the exact Shanks giant-step index for the text hash.
2. As a raw field target, it projects to `8YZ29`, one of the five missing pair labels in the 26-state cycle.

The second result is weaker on its own because a match to one of five missing pairs is not unique. The exact BSGS giant-step match in section 3 is the stronger part.

## 6. Controls and probability caveats

### The payment and fee

The 420,000-sat output is exactly 42×10,000, matching the 42 non-motif positions in a 52-character WIF. The 1,128-sat fee also resembles the date 11/28, but the transaction was about 140.5 vbytes and the fee is consistent with roughly 8 sat/vB rounded up to 141 vbytes. The date/fee digit match is therefore only secondary.

The 420,000-sat recipient address is heavily reused (6,501 transactions in the current Mempool record). The output was later spent on 2024-12-03 as input number 78 of a large transaction. This is consistent with a high-volume wallet or service, not an identifiable second wallet of the puzzle author. No recipient identity is asserted.

Sources:
- [420,000-sat recipient address and its transaction history](https://mempool.space/address/bc1qzcj46p0yevf22eaddu3w9g7ve7xj6tf3szqh34)
- [Transaction that later spent the 420,000-sat output](https://mempool.space/tx/2c216b2c0e9025e42e6cba80e17ce6e00185ee56127ab997bfc5677e3b1b2f2a)

### How rare is the decimal pattern?

There are 100 five-digit values of the form `9??04` (from 90,004 through 99,904). Exactly seven are divisible by 52:

~~~text
91,104
92,404
93,704
95,004
96,304
97,604
98,904
~~~

If a change amount were uniformly distributed from 1 through 513,532 sat, the joint condition “has the pattern 9??04 and is divisible by 52” would occur for 7 out of 513,532 values, roughly 1 in 73,361. Conditional on already having the `9??04` pattern, 7 of the 100 candidates are divisible by 52 (7%).

These are combinatorial reference counts, **not a valid statistical p-value**: change outputs are not uniformly distributed, the pattern was noticed after seeing the amount, and several clue-derived transformations have been examined. The Base58/BSGS alignment should be assessed as a reproducible structural relation, not multiplied into a made-up combined probability.

## 7. What this changes in the investigation

The 2021 transactions are now best treated mainly as provenance:
- the 513,532-sat UTXO originated in the October 2021 spend and remained untouched until the pre-puzzle transaction;
- the 1,928,356-sat UTXO from November 2021 remained untouched and became the other part of the prize balance.

The strongest newly discovered material is the **28 November 2024 transaction**, because it:
- occurred 23 calendar days before the puzzle announcement;
- split 513,532 sat into 420,000 sat, a 1,128-sat fee and 92,404 sat of change;
- contains the 42/52 WIF-length relationship;
- creates a 92,404-sat change output that encodes BSGS coordinates 118/63 for the original-paragraph SHA256d target under the earlier p/g model;
- leaves that 92,404-sat output unspent as part of the prize address.

This substantially raises the priority of the old candidate model `p=Base58(9vw14), g=5` for the text-hash branch. It does not prove that the author deliberately chose every transaction field, nor does it recover the rainbow-table H/R functions.

## 8. Next narrowly defined task

The most constrained next task is to use the exact BSGS target already identified—the first-paragraph SHA256d—and derive how its **full 20,219-subgroup coordinate (118,63)** feeds into the three rainbow chains and the WIF mask.

Do not switch to the raw transaction TXID or target HASH160 just because the author used the word “address”. The new transaction clue specifically favours the paragraph-text hash in this candidate model. It remains a working hypothesis until one consistent H/R rule predicts all three chains and the resulting WIF passes Base58Check, compressed-public-key and address validation.

No valid WIF has been recovered.
