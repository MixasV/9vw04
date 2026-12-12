> **SUPERSEDED / FALSE CROSS-MATCH:** This note's claimed exact reverse match of the 11-row old-Electrum word channel relied on the same omitted first balance (`0.347383`). With all 12 visible rows, the channel is `ZVSFCNLJOYUI`, whose reverse `IUYOJLNCFSVZ` does not match the Base58/ORDER channel `EIUYOJLNCFSV`. The patent-week / POET-CORE interpretation is not established and is demoted. See [UPD-76](UPD-76-12-row-base58-selects-chain3-and-block138725-20byte-ascii.md) for the corrected 12-row Base58 / Chain-3 / Block 138725 analysis.

# 9vw04 — UPD-74: legacy Electrum mirror, patent-week clue, and POET/CORE digit channel

**Date:** 2026-12-12  
**Status:** Several exact cross-view correspondences support the legacy Electrum branch, but no complete seed/WIF has been recovered.

## 1. Legacy Electrum mnemonic rule

The pre-2.0 Electrum mnemonic uses a 1,626-word list sourced from a Contemporary Poetry frequency list. Each 8-hex-character (32-bit) block becomes three words. For n=1626 and block integer x:

- w1 = x mod n
- w2 = (floor(x/n) + w1) mod n
- w3 = (floor(x/n²) + w2) mod n

Electrum's source explicitly comments on US Patent 5,892,470: unlike that patent's positional digit mapping, the value carried by a word in Electrum depends on its predecessor.

Sources: https://github.com/pooler/electrum-ltc/blob/master/electrum_ltc/old_mnemonic.py and https://sources.debian.org/src/electrum/1.9.8-4/lib/mnemonic.py

## 2. Encode the eleven balance integers

UPD-73 contains the corrected eleven six-decimal values. If the balances are BTC, reading the six fractional digits as an integer bit amount is natural under BIP 176 (1 bit = 10^-6 BTC = 100 satoshis). The unit suffix in the image remains unclear, so the BTC/bits reading is conditional. The computations below use exactly the six displayed digits.

| # | Integer | Hex block | Old Electrum words |
|---:|---:|---|---|
| 1 | 347328 | 00054cc0 | egg / shower / shower |
| 2 | 347273 | 00054c89 | bang / card / card |
| 3 | 347218 | 00054c52 | hospital / couple / couple |
| 4 | 347163 | 00054c1b | dirty / cling / cling |
| 5 | 347108 | 00054be4 | cruel / unable / unable |
| 6 | 347053 | 00054bad | wife / spider / spider |
| 7 | 346998 | 00054b76 | smooth / purple / purple |
| 8 | 346943 | 00054b3f | feed / wheel / wheel |
| 9 | 346888 | 00054b08 | gun / page / page |
| 10 | 346833 | 00054ad1 | angry / letter / letter |
| 11 | 346778 | 00054a9a | cross / join / join |

The first-word indices are 990, 935, 880, 825, 770, 715, 660, 605, 550, 495, 440. Projecting each index modulo 26 through ORDER = TUVWYZROBMJKHLXQNPACDEFGIS gives:

VSFCNLJOYUI

Reverse it:

IUYOJLNCFSV

This is an exact 11-character match to the sequence obtained independently by taking the eleven balance integers modulo 58 (Bitcoin Base58 alphabet), then mapping each residue modulo 26 through ORDER. The literal every-55th grid sample has the ten-transition suffix UYOJLNCFSV.

Base58 -> ORDER: IUYOJLNCFSV

Electrum first-word ORDER: VSFCNLJOYUI

Reversed Electrum: IUYOJLNCFSV

This is a strong mirror cross-check. It still depends on treating each displayed six-digit amount as an integer input to legacy mn_encode and projecting its word index through ORDER; neither instruction is written visibly in the image.

All values are below 1626² = 2,643,876, so floor(x/1626²)=0 and w3=w2. Also, all values have floor(x/1626)=213; thus the second-word index is w1+213 modulo 1626. The repeated second/third word is a mathematical consequence of the small values, not a separately imposed rule.

### Unit control

If each BTC amount is instead converted to satoshis (multiply the six-digit integer by 100), the old-Electrum first-word projection through ORDER becomes JHXYRFITNAD, not the reverse match above. This makes the bit-scale interpretation more specific, but does not prove that the image's unit is BTC or that the author intended BIP 176.

## 3. The 55-skip digit channel gives POET and CORE

The every-55-character grid sample from UPD-73 is U4Y6O4J2L9N7C6F7S8V. Its digit-only channel is 464297678.

Interpreting this as a decimal integer gives 464,297,678 = 1BAC9ECE (hex), which legacy Electrum encodes as aunt / dull / poet.

Reverse the digit channel, as suggested by the mirror hint: 876792464 = 3442CA90 (hex), which encodes as mass / nightmare / core.

The forward output ends with poet, echoing the Contemporary Poetry source of the legacy word list. The reversed output ends with core, echoing the author's phrase Bitcoin-core in the same post. Both directions must be preserved; the reverse direction is only conditionally preferred by the mirror instruction and the word core in the post.

## 4. The screenshot's top rows may point to the legacy mnemonic patent

The corrected transcription in UPD-73 reads:

- patetes birt
- birthday we
- Koketes birt

Possible readings, not corrected transcriptions: patetes may approximate patent's; birt may be birth; birthday we may continue as birthday week. Koketes may be Lithuanian koketės (coquettes), meaning a flirt/coquette. The author's language is not established, so this remains tentative.

Electrum's old mnemonic implementation explicitly cites US Patent 5,892,470, Method and system for mnemonic encoding of numbers. The patent was filed on 1997-01-08 and granted/published on 1999-04-06:

https://patents.google.com/patent/US5892470A/en

The patent number 5,892,470 (hex 0059E976) encodes in the legacy Electrum dictionary as flirt / small / sure. If the same Electrum 1,626-word list is applied to the patent's ordinary positional base-1626 digits (2, 371, 1472), it gives love / decide / flirt. This is a comparison using Electrum's list, not a claim that the patent itself used that word list. The shared word flirt is the low-order remainder 1472: Electrum places it first, while the patent's ordinary positional expansion places it last. This is an order reversal caused by the different encodings, not two unrelated discoveries.

If Koketes is Lithuanian koketės, its translation to coquettes/flirt points to the exact word flirt in the patent-number encoding. Linguistic references: https://tzz.lt/k/kokete/ and https://www.lietuviuzodynas.lt/lietuviu-anglu-zodynas/kokete

## 5. Patent birthday week and fixed-14 grid extraction

The patent's grant/publication date 1999-04-06 falls in ISO week 14. Its filing date 1997-01-08 falls in ISO week 2. Thus birthday week points to 14 only if birth means grant/publication date rather than filing date.

This is potentially important because UPD-25 already documents a reproducible 14-character skip across the three seven-row grid bands. That fixed-14 extraction reconstructs the six non-seed columns of the 3×7 rainbow tableau, in the role order P0 -> H1 -> P1 -> H2 -> P2 -> H3 -> P3. In particular, the phase-10 exclusion yields G/N/M and restores H2 = G3/N0/M9.

UPD-25: https://github.com/MixasV/9vw04/blob/main/UPD-25-fixed-14-sweep-reconstructs-rainbow-table-states.md

The patent-week interpretation would supply a concrete source for the previously inferred 14-character interval. It is not proof: the patent filing date gives week 2, so the meaning of birth remains decisive.

## 6. Bottom phrase and WIF fragments remain unresolved

- never, hug, and again occur in the old list; her does not. Replacing her by here or omitting it is not justified by the source algorithm. The triplet never hug again decodes to C39B58BE, but repeated versions do not derive the target.
- The visible strings are short fragments, not complete WIFs: 5kB8kLf9: and 5KJvsf3hS. The first resembles the famous sample prefix 5Kb8kLf9..., but the case of K/b is reversed. Base58 is case-sensitive.
- A mainnet WIF starting with 5 is the uncompressed form. The target is a compressed P2WPKH public key/address, so a literal old-Electrum private-key interpretation still has a format mismatch.
- Bounded direct combinations of obvious three-word blocks (patent number, phrase, digit channel, patent week/date) did not produce the visible 5KJvsf3hS prefix. This rejects only those simple direct concatenations.
- Old Electrum's gap limit was 5 by default; Electrum 2.0 changed it to 20. The visible extra 5/55 fragments may be worth retaining as side data, but there is no proven mapping from them to the gap limit.

## 7. Evidence ledger

**Exact / source-reproducible:**
- Legacy Electrum's 1,626-word, three-word-per-32-bit encoding and its source comment citing patent 5,892,470.
- All eleven displayed values descend by exactly 55 at six-decimal precision.
- Legacy Electrum encodings of the eleven integer values produce first-word ORDER string VSFCNLJOYUI; its reverse exactly equals IUYOJLNCFSV, the Base58/ORDER stream from the same balances.
- Grid every-55 sample letter channel is the ten-transition suffix UYOJLNCFSV.
- Digit channel 464297678 encodes as aunt / dull / poet; reversed it encodes as mass / nightmare / core.
- Patent 5,892,470 encodes in old Electrum as flirt / small / sure; grant week is 14 and filing week is 2.

**Hypotheses:**
- patetes birt / birthday we signal the patent's birth date and ISO week 14.
- Koketes is Lithuanian koketės, pointing to flirt.
- The author intended the old Electrum mnemonic algorithm for the balance and digit channels.
- The reverse digit stream is preferred because it yields core, echoing the post.

**Not solved:**
- No complete valid 12-word old Electrum seed derived.
- No single consistent rainbow-table H/R pipeline yet.
- No checksum-valid 52-character compressed WIF matching the published public key and target address.
- No intermediate word sequence or WIF-looking fragment should be treated as the target private key.

## References

- Electrum legacy implementation and patent note: https://github.com/pooler/electrum-ltc/blob/master/electrum_ltc/old_mnemonic.py
- Patent: https://patents.google.com/patent/US5892470A/en
- BIP 176 bits denomination: https://github.com/bitcoin/bips/blob/master/bip-0176.mediawiki
- Lithuanian koketė: https://tzz.lt/k/kokete/
- UPD-23 canonical source grid: https://github.com/MixasV/9vw04/blob/main/UPD-23-canonical-o-preserving-grid-and-o-aligned-stream.md
- UPD-25 fixed-14 rainbow table extraction: https://github.com/MixasV/9vw04/blob/main/UPD-25-fixed-14-sweep-reconstructs-rainbow-table-states.md
- UPD-73 corrected balance / stride-55 analysis: https://github.com/MixasV/9vw04/blob/main/UPD-73-electrum-55-bit-base58-grid-skip-bridge.md