# 9vw04 — UPD 58: the historical 75% snapshot, Solver1998's approach, and the colour/O-marker roles

**Date:** 2026-12-11  
**Status:** Historical reconstruction and source-structure audit. No WIF recovered.

## 1. Recovering exactly what was visible at the 75% checkpoint

The Git history lets us identify the early repository state precisely:

- **2026-12-09 17:29:03 UTC:** initial `README.md` commit `9292ee0361e2976214e306dc7c7b308ae1a1d3cd`. It already contains the main research summary and the appended **UPD 1**.
- **2026-12-09 17:37:10 UTC:** commit `7cc0b0feee0604b23fb328a22e4b00da0e9620a3` adds `UPD-2-validation-audit.md`.
- The README blob SHA is `468e37c31c31dda2ed7c756475aeb460e23e2933` both before and after the UPD-2 commit. UPD-2 did not alter the README; it was a separate file.

Therefore the reproducible early checkpoint is the initial README (including UPD 1) plus the separate UPD-2 validation audit. Later files and deductions—UPD-9 onward, N=25 phase testing, M-channel text indexing, grey-O block segmentation and the recent curve model—were not part of that snapshot.

Links:
- [README at the initial commit, including UPD 1](https://github.com/MixasV/9vw04/blob/9292ee0361e2976214e306dc7c7b308ae1a1d3cd/README.md)
- [UPD-2 validation commit](https://github.com/MixasV/9vw04/commit/7cc0b0feee0604b23fb328a22e4b00da0e9620a3)
- [UPD-2 file at that commit](https://github.com/MixasV/9vw04/blob/7cc0b0feee0604b23fb328a22e4b00da0e9620a3/UPD-2-validation-audit.md)

The user's report is that the author saw this early version and rated it about 75%, versus about 80% for Solver1998. The percentages and the explanation are private/qualitative feedback; the public archive does not give a rubric or identify the exact missing operation.

## 2. What our 75% branch actually contained

### 2.1 The five-character mirror extraction

From each 25-pair physical row, use the same pair positions:

- digit from pair 1;
- letter from pair 3;
- letter from pair 4;
- digit from pair 5;
- digit from pair 7.

The selected pair positions are `1,3,4,5,7`; their gaps are `2,1,1,2`, a palindrome. This produces:

```text
Chain 1:
9VW04 0UV32 1TU45 2ST20 6IS15 7GI83 5FG46

Chain 2:
8EF57 2DE63 6CD24 4AC61 6PA43 3NP12 4QN72

Chain 3:
0XQ43 0LX87 1HL58 5KH73 2JK51 1MJ36 6BM17
```

This was a **3×7 set of five-character extracted row states**. At the checkpoint, it was not yet a demonstrated rainbow table: no common H function or R1/R2/R3 transition rule reproduced the rows.

The two-letter labels of the 21 states, in order, are:

```text
VW UV TU ST IS GI FG EF DE CD AC PA NP QN XQ LX HL KH JK MJ BM
```

They are consecutive adjacent pairs in the custom alphabet `TUVWYZROBMJKHLXQNPACDEFGIS`, traversed backwards through that order. This was an exact property of the extraction, but does not independently prove that the states are successive cryptographic chain values.

The numeric components were separated as:

```text
904 032 145 220 615 783 546
857 263 624 461 643 312 472
043 087 158 573 251 136 617
```

### 2.2 The 52-zero / predecessor-letter route

The early README and UPD-2 also pursued a second object: the letter immediately preceding each of the 52 true numeric-zero cells. The first stored transcription in UPD-2 was provisional and contained a source-order error; it was later corrected in UPD-8/23 to:

```text
YHSOXUHWBPIKFVMSLTJEYXUMPVKIRQUJFZHIKAVLIOXTJAWHIBXT
```

The proposed direct transform A=0…Z=25 followed by +53 modulo 58 produced a 52-character Base58-looking string with a mainnet version byte, but the compression marker and checksum failed. UPD-2 explicitly rejected it as a valid WIF construction. Thus the **52-letter source stream** was retained; the **+53 WIF rule** was not validated.

### 2.3 Other early observations

The early README also recorded:
- the repeated pair fragment `N8P1A9C4D2E7`, at two source positions separated by 286 pairs (=572 characters = 11×52);
- the custom alphabet's 26-pair cycle and a possible completion through five missing adjacent-pair labels;
- whole-token Base36/Base58 conversions of `9VW04`, including `2U6u1), and the corresponding hexadecimal/RGB value;
- a hypothesis that colour classes might identify chains or reductions;
- early Shanks/BSGS, Brian/Brain and hash ideas.

None of these supplied the missing H/R mapping. In particular, the first README did not systematically use the 20 grey O markers as a selector channel.

## 3. What Solver1998 had publicly shown

The available public profile and attached image show a different emphasis:

- His image is a **sparse coordinate map of the full 21×50 grid**, with row labels B01–B21 and the 50 column positions retained. It marks occurrences of `9`, `v/V`, `w/W`, `0`, and `4`, while replacing other cells with dots. It is not a published 3×7 chain table.
- He explicitly asked whether the task was to find the correct jump sequence that makes `9vw04` occur twice.
- He interpreted the three missing `n` letters in the author's misspellings as a possible sign of three jump types. This is his hypothesis, not a confirmed author instruction.
- He asked whether characters must be removed before running the skip/jump.
- He asked how to determine upper/lower case and what decimal symbol replaces the zero.
- He proposed `9vw04wy28` and asked the author whether that sequence was liked. The post is a question, not proof that the author confirmed it.

Public sources:
- [Solver1998's profile and posts](https://www.sotwe.com/solver1998?lang=en)
- [His sparse 21×50 anchor map](https://pbs.twimg.com/media/HYJNsc0acAArUZh.jpg)

The public record therefore supports this comparison: **our early branch reduced the image to 21 candidate states; Solver1998 kept the full grid geometry and tried to reconstruct a repeated-anchor path through it.** There is no public evidence in the inspected posts that he had independently derived our 3×7 five-character table.

## 4. The most plausible explanation for 75% versus 80%

This remains an inference, not something the author explicitly explained.

The likely five-point difference is methodological:

- Our work had a strong **state extraction**: the mirror-like five-character rule, 21 states, a 3×7 layout, a reverse custom-alphabet sequence, and the 52-zero predecessor stream.
- Solver1998's work was focused more directly on the missing **transition/order mechanism**: preserve the entire 21×50 map, find a repeated `9vw04` path, decide whether cells are deleted before subsequent jumps, and resolve case/zero representation.

The author may have regarded the second line as closer to the operational step that turns the source into a key. Our extraction may have identified good candidate states while discarding much of the spatial data needed to determine how one state leads to the next.

That is the most useful reading of the comparison, but we must not claim that `9vw04wy28` was the correct sequence. Solver1998's public posts still show him asking about its interpretation and about letter case. The 80% figure is not a measurable score and does not validate every part of his public theory.

### 4.1. Our later work did converge on a repeated jump path

After the 75% checkpoint, we also searched the full row-major 21×50 stream rather than only the reduced 3×7 states. Under the condition that each transition is no more than one 50-character physical row, the sequence `9→V→W→0→4` appears twice with the same gap vector:

```text
[11, 2, 21, 28]
```

The two starts are 468 characters apart (= 9×52). This is the later UPD-8 observation and is conceptually close to Solver1998's full-grid jump approach. It was not part of the 75% snapshot.

But it is not yet a proven decoding rule: the maximum-gap-50 condition is motivated by row width rather than explicitly stated by the author, and extending the paths to the proposed `9VW04WY28` does not reproduce the same complete jump vector. The direct interpretation of 2/21/28 as three rainbow reductions also remains unproved. Thus we did later recover an interesting repeated path, but it does not retroactively show that the early 75% model had already solved that part.

A key distinction: the three missing `n`s, the three rainbow chains, and the three reduction functions R1/R2/R3 are three different ideas. They may be related, but they cannot be equated until one rule works across every chain.

## 5. How the mirror instruction overlays the early extraction

There are at least three distinct mirror readings; keep them separate.

1. **Palindrome of pair positions:** the selection `1,3,4,5,7` has gaps `2,1,1,2`. This was already in the 75% README and is the cleanest source-local mirror clue.
2. **Reverse custom-alphabet traversal:** the extracted letter-pair labels walk backwards through the custom order. This is an exact property of that selected view, but is shared by other fixed-column phases in the grid and is not by itself a unique phase proof.
3. **Mirror the words in the announcement:** seven words end in `n`; reversing them makes them begin with N. Ordinary A–Z reflection maps N→M, pointing to the blue M channel. This was discovered later (UPD-24), not part of the 75% snapshot. It is a coherent candidate reading, but it is a separate mirror operation from the pair-gap palindrome.

A global reversal of all 20 O-started blocks was a later hypothesis and has been demoted. The author's mirror wording does not, by itself, prove that all lines should be read backwards.

## 6. What we did with O at the 75% checkpoint—and what changed later

At the 75% checkpoint, O was **not** used as a systematic 20-marker channel. UPD 1 noticed that O was one of the special-colour letters and one of the five missing adjacent-pair labels suggested by completing the 26-letter cycle. It did not segment the 525 source pairs at each of the 20 grey O cells or use their attached digits.

That systematic analysis came later:

- The 20 grey O markers occur at flattened pair positions `8,34,60,…,502`, always 26 pairs apart.
- This partitions the 525 pairs without loss into a seven-pair prefix, 19 complete O-started blocks of 26 pairs, and a final 24-pair tail: `7 + 19×26 + 24 = 525`.
- The prefix is `T9 U3 V8 W2 Y0 Z5 R4`; applying the original mirror selector gives `9VW04`.
- Starting from each O, the four special letters appear at fixed offsets in the O-started cycle `OBMJKHLXQNPACDEFGISTUVWYZR`: O=0, M=2, N=9, G=16.
- Their attached digit streams are:
  - O (grey): `10219675314392290314`
  - M (blue): `68731067807659145623`
  - N (lavender): `89348895941534286895`
  - G (blue): `83243758425942567565`

The later caption transcribed in UPD-52 says the grey numbers form a map that identifies which character to take and in what order. The natural test—use each grey digit as a zero-based pair offset from its O anchor—produces the selected-pair stream:

```text
B9 O0 M7 B0 N8 L3 X2 H3 J5 B3 K0 J2 N3 M9 M1 N8 O0 J0 B4 K2
```

The letter channel starts with `BOMB`, but the full stream is not plaintext and the digit channel must be preserved. This O-map was not part of the original 75% solution; it is a later source-driven layer. Its bridge to the early 3×7 chains is not yet proven.

## 7. What the colours suggest—and what they do not prove

The source distinguishes special letters by pair colour: G and M are blue, N is lavender, and O is grey. In the 75% five-character table:
- G marks the last two states of chain 1;
- N marks the last two states of chain 2;
- M marks the last two states of chain 3;
- O is absent from those 21 selected letter-pair labels.

The later O-aligned view restores the digits paired with these special letters. At the relevant terminal intersections:
- G's paired digits are 3 and 7 (O-blocks 4 and 5);
- N's are 5 and 3 (blocks 11 and 12);
- M's are 2 and 3 (blocks 18 and 19).

This is a useful reason to retain G/N/M as chain-specific marker channels, not to discard them as exceptional characters. O is different: it is the grey anchor/delimiter that defines the 26-pair blocks and carries the selector digits.

The later N=25 candidate P/H view adds another cross-check: in the preferred phase-1 3×7 pair table, G3, N0 and M9 lie at the H2 positions of chains 1, 2 and 3 respectively; O2 lies at chain 3 H3. This phase-1 table is a **different extraction** from the earlier 21 five-character states; the two 3×7 views must not be conflated.

In the early chain order G, N, M, the marker colours are therefore blue–lavender–blue: the lavender N is visually centred between the two blue markers. This is a real source pattern and a reasonable reason not to discard N. The text mirror N→M gives a candidate route from the seven N-ending words to the blue M channel. Both are plausible clues, not yet a proven colour-to-function map.

## 8. The four special markers inside the 52-zero extraction

A fresh coordinate audit of the canonical table gives 52 true digit-zero cells. The letters immediately preceding those zeros include exactly four special-colour letters:
- O at positions 4 and 42 of the 52-letter predecessor stream;
- M at positions 15 and 24;
- no G or N among those 52 predecessors.

In the original grid these are the pairs O0 at global pair positions 34 and 424, and M0 at positions 140 and 244. This is an exact cross-view fact; it may matter to the author's zero clue, but no rule yet explains why O/M are selected and G/N are not. Do not turn the four positions into another number pattern without an independently specified operation.

### 8.1. The filtered colour subsequence is itself a mirror palindrome

If we keep only the four special-colour letters in the 52-character predecessor stream, the result is:

```text
O M M O
```

Using zero-based positions in the custom alphabet `TUVWYZROBMJKHLXQNPACDEFGIS`, O=7 and M=9, so the corresponding index sequence is:

```text
7, 9, 9, 7
```

That is also a palindrome. This is a direct intersection of three source operations: select the letters before true zeroes, filter by the explicitly coloured marker identities, and read their order. It may be a more literal mirror clue than some of the later whole-stream reversals.

It still does not determine a key transformation. The important constraint is that this zero-predecessor view selects the O/M pair of marker classes, while G/N are absent. Any proposed use of the colour channels should explain this asymmetry rather than silently treating all four markers as interchangeable.

## 9. Working conclusion

The most defensible reconstruction is:

- **At 75%:** we had the five-character mirror extraction, its 3×7 organisation, reverse custom-alphabet labels, and the tentative 52-zero predecessor stream. We had not yet used the O markers as a map and had not derived the H/R functions.
- **Solver1998:** publicly, he kept the full 21×50 coordinate map and focused on a twofold `9vw04` jump path, three possible jump types, deletion-before-jump, case and zero. No public 3×7 derivation or valid WIF was shown in the posts inspected.
- **Most likely reason for the small gap:** our branch identified candidate states, while his branch pursued the missing path/order operation on the full grid. This matches the author's qualitative comparison, but the exact reason remains unknown.
- **Mirror:** the early symmetric sampling is solid; word reversal/Atbash N→M is a later, coherent clue; reversing all O-blocks is not established.
- **Colours:** retain all four special channels. G/N/M behave as chain markers; O behaves as a grey block anchor/selector. N's different colour may distinguish the middle chain or the source N-marker from its mirrored M destination, but this is not yet a proven R-function assignment.

The next useful task is to join the full-grid jump/selection model to the 3×7 chain states and the O/M/N/G paired-digit channels with one deterministic rule. No additional modulus or arbitrary WIF string should be introduced until that rule is found.

No valid WIF has been recovered.
