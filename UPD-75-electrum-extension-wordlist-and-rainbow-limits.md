# 9vw04 — UPD-75: Electrum seed vs extension, wordlist audit, WIF fragments, and rainbow-table limits

**Date:** 2026-12-12  
**Status:** Corrective / boundary note. No key recovered. The screenshot words may be extension/passphrase material, but the exact seed and rainbow H/R functions are not established.

## 1. DeepSeek claim: what is right

For current Electrum's English language, `electrum/wordlist/english.txt` contains the same 2,048 words in the same order as BIP39's official English list. This was checked entry-by-entry against both repositories.

However, matching wordlists do not mean matching seed systems:
- Electrum's native modern seed uses Electrum's own version-prefix test (`HMAC-SHA512` with key `Seed version`) and Electrum's own seed derivation.
- Electrum's native mnemonic-to-seed PBKDF2 uses salt `electrum` + normalized extension.
- When Electrum imports a BIP39 seed, it has a separate BIP39 path using PBKDF2 salt `mnemonic` + NFKD passphrase.
- Electrum's UI explicitly distinguishes `Electrum` and `BIP39 seed` types and offers `Extend this seed with custom words`.

Sources:
- https://github.com/spesmilo/electrum/blob/master/electrum/mnemonic.py
- https://github.com/spesmilo/electrum/blob/master/electrum/keystore.py
- https://github.com/spesmilo/electrum/blob/master/electrum/gui/qt/seed_dialog.py
- https://github.com/spesmilo/electrum/blob/master/electrum/wordlist/english.txt
- https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt

## 2. Critical distinction: current extension vs pre-2.0 old mnemonic

The old pre-2.0 Electrum format uses a separate 1,626-word list and three words per 32-bit block. Current source explicitly says an old seed cannot have a passphrase/seed extension (`can_seed_have_passphrase` returns false for type `old`). Other modern seed types can have an extension, subject to the 2FA legacy exception.

Therefore do not combine these two explanations without an explicit bridge:
- If `birthday`, `never`, `hug`, `again` etc are meant as pre-2.0 old-mnemonic words, they cannot simultaneously be the built-in seed extension for that same old seed.
- If `patetes`, `Koketes`, or the bottom phrase are arbitrary custom extension text, they can be used as an extension for a modern Electrum seed or a BIP39 seed imported into Electrum, but they are not the primary seed words.

Source for passphrase eligibility: https://github.com/spesmilo/electrum/blob/master/electrum/mnemonic.py (`can_seed_have_passphrase`).

## 3. Exact dictionary membership of screenshot tokens

Tokens below are checked as written. `birt` is not silently repaired to `birth`; `we` is not silently expanded to `week`.

| Token | Current Electrum English / BIP39 | Old Electrum 1,626 list |
|---|---:|---:|
| patetes | No | No |
| birt | No | No |
| birthday | No | Yes |
| we | No | No |
| Koketes | No | No |
| never | Yes | Yes |
| hug | No | Yes |
| her | No | No |
| again | Yes | Yes |
| birth (if image actually says full `birth`) | Yes | Yes |
| week (if image actually says full `week`) | No | Yes |

The bottom line `never hug her again never h...` is not a valid complete mnemonic in either dictionary as transcribed: `her` is absent from both. The top rows likewise are not valid current/BIP39 seed words as shown. Some fragments could be cropped or intentionally misspelled, but correcting them requires a separate rule.

One superficial observation worth retaining: the three top rows contain six visible tokens, and the bottom line contains five full words plus a truncated sixth token. That gives a possible 12-token layout, which is the common 12-word mnemonic length. It is only a layout observation: the words as transcribed do not pass either seed-word list check, and the twelfth token is incomplete.

## 4. What the words could be

Possible roles, kept distinct:
- Primary seed words: not supported by exact dictionary membership as transcribed.
- Seed extension / passphrase: technically possible for modern Electrum-native or imported BIP39 seeds; arbitrary strings need not be in the wordlist. But the main seed is still required, and no passphrase-only derivation can identify the wallet.
- Plaintext candidates for the puzzle's rainbow table: possible in principle, but that is a different role from Electrum seed extension.

The visible words therefore may be relevant to a wallet while still not being mnemonic words. This is the clean distinction missing from a simple 'not in BIP39 => irrelevant' reading.

## 5. WIF fragments are not complete WIFs

Visible fragments are transcribed as `5kB8kLf9:` and `5KJvsf3hS`. Each is only about nine characters; neither can be checksum-validated as a WIF.

Mainnet WIF formats:
- uncompressed: 51 Base58Check characters, normally starts `5`;
- compressed: 52 Base58Check characters, normally starts `K` or `L`.

The target is a native SegWit P2WPKH address with a compressed public key. Thus a fragment beginning with `5` is not the beginning of the target's compressed WIF, although it could be a different example or an interior fragment of a larger string.

Sources:
- https://elementarybitcoin.org/chapters/09-keys-addresses.html
- https://github.com/bitcoin/bitcoin/blob/master/doc/descriptors.md

## 6. Can `Koketes`, `patetes`, or `birthday` lead to `9vw04` through the rainbow table?

Not reproducibly with the information presently available.

A rainbow chain requires a specified hash function H and position-specific reduction functions R1/R2/R3. The diagram in the author's post is the standard educational illustration: the letters H and R label abstract functions; the diagram does not define their algorithms or parameters. A rainbow-table search is not simply 'hash a word and read the five-character result'; the correct sequence of hash and reduction operations must be known.

An educational source with the same three example chains explains that only chain starts/endpoints are stored and that recovery requires applying the reduction functions in reverse positions, then rebuilding a matching chain: https://publications.gc.ca/collections/collection_2015/rddc-drdc/D68-2-27-2014-eng.pdf

A bounded direct-hash control was run on exact/lowercase/uppercase and space-joined/space-removed variants of `patetes`, `birthday`, `Koketes`, the visible row phrases, the bottom phrase, and the visible WIF fragments. Tested MD5, SHA-1, SHA-256, double-SHA-256, HASH160, SHA3-256 and BLAKE2s; checked common five-character hex/Base36/Base58 representations and simple modulus reductions against `9vw04`, `9vw14`, and the 21 five-character grid states. No direct hit occurred.

This is only a negative control for simple direct hash encodings. It does not reject a real rainbow chain using as-yet-unknown R1/R2/R3 functions.

## 7. Demotions / corrections

- `Koketes -> flirt -> patent 5,892,470` is an interesting language association, but not a demonstrated decoding rule. Do not treat it as a finding.
- `patetes -> patent's` and `birthday we -> birthday week` are possible readings, not exact transcription or verified instructions.
- `birthday` belongs to the old Electrum wordlist, not the current English Electrum/BIP39 wordlist. This may be a clue toward legacy material, but the other words still fail exact membership checks.
- The old Electrum mnemonic and the modern custom seed extension are incompatible branches unless an additional step explains the transition.
- A passphrase by itself does not yield a wallet; the primary seed and derivation rules are also required.

## Conclusion

The most straightforward interpretation that remains open is that some screenshot text is an arbitrary seed extension/passphrase, while the 5K-like fragments are examples or fragments of key serialization and the balances provide a separate numeric clue. But the image does not yet identify which text is seed, which is extension, and which belongs to the rainbow-table plaintext domain.

The next necessary puzzle fact is not another arbitrary hash guess: it is a reproducible identification of H and R1/R2/R3, or an exact primary mnemonic that can be tested with the known target pubkey/address.

No WIF/private key recovered.