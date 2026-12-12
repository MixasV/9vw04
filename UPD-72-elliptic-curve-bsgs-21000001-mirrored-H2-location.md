# 9vw04 — UPD 72: elliptic-curve Shanks model from 21,000,001, the Base58 seed, and the exact H2 row

**Date:** 2026-12-12  
**Status:** New, reproducible candidate indexing model. It locates the published target HASH160 at one exact source-grid state, and several independent source values land on neighbouring chain-3 hash-stage rows. It does **not** recover H/R or a WIF.

## 1. Inputs and clue-derived parameters

The author posted **21,000,001** on 11 December 2026:

- https://x.com/GemfinderOfX/status/2131194763277942921

The author posted the Bitcoin curve equation \(y^2=x^3+7\) with the caption “Art this is art.” on 10 December:

- https://x.com/GemfinderOfX/status/2131084865080848834

The 9vw04 grid has exactly 21 rows × 50 characters = **1,050** characters. The author has since said that the grid has no accidental mistakes and was designed exactly as shown (researcher-supplied direct quote; exact post permalink still needs archiving).

The repeated 9VW04 route previously found under the explicit ≤50-character-gap model is [11, 2, 21, 28]. The first gap is 11. Using that as the divisor gives:

~~~text
21,000,001 = 11 × 1,909,091
p = 1,909,091
~~~

The quotient is prime, palindrome in decimal, and \(p\equiv2\pmod3\). **The division by 11 is a modelling choice**, motivated by the repeated-path observation; the author has not said to divide by 11.

The BINGO reply supports the single-symbol Base58-zero reading 0 → 1, so the seed candidate is:

~~~text
9vw04 → 9vw14
Base58("9vw14") = 101,054,563
101,054,563 mod 1,909,091 = 1,781,831
~~~

## 2. Why the curve has a particularly useful property over this p

Use the curve shown in the author's image:

\[
E: y^2=x^3+7\pmod p.
\]

Because \(p\equiv2\pmod3\), cubing is a permutation of \(\mathbb F_p\). Thus every chosen \(y\in\mathbb F_p\) gives one and only one \(x\):

\[
x=(y^2-7)^{3^{-1}\bmod(p-1)}\bmod p.
\]

Here:

\[
3^{-1}\bmod(p-1)=1,272,727.
\]

There is also a compact group-order proof. Since \(x\mapsto x^3\) permutes the field, the quadratic-character sum over \(x^3+7\) is the same as the sum over all field elements, hence zero. There are \(p\) affine points and one point at infinity:

\[
\#E(\mathbb F_p)=p+1=1,909,092
=2^2\cdot3\cdot23\cdot6917.
\]

This factorisation contains 3 and 23, both with possible source-grid interpretations. The curve group has a point of full order \(p+1\) in the construction below.

## 3. Construct the base point from the corrected 9vw04 seed

Treat the Base58 value of 9vw14 as the \(y\)-coordinate, reduced modulo p:

\[
y_P=1,781,831.
\]

The unique cube-root lift is:

\[
P=(342,939,\;1,781,831).
\]

The published compressed public key is:

~~~text
039d7ce87733444acfde33960964344d8201d2d92ccdad0f5045e40fdcf963475b
~~~

Its P2WPKH HASH160 is:

~~~text
1d370807509edbc004b999aad16f0665bc071e3f
~~~

Treating this 160-bit value as the \(y\)-coordinate modulo p gives:

\[
y_Q=1,645,736,\qquad
Q=(904,830,\;1,645,736).
\]

Both points lie on the displayed curve. Both have full group order 1,909,092: multiplying by the full order gives the point at infinity, while multiplying by the order divided by any prime factor (2, 3, 23, or 6917) does not.

**Assumption:** using the numerical input as a \(y\)-coordinate is a deterministic lift made possible by \(p\equiv2\pmod3\), but the author has not explicitly specified this encoding.

## 4. Shanks BSGS gives an exact logarithm

Solve the small-curve discrete logarithm:

\[
Q=[k]P.
\]

The exact result is:

\[
k=1,447,261\pmod{1,909,092}.
\]

A direct BSGS over the full group uses:

\[
m=\lceil\sqrt{1,909,092}\rceil=1,382,
\]

with giant index 1,047 and baby index 307:

\[
1,047\times1,382+307=1,447,261.
\]

### Mirror interpretation

The curve-group inverse is the exact reflection:

\[
-Q=(x_Q,-y_Q\bmod p).
\]

This is a mathematically precise candidate for the author's mirror instruction. Its logarithm is:

\[
k_{mirror}=1,909,092-1,447,261=461,831.
\]

The Pohlig–Hellman / BSGS projection to the largest prime subgroup \(q=6,917\) gives:

\[
k_{mirror}\bmod6,917=5,309
=63\times84+17,
\]

where:

\[
m_q=\lceil\sqrt{6,917}\rceil=84.
\]

The coordinates are unusually source-compatible:

- \(63=3\times21\): three chains × 21 grid rows.
- 17 is the **one-based** position of G in the O-started 26-letter cycle OBMJKHLXQNPACDEFGISTUVWYZR.
- \(k_{mirror}\bmod3=2\): third chain (zero-based chain numbering).
- \(k_{mirror}\bmod23=14\): N's A1Z26 position and the value suggested by the author's fixed-interval N hint.

These are exact arithmetic results. Their semantic interpretation is a hypothesis.

## 5. The decisive source-grid lookup: exact five-character H2 state

Reduce the mirrored logarithm modulo the exact grid length:

\[
461,831\bmod1,050=881.
\]

Using zero-based row-major indexing, character index 881 is row 18, column 32 (one-based coordinates).

Applying the already established mirror extraction to source row 18—digit from pair 1, letters from pairs 3 and 4, digits from pairs 5 and 7—gives:

~~~text
5KH73
~~~

This is not merely a two-letter match. It is the exact five-character state at **Chain 3, H2** in the provisional 3×7 layout:

~~~text
Chain 3:
P0  0XQ43
H1  0LX87
P1  1HL58
H2  5KH73   ← target HASH160 maps here
P2  2JK51
H3  1MJ36
P3  6BM17
~~~

Without the mirror (using \(k\) rather than \(-k\)), the same target maps to row 8, state 8EF57 (Chain 2 P0). The mirror instruction therefore selects the exact Chain-3 H2 interpretation rather than the alternative P0 row.

## 6. Cross-check: three different source inputs land on H1, H2, H3 of the same chain

Using the **same p, same curve, same base point P, same unique y-lift, same DLP procedure, same mirror, and same 1,050-character row mapping**, the following values give:

| Input | DLP after mirror | Grid index mod 1,050 | Row/state | Provisional role |
|---|---:|---:|---|---|
| Raw 92,404-sat change amount | 155,127 | 777 | Row 16: 0LX87 | Chain 3 H1 |
| Published target HASH160 | 461,831 | 881 | Row 18: 5KH73 | Chain 3 H2 |
| SHA256d of the entire original post, whitespace removed | 933,394 | 994 | Row 20: 1MJ36 | Chain 3 H3 |

The 92,404-sat change amount is the transaction value the author separately said was sent “for a reason” (see UPD-49/68 for the transaction audit). The full-post hash input preserves the exact announcement text, the Address⬇️ showing proof of funds. 9vw04 line, and the published address; after removing whitespace it is 292 UTF-8 bytes. Its SHA256d is:

~~~text
e2531c28c79aa26dd72de1ac71ec252112263a4ac523a29707d332b45b1ad1ae
~~~

A further input, SHA256d of the original 50-token announcement paragraph with whitespace removed (212 UTF-8 bytes), maps under the same mirrored procedure to row 8, state 8EF57 (Chain 2 P0). Its digest is:

~~~text
9d0114570e1c7659440b00fdee564bbbdfc78b466892e0e95238fbea2b434e8c
~~~

The 2,032,356-sat output in the older 2021 transaction history also maps to row 16, 0LX87; this is a secondary on-chain cross-check, not an independent author instruction.

This pattern is potentially the most useful bridge found so far: three natural puzzle-related inputs land on the three successive hash-stage rows of Chain 3. It does **not** yet show that the three values are generated by one common H function or that these rows form a working rainbow chain.

## 7. What 21,000,001 itself does in this model

Since \(21,000,001=11p\), using it as a \(y\)-input gives \(y=0\). The unique point on the curve with \(y=0\) is:

\[
T=(1,751,520,\;0).
\]

It has order 2, is its own mirror, and its logarithm relative to P is \(n/2=954,546\). Reducing this modulo 1,050 gives index 96, row 2 column 47, whose mirror extraction is 0UV32 (Chain 1 H1).

This is an exact consequence of the candidate construction, but the zero modulo p is automatic because p was defined as 21,000,001/11. Treat the subsequent row-2 match as a cross-check, not independent proof.

## 8. Falsification / remaining gaps

1. **This is not the Bitcoin private scalar.** A separate BSGS test on the actual secp256k1 curve, using the published compressed public key and the full interval \(0\le k<21,000,001\), found no match. The small curve over \(\mathbb F_p\) is a possible indexing device, not the real Bitcoin curve.
2. **The H/R transition remains open.** A bounded test hashed the nine proposed P states in full, lowercase, digits-only, letters-only, and reversed forms, using common hashes (MD5, SHA-1, SHA-256, SHA256d, HASH160, SHA3-256, BLAKE2s) and literal 9vw04/9VW04/9vw14/9VW14 prefixes or suffixes. The best common configuration hit only 4 of 9 expected H states; no single H reproduced all nine transitions.
3. The parameter choices remain hypotheses: divide 21,000,001 by 11; use Base58(9vw14) as the base point's y-coordinate; use HASH160 as the target y-coordinate; apply the group inverse for mirror; reduce the exponent modulo the 1,050-character grid length. Each choice is clue-motivated, but the author has not supplied this formula.
4. The small-curve logarithm and the row-18 hit do not by themselves recover a 52-character WIF.

## Conclusion

The new curve/Shanks construction is a substantially stronger **target-to-grid locator** than the earlier p=1051 or multiplicative p=Base58(9vw14), g=5 sketches. It combines the author's 21,000,001 number, the +7 Bitcoin curve image, BINGO's one-symbol zero representation, the seed 9vw14, the mirror hint, the exact 21×50 grid, the three-chain layout, and the published HASH160. It locates the target at the exact full state 5KH73 (Chain 3 H2), and three natural inputs align with Chain-3 H1/H2/H3 rows.

But the decisive operation is still missing: one clue-derived H and three consistent reductions R1/R2/R3 must reproduce all three chains. No private scalar or valid WIF has been recovered.

## Source and research links

- Author's 21,000,001 post: https://x.com/GemfinderOfX/status/2131194763277942921
- Author's y²=x³+7 image post: https://x.com/GemfinderOfX/status/2131084865080848834
- Author's rainbow-table diagram: https://x.com/GemfinderOfX/status/2130433759522791891
- Stanford CS45 Lecture 14, slide 33 (the exact three-chain example): https://web.stanford.edu/class/cs45/lectures/14-cryptography.pdf#page=33
- Stanford CS45 Lecture 14, slides 32 and 36 (salt definition and rainbow-table implications): https://web.stanford.edu/class/cs45/lectures/14-cryptography.pdf#page=32
- Canonical grid and extraction: UPD-23.
- Prior 21,000,001 multiplicative-group sketch: UPD-45.
- Prior Base58-zero finite-field sketch: UPD-16 and UPD-18.
- Historical 75%/80% and solver1998 comparison: UPD-58.
