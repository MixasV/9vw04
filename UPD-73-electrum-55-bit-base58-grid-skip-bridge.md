# 9vw04 — UPD-73: Electrum balances expose a 55-bit / Base58 / fixed-55 grid bridge

**Date:** 2026-12-12  
**Status:** New cross-view structural candidate. Not a WIF recovery.

## 1. New author post and image

Source post: https://x.com/GemfinderOfX/status/2131631718738383085

Text:

> I still use electrum, anyone else?
>
> I love the old Bitcoin vibes I get from it, almost the same way Bitcoin-core felt.

The attached portrait screenshot is wallet-like and shows a `Balance` column. The twelve visible values, top to bottom, are read as:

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

The exact application is not independently established by the screenshot alone; Electrum is named in the post text. Some nearby labels/address-like fragments are too small or truncated to use as reliable data.

## 2. Exact 55-bit decrement

The difference between every adjacent balance is exactly:

```
0.000055 BTC
```

BIP 176 defines one bit as 100 satoshis, i.e. 0.000001 BTC. Thus the balances expressed as integer bits are:

```
347383, 347328, 347273, 347218, 347163, 347108,
347053, 346998, 346943, 346888, 346833, 346778
```

They form the exact arithmetic progression

```
b_i = 347383 - 55*i,  i = 0,...,11.
```

So the decrement is **55 bits**. This gives a concrete candidate for the author's earlier “Every Nth character” / fixed-interval hint: **N = 55**.

Electrum's source code retains `bits` / `ubtc` as a supported base-unit setting (the legacy config migration maps both to decimal point 2). The screenshot itself does not prove which display unit was selected; converting its BTC figures to bits is a derived reading, not a directly visible label.

## 3. Base58 residues produce a +3 progression

Use the Bitcoin Base58 alphabet, in its standard order:

```
123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz
```

Take each integer-bit amount modulo 58. The zero-based residues are:

```
21, 24, 27, 30, 33, 36, 39, 42, 45, 48, 51, 54
```

Their Base58 symbols are:

```
NRUXadgjnqtw
```

This is exact: because the amounts decrease by 55 and `-55 ≡ +3 (mod 58)`, the Base58 indices advance by +3 each row.

## 4. Bridge to the puzzle's custom 26-letter order

The established puzzle alphabet is:

```
ORDER = TUVWYZROBMJKHLXQNPACDEFGIS
```

Take each Base58 residue modulo 26 and use that as a zero-based index into ORDER. This produces:

```
indices: 21, 24, 1, 4, 7, 10, 13, 16, 19, 22, 25, 2
letters: E  I  U  Y  O  J   L   N   C   F   S   V
```

Therefore the twelve balances map to the ORDER-string:

```
EIUYOJLNCFSV
```

The leading `EI` is currently unexplained. Do not silently drop it; record it as a two-letter prefix whose role is unknown.

## 5. Literal every-55th-character read of the 21×50 grid

Using the canonical 1,050-character source grid in UPD-23, flattened row-major, take the literal 1-based positions:

```
55, 110, 165, ..., 1045
```

The exact 19-character stream is:

```
U4Y6O4J2L9N7C6F7S8V
```

Its letter channel is:

```
UYOJLNCFSV
```

The letter channel's zero-based positions in ORDER are:

```
1, 4, 7, 10, 13, 16, 19, 22, 25, 2
```

This is an exact match to the final ten letters of the balance-derived ORDER sequence:

```
EI + UYOJLNCFSV
     └────────── exact grid letter channel
```

The digit channel of the 19-character skip stream is `464297678`. Retain the full mixed stream and digit channel for future work; no key/role interpretation has been validated for them.

## 6. Why the +3 relation is structurally natural

Two different inputs expose the same step:

- Balance side: `-55 bits ≡ +3 (mod 58)`.
- Grid side: a 55-character stride advances one row and five character columns. Since the stride is odd, every second sampled character is a letter. Between successive sampled letters the displacement is 110 characters = two 50-character rows plus ten characters = five letter-digit pairs. In the source grid's letter rule `ORDER[(pair_column - row) mod 26]`, this changes the ORDER index by `+5 - 2 = +3`.

Thus the +3 arithmetic is not an arbitrary pattern match: it follows from the visible 55-bit decrement, Base58's 58-symbol alphabet, the 55-character skip, and the known grid construction. The starting phase also agrees: the first grid letter is U (ORDER index 1), which is the third balance-derived ORDER letter after the two-symbol prefix EI.

This is a strong structural bridge, but not a proof of the complete intended cipher. The repeated +3 slope on the grid side is already implied by the grid's known letter-generation rule once stride 55 is chosen; the meaningful cross-check is the matching starting index / ten-letter alignment.

## 7. Controls and limitations

### Satoshi-scale control

If instead the BTC values are converted to satoshis (100 times the bit values) before reducing modulo 58, the Base58 string is:

```
DPZju5FRbmw7
```

Its ORDER projection is `HFRNTYXIBAVR`, which does **not** reproduce the grid sample. The 55-bit interpretation is the one that supplies both N=55 and the exact ORDER suffix. This is a useful control, not proof that the author intended the bits denomination.

### Image text fragments

Small fragments that appear to begin `5K...` are not sufficiently legible to treat as complete WIFs. If such a fragment really is uncompressed mainnet WIF, that would conflict with the puzzle's published compressed public key; preserve the discrepancy rather than assuming it is the target key.

### No WIF recovered

The chain above only links the image balances to one grid skip channel. It does not derive all 52 WIF characters, a private scalar, a matching compressed public key, or the target address. The Base58-mod-58 and ORDER-mod-26 operations remain hypotheses until the author or another independent puzzle constraint confirms them.

## References

- Author post: https://x.com/GemfinderOfX/status/2131631718738383085
- BIP 176 (1 bit = 100 satoshis = 0.000001 BTC): https://github.com/bitcoin/bips/blob/master/bip-0176.mediawiki
- Electrum source (legacy unit mapping includes `ubtc` and `bits`): https://github.com/spesmilo/electrum/blob/master/electrum/simple_config.py
- Canonical source grid and O/0-preserving transcription: UPD-23.
