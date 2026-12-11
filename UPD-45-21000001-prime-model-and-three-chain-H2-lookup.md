# 9vw04 — UPD 45: the 21,000,001 / 11 prime and a three-chain H2 lookup

**Date:** 2026-12-11  
**Status:** New candidate finite-field model and cross-view lookup. This is a stronger structural fit, not a recovered WIF. The parameter choices remain hypotheses.

## 1. Two new author posts suggest a different small-field model

Two posts appeared on GemfinderOfX's public profile immediately before/around this audit:

- 2026-12-11 01:10 UTC: a standalone number, **21,000,001**.
- 2026-12-10 17:53 UTC: “Art this is art”, with the Bitcoin curve equation (y^2=x^3+7) compared with NIST P-256.

The number factors exactly:

~~~text
21,000,001 = 11 × 1,909,091
~~~

The quotient **1,909,091** is prime and is a palindrome. The factor 11 is already the first gap in the repeated source path [11,2,21,28]. This motivates a candidate finite-field modulus:

~~~text
p = 1,909,091
g = 7
~~~

The displayed +7 is the coefficient (b) in the secp256k1 equation, not mathematically a declaration that 7 is a multiplicative generator. Nevertheless, 7 is a primitive root modulo this particular prime:

~~~text
p − 1 = 1,909,090 = 2 × 5 × 190,909
ord_p(7) = 1,909,090
~~~

The largest prime subgroup has order 190,909, so a Shanks BSGS calculation needs only:

~~~text
m = ceil(sqrt(190,909)) = 437
~~~

This is a clue-derived candidate model, not an author-confirmed prescription. The standalone 21,000,001 itself is 0 modulo p, so it is **not** a valid multiplicative-group DLP target; its role here is only to expose the candidate prime p through division by 11.

Sources:
- [Author's 21,000,001 post, 11 Dec 2026](https://x.com/GemfinderOfX/status/2131194763277942921)
- [Author's “Art this is art” curve image post, 10 Dec 2026](https://x.com/GemfinderOfX/status/2131084865080848834)
- [Solver1998's reply asking whether 21,000,001 is a brainwallet key](https://x.com/solver1998/status/2131301319654912203)

## 2. Encode DLP outputs in the existing 26,000-state domain

UPD-37 already defined a natural 26,000-state domain: 26 adjacent-letter pairs in the custom cycle, each with a three-decimal-digit payload.

~~~text
ORDER = TUVWYZROBMJKHLXQNPACDEFGIS

v = x mod 26,000
i = floor(v / 1,000)
payload = v mod 1,000
state = digit_1(payload) + ORDER[i] + ORDER[(i+1) mod 26] + digit_2(payload) + digit_3(payload)
~~~

This yields a five-character state of the same form as the source mirror table. It is important to distinguish a **pair-label hit** from an exact state hit: the last two numeric digits can differ even when the two-letter pair matches.

The existing mirror table's H2 column is:

| Chain | Source H2 state | 26k-state index |
|---|---|---:|
| 1 | **2ST20** | 25,220 |
| 2 | **4AC61** | 18,461 |
| 3 | **5KH73** | 11,573 |

The three exact source inputs below each select one of these three H2 pair labels under the same p/g model.

## 3. All three H2 pair labels are independently selected

### Chain 1: the exact first announcement paragraph

Take the 50-token announcement paragraph and remove whitespace only. Preserve original case, punctuation, curly apostrophes, and the standalone ≈ symbol. Apply SHA256d to its UTF-8 bytes.

~~~text
SHA256d = 9d0114570e1c7659440b00fdee564bbbdfc78b466892e0e95238fbea2b434e8c
h_text mod p = 1,823,267
log_7(h_text) = 545,697
x mod 26,000 = 25,697
encoded state = 6ST97
~~~

The pair **ST** is Chain 1's H2 label. The source state is 2ST20; the numeric index difference is:

~~~text
25,697 − 25,220 = +477 = 9 × 53
~~~

### Chain 2: the 20 October 2021 transaction output

The transaction that spent the original 2,547,616-sat output on 20 October 2021 had two outputs:
- 2,032,356 sat to a separate P2PKH address;
- 513,532 sat returned to the puzzle address.

The 2,032,356-sat output is not part of the prize address's later balance. It is an output from the transaction in the prize address's history. Use the raw satoshi amount as the field target, without hashing it:

~~~text
h_tx mod p = 123,265
log_7(h_tx) = 278,725
x mod 26,000 = 18,725
encoded state = 7AC25
~~~

The pair **AC** is Chain 2's H2 label. The source state is 4AC61; the numeric index difference is:

~~~text
18,725 − 18,461 = +264 = 11 × 24
~~~

### Chain 3: the published target public-key HASH160

Use the 20-byte P2WPKH HASH160 corresponding to the published compressed public key:

~~~text
1d370807509edbc004b999aad16f0665bc071e3f
~~~

Then:

~~~text
h_target mod p = 1,645,736
log_7(h_target) = 1,805,539
x mod 26,000 = 11,539
encoded state = 5KH39
~~~

The pair **KH** is Chain 3's H2 label. The source state is 5KH73; the numeric index difference is:

~~~text
11,539 − 11,573 = −34 = −(2 × 17)
~~~

### Combined result

| Input | Exact DLP x | Encoded state | Matched H2 pair | Source H2 |
|---|---:|---|---|---|
| First paragraph SHA256d | 545,697 | 6ST97 | **ST** | 2ST20 |
| 2,032,356 sat transaction output | 278,725 | 7AC25 | **AC** | 4AC61 |
| Target public-key HASH160 | 1,805,539 | 5KH39 | **KH** | 5KH73 |

The three pair labels are not arbitrary: they are exactly the three H2 labels already present in the three-chain mirror table. In the independent fixed-14 / N=25 view, the H2 marker letters are G, N, M. The mirror table shifts each such letter to the adjacent pair +2,+3 in the same custom ORDER:

~~~text
G → ST
N → AC
M → KH
~~~

Thus the new p/g model maps:
- paragraph SHA256d → G / Chain 1 H2;
- 2021 transaction amount → N / Chain 2 H2;
- target HASH160 → M / Chain 3 H2.

This is the most coherent cross-view alignment yet between the new author posts, three candidate hash/transaction inputs, and the H2 column. It is still a pair-label match, not an exact match of all five characters.

## 4. The complete post hash points to Chain 2 P1, not H2

A separate calculation hashes the **entire original post** with every word retained, including the exact proof-of-funds line “Address⬇️ showing proof of funds. 9vw04” and the address. Remove whitespace only; do not omit the word “of”.

~~~text
full-post SHA256d mod p = 502,861
log_7(full-post hash) = 1,111,610
x mod 26,000 = 19,610
encoded state = 6CD10
~~~

The pair **CD** is Chain 2's P1 label, whose source state is 6CD24. The numeric difference is exactly:

~~~text
19,610 − 19,624 = −14
~~~

Fourteen is the ordinary alphabetic position of N, the same value used in the author's fixed-interval hint and in the UPD-25 reconstruction.

A transcription control matters here: the proof-of-funds line contains the word **“of”**. Omitting it changes the hash and the resulting state. The earlier scratch calculation that produced 4AC68 accidentally omitted “of” and is not the exact post; it is excluded from this result.

This whole-post branch may connect the text's P1 lookup to the transaction-derived Chain 2 H2 node AC. It does not yet demonstrate the cryptographic transition CD→AC.

## 5. BSGS coordinates add a 21-state relation

For the order-190,909 subgroup, BSGS uses m=437. The exact giant/baby coordinates are:

| Input | q-subgroup logarithm | Giant | Baby |
|---|---:|---:|---:|
| Target HASH160 | 87,358 | 199 | 395 |
| 2,032,356-sat output | 87,816 | 200 | 416 |
| First paragraph SHA256d | 163,879 | 375 | 4 |
| Full-post SHA256d | 157,065 | 359 | 182 |

The transaction amount and target HASH160 have a particularly simple coordinate difference:

~~~text
(giant, baby)_tx − (giant, baby)_target = (1, 21)
qlog_tx − qlog_target = 458 = 437 + 21
~~~

Their baby indices also have the same remainder modulo the 21 source states:

~~~text
395 mod 21 = 17
416 mod 21 = 17
~~~

Index 17 in the N=25 table is M9/H2. This is an independent BSGS-coordinate echo of the fact that both the target hash and the 2,032,356-sat output select an H2 location. The exact meaning of the one-giant-step / 21-baby-step displacement remains unresolved.

## 6. Bounded negative controls

The new p/g model has not yet supplied the actual rainbow H/R functions.

- For the nine P→H edges in the three mirror chains, direct SHA-256, SHA256d, and HASH160 of the exact five-character P states were tested under natural original/lowercase/reversed encodings. No single rule reproduced the full H states. The best pair-label count was only one or two of nine.
- A bounded check applying the three observed H2 numeric differences (477, 14, 34), in every stage assignment and sign choice, to those nine direct-hash transitions produced zero exact full-state matches.
- The three H2 pair hits therefore identify **where** the candidate inputs land, but they do not establish the numeric reduction of each state.
- The three numeric differences factor into clue-compatible values: 477=9×53, 264=11×24, and 34=2×17. These factorizations are recorded as constraints, not promoted to reduction functions without a rule that works across all chains.

The 21,000,001 / 11 prime and g=7 model is more closely tied to the latest posts than the earlier p=Base58(9vw14), g=5 candidate. The earlier model nevertheless produced different exact cross-checks (UPD-42–44); neither model is author-confirmed, and they should remain competing hypotheses until one derives a common H/R mechanism.

No private scalar or checksum-valid WIF has been recovered. Final acceptance still requires the 52-character compressed mainnet WIF to derive the published compressed public key and target address exactly.

## Sources

- [Gem Finder's 21,000,001 post](https://x.com/GemfinderOfX/status/2131194763277942921)
- [Gem Finder's Bitcoin-vs-P-256 curve image post](https://x.com/GemfinderOfX/status/2131084865080848834)
- [Original announcement and puzzle archive](https://puzzles.agntn.dev/collections/9vw04)
- [20 Oct 2021 transaction with 2,032,356-sat and 513,532-sat outputs](https://mempool.space/tx/82702e8a59babe3ad12ac5c7246f9ea98ad384860c9bbb119a6aeaf184146cb0)


## 5.1. The BSGS width is the product of two custom-cycle positions

The large subgroup order and its BSGS width give one more exact source-grid relation:

~~~text
q = 190,909
m = ceil(sqrt(q)) = 437
437 = 19 × 23
~~~

In the known custom alphabet:

~~~text
ORDER = TUVWYZROBMJKHLXQNPACDEFGIS
ORDER.index(C) = 19
ORDER.index(G) = 23
~~~

Thus the BSGS width is exactly the product of the zero-based cycle positions of **C** and **G**. G is one of the special coloured markers in the original grid; C is part of the same custom cycle. This is an exact arithmetic relation, not a reason by itself to choose p or g, but it is another independent compatibility check for the 437-step BSGS suggested by the new prime.

The target HASH160 and 2,032,356-sat output also share the same baby-step residue modulo the 21 source states:

~~~text
395 mod 21 = 416 mod 21 = 17
~~~

The 21-state index 17 is M9/H2 in the N=25 table. Their giant-step indices differ by exactly one, while their baby-step indices differ by exactly 21. This is consistent with the two inputs selecting the same 21-state lookup coordinate through adjacent BSGS giant steps, although the full interpretation remains open.
