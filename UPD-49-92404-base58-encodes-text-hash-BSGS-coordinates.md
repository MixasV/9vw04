# 9vw04 — UPD 49: the 92,404-sat change encodes both Shanks coordinates for the text hash

**Date:** 2026-12-11  
**Status:** The author has now reportedly confirmed that the 2024-11-28 transaction arrangement was intentional. The specific 92,404→UUB→118 / text-hash BSGS interpretation remains a strong but conditional candidate; p/g are not author-confirmed, and no WIF is recovered.

## 1. The 28 November 2024 transaction is the key new event

The prize address was spent once more on **2024-11-28**, 23 calendar days before the puzzle post on **2024-12-21**. The puzzle archive records the post at 04:05 UTC and explicitly notes that the 28 November spend happened 23 days before it; the same address has had no later spend, and the 2,020,760-sat prize remained in two UTXOs as of the archive's 10 December 2026 check.

The transaction's exact accounting is:

~~~text
input:          513,532 sat
payment:        420,000 sat
fee:              1,128 sat
change:          92,404 sat
                ----------
513,532 − 420,000 − 1,128 = 92,404
~~~

The transaction has one P2WPKH input from the puzzle address and two P2WPKH outputs:
- 420,000 sat to `bc1qzcj46p0yevf22eaddu3w9g7ve7xj6tf3szqh34`;
- 92,404 sat returned as change to the puzzle address itself.

The returned 92,404-sat output is the newer of the two UTXOs that later formed the prize balance. The other UTXO, 1,928,356 sat, had been received in 2021 and remained untouched. I treat the 2021 transaction history as provenance for the input, not as evidence that the author designed the puzzle back in 2021.

Exact transaction details from Mempool:
- TXID: `67dbb2436ed6d064b96b5854c31f74856e86152a11a4ea8224bbd3ba78984a21`
- block: 872331
- block time: 2024-11-28 10:54:45 UTC
- size: 223 bytes; weight: 562 WU; virtual size: 141 vB
- fee: 1,128 sat = exactly 8 sat/vB.

The announcement timestamp is 2024-12-21 04:05 UTC. The exact elapsed time from the transaction's block timestamp to the post is **22 days, 17 hours, 10 minutes, 15 seconds**. The dates differ by 23 calendar days; it is not a full 23×24-hour interval.

Sources:
- [Puzzle archive: chronology, 23-day interval, post timestamp, transaction list and UTXOs](https://puzzles.agntn.dev/collections/9vw04)
- [2024-11-28 transaction in Mempool](https://mempool.space/tx/67dbb2436ed6d064b96b5854c31f74856e86152a11a4ea8224bbd3ba78984a21)
- [Prize address in Mempool](https://mempool.space/address/bc1qr5mssp6snmduqp9enx4dzmcxvk7qw83lceyy2v)

## 2. The amount has three simple links to the puzzle

### 2.1 The payment is 42 times 10,000 sat

The author's mask shows two occurrences of the five-character motif `9vw04`. For a 52-character compressed WIF:

~~~text
52 − 5 − 5 = 42 positions outside the two motifs
420,000 sat = 42 × 10,000 sat = 0.0042 BTC
~~~

The outgoing payment is therefore exactly 42×10,000 sat, matching the number of WIF positions not occupied by the two five-character motifs.

This does not prove the amount was chosen for that reason, but it is a direct, easy-to-read numerical match in the transaction that created the clue-like change output.

### 2.2 The change reproduces the visible digit pattern

The change amount is `92404`, which has the same five-character shape as `9vw04`:

~~~text
9 2 4 0 4
9 v w 0 4
~~~

The two middle decimal digits have not been independently decoded as `v` and `w`; this remains a pattern match, not a substitution rule.

It is also exactly divisible by the compressed-WIF length:

~~~text
92,404 = 52 × 1,777
~~~

The quotient 1,777 is recorded as a secondary arithmetic fact. I do **not** use it to manufacture the Shanks logarithm; the earlier expression `9×1,777 + 8×118` is too under-motivated and is withdrawn as a proposed decoding rule.

### 2.3 The fee echoes the date, but has a mechanical explanation

The fee is 1,128 sat, visually matching November 28 as `11/28`. However, it is also exactly:

~~~text
1,128 sat = 141 vB × 8 sat/vB
~~~

So the fee's digits can be explained by the transaction's 141-vbyte size and an 8-sat/vB fee rate. The date/fee match is noteworthy but weaker than the change-output result. A further numerical echo is that the BSGS width below is 143 = 141 + 2, where 2 is the number of repeated mask motifs; this too is secondary, not proof.

## 3. Strongest result: Base58(92,404) gives the exact BSGS giant step for the text hash

This is the most specific connection between the transaction and the rainbow-table/Shanks clues.

### 3.1 Convert the change amount to Base58

Using Bitcoin's standard Base58 alphabet:

~~~text
92,404 decimal = UUB in Base58
~~~

This can be checked by hand:

~~~text
92,404 = 27 × 58² + 27 × 58 + 10
       = 27 × 3,364 + 27 × 58 + 10
       = UUB
~~~

The custom letter order read from the grid is:

~~~text
ORDER = TUVWYZROBMJKHLXQNPACDEFGIS
~~~

The zero-based positions are:

~~~text
U = 1
U = 1
B = 8
~~~

Reading them left-to-right gives **118**. All three Base58 characters are uppercase letters present in the custom cycle; no case-folding, digit substitution or guessed offset is needed.

### 3.2 The candidate finite-field model

The earlier clue-derived model is:

~~~text
p = Base58(9vw14) = 101,054,563
g = 5
p − 1 = 2 × 3 × 7² × 17 × 20,219
~~~

The modulus is prime and 5 has order p−1. The 20,219 factor is prime. These parameters remain provisional: the author has not confirmed that `9vw14` and the five colour classes are intended to define p and g.

For the exact first announcement paragraph (50 whitespace-delimited tokens), remove whitespace while preserving case, punctuation, curly apostrophes, and the standalone `≈` symbol; then calculate SHA256d of the UTF-8 bytes. The resulting input is 212 bytes, and the digest is:

~~~text
SHA256d = 9d0114570e1c7659440b00fdee564bbbdfc78b466892e0e95238fbea2b434e8c
SHA256d mod p = 23,099,249
~~~

Under the candidate p/g model, the discrete logarithm is:

~~~text
x_text = 28,222,442
x_text mod 20,219 = 16,937
~~~

Shanks BSGS for the subgroup of order 20,219 uses:

~~~text
m = ceil(sqrt(20,219)) = 143
~~~

The standard giant/baby decomposition is therefore:

~~~text
16,937 = 118 × 143 + 63
         giant      baby
~~~

The 92,404-sat change has independently produced the **exact giant-step coordinate 118** through Base58 → custom-cycle positions.

### 3.3 The grid and rainbow geometry give the baby step

The source has 21 visible grid rows. The author's December 2026 rainbow-table diagram has **three chains**. Their product is:

~~~text
21 rows × 3 chains = 63
~~~

That is exactly the BSGS baby-step coordinate:

~~~text
baby = 63
~~~

The complete BSGS lookup coordinate is thus explained by three clue-derived pieces:

| BSGS component | Value | Source |
|---|---:|---|
| subgroup order q | 20,219 | prime factor of p−1 |
| width m | 143 | ceil(sqrt(q)) |
| giant index i | **118** | 92,404 sat → Base58 UUB → cycle positions 1,1,8 |
| baby index j | **63** | 21 grid rows × 3 rainbow chains |

Together they reconstruct the text-hash subgroup logarithm exactly:

~~~text
118 × 143 + 63 = 16,937
~~~

This is cleaner than combining the change/WIF quotient through extra coefficients. The 1,777 quotient is not needed for this derivation.

## 4. Bounded controls: is 92,404 unique among values of the visible form?

The visible amount pattern `9??04` admits exactly 100 five-digit candidates (90,004 through 99,904). Of those, exactly seven are divisible by 52:

| Candidate sat | ÷ 52 | Base58 | Custom-cycle result |
|---:|---:|---|---|
| 91,104 | 1,752 | U5m | Not all three characters belong to ORDER |
| **92,404** | **1,777** | **UUB** | **1,1,8 → 118** |
| 93,704 | 1,802 | Urb | Contains lowercase characters outside ORDER |
| 95,004 | 1,827 | VF1 | Contains a digit outside ORDER |
| 96,304 | 1,852 | VdR | Contains lowercase d outside ORDER |
| 97,604 | 1,877 | W1q | Contains a digit and lowercase q outside ORDER |
| 98,904 | 1,902 | WQF | 3,15,22 → 31522, not 118 |

Among the seven `9??04` candidates divisible by the known WIF length 52, **92,404 is the only one whose Base58 representation maps entirely into the custom letter cycle and gives 118**. Across all 100 `9??04` candidates, it is also the only one that gives the exact 118 triple.

This is a finite control, not a formal p-value. The pattern was noticed after seeing the amount, and the puzzle already supplies several possible encodings. It should be treated as a strong structural alignment, not as a statistically calibrated probability.

## 5. Which hash does the rainbow table most likely look up?

The author explicitly asked whether the lookup target should be the text hash, address, or public-key hash. Under the older p/g model, their q-subgroup BSGS coordinates are different:

| Candidate target | q-log | Giant | Baby |
|---|---:|---:|---:|
| First announcement paragraph SHA256d | **16,937** | **118** | **63** |
| Target public-key HASH160 | 16,526 | 115 | 81 |
| Raw 92,404-sat amount | 15,424 | 107 | 123 |
| Raw 420,000-sat amount | 19,660 | 137 | 69 |
| Raw 1,128-sat fee | 5,834 | 40 | 114 |
| Raw setup-transaction TXID | 5,119 | 35 | 114 |
| SHA256d of the TXID's ASCII hex | 5,845 | 40 | 125 |
| HASH160 of the 420,000-sat recipient address | 20,147 | 140 | 127 |

The exact `118,63` coordinate pair is specific to the **first-paragraph SHA256d** among these natural candidates. The transaction ID itself does not produce it; neither does the target HASH160 or the output-recipient HASH160.

This points toward the rainbow table looking up a hash of the announcement text, with the 28 November change output encoding the BSGS coordinates. It does not prove that interpretation: the p/g model is still a hypothesis and the first-paragraph normalization is a selected candidate.

### A clue-sized displacement connects the text hash to the target HASH160

The two candidates most directly named by the author — text hash and public-key HASH160 — have BSGS coordinates:

~~~text
first-paragraph SHA256d: (giant, baby) = (118, 63)
target public-key HASH160:              (115, 81)
difference (target − text):              (−3, +18)
~~~

The offsets have simple source interpretations:
- `3` is the number of rainbow chains;
- `18 = 2 × 9` uses the two repetitions of the motif `9vw04` and its leading digit 9.

The q-subgroup logarithms differ by exactly the same amount:

~~~text
16,937 − 16,526 = 411
411 = 3 × 143 − 18
~~~

There is a second small-factor relation. Their Pohlig–Hellman residues agree modulo 3, 7 and 17:

~~~text
text:   (x mod 3, x mod 7, x mod 17) = (2, 3, 11)
HASH160:(x mod 3, x mod 7, x mod 17) = (2, 3, 11)
~~~

So both select the same small-factor coordinate in the provisional chain/position interpretation, while their q-subgroup coordinates differ by the clue-sized offset above. Their residues modulo 49 are 10 and 3, differing by exactly **7**, the seven-node length of one rainbow chain.

The same offset is **not** reproduced by the obvious competing inputs:
- SHA256d of the full post: BSGS `(114,103)`;
- SHA256d of the displayed Bech32 address: `(67,86)`;
- HASH160 of the displayed address string: `(97,14)`;
- HASH160 of the 420,000-sat recipient address: `(140,127)`;
- raw setup TXID: `(35,114)`;
- SHA256d of the TXID's ASCII hex: `(40,125)`.

This is a candidate relation between the two hash targets, not a proven reduction function. It is nevertheless more specific than saying the two inputs happen to land in the same H2 cell: the full q-coordinate displacement also matches the three-chain count and the two copies of the 9 motif.

## 6. What the 420,000-sat recipient tells us — and what it does not

The 420,000-sat output went to:

~~~text
bc1qzcj46p0yevf22eaddu3w9g7ve7xj6tf3szqh34
~~~

Mempool showed this address with a high transaction count (6,501 at the time checked). The 420,000-sat output was later spent on 2024-12-02 as input index 78 of transaction `2c216b2c0e9025e42e6cba80e17ce6e00185ee56127ab997bfc5677e3b1b2f2a`. This suggests a high-volume wallet/service endpoint or a batched sweep; it does not identify the recipient or prove that it belongs to the puzzle author.

The useful clue is therefore the **amount selected by the outgoing payment**, not an assumption that the recipient address is itself a puzzle wallet. The author could have chosen a 420,000-sat payment to leave a 92,404-sat change output; alternatively, the amount could have arisen from an ordinary payment. The public chain alone cannot distinguish those motives.

## 7. Interpretation of the 23-day delay

The on-chain transaction precedes the post by 23 calendar days. There are no later spends from the prize address. A plausible scenario is:

1. On 28 November, the author selected an old 513,532-sat UTXO and made a 420,000-sat payment.
2. That choice, after the 1,128-sat fee, left exactly 92,404 sat as change on the address.
3. The 92,404-sat output was retained.
4. On 21 December, the author published the puzzle and pointed to that same address as proof of funds.

This is consistent with the theory that the transaction prepared a clue before the public launch. The exact Base58/BSGS alignment makes that theory substantially more plausible than a mere digit resemblance. Still, the delay alone does not establish intent, and the transaction's ordinary payment/fee structure remains a competing explanation.

The older 2021 transactions are not needed to construct the BSGS coordinate pair. They explain where the spent input came from and why another 1,928,356-sat UTXO remained on the address; they should not be forced into the key derivation unless a future clue requires them.

## 8. What this establishes and the next step

Established exactly, conditional on the old p/g model:
- 92,404 sat is the 28 November 2024 change output and remains part of the prize address;
- 92,404 in Base58 is UUB;
- UUB maps to custom-cycle indices 1,1,8, i.e. BSGS giant index 118;
- 21 rows × 3 rainbow chains gives baby index 63;
- 118×143+63 equals the text hash's q-subgroup logarithm 16,937.

This is the strongest evidence so far that the 28 November transaction was not merely incidental and that the rainbow lookup target may be SHA256d of the first announcement paragraph.

Still missing:
- independent confirmation that `p=101,054,563` and `g=5` are the intended parameters;
- the actual H and R1/R2/R3 transformations;
- the full WIF.

The next falsifiable task is to use the reconstructed BSGS lookup `(giant=118, baby=63)` to derive a single consistent rainbow-chain path and the 52-character compressed WIF. A final candidate must pass Base58Check and reproduce the published compressed public key and address exactly.

No WIF has been recovered.

## 9. New author confirmation: the 28 November transaction was intentional (2026-12-12)

The researcher reports that, when asked about the 2024-11-28 wallet transaction and its distinctive 92,404-sat change amount, Gem Finder replied:

> “I sent it like that for a reason.”

The exact X reply permalink was not included in the material available for this repository update, so this is recorded as a researcher-reported direct author reply, not as an independently archived post. The wording is important: it supports deliberate intent behind the transaction arrangement. It does **not**, by itself, prove which transaction field is the encoded clue or endorse the Base58/BSGS interpretation below.

### 9.1 What the reply changes

Before this reply, 92,404 sat → UUB → 118 was a numerical cross-link that might have been accidental. The author's statement materially raises the priority of the whole 2024-11-28 transaction as designed puzzle material.

Keep the transaction accounting exact:

- 513,532 sat input;
- 420,000 sat external payment;
- 1,128 sat fee;
- 92,404 sat change returned to the puzzle address.

Thus **92,404 sat is the change output**, not the amount paid to the external recipient. The author's phrase “I sent it like that” most safely confirms the deliberate transaction arrangement; it does not yet isolate the change output from the payment amount and fee as the intended field.

### 9.2 The most constrained candidate reading

Two transaction values connect independently to the visible WIF mask:

1. The outgoing payment is exactly `420,000 = 42 × 10,000` sat. A 52-character compressed WIF with two five-character `9vw04` motifs has `52 − 5 − 5 = 42` other positions.
2. The change amount is `92,404` sat. Encoding the integer 92,404 in Bitcoin Base58 gives `UUB`. The letters U/U/B occupy zero-based positions 1/1/8 in the source's custom order `TUVWYZROBMJKHLXQNPACDEFGIS`, yielding the three-digit value `118` without case folding or a guessed substitution.

The candidate modulus in this branch also has a specific Base58 rationale. The Bitcoin Base58 alphabet has no glyph `0`; its zero-valued digit is represented by the glyph `1` (Base58 alphabet index 0). Thus, **only when parsing the visible motif as a Base58 numeral**, the literal zero glyph can be represented by Base58's zero digit, giving `9vw14`. Parsing that numeral gives `p = 101,054,563`, which is prime; `g=5` (the five colour classes) has full order `p−1`. This is a local numeral interpretation, not a global replacement of grid `0` or letter `O`, and the author has not confirmed that this is the intended construction.

The second result is the useful Shanks coordinate: in the provisional finite-field branch already tested above, the first-announcement-paragraph SHA256d target has q-subgroup logarithm 16,937, and:

```text
q = 20,219
m = ceil(sqrt(q)) = 143
16,937 = 118 × 143 + 63
         giant      baby
```

The other coordinate is source-sized: `63 = 21 visible grid rows × 3 rainbow chains`. Recomputing the projection and BSGS search gives `(giant, baby) = (118, 63)` and verifies the collision in the q-subgroup.

This makes the transaction clue operational rather than decorative: it supplies a candidate giant-step index, while the grid/rainbow geometry supplies the baby-step index. It points most directly to the **SHA256d of the first announcement paragraph** as the lookup target among the natural inputs compared in this model.

A second, weaker transaction-wide consistency is worth retaining, but not counting as an independent proof:

- the `UUB` custom-order sequence ends in index `8`;
- the actual fee is `1,128 = 141 vB × 8 sat/vB`, so the last UUB index also matches the fee rate;
- the observed transaction vsize `141` is `143 − 2`, where `143` is the candidate BSGS width and `2` is the number of repeated five-character motifs;
- the external payment `420,000 = 42 × 10,000` matches the 42 positions outside those two five-character motifs in a 52-character compressed WIF.

Taken together, the transaction can be read as encoding several dimensions of the same candidate: 42 non-motif positions, giant index 118, fee-rate digit 8, and a 141-vbyte size two below the 143-step width. The 141-vbyte size is mechanically determined by transaction structure, and the 8 sat/vB rate is a wallet fee choice; the exact relationship may be intentional, but it remains a secondary interpretation rather than a newly established decoding rule.

### 9.3 Exact status boundaries

**Now strengthened by direct author intent:**
- the 2024-11-28 transaction arrangement was deliberate, according to the author's reported reply;
- the payment amount is 42 × 10,000 sat;
- the change amount's Base58 representation is UUB;
- UUB maps to custom-order indices 1,1,8 → 118;
- under the candidate p/g model, the first-paragraph SHA256d gives the exact BSGS coordinate pair (118,63).

**Still conditional / not confirmed by the author:**
- that the intended clue is specifically the 92,404-sat change rather than another part of the transaction;
- that 92,404 should be converted as a Base58 integer and then mapped through the custom letter order;
- that `p = Base58(9vw14) = 101,054,563` and `g = 5` are the intended field parameters (the zero-to-one step remains a hypothesis);
- that the first-paragraph SHA256d is the exact hash target of the rainbow table;
- that the resulting BSGS coordinate is intended to identify the missing H/R path or private key.

The 1,128-sat fee remains mechanically explained by `141 vB × 8 sat/vB`; do not promote the superficial 11/28 date resemblance as another independent clue. The quotient `92,404 / 52 = 1,777` remains unused in the proposed decoding.

### 9.4 Next falsifiable work

Use `(i,j) = (118,63)` as a fixed constraint, not as a number to reinterpret repeatedly. The next valid derivation must connect that pair to the three rainbow chains and the source-derived states with one common, pre-specified H/R procedure. Check every transition in all three chains, then reconstruct a candidate WIF and require both Base58Check validity and an exact match to the published compressed public key/address.

No WIF has been recovered.
### 9.5 Control: do not automatically use 118 as the fixed-skip interval N

The March 2026 clue mentions an every-Nth-character / fixed-interval skip. Since the intentional transaction now supplies the number 118, it is tempting to identify N=118. A bounded test on the canonical 1,050-character row-major grid does **not** support that direct reading:

- exhaustive starts for the character stride 118 give only 8- or 9-character samples; because 118 is even and the grid alternates letter/digit, each sampled sequence stays on one character parity (all letters or all digits), so no single sample can spell the mixed-type motif `9VW04` or its reverse `40WV9`;
- interpreting the same stride as 59 whole letter-digit pairs, sweeping all 59 pair phases and applying the established mirror selector (pair positions 1,3,4,5,7) yields no `9VW04`/`40WV9` and no exact match to any of the 21 known mirror states.

This does not rule out a skip cipher over another source sequence, another N, or a colour-channel stream. It does mean that **118 should currently be used as the BSGS giant-step coordinate, not assumed to be the every-N skip interval**. The fixed-skip hint remains a separate unresolved clue.
## Priority correction after UPD-68 (2026-12-12)

The author confirmed only that the transaction was deliberate. The interpretation `92,404 → UUB → custom-order indices 1,1,8 → 118` is **not author-confirmed** and should be treated as a secondary candidate, not the primary explanation of the amount.

UPD-68 now tests a more source-direct alternative: `92,404 = 34×52² + 9×52 + 0`, which reads as the O-map coordinate `(global pair 34, offset 9, O digit 0)`. Pair 34 is O0; offset 9 reaches N9; the mirrored marker N→M yields M9, the Chain 3 H2 state. This interpretation is based on the 52-character WIF/O-cycle dimension and the O/M/N/G map, without using Base58 or 118.

Keep the UUB/118 branch as a separate exact arithmetic cross-check only. Do not treat it as an established instruction unless it independently explains the chain transitions or receives author confirmation. See [UPD-68](UPD-68-92404-base52-o-coordinate-selects-mirror-M9-and-fixed14-chain-tail.md).