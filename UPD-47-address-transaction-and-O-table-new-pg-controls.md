# 9vw04 — UPD 47: O-table hash controls, address encodings, and transaction-to-state projections

**Date:** 2026-12-11  
**Status:** Bounded cross-view audit under the provisional p=1,909,091 / g=7 model. No common H/R function or WIF recovered.

## 1. Direct H audit on the O-aligned P/H chains

The O-aligned 3×7 table has the provisional role sequence P0,H1,P1,H2,P2,H3,P3. Its nine H edges are:

| Chain | P0 → H1 | P1 → H2 | P2 → H3 |
|---|---|---|---|
| 1 | 9VW04 → 1688 | 0893 → 2732 | 1344 → 9183 |
| 2 | 7695 → 5758 | 3894 → 1042 | 4715 → 3659 |
| 3 | 2942 → 2125 | 9486 → 0567 | 3685 → 1296 |

Each O-table H node corresponds positionally to a five-character H state in the mirror table:

| Chain | H1 mirror | H2 mirror | H3 mirror |
|---|---|---|---|
| 1 | 0UV32 | 2ST20 | 7GI83 |
| 2 | 2DE63 | 4AC61 | 3NP12 |
| 3 | 0LX87 | 5KH73 | 1MJ36 |

The new p/g model was tested with the same standard hash families and natural serializations on these nine P inputs:
- MD5, SHA-1, SHA-256, SHA256d, HASH160, SHA3-256, BLAKE2s and SHA-512;
- raw ASCII, reversed ASCII, normalized decimal ASCII, minimal big-endian/little-endian integer bytes, per-digit byte encoding, case variants, and the single-symbol 0→1 version where relevant;
- direct four-digit digest projections and digest → mod p → DLP → mod 26,000 state projections.

The only exact full five-character hit in the bounded family was:

~~~text
P = "0893"
normalized decimal ASCII = "893"
SHA3-256("893") mod p = 886,604
log_7(886,604) = 1,247,220
1,247,220 mod 26,000 = 25,220
25,220 → 2ST20
~~~

This reproduces Chain 1's mirror H2 state. It is one isolated hit among the tested families; the other eight P→H transitions do not reproduce their expected states. Because multiple hash functions, serializations and projections were checked, the isolated hit is not enough to identify H and is retained as a chance-level control, not a rule.

No common direct H was recovered for the O-aligned chains.

## 2. What the p/g projection does to the exact source and address candidates

The candidate field model remains:

~~~text
p = 1,909,091
g = 7
p−1 = 2 × 5 × 190,909
BSGS width for q=190,909: 437
~~~

The following candidates were evaluated with the same operation: interpret the supplied bytes as a big-endian integer, reduce modulo p, solve the DLP base 7, and encode x mod 26,000 as a state `dXYab`.

| Input | Exact operation | DLP x | Encoded state | Source-table pair/role |
|---|---|---:|---|---|
| First 50-token announcement paragraph | SHA256d of UTF-8 after whitespace removal | 545,697 | **6ST97** | ST = Chain 1 H2 |
| Entire post, including exact “proof of funds” line and address | SHA256d of UTF-8 after whitespace removal | 1,111,610 | **6CD10** | CD = Chain 2 P1; source is 6CD24, numeric difference −14 |
| Published compressed public-key HASH160 | Raw 20-byte value | 1,805,539 | **5KH39** | KH = Chain 3 H2 |
| Displayed Bech32 address | SHA256d of ASCII address string | 504,164 | **1JK64** | JK = Chain 3 P2 |
| Displayed Bech32 address | HASH160 of ASCII address string | 1,145,921 | **9UV21** | UV = Chain 1 H1 |
| Address witness program / target HASH160 bytes | SHA256d of the raw 20 bytes | 122,284 | **2AC84** | AC = Chain 2 H2 |
| Hex text of target HASH160 | SHA256d of ASCII hex | 645,371 | **3EF71** | EF = Chain 2 P0 |

The author's Dec 9 question asked whether the rainbow lookup should use a hash of text, the address, or the public-key hash. This audit demonstrates why the exact meaning of “address” matters:
- SHA256d of the visible Bech32 characters lands at P2/JK;
- SHA256d of the decoded 20-byte witness program lands at H2/AC;
- the raw public-key HASH160 lands at H2/KH.

The first paragraph hash lands at H2/ST. Thus a particular choice of the address's binary payload gives a neat three-H2 distribution (ST, AC, KH), but the literal address-string hash does not. This is a useful candidate interpretation, not proof that the author intended hashing the raw witness program with SHA256d.

The entire-post result is especially sensitive to exact text. It retains the word **“of”** in “showing proof of funds”. Omitting that word is a different byte string and is not the full published post.

## 3. Historical transaction amounts under the same p/g projection

All raw satoshi amounts below use the same direct operation as UPD-45: big-endian integer amount, mod p, DLP base 7, then x mod 26,000.

| Historical amount | DLP x | Encoded state | Pair label |
|---|---:|---|---|
| Total prize residue, 2,020,760 sat | 1,666,875 | **8VW75** | VW = Chain 1 P0 pair |
| Round 0.02 BTC, 2,000,000 sat | 1,752,441 | **4JK41** | JK = Chain 3 P2 pair |
| Excess, 20,760 sat | 375,595 | **5KH95** | KH = Chain 3 H2 pair |
| 2021 funding output, 2,547,616 sat | 465,065 | **0GI65** | GI = Chain 1 H3 pair |
| 2021-10-20 external output, 2,032,356 sat | 278,725 | **7AC25** | AC = Chain 2 H2 pair |
| 2021-10-20 change, 513,532 sat | 704,555 | **5VW55** | VW = Chain 1 P0 pair |
| 2021-11-03 target output, 1,928,356 sat | 1,885,742 | **7LX42** | LX = Chain 3 P1 pair |
| 2024-11-28 external output, 420,000 sat | 1,095,966 | **9WY66** | WY = one of the five absent pairs |
| 2024-11-28 change, 92,404 sat | 1,126,383 | **3BM83** | BM = Chain 3 P3 pair |
| 2024-11-28 fee, 1,128 sat | 1,303,747 | **7WY47** | WY = one of the five absent pairs |

The correction to the earlier scratch note is important: **2,020,760 sat gives 8VW75, not 2VW75**. It matches the P0 letter pair VW, not the complete five-character state 9VW04. The 513,532-sat change also maps to VW, but to a different payload (5VW55); these are related values in the same transaction history and must not be counted as independent exact hits.

The round 2,000,000 and excess 20,760 projections do not preserve the same VW pair. This supports retaining the exact full amount as a candidate source datum, but does not prove a designed transaction clue.

## 4. DLP projections of all 20 four-digit O/M/N/G tuples

Applying the same p/g DLP operation directly to each of the 20 raw four-digit O/M/N/G tuples gives:

~~~text
Chain 1:
1688 → 8DE31
0893 → 3WY29
2732 → 8DE28
1344 → 7PA01
9183 → 6ST31
6087 → 1LX35

Chain 2:
7695 → 9WY79
5758 → 9ZR29
3894 → 7CD64
1042 → 4LX64
4715 → 7WY98
3659 → 0RO02
9534 → 9FG27

Chain 3:
2942 → 1HL00
2125 → 5QN90
9486 → 3QN42
0567 → 2JK07
3685 → 9YZ03
1296 → 8PA20
4355 → 3IS88
~~~

Six of these twenty outputs carry one of the five missing edge labels:
- WY appears three times;
- ZR appears once;
- RO appears once;
- YZ appears once;
- OB does not appear in this view.

This is a suggestive coverage pattern, but 6/20 is not by itself a strong statistical result and none of the six matches has the required full five-character payload of a missing source state.

## 5. DLP projections of the 21 mirror states in the 26,000-state encoding

For each five-character source state `dXYab`, use the already-defined 26,000-state index:

~~~text
code = 1,000 × ORDER.index(X) + int(dab)
~~~

Apply the same p/g DLP and encode x mod 26,000 back to `dXYab`. The output letter-pair labels are:

~~~text
Chain 1: KH OB KH OB DE PA YZ
Chain 2: HL IS GI RO AC ST VW
Chain 3: AC NP OB LX KH RO NP
~~~

The missing arc labels OB, YZ and RO appear in this view; WY and ZR do not. Combined with the raw four-digit O/M/N/G projection above, the union covers all five missing pairs (WY, YZ, ZR, RO, OB).

However, this does **not** close the 26-state cycle:
- the O/M/N/G tuple inputs and the mirror-state inputs use two different source encodings;
- each missing pair has multiple candidate outputs in some cases, so the five-state completion is not unique;
- no output's full three-digit payload has been shown to be the intended missing source value;
- the operation does not reproduce the nine P→H edges.

Therefore, the combined missing-pair coverage is a lead for further testing, not an accepted H/R rule.

## 6. Conclusion and next constraint

The new p/g model continues to produce a notable three-H2 pair alignment for the first-paragraph SHA256d, the raw target HASH160 and SHA256d of the raw witness program. But the visible address-string hash selects a different table position. Raw transaction amounts also map to source pair labels, including VW for the exact prize residue and 513,532-sat change.

The direct O-table P→H hash tests produce only one exact hit among the bounded candidates. The p/g DLP projections of source tuples and mirror states can cover the five missing pair labels only by combining two different input encodings, and do not supply a unique completion or numeric transition.

No common H, no three validated reductions, and no WIF have been recovered. Do not select an arbitrary address normalization or fill the missing cycle by choosing among duplicate pair outputs. The next valid step must specify one input representation and one H/R rule before checking every chain.
