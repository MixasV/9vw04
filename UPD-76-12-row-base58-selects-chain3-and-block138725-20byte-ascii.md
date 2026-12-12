# 9vw04 — UPD-76: 12-row Base58 balance channels select Chain 3; Block 138725 points to 20-byte ASCII payloads

**Date:** 2026-12-12  
**Status:** New reproducible cross-view selection. The screenshot's balance stream now has a specific relation to Chain 3 and the fixed-55 grid channel. Block 138725 strengthens the 20-byte/HASH160 interpretation of the O-map. No WIF/private key recovered.

## 1. Corrected screenshot transcription and UI interpretation

Original post: https://x.com/GemfinderOfX/status/2131631718738383085  
Original image: https://pbs.twimg.com/media/HZUTwGIaMAAizX2.jpg?name=orig

The full-resolution inspection shows **12** balance values, not 11:

```
0.347383
0.347328
0.347273
0.347218
0.347163
0.347108
0.347053
0.346998
0.346943
0.346888
0.346833
0.346778
```

The suffix/glyph after the values is not reliably readable: separate visual passes read it as `E` or `€`. Do not assume it is BTC, EUR, or ETH based on the glyph alone.

The visible table area clearly shows a `Balance` header and the 12 numeric rows. The other strings (`patetes birt`, `birthday we`, `Koketes bir`, the `5K...` fragments, and `never hug her again...`) appear outside the visible balance column in the screenshot; their exact table-row alignment is not established.

Electrum's History tab has the standard columns `Date`, `Description`, `Amount`, and `Balance`, so the screenshot may be a cropped History view. This is a better UI-level explanation for a single visible Balance column than assuming the surrounding text is a mnemonic field. It remains a UI hypothesis, not a confirmed application identification.

If the values are BTC running balances, every adjacent difference of 0.000055 BTC is 5,500 satoshis. There are 11 intervals across the 12 rows, for a total difference of 60,500 satoshis. The direction (debit/credit) depends on the history ordering, so do not call each entry a debit without the timestamps/amount column. If the displayed unit is not BTC, the certain fact is simply a -55 change at six-decimal precision.

## 2. Convert each displayed six-digit value directly to Base58

Treat the six digits after the decimal point as an integer, without asserting a currency unit. Convert that integer to ordinary Bitcoin Base58 (not modulo 58):

| Row | Integer | Base58 |
|---:|---:|:---:|
| 1 | 347383 | `2nGN` |
| 2 | 347328 | `2nFR` |
| 3 | 347273 | `2nEU` |
| 4 | 347218 | `2nDX` |
| 5 | 347163 | `2nCa` |
| 6 | 347108 | `2nBd` |
| 7 | 347053 | `2nAg` |
| 8 | 346998 | `2n9j` |
| 9 | 346943 | `2n8n` |
| 10 | 346888 | `2n7q` |
| 11 | 346833 | `2n6t` |
| 12 | 346778 | `2n5w` |

All values share the prefix `2n`. The two varying Base58 characters are:

```
penultimate: G F E D C B A 9 8 7 6 5
last:        N R U X a d g j n q t w
```

Use the standard Base58 alphabet index (zero-based), reduce that index modulo 26, and select from the established puzzle order:

```
ORDER = TUVWYZROBMJKHLXQNPACDEFGIS
```

The two projected channels are:

```
penultimate channel -> QXLHKJMBORZY
last channel        -> EIUYOJLNCFSV
```

### 2.1 The penultimate channel selects Chain 3

Rows 4–10 of the first channel are:

```
HKJMBOR
```

This is exactly the seven state letters of Chain 3, in its established role order:

| Chain 3 role | State | Letter |
|---|---:|:---:|
| P0 | H0 | H |
| H1 | K5 | K |
| P1 | J3 | J |
| H2 | M9 | M |
| P2 | B6 | B |
| H3 | O2 | O |
| P3 | R1 | R |

So the seven central balance rows map, letter-for-letter and in order, to **the entire Chain 3 row**. This is the most useful new result from the screenshot.

Context around this seven-letter run is preserved:

```
QXL + HKJMBOR + ZY
```

`QXL` is also the last three letters of Chain 2's state sequence (`C8 A0 P2 N0 Q5 X5 L1`). The trailing `ZY` has no established role yet; do not discard it silently.

### 2.2 The last-character channel cross-checks the fixed-55 grid sample

Rows 3–12 of the second channel are:

```
UYOJLNCFSV
```

The literal grid extraction at 1-based positions 55, 110, ..., 1045 gives:

```
U4Y6O4J2L9N7C6F7S8V
```

Its letter channel is exactly:

```
UYOJLNCFSV
```

This gives an exact ten-letter match. The first two screenshot rows are a prefix `EI`; the following ten rows reproduce the fixed-55 grid letters. The Base58 conversion therefore ties the new balance image to both (a) Chain 3's seven states and (b) the previously found grid skip stream.

### 2.3 Why the -55 step produces these two channels

Each integer decreases by 55. In Base58 positional notation, subtracting 55 is subtracting one from the penultimate digit (one unit of 58) and adding three to the final digit:

\-55 = \-58 + 3.

So, while there is no carry across the chosen twelve values:
- the penultimate Base58 index decreases by 1 each row;
- the final Base58 index increases by 3 each row.

This exactly explains the two observed progressions; no extra per-row arithmetic is needed.

## 3. A possible seed from Block 138725

Author's later hint: `Block 138,725 ifykyk`. Public sources identify block 138,725 (30 July 2011) as the location of Dan Kaminsky and Travis Goodspeed's Len Sassaman tribute. The key technical feature is that the transaction stores ASCII text in the 20-byte data fields of P2PKH output scripts. Those fields are normally HASH160 values; in this transaction they are deliberately arbitrary bytes, so each output carries a 20-byte text line.

Sources:
- https://x.com/GemfinderOfX (author's public timeline; hint text)
- https://bitcoin.stackexchange.com/questions/3370/in-which-block-was-len-sassaman-memorialised
- https://bitquery.io/investigations/embeddings-in-bitcoin
- https://elementarybitcoin.org/chapters/10-transactions.html (P2PKH script format)
- transaction: https://mempool.space/tx/930a2114cdaa86e1fac46d15c74e81c09eee1d4150ff9d48e76cb0697d8e1d72

The relevant P2PKH script template is `76a914{20 bytes}88ac`. The cited transaction has 78 outputs; 76 output fields are used as 20-byte ASCII lines for the tribute, while the other outputs are not ordinary text lines.

### 3.1 Why this may connect to the puzzle grid

The canonical puzzle grid has exactly **20 capital letter-O markers**, distinct from its 52 numeric-zero markers. The O-map's uniform forward selector from UPD-54 yields 20 selected pairs:

```
B9 O0 M7 B0 N8 L3 X2 H3 J5
B3 K0 J2 N3 M9 M1 N8 O0 J0 B4 K2
```

Separating the two channels gives:

```
20-letter channel: BOMBNLXHJBKJNMMNOJBK
20-digit channel:  90708323530239180042
```

The 20-letter channel is exactly 20 ASCII characters / 20 bytes. The Block-138725 hint makes it reasonable to preserve this as a possible 20-byte payload, rather than automatically treating it as a seed phrase or as a WIF fragment. The digit channel must be preserved alongside it; the screenshot/block clue does not yet say whether those digits are selectors, metadata, or a second payload.

Control: HASH160 of the literal ASCII string `BOMBNLXHJBKJNMMNOJBK` is `794e88e36d2981e8df43c3d4972fea2e4db14590`, not the target HASH160 `1d370807509edbc004b999aad16f0665bc071e3f`. Thus the 20-letter string is not a direct preimage of the published target hash under the ordinary HASH160 operation. It could still be input to a different stage, but that is unproved.

## 4. The 20 / 52 structure

Two source counts now have a natural Bitcoin-format interpretation:

- 20 capital O markers: the length in bytes of a HASH160 field / P2PKH address payload;
- 52 numeric-zero markers: the character count of a compressed mainnet WIF.

This is a plausible design-level explanation for why the grid distinguishes letter O from numeric zero. It is not yet a full extraction rule: the 20-letter output and 52-character WIF stream have not been joined by a validated algorithm.

## 5. Corrected status of earlier Electrum branches

- The earlier `UPD-73` analysis used an incomplete 11-row transcription. It omitted `0.347383`; its claim that the 11-row old-Electrum encoding reversed to the same Base58/ORDER channel is not valid for the full 12-row image.
- With all 12 rows, old Electrum's first-word channel is `ZVSFCNLJOYUI`; reversed it is `IUYOJLNCFSVZ`, which does **not** equal the Base58/ORDER channel `EIUYOJLNCFSV`.
- The earlier `UPD-74` patent-week / POET-CORE interpretation depended on the missing first row and must be treated as superseded. The patent connection remains an interesting historical fact about old Electrum, but it does not explain the complete screenshot sequence.
- `patetes`, `birt`, `Koketes`, `we`, and `her` are not exact words in current Electrum/BIP39 or the old 1,626-word list as transcribed. They may be arbitrary labels/passphrase text, but no seed has been identified.
- The fragments `5kB8kLf9:` and `5KJvsf3hS` are incomplete Base58/WIF-like strings. They cannot be checksum-validated. The target's compressed public key requires a compressed-key WIF if this is the target key.

## 6. What remains unproved

**Established arithmetic / sources:**
- 12 displayed six-digit values and the exact -55 step;
- the 12 full Base58 encodings;
- Base58/ORDER channels `QXLHKJMBORZY` and `EIUYOJLNCFSV`;
- rows 4–10 of the first channel equal the full Chain-3 letter sequence `HKJMBOR`;
- rows 3–12 of the second channel equal the grid's fixed-55 letter stream `UYOJLNCFSV`;
- Block 138725 contains 20-byte P2PKH script fields deliberately used for ASCII text;
- the 20-O forward map produces a 20-letter ASCII string and a parallel 20-digit channel.

**Hypotheses:**
- the screenshot is an Electrum History/balance view and the balances are BTC running balances;
- the author intended ordinary Base58 conversion followed by projection through ORDER;
- the 20-O output is designed to be treated as a 20-byte ASCII/hash payload;
- the 20-O / 52-zero counts encode the HASH160/WIF lengths.

**Not solved:**
- no consistent H and R1/R2/R3 transformations have been recovered;
- the complete 52-character compressed WIF is not reconstructed;
- the derived data has not produced the published compressed public key or address.

## 7. Immediate next test

Use the exact seven-row Chain-3 selection as a positional constraint on the missing rainbow reduction functions. In parallel, treat the O-map letter channel as exactly 20 ASCII bytes and the digit channel as a separate selector stream. Any proposed H/R rule must explain the screenshot's two Base58 channels, all three rainbow chains, and the published target without per-chain exceptions.

No WIF/private key recovered.

## 8. Control: do not claim a direct Base58 match from block height 138725

The ordinary Base58 representation of the block height is:

```
138725 -> iEp
```

Projecting its final two Base58 symbols through ORDER gives:

- `E`: Base58 index 13 -> ORDER[13] = `L`;
- `p`: Base58 index 47 -> ORDER[47 mod 26] = `E`.

So the consistent Base58-suffix projection is `LE`, **not** the first balance's `QE`. A previous speculative comparison that used decimal (138725 \bmod 26) for the first character and Base58 (138725 \bmod 58) for the second applied two different transformations and is withdrawn. Do not treat block height as a direct derivation of the balance prefix.

The Block-138725 connection remains independently relevant because the tribute transaction deliberately encodes arbitrary 20-byte ASCII lines in P2PKH data fields (§3), which is a source-grounded explanation to consider for the grid's 20-O / 20-letter channel.

## 9. The upper screenshot text may literally spell the beginning of TRIBUTE in the mirror

The three small text rows are transcribed (with some cropping/character uncertainty) as:

```
patetes birt
birthday we
Koketes birt
```

The two occurrences of the visibly truncated/misspelled token `birt` reverse character-by-character to:

```
birt -> trib
```

The word `birthday`, reversed character-by-character, is `yadhtrib`, whose final four letters are also `trib`:

```
birthday -> yadhtrib -> ...trib
```

This is a notably simple reading of the author's earlier “look in the mirror” hint: do not repair `birt` to `birth`; reverse it as printed. The resulting `TRIB` is the beginning of **TRIBUTE**, matching the author's separate “Block 138,725 ifykyk” hint. Block 138,725 is well known for the Len Sassaman memorial transaction, whose P2PKH 20-byte data fields spell an ASCII tribute. Sources: https://www.sotwe.com/GemfinderOfX and https://bitcoinbazis.hu/bbm/exhibits/a-portrait-that-cannot-be-spent.

This cross-reference is a much more economical explanation for the repeated `birt` typo than the earlier speculative patent/birthday-week interpretation. It is not necessary to guess translations for `patetes` or `Koketes`; their roles remain unresolved. The bottom repeated phrase (`never hug her again never h...`) may be another memorial/loss clue, but its exact transcription and operation are not established.

## 10. The fish marker and the Chain-3 slice

A visual inspection places the orange fish marker across/next to balance rows 3 and 4. In the penultimate-character Base58/ORDER channel, rows 4–10 are exactly the seven Chain-3 letters `HKJMBOR`. The fish's location at the row-3/row-4 boundary is consistent with selecting the seven rows immediately after it:

```
row 3 | fish marker | rows 4–10 -> H K J M B O R
```

This is a useful positional hypothesis, not a proven instruction. It gives a straightforward visual reason for the Chain-3 window start, rather than choosing the central seven rows only after noticing a match. Keep rows 1–3 and 11–12 in the full channels; do not discard `QXL` or `ZY`.

## 11. Electrum UI caution: a six-decimal euro balance is not the normal current fiat formatter

Electrum's current exchange-rate formatter uses ISO currency precision and defaults to 2 decimal places for currencies not explicitly assigned a different precision. Its source lists BTC and ETH as 8-decimal currencies; EUR is not assigned a special precision and therefore defaults to 2. See https://github.com/spesmilo/electrum/blob/master/electrum/exchange_rate.py.

Thus if the suffix in the screenshot is definitely `€`, six decimals do not look like the ordinary current Electrum EUR formatting. The safer claim is: the author says he uses Electrum; the image resembles a balance/history view; but the screenshot may be stylized, cropped, or use a custom display. The six-digit sequence and -55 step remain visible regardless of the unit.

## 12. Full 12-row channel as a two-axis Base58 walk

The two varying Base58 suffix digits have standard zero-based indices:

```
penultimate: 15,14,13,12,11,10,9,8,7,6,5,4
last:        21,24,27,30,33,36,39,42,45,48,51,54
```

This shows the whole pattern with no arbitrary character-level reading:
- the penultimate index walks down by exactly 1;
- the last index walks up by exactly 3.

After projection through ORDER, the first axis is the contiguous descending ORDER slice:

```
ORDER[15..4] = QXLHKJMBORZY
```

The reconstructed chain roles explain its internal segmentation:

```
QXL | HKJMBOR | ZY
Chain 2 P2/H3/P3 | Chain 3 P0/H1/P1/H2/P2/H3/P3 | unresolved
```

This is stronger than merely noting that the middle seven letters happen to match Chain 3: the first three letters are also a known chain tail in exact role order. The final `ZY` remain unresolved and are deliberately retained.

The second axis is the +3 ORDER progression:

```
ORDER[21], ORDER[24], ORDER[1], ORDER[4], ..., ORDER[2]
= EIUYOJLNCFSV
```

Its final ten letters exactly reproduce the independent every-55 grid letter channel. In this view, the screenshot yields a two-axis walk: one axis traverses a contiguous slice of the rainbow tableau, while the other recovers the fixed-55 grid channel.
## 13. Negative control: the O-map pairs do not directly read the first ten tribute lines as coordinates

One simple interpretation was tested because the O-cycle letter offsets and paired digits are both 0–9: treat them as row/column coordinates in the first ten 20-byte tribute lines. Reading `line[letter_offset][digit]` gives:

```
T·e- '  :B::W . ·:E:
```

Swapping row/column gives:

```
l· ·7:e: :hB:W-7··:i
```

Neither yields meaningful text. So the Block-138725 relation should currently be read as a **20-byte-width / ASCII-format clue**, not as an already solved direct coordinate lookup. Keep the 20-letter channel and paired digit channel separate until a justified row/order rule is found.