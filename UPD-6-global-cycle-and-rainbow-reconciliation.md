# 9vw04 — UPD 6: global 26-pair cycle and rainbow-table reconciliation

**Date:** 2026-12-09  
**Status:** Unsolved. No WIF recovered; no candidate has passed public-key verification. This update revises the structural model without claiming that the rainbow-table mechanics have been reconstructed.

## Executive summary

The grid should be tested as one continuous stream, not only as 21 independent visual rows.

The audited transcription contains 21 × 50 = 1,050 characters = 525 letter/digit pairs. After removing visual line breaks, the letter in every pair follows the same 26-letter cycle:

**TUVWYZROBMJKHLXQNPACDEFGIS**

This produces 20 complete blocks of 26 pairs (52 characters each), followed by five pairs of a 21st block. The 52-character block length matches a compressed WIF length, but the raw blocks are not themselves valid WIFs: they start with T and contain Base58-excluded characters, including I, O and 0.

The first seven pairs before the first grey O are:

**T9 · U3 · V8 · W2 · Y0 · Z5 · R4**

Taking pair positions 1, 3, 4, 5 and 7, symmetrically around position 4, and selecting the relevant character from each pair gives:

**9VW04**

This ties together the initial clue, the mirror hint, the seven-pair run, the first grey O boundary, the 26-pair cycle and the 52-character WIF length. What remains unknown is what the blocks and extracted states mean cryptographically.

## 1. Continuous stream and the 52-character period

Source transcription: [Jeesseldn1/BaHeyDi — grid_chars.txt](https://github.com/Jeesseldn1/BaHeyDi/blob/main/clues/grid_chars.txt). Visual source: [official puzzle image](https://puzzles.agntn.dev/assets/9vw04/puzzle.jpg).

- The image contains 21 visual rows of 50 characters, or 25 pairs per visual row.
- The letter sequence repeats after 26 pairs, not after each visual row.
- Thus the visual line breaks split logical 26-pair units: one logical unit is 52 characters.
- 525 pairs = 20 × 26 pairs + 5 pairs. The visible stream contains 20 complete 52-character units and the first five pairs of unit 21.
- The visible tail is T0 · U3 · V2 · W8 · Y6. Completing a 26-pair unit would require 21 more pairs (42 characters), if the image is cropped and the stream continues. This is possible, not confirmed.

The transcription file uses a zero-like glyph in some letter slots for the grey uppercase O. The original image confirms that O and digit zero are different glyphs; the parsing must preserve that distinction.

The archive notes that the final visual row touches the bottom edge and the image may continue beyond the visible crop. That is consistent with, but does not prove, the partial 21st logical unit.

A compressed mainnet WIF is 52 Base58 characters. This is a meaningful structural match, but not permission to call each 52-character unit a WIF. The raw blocks start with T rather than the usual compressed-WIF prefix K/L, and their alphabet contains I, O and 0, which standard Base58 excludes.

**Working interpretation:** the 26-pair units may be table records, encoded candidates, or intermediate states whose output is later transformed into WIF. They are not literal WIF strings.

## 2. First O and the mirror extraction

The first grey O is pair 8. The seven preceding pairs are:

| Pair position | Pair |
|---:|:---:|
| 1 | T9 |
| 2 | U3 |
| 3 | V8 |
| 4 | W2 |
| 5 | Y0 |
| 6 | Z5 |
| 7 | R4 |
| 8 | O1 — first grey O |

The mirror selection uses pair positions **1, 3, 4, 5, 7**. The selected positions are symmetric around pair 4; positions 2 and 6 are the omitted mirror positions. Reading the selected characters gives **9VW04**.

This concretely fits “Every word is a clue … look in the mirror.” It also links the first row to the author's repeated 9vw04 motif. But the extracted token's role is unknown: target hash, candidate/password, chain identifier, reduction input, or marker. Its role must not be assumed from its five-character length.

Reversing the selected sequence gives the mirror form **40WV9**. It is a useful companion to test, but it is not a second occurrence of literal 9vw04.

## 3. Reassessing the 3×7 extraction

Applying the same five-character mirror mask to all 21 visual rows gives:

    Row 1: 9VW04  0UV32  1TU45  2ST20  6IS15  7GI83  5FG46
    Row 2: 8EF57  2DE63  6CD24  4AC61  6PA43  3NP12  4QN72
    Row 3: 0XQ43  0LX87  1HL58  5KH73  2JK51  1MJ36  6BM17

This matches the shape of the author's rainbow-table drawing: three chains, seven displayed nodes per chain. Keep it as a serious hypothesis.

However, the two-letter portions of the 21 states are 21 consecutive adjacent pairs in the custom alphabet, traversed in reverse order:

**VW, UV, TU, ST, IS, GI, FG, EF, DE, CD, AC, PA, NP, QN, XQ, LX, HL, KH, JK, MJ, BM**

The five remaining adjacent pairs needed to complete the 26-letter cycle are:

**OB, RO, ZR, YZ, WY**

So the 21 states can also be read as one continuous walk around the alphabet cycle, with five further states potentially beyond the visible crop. The 3×7 grouping may be intended, but 21 = 3×7 alone does not prove that the rows are independent chains. We need H/R transitions or another independent delimiter to settle this.

## 4. Special-colour positions and the three jump types

Within each 26-pair cycle, special-colour letters occupy fixed positions:

| Letter | Pair position | Colour |
|---|---:|---|
| O | 8 | grey |
| M | 10 | blue |
| N | 17 | purple/lavender |
| G | 24 | blue |

The gaps around the cycle are:

**O → M = 2; M → N = 7; N → G = 7; G → next O = 10**

There are exactly three distinct distances: **2, 7 and 10**.

This could connect the three deliberately missing “n” letters, solver1998's three-jump theory, the author's fixed-interval skip hint, and the three reduction functions R1/R2/R3 in a rainbow chain. But this remains a hypothesis: these distances have not yet been shown to transform the extracted states into valid hash/reduction transitions. Test them as candidate column-dependent steps before inventing other skip values.

A separate possible reading is that “N” names the 17th position in the custom alphabet. Simple every-17th-character sampling did not yield an obvious plaintext, so do not adopt N=17 without more evidence.

## 5. The repeated segment

The six-pair segment **N8P1A9C4D2E7** appears in logical units 5 and 16, both beginning at pair position 17 of their unit. Their unit numbers differ by 11; their starts in the full stream are pair positions 121 and 407:

**407 − 121 = 286 = 11 × 26**

Across the 20 complete units, this is the only repeated six-pair window. It deserves attention, but it is not yet a proven rainbow-chain collision. In a conventional rainbow chain, two chains meeting at the same column and state should follow the same remaining column-dependent H/R operations and share the rest of the suffix. These units agree for six pairs and then diverge. The repetition may instead be a repeated marker, short shared state, or encoded lookup clue.

The N at the start of the repeated segment also connects it to the purple N marker and to the author's repeated emphasis on N/hint misspellings.

## 6. What “the key is at the end” means in a rainbow table

DeepSeek's useful point is the standard rainbow-table lookup process. A chain alternates hash and reduction operations:

    P0 --H--> h1 --R1--> P1 --H--> h2 --R2--> P2 --H--> h3 --R3--> P3

The table normally stores the chain's start and end values. When a target hash may occur inside a chain, the solver applies the remaining H/R steps to candidate positions and compares the resulting endpoint with stored endpoints. After a match, the chain is regenerated from its start to locate the target preimage.

Therefore, the final node P3 is an **endpoint**, not automatically the private key. The key/password is the value immediately before the matching hash operation, once the correct chain is reconstructed. “The key is at the end” is not a valid general rule for rainbow tables.

Reference: [Eurojust/Europol, Technical box 2 — Rainbow tables in a nutshell](https://www.eurojust.europa.eu/sites/default/files/assets/joint-ep-ej-third-report-of-the-observatory-function-on-encryption-en.pdf), pp. 19–20. The report describes the alternating hash/reduction chain, storing only the first and last elements, and rebuilding a matching chain from its start.

## 7. Direct tests against the new 52-character interpretation

These tests rule out obvious direct encodings, not a more involved table construction.

1. Parsed all 20 full 52-character units as Base36 integers, using both the standard Base36 alphabet and the custom letter order; tested forward and reversed units (80 scalar candidates). None produced the published secp256k1 public key.
2. Hashed each full 52-character unit with SHA-256, double-SHA-256 and SHA3-256, including upper/lower and reversed forms, then tested the resulting scalar against the published public key. No match.
3. Interpreted 9VW04 as a standard/custom Base36 bound for a direct small-interval BSGS search, including mirrored form 40WV9. No match.
4. Earlier simple direct-hash tests on the 21 five-character states also returned no match.

Do not claim that the 52-character units are Base36 private scalars, that 9vw04 itself defines the BSGS interval, or that a direct SHA-256 of a visible token is the key.

## 8. Demote the hex-colour interpretation

Standard Base36 conversion gives:

**9VW04₃₆ = 16,604,356 = 0xFD5CC4**

This can be written as CSS-style colour #FD5CC4, which initially looked tempting because the author later showed a rainbow table with a plate marked #.

But the independent glyph audit reports the grid's pink glyph family at hue 294–298°. #FD5CC4 has hue about 321°. It is not an exact match to the measured pink family. The hex-colour coincidence should therefore be **demoted**; the plate marked # is more directly explained by the author's explicit rainbow-table/hash hint.

Colour audit: [Jeesseldn1/BaHeyDi — glyph_audit.json](https://github.com/Jeesseldn1/BaHeyDi/blob/main/clues/glyph_audit.json).

## 9. Reconciled author hints

| Author hint | Best current connection | Status |
|---|---|---|
| WIF | Required output; 52-character compressed-WIF length matches 26 pairs | Output format confirmed; block interpretation unproven |
| “look in the mirror” | Symmetric pair positions 1,3,4,5,7 produce 9VW04 | Concrete extraction |
| “small thing overlooked” | Letter cycle and pair period may be the overlooked structure | Plausible |
| “Brian” | Likely points to “brain” / brainwallet | Unproven; obvious direct SHA tests failed |
| “hit” / “a imagine” | Three missing N letters | Deliberate typo clue; meaning unproven |
| “Every Nth character” | Fixed skips; possible values 2,7,10 from marker positions | Strong direction, exact operation unknown |
| Rainbow GIF / “I don't like rainbows” / “utility of repeated hints” | Rainbow-table construction and repeated segment | Theme explicitly confirmed |
| Daniel Shanks / Baby-step Giant-step | Search within a justified discrete-log interval | Hint explicit; interval not derived |
| Literal 0, not O | Digit zero is real in the source; Base58 conflict remains unresolved | Author statement confirmed; inconsistent with standard Base58 |
| “Don't take things at face value” | Grid strings likely represent indices/states, not literal WIF characters | Strong warning; exact transform unknown |
| Block 138,725 | Len Sassaman / ASCII / missing-N possibilities | Separate, unconnected lead |

The user's private author reply (“75%” versus solver1998 “80%”) supports preserving the overall direction and looking for one or a few wrong interpretations. It does not validate any particular candidate WIF.

The author's latest public profile also says some solvers are close and repeats “Rainbow table my friend”; a new shortened “good starting place” link is present, but its destination has not been verified. Do not assign meaning to that link until the target is opened and checked.

## 10. Best next experiments

1. **Treat each 26-pair / 52-character unit as a table record, not a finished WIF.** Identify how its 26 labelled cells and 26 digits feed the H/R process. Start with O, M, N, G and the three observed gaps 2, 7 and 10.
2. **Test the 3×7 extraction as three chains only after defining the state encoding.** We need one deterministic H and three column-dependent reductions that reproduce the observed transitions; arbitrary hash functions and arbitrary five-character truncations are not useful.
3. **Resolve the possible bottom crop.** If the stream continues, the next five adjacent-letter states predicted by the cycle are OB, RO, ZR, YZ and WY. Their digits are not inferable from the visible image; an uncropped original or author clarification would matter.
4. **Locate the second occurrence of 9vw04 with the same rule as the first.** Do not assume it is simply a second literal five-character chunk; the first occurrence is produced by a mirror selection across seven pairs.
5. **Use Shanks only after a numeric interval has been derived.** BSGS is an efficient algorithm for a bounded discrete-log problem, not a general way to invert SHA-256 or an unrestricted secp256k1 key.
6. **Keep the Base58 zero contradiction explicit.** A verified WIF must decode and re-encode correctly and derive the published compressed public key and address. A visually plausible string is not enough.

## Current conclusion

The most coherent working model now has two structural layers:

- **Outer layer:** a continuous stream of 26 letter/digit pairs per 52-character unit, with special-colour columns and one repeated six-pair segment.
- **Inner layer:** a mirror-based five-character extraction that yields 21 states, possibly arranged as three seven-node rainbow chains, but also interpretable as 21 consecutive steps around the custom alphabet cycle.

The author's rainbow-table and Shanks hints may describe two different stages: recover or identify a preimage through a bounded H/R construction, then validate the resulting scalar using the secp256k1 public key. That is the best synthesis so far, not yet a demonstrated solution. The next breakthrough must be one deterministic rule that maps the visible grid into the correct chain transitions and ultimately into a WIF that passes checksum, public-key and address validation.


## Addendum: the logical table is 20 × 26 pairs

A further reconstruction clarifies why the physical 21 × 50 image should not be read as 21 independent rows.

Each physical image row contains 25 pairs. The custom letter cycle repeats every 26 pairs. Therefore each logical 26-pair table row crosses one physical line break: the first 25 pairs appear on one image row and the 26th pair begins the next image row.

The visible data can consequently be rearranged as:
- 20 complete logical rows × 26 pair-columns = 520 pairs;
- plus the first five pairs of logical row 21;
- total 525 pairs, matching the original 21 × 25-pair physical transcription.

The 26 letter labels in every logical row are identical and in the same fixed order:
\`TUVWYZROBMJKHLXQNPACDEFGIS\`

Only the digit paired with each label changes by logical row. Thus the image is naturally represented as a **20 × 26 digit matrix with fixed letter headers**, plus a five-cell partial final row. This is a better outer-table model than treating the visual rows as independent units.

The special-colour letters are fixed table columns:
- O = column 8 (grey)
- M = column 10 (blue)
- N = column 17 (purple/lavender)
- G = column 24 (blue)

The gaps between these column markers around the 26-column cycle are still 2, 7, 7 and 10. The marker digits by logical row are:

\`\`\`text
O: 10219675314392290314
M: 68731067807659145623
N: 89348895941534286895
G: 83243758425942567565
\`\`\`

This suggests testing whether the coloured columns identify checkpoints, reductions, or lookup fields in a table. It does **not** yet identify a hash function or a reduction formula.

### Consequence for the 3×7 model

The 3×7 extraction from the 21 physical rows remains reproducible, but it may be a secondary view produced by the way the table is wrapped into 25-pair image rows. Since the logical 26-pair rows cross the line breaks, the physical 3×7 layout is not automatically three independent rainbow chains.

The 20 × 26 logical table should now be treated as the primary data model. The 3×7 interpretation remains an alternative projection that must be justified by actual H/R transitions, not by shape alone.

### Consequence for the “key at the end” idea

If the logical rows are table records, the end of a 26-pair row may be an endpoint or a record boundary—but the fact that the 52-character row length matches WIF length does not prove that the private key is the last 52 characters, nor that each row is a WIF. The rows contain forbidden Base58 characters and start with T. A rainbow-table endpoint would be used to locate/reconstruct a chain; it would not itself be presumed to be the preimage or private key.

### Immediate next tests

1. Preserve each 26-column digit row in the fixed letter-header order and test only clue-derived column selections.
2. First isolate the O/M/N/G columns as four 20-digit streams; compare their roles with the three candidate jump distances 2, 7 and 10.
3. Test the repeated \`N8P1A9C4D2E7\` segment as a same-column repeated marker in logical rows 5 and 16 (column 17 through 22), not as a confirmed chain collision.
4. Only after one deterministic transition rule is found should the table be converted to candidate hash inputs or used in BSGS.

This addendum supersedes any reading of the physical 21 rows as the primary table layout. It does not supersede the extracted 21 five-character states as a useful secondary pattern.

## Addendum: run the mirror mask down the logical table

The seven-pair prefix before column O is not special only in the first logical row. Every complete 26-pair logical row begins with the same seven letter labels:

`T · U · V · W · Y · Z · R`

Applying the same symmetric mask to pair positions 1, 3, 4, 5 and 7 in the first seven columns of **each of the 20 complete logical rows** produces 20 five-character tokens:

```text
01  9VW04
02  4VW67
03  7VW56
04  6VW45
05  1VW83
06  5VW71
07  6VW12
08  0VW38
09  5VW06
10  3VW84
11  8VW56
12  1VW70
13  5VW17
14  3VW64
15  8VW76
16  4VW65
17  1VW73
18  0VW17
19  7VW68
20  8VW56
```

This means the `9VW04` at the head of the puzzle is the first member of a 20-state sequence obtained by one uniform extraction rule. The two central letters `VW` are fixed because they are the labels at columns 3 and 4; the first, fourth and seventh selected cells contribute the three row-dependent digits.

There is exactly one duplicated five-character token in this 20-row list: `8VW56`, at rows 11 and 20. All other tokens occur once. This gives another repeated-state lead, but it does not yet prove an H/R chain collision: the remaining table columns and the intended reduction rules still need to be tested.

This 20-token sequence is a more controlled candidate set for the next rainbow-table experiment than arbitrary five-character chunks. Do not equate any token with a hash or password until the node types are derived independently.