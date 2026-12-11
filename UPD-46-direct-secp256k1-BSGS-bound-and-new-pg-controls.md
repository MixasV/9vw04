# 9vw04 — UPD 46: direct secp256k1 BSGS bound rejected; new p/g transition controls

**Date:** 2026-12-11  
**Status:** Bounded falsification of the direct 21,000,001 key-range reading and re-audit of the newer p/g model. No WIF recovered.

## 1. Does 21,000,001 bound the private scalar itself?

The author's new standalone number could be read as a direct upper bound for a Baby-Step Giant-Step search on the published secp256k1 public key. This is a useful interpretation to test because it requires no guessed hashing or 26-state encoding.

The published compressed public key is:

~~~text
039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b
~~~

A direct elliptic-curve BSGS search was run for:

~~~text
Q = kG, 0 ≤ k ≤ 21,000,001
m = ceil(sqrt(21,000,002)) = 4,583
~~~

The search used 4,583 baby steps and 4,584 giant steps. **No scalar in the interval was found.**

This rejects only the simplest reading that the target private scalar itself is an integer no greater than 21,000,001.

## 2. Could 21,000,001 bound a small difference between known public keys?

The address's historical spends expose two additional compressed public keys:

- Funding-source P2WPKH input: `0371caf6d642b60f2900dbbc892101b0d4c9c58d5bf40d0c22591bc62e36e6d487`.
- 2021 P2PKH counterparty: `03da2522f66a22a2d9870c22dfdc335205c36550dd0076b6b1dadcde55be1a33d0`.

All six directed differences between these two keys and the puzzle's target public key were checked with the same secp256k1 BSGS bound, 0 through 21,000,001. No small positive difference was found.

The WIF-shaped intermediate from UPD-19 also has a known derived public key:

~~~text
02a2d1c9b1caa06d62cfd484746c4ae97f3d63ee3a9ea04c9551a7b4087bb82ac8
~~~

Both directed differences between that candidate public key and the target public key were searched over the same interval. Neither produced a scalar in the range.

Thus the direct small-difference interpretation is also negative. The number 21,000,001 may still parameterise a modular construction, but the BSGS range reading is not supported by these tests.

## 3. Re-run the direct P→H tests under the newer p/g candidate

UPD-45 proposed:

~~~text
p = 21,000,001 / 11 = 1,909,091
g = 7
~~~

Here 1,909,091 is prime and 7 is a primitive root. The large prime factor of p−1 is 190,909 and the BSGS width is 437.

UPD-33's direct H tests were previously run under the older candidate p/g=101,054,563/5. This update repeats the same bounded idea under the newer p/g candidate.

### Two-character N=25 pair states

For the nine P→H edges in the three N=25 chains, the same six input encodings were tested:
- ASCII pair;
- two bytes [custom-order index, digit];
- one-byte packed value;
- uint16 big-endian and little-endian;
- decimal ASCII of index followed by digit.

Each was tested with SHA-256, double-SHA-256 and HASH160; digest bytes were interpreted big-endian and little-endian before the p/g DLP and mod-260 projection.

Across 324 comparisons, the best common transform produced **one exact edge out of nine**. The other eight did not match. This is consistent with chance, not a common H function.

### Five-character mirror states

The nine P→H edges in the 21 five-character mirror states were tested with original, lowercase, reversed and reversed-lowercase input; SHA-256, double-SHA-256 and HASH160; and both digest byte orders before the DLP and mod-26,000 projection.

Result: **zero exact five-character state matches**. The best pair-label overlap was two of nine, which is not evidence for a common H function.

### Base58 scalar interpretation

A separate natural check replaced the single digit zero by the Base58 zero-value character `1`, interpreted each legal five-character P state as a Base58 integer, derived a secp256k1 compressed public key, computed HASH160, then applied the newer p/g DLP projection.

No exact P→H transition matched. One isolated pair-level overlap occurred for Chain 3 P1→H2; it does not define a consistent chain rule.

These tests do not reject a compound H/R construction. They do reject the simple claim that the newer p/g model alone turns visible P strings into the next visible H states.

## 4. Address-history HASH160 values under the new p/g model

The four relevant address payloads are:
- Puzzle target P2WPKH HASH160: `1d370807509edbc004b999aad16f0665bc071e3f`.
- 2021 funding-source P2WPKH HASH160: `80265f100d82a72d27b356bc932e91d322f6e477`.
- 2021 P2PKH counterparty HASH160: `c60603206bdcb03f5e1c9a7c3415fdc8106eae6e`.
- 2024 P2WPKH payout HASH160: `16255d05e4cb12a567ad6f22e2a3cccf8d2d2d31`.

Feeding each raw HASH160 into the same p/g DLP and mod-26,000 encoding gives:

| HASH160 source | DLP x | Encoded state | Pair label |
|---|---:|---|---|
| Puzzle target | 1,805,539 | 5KH39 | **KH** — Chain 3 H2 |
| 2021 funding source | 1,764,190 | 1FG90 | **FG** — Chain 1 P3 |
| 2021 P2PKH counterparty | 1,440,806 | 8JK06 | **JK** — Chain 3 P2 |
| 2024 P2WPKH payout | 1,018,822 | 8YZ22 | **YZ** — one of the five missing pair labels |

This is a source-grounded four-address graph, but only the target HASH160 was explicitly proposed as a puzzle lookup target by the author. The other three are counterparties found by following the published address history. Their pair hits are useful diagnostics, not proof that the author intended every historical counterparty.

## 5. Exploratory completion of the five missing pair labels

The 21 mirror states cover 21 adjacent pairs of the custom 26-letter cycle. The missing contiguous arc is:

~~~text
WY → YZ → ZR → RO → OB
~~~

Under the same p/g DLP and 26,000-state encoding, five natural but **non-uniform** transformations of the revealed transaction addresses / target public key happen to produce these five pair labels:

| Missing pair | Input and operation | Encoded state |
|---|---|---|
| WY | HASH160 of the ASCII 2021 P2PKH counterparty address | 6WY70 |
| YZ | SHA-256 of the ASCII funding-source address | 0YZ28 |
| ZR | SHA-256 of the raw target compressed public-key bytes | 8ZR45 |
| RO | double-SHA-256 of the ASCII 2021 P2PKH counterparty address | 3RO82 |
| OB | double-SHA-256 of the ASCII hex text of the target compressed public key | 9OB77 |

These outputs can fill the five missing **letter-pair labels** in cycle order, but the operations mix SHA-256, SHA256d and HASH160, and mix raw bytes with ASCII representations. That is not a single source-defined H function. It is therefore recorded as an exploratory coincidence/control, not accepted as a reconstruction of the omitted rows or a solved rainbow table.

The important next constraint is to discover a single principled choice of input representation and H/R operations that explains these pair labels and their numeric payloads simultaneously.

## 6. The WIF-shaped intermediate remains only an intermediate

The UPD-19 candidate's own P2WPKH HASH160 is:

~~~text
01c291a091dd44956efee627ddcb3d4222e8d935
~~~

Under p=1,909,091 and g=7 it produces:

~~~text
x = 411,926
x mod 26,000 = 21,926
state = 9EF26
~~~

The pair EF is Chain 2 P0 in the mirror table (source state 8EF57). The published target HASH160 produces 5KH39, whose pair KH is Chain 3 H2. This is a possible reverse-lookup cross-view, but the numeric payloads differ and no common transition rule has been recovered.

## 7. Current conclusion

The newer p/g candidate has a better source connection than a blind BSGS range search:
- 21,000,001 factors as 11 × 1,909,091;
- the prime quotient and the curve's displayed +7 motivate p and g;
- the text hash, the 2021 transaction output, and target HASH160 select the three mirror-table H2 pair labels ST, AC and KH;
- the exact full-post SHA256d selects the Chain 2 P1 pair CD with a 14-unit numeric difference from the source state.

But direct P→H tests still fail. The 21,000,001 secp256k1 interval and small public-key-difference readings are negative. The exploratory address/public-key hashes fill missing pair labels only by changing transformations, so they do not supply a valid H rule.

No private scalar or checksum-valid WIF has been recovered. The acceptance check remains: Base58Check-valid 52-character compressed mainnet WIF, matching the published compressed public key and P2WPKH address.
