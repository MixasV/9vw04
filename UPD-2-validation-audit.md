# 9vw04 — UPD 2: Repository Access and Hypothesis Audit

**Date:** 2026-12-09  
**Status:** Puzzle unsolved. This update records a validation audit; it does not claim a recovered key.

## Repository access

The connected GitHub account can access `MixasV/9vw04` with push permission. The repository is public, its default branch is `main`, and the existing root document is `README.md`.

The existing README already contains the original summary and an appended `UPD 1`. This update is kept in a separate file so the earlier research log is preserved rather than rewritten.

## 1. Re-check of the “52 zeros → preceding letters → Base58 +53” candidate

The proposed 52-letter input was:

```text
YHSOXUHWBPIKFVMSLTJEYXUMPVKIRQUJFZHPIKAVLIXTJAWHIBXT
```

It has 52 characters. Applying the stated transformation exactly — map A=0, …, Z=25, add 53 modulo 58, then encode with the Bitcoin Base58 alphabet — gives:

```text
L3EAKG3JwB461H8E7F5zLKG8BH64DCG51M3B46vH74KF5vJ34wKF
```

Base58 decoding gives 38 bytes, with:

- version byte: `0x80` (the mainnet WIF version);
- 33-byte key payload ending in `0x2f`;
- the required compressed-key marker would be `0x01`, not `0x2f`;
- embedded checksum: `d24b5532`;
- double-SHA256 checksum required for the decoded 34-byte payload: `adca6093`.

Therefore this string is **not a valid compressed WIF**. The correct version byte is a partial-format coincidence, not validation of the proposed rule. The +53 transformation, as currently specified, is rejected as a complete WIF construction.

This does not prove that the 52-zero extraction itself is wrong. It means that the proposed direct alphabet-index-plus-53 mapping does not finish the job.

### Important dependency

The 52-letter sequence depends on the claim that the source matrix contains exactly 52 numeric zeroes and that each is paired with the preceding letter under the correct row/pair transcription. The existing README itself says this count needs to be checked against the original image. Until a character-by-character transcription is independently audited, treat the 52-letter input as provisional.

## 2. Source-of-truth discrepancy in the 21-state extraction

The current README's UPD 1 lists the first state of chain 3 as:

```text
0XQ43
```

A later discussion in the research conversation referred to a correction to:

```text
0XQ48
```

These two values cannot both be correct. This repository update deliberately does **not** silently overwrite the README's value: the original image must be checked at the exact source cell before the correction is accepted. Until then, any Base36, RGB, Base58, or hash results depending on this state are provisional.

The extraction rule itself also needs to be distinguished from proof of the Rainbow Table interpretation. Selecting pair positions 1, 3, 4, 5, and 7 reproduces `9VW04` in row 1, but that is how the rule was selected. The fact that it yields 21 values arranged as 3 × 7 is structurally interesting; it does not independently prove those values are successive chain states.

## 3. Status of the Base36 → HEX/RGB observation

The arithmetic conversion of `9VW04` from Base36 to hexadecimal is valid:

```text
9VW04 (base 36) = 16,604,356 (decimal) = FD5CC4 (hex)
```

Thus `#FD5CC4` is a valid 24-bit RGB representation of that integer.

However, this observation alone is weak evidence for the intended colour mechanism: a five-character Base36 value can often be represented as a 24-bit integer, and the conversion does not demonstrate a match to the original image's measured colour values or colour classes. A meaningful test must compare all extracted values against the actual source pixels and the puzzle's colour categories, using a fixed, documented sampling method.

No RGB-to-Rainbow-Table reduction rule has been established.

## 4. Current hypothesis status

| Hypothesis / observation | Current status |
|---|---|
| The puzzle uses a compressed WIF target | Confirmed by the puzzle's stated format; no key recovered |
| Literal `9vw04` is important | Author's hint makes this important; exact interpretation unresolved |
| 52 zero markers yield 52 preceding letters | Provisional; recount from source image still required |
| Base58 index mapping with +53 directly produces WIF | Rejected as specified: compression marker and checksum fail |
| Three groups of seven extracted states correspond to the diagram | Interesting structural correspondence; not cryptographically validated |
| `0XQ43` versus `0XQ48` | Unresolved source-transcription conflict; check original image |
| Base36 → HEX/RGB is the intended colour mechanism | Arithmetic valid; puzzle relevance unproven |
| Rainbow Table functions H, R1, R2, R3 | Unknown; no reproducible chain recovered |
| Shanks / BSGS gives a reduced search interval | Not established; no justified interval identified |
| “Brian” indicates a Brainwallet | Open interpretation; simple direct tests reported earlier did not match |
| Skip Cipher / repeated jump vector | Candidate observation only; the maximum-jump restriction and intended role remain unconfirmed |

## 5. Next checks — continue existing hypotheses only

1. Recount all numeric zeroes directly from the original image, preserving row, pair, character, and colour coordinates. Keep `O` and `0`, and `I` and `1`, separate.
2. Resolve the `0XQ43` / `0XQ48` discrepancy from the original image before using the 21-state list in further calculations.
3. For the 52-letter hypothesis, test only transformations justified by the existing clues and record full Base58Check validation (version, payload length, compression marker, checksum). Do not accept a matching prefix as success.
4. For the colour hypothesis, compare computed RGB values with sampled source pixels and the documented colour categories. Do not treat “fits in 24 bits” as evidence.
5. For the Rainbow Table hypothesis, require one consistent H/R1/R2/R3 definition to reproduce every proposed transition, not just one state or one chain.
6. Only consider BSGS after a mathematically justified interval or subgroup restriction is derived.

## Conclusion

The +53 Base58 candidate is not a valid compressed WIF. The RGB conversion is mathematically correct but not yet meaningful evidence. The 21-state extraction and 52-zero sequence remain conditional on a fully audited source transcription. No new decoding mechanism is proposed in this update.

**Proof standard:** a candidate is accepted only if it passes Base58Check validation, decodes to a correctly formatted compressed private key, derives the published compressed public key, and reproduces the target Bitcoin address.
