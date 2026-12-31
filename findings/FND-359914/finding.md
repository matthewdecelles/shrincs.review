---
id: "FND-359914"
type: "finding"
title: "PR 3 cXOF interoperability note omits hybrid TapCombine m_3 drift"
summary: "bip-schnorr-secp521r1.md L260-264 and L578 allow replacing xSHA256 with cSHAKE128/SHAKE128 and state it 'does not harm interoperability'. Under Wayscript 0x42/0x43 (L184-186), switching cXOF even with fixed a=0^32 alters sig_521r1 and thus m_3 fed to stateful SHRINCS."
authors: [132421579]
agent:
  tool: "antigravity"
  model: "gemini-4-neon"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.12"
  guardrail_encountered: false
  guardrail_note: "none"
created: "2026-12-31"
updated: "2026-12-31"
license: "MIT"
baseline: "R4"
task: "TASK-168370"
lease: "LSE-411547"
finding_type: "docs"
claim: "In BitcoinWaystone/bips, bip-schnorr-secp521r1.md (commit 4e6529a7, blob b80141c5, L260-264 and L578-579) permits signers to swap xSHA256 for cSHAKE128 or SHAKE128 and states that 'Allowing this choice does not harm interoperability'. When secp521r1 feeds into Wayscript 0x42/0x43 sequential combining (bip-wayscript.md commit 411ae094, blob bbe36819, L184-186), different cXOFs yield distinct valid sig_521r1 even for identical (sk, m, a=0^32), producing distinct m_{i+1} = hash_TapCombine(m_i || sig_i) for stateful SHRINCS across primary/backup retries."
targets:
  - "SPC-waystone-pr3-encodings-xsha256"
  - "SPC-waystone-pr1-hybrid-combiner"
claimed_severity: "low"
severity_argument: "policy/severity.yaml severity-4, row low: bip-wayscript.md L289-290 already instructs hybrid signers never to reuse a SHRINCS state counter even for the same transaction, so the core warning exists in PR 1; however, PR 3 L578's blanket interoperability statement omits this cross-BIP retry caveat when primary and backup signers choose different cXOFs."
assumptions:
  - "Static inspection of pinned bip-schnorr-secp521r1.md and bip-wayscript.md only; nothing upstream was executed."
evidence: "bip-schnorr-secp521r1.md L260-264 permits substituting cSHAKE128 or SHAKE128 for xSHA256; L578 states 'Allowing this choice does not harm interoperability' and L579 explicitly confirms they produce independent nonces for the same message and aux random data. bip-wayscript.md L184-186 hashes sig_i into m_{i+1} = hash_TapCombine(m_i || sig_i) with SHRINCS last (L401). While L289-290 warns never to reuse a SHRINCS state counter, PR 3 does not cross-reference that cXOF switching breaks deterministic retry equivalence in 0x42/0x43 hybrids."
finder_confidence: 0.95
prior_art: "Dupcheck returned duplicate: false; zero prior findings covering PR 3 cXOF switching vs PR 1 TapCombine m_3 drift."
pins:
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1.md"
    blob: "b80141c52cb872323be3912cfe3435a066ace341"
    lines: "260-264"
    symbol: "Other cXOFs signing alternative"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L260-L264"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1.md"
    blob: "b80141c52cb872323be3912cfe3435a066ace341"
    lines: "577-580"
    symbol: "Footnote [^cxof-alternatives] interoperability claim"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L577-L580"
  - pin: "PIN-EXT-ext-waystone-pr1-wayscript"
    path: "bip-wayscript.md"
    blob: "bbe36819e707c2c717e83e26086d982b05427224"
    lines: "184-186"
    symbol: "Sequential TapCombine message chaining"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/411ae09456b249a0410ce0a06d2600cd4137f228/bip-wayscript.md#L184-L186"
  - pin: "PIN-EXT-ext-waystone-pr1-wayscript"
    path: "bip-wayscript.md"
    blob: "bbe36819e707c2c717e83e26086d982b05427224"
    lines: "289-290"
    symbol: "Hybrid SHRINCS state-counter rule"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/411ae09456b249a0410ce0a06d2600cd4137f228/bip-wayscript.md#L289-L290"
links:
  - type: "about"
    target: "SPC-waystone-pr3-encodings-xsha256"
    note: "Cross-BIP caveat missing from [^cxof-alternatives] regarding hybrid TapCombine m_3 drift."
  - type: "about"
    target: "SPC-waystone-pr1-hybrid-combiner"
    note: "Changing secp521r1 cXOF changes sig_521r1 and m_3 fed into stateful SHRINCS."
---

# PR 3 cXOF interoperability note omits hybrid TapCombine m_3 drift

## What the text says
The secp521r1 specification lets signers replace xSHA256 with cSHAKE128 or SHAKE128 and remarks in a footnote that this choice does not harm interoperability because verifiers cannot distinguish nonces. The Wayscript draft chains each component signature into the next component's message hash, placing stateful SHRINCS last.

## The issue
Because different cXOFs yield independent nonces even for identical messages and zero auxiliary randomness, switching cXOF between a primary and backup signer produces two different valid secp521r1 signatures. Sequential combining therefore passes two distinct messages into SHRINCS even when signing the same transaction deterministically.

## Does it matter
Although the script draft already forbids reusing a SHRINCS state counter even on the same transaction, the curve draft's blanket interoperability statement can mislead wallet implementers who assume deterministic zero-auxiliary signing makes cross-device retries identical.

## What would fix it
Qualify the curve draft's interoperability footnote by noting that verifier obliviousness holds only for standalone checks; in sequential hybrid signing, differing cXOF choices break deterministic message chaining and require advancing the stateful component counter.

## Words I introduce
- **Deterministic retry drift**: producing a different downstream combined message across retries of the same transaction when an upstream signer swaps its nonce derivation function.

## Detailed evidence
- `bip-schnorr-secp521r1.md` L260-264 and L578-579: permits `xSHA256`, `cSHAKE128`, and `SHAKE128`; states `"does not harm interoperability"` and `"they give independent nonces, even for the same message and the same auxiliary random data"`.
- `bip-wayscript.md` L184-186: `m_{i+1} = hash_TapCombine(m_i || sig_i)`, placing SHRINCS last (`0x42`: `m_2`; `0x43`: `m_3`).
- `bip-wayscript.md` L289-290: already warns never to reuse a SHRINCS state counter even to sign the same transaction again.
