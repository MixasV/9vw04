# 9vw04 — UPD 11: correcting the BINGO clue and the author's rainbow-table replies

**Date:** 2026-12-10  
**Status:** Unsolved. No WIF has been validated against Base58Check and the published public key.

This update corrects overstatements in UPD-9 and UPD-10. It separates what the author actually confirmed from what we inferred.

## 1. The BINGO reply: only the zero mapping is confirmed

The exact question, as supplied by the user, was:

> “0 meaning maybe 1 decimal base58 char, but how 9vw04 appear in the WIF since there isnt lower case in the grid.”

The author replied with a BINGO GIF.

The confirmed point is **the proposed interpretation of the single digit zero as one Base58 character**. In Bitcoin's Base58 alphabet, the zero-valued digit is represented by the character `1`. This is a one-symbol mapping for the zero-value position; it is **not** confirmation that the entire five-character string `9vw04` should be interpreted as a Base36 integer and converted to Base58.

Therefore:
- Retain the proposed `0 → Base58 digit 1` interpretation as author-endorsed.
- Do not claim that the author endorsed `9vw04₃₆ → 2U6u1₅₈`.
- The arithmetic `9VW04₃₆ = 16,604,356 = 2U6u1₅₈` remains mathematically correct, but its relevance to the puzzle is unconfirmed.
- The lowercase `v,w` question remains open. A reduction/encoding step could produce lowercase Base58 characters even if the source grid uses uppercase letters, but BINGO did not specify how.

This corrects the interpretation in UPD-9 and the way it was used in UPD-10.

## 2. The two rainbow-table replies are separate and more important than a generic salt guess

Before the user's direct exchange with the author, another participant asked:

> “Is the rainbow table meant to look up a hash of text extracted from the post, or the Bitcoin address/public-key hash?”

The author replied:

> “Wouldn’t be much of a puzzle if I said so, you got it a few people are so so close”

This is a strong confirmation that the **hash-lookup framing** is close to the intended method. However, the question itself offers two alternatives:
1. a hash of text extracted from the original post; or
2. the Bitcoin address / public-key hash.

The reply does not say which alternative is the target. It also does not prove that both are used. The correct status is: *the target-hash / rainbow-table lookup idea is confirmed as a close direction; the specific target hash is unresolved.*

The second exchange asks whether:
- the author's statement that `0` appears unchanged refers to the final importable WIF or an intermediate representation; and
- the January 2 mask `******9vw04********************9vw04` is position-exact or only an example showing the repeated token.

The author's answer was:

> “Rainbow table my friend 😊”

This is not a yes/no answer to either question. It redirects the solver to the rainbow-table mechanism. It therefore does **not** establish that the mask is a literal positional template, nor that the final Base58Check WIF literally contains the character `0`.

The public timeline shows the hash-lookup question and the author's replies to the same participant:
- https://www.sotwe.com/mouthwash_eth
- https://www.sotwe.com/GemfinderOfX

The current web snapshot exposes the question on the participant's profile and the two answers on the author's profile. The user supplied the exact wording of the separate two-question post.

## 3. Consequences for the WIF contradiction and the mask

Standard Bitcoin Base58 excludes `0`, `O`, `I`, and lowercase `l`. A standard Base58Check WIF therefore cannot literally contain the ASCII digit `0`.

The author separately says the zero is truly zero and that it appears “as is” in the WIF, but later answers a direct question about final versus intermediate representation with “Rainbow table my friend”. The safe reading is not to silently rewrite zero as O, nor to force ASCII `0` into a standard WIF. Instead, preserve zero in the extracted/intermediate material and let the intended chain/lookup procedure explain how it is represented in the final output.

Likewise, January 2's 36-character mask is not proven to be a 52-character positional template. The extra 16 trailing stars in our earlier model were inferred only to reach the length of compressed WIF; the author has not confirmed them. The mask reliably shows the token twice in the example, but exact positions remain unknown.

## 4. Corrected status of the earlier Base36/Base58 construction

The following remains exact arithmetic:

`9VW04` in Base36 = `16,604,356` decimal = `2U6u1` in Base58.

However, no author response quoted above endorses this whole-token conversion. Thus:
- Keep it in the notebook as an optional numerical experiment.
- Do not use it as an established interpretation of BINGO.
- Do not build the main WIF construction around two literal `2U6u1` fragments unless a separate clue justifies it.
- Reclassify the 21-pair Base36→Base58 concatenation and the +54 offset from UPD-9 as exploratory, unconfirmed constructions. They failed WIF compression-marker, checksum, and public-key checks, so they are not near-solutions.

## 5. What the “75% vs 80%” comparison now suggests

The author's estimate that the user's work was about 75% close when solver1998 was about 80% close was given before the latest rainbow-table image. The chronology matters.

The most conservative comparison is:

| Workstream | What was already in hand | Likely gap |
|---|---|---|
| User's early UPD-1/2 line | Mirror extraction, 21 five-character states, 3×7 arrangement, custom alphabet cycle, 52-zero / preceding-letter stream | The final meaning of the extracted states and the target-hash lookup procedure |
| solver1998's public line | Two occurrences of `9vw04`, a sequence search, three possible jump types, and the question whether characters must be removed before jumping | Exact jump rule, case, and zero/Base58 handling |
| Author's reply to the other participant | Hash lookup using either text derived from the post or Bitcoin address/public-key hash was identified as a close framing | Which hash is the target and how the table links it to the extracted sequence |

The five-percentage-point difference cannot be calculated from the public evidence, and we cannot prove that the two solver workstreams differed in exactly this way. But a plausible explanation is that solver1998 had moved further on the **lookup/jump mechanism**, while the user's work had more fully reconstructed the **source layout and mirror-derived data**.

The “Bingo” confirmation belongs to the zero/Base58-symbol idea only. The “you got it” reply belongs to the rainbow-table hash-lookup framing. They are separate confirmations and must not be merged into one Base36 conversion claim.

## 6. Reinterpreting the latest rainbow-table diagram

The Stanford diagram contributes the standard mechanics:
- a target hash can appear at any hash column;
- each column has its own reduction function `R1`, `R2`, or `R3`;
- to test whether a target lies in a chain, run the remaining suffix operations and compare the resulting endpoint;
- after an endpoint match, regenerate the chain from its start to recover the preimage/candidate at the matching position.

This is a better fit to the author's two evasive answers than treating the diagram as a decorative confirmation of 3×7 alone. The 21 mirror states may form the visible chain material, but the missing task is to determine:
1. what hash is being looked up (post-derived text hash or Bitcoin address/public-key hash);
2. which extracted strings are candidates / intermediate states versus H outputs;
3. how the three column-specific reductions are derived from the existing 52-zero stream, 26-letter order, repeated-token clue, and skip/mirror instructions.

The fact that the Stanford slide appears in a lecture that also discusses salts is contextual. No author reply quoted here confirms that `9vw04` is a cryptographic salt. Salt should remain a secondary possibility, not the main interpretation.

## 7. Revised next-step priority

Do not repeat broad Base36 conversion, arbitrary salt-prefix hashing, or direct WIF concatenation. The next comparison should be a two-target audit:

**Branch A — post-text hash**
- Use only text demonstrably extracted from the original post/image under the already established mirror/skip procedure.
- Preserve literal ASCII `0` in the intermediate text.
- Test whether the resulting hash corresponds to any node or target in the three-chain model.

**Branch B — Bitcoin address/public-key hash**
- Use the published HASH160 of the target compressed public key as the candidate lookup target.
- Keep the fact that the public key itself is already known explicit: a rainbow-table preimage of HASH160(public key) is the public key, not automatically the private scalar. A further clue-derived candidate/reduction mapping is required to recover a WIF.
- Check whether the 3×7 chain material can be interpreted as candidate private-key representations or reductions whose hash stage is related to the published witness hash.

For both branches, require the same H/R rules to work consistently across all three chains. Do not select one branch merely because one arbitrary hash happens to resemble a node.

## Conclusion

The new source corrections sharpen the problem:

- BINGO confirms only the single-symbol Base58 representation of the zero (the `1` character), not a whole-token Base36 conversion.
- “You got it” confirms that a rainbow-table hash lookup is close, while leaving the target hash ambiguous between post-derived text and Bitcoin address/public-key hash.
- “Rainbow table my friend” refuses to validate the mask's exact positions or settle final-WIF versus intermediate-zero; it points back to the chain/lookup procedure.
- The 75%/80% comparison most plausibly reflects a gap between recovering the source structure and identifying the final lookup/jump mechanism, but this remains an interpretation.

No WIF has been recovered. All future candidates must pass Base58Check, the compressed marker, the published compressed public key, and the target address.
