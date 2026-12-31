---
id: "FND-360163"
type: "finding"
title: "Wayscript lazy key_data check diverges from bitcoin-dev eager abort"
summary: "bip-wayscript.md L169-170 validates key_data length only when sig is non-empty, letting empty-sig checks on malformed defined keys continue. By contrast, bitcoin-dev EvalChecksigP2MR (src/script/interpreter.cpp L419-420, L435-442) aborts immediately with SCRIPT_ERR_P2MR_PUBKEY_SIZE."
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
task: "TASK-169427"
lease: "LSE-411800"
finding_type: "discrepancy"
claim: "In BitcoinWaystone/bips 411ae094 (bip-wayscript.md, blob bbe36819, L169-170, L195-199), step 1.3 checks key_data byte length only inside `if t is a defined key type and sig is not empty`, so an empty signature on a malformed defined key continues as an unsatisfied check (preserving behavior across soft-fork activation of new key types). By contrast, bitcoin-dev (commit d8b78453, src/script/interpreter.cpp blob 2f398930, L419-420 and L435-442) classifies wrong-size known 0xc2 keys as P2MRKeyType::MALFORMED and aborts with SCRIPT_ERR_P2MR_PUBKEY_SIZE regardless of whether sig is empty."
targets:
  - "SPC-waystone-pr1-key-types"
claimed_severity: "low"
severity_argument: "policy/severity.yaml severity-4, row low: direct consensus discrepancy between the Wayscript draft specification and the earlier bitcoin-dev prototype on malformed defined-type keys with empty signatures; honest scripts never commit malformed public keys, so practical exposure is confined to edge cases and soft-fork activation transitions."
assumptions:
  - "Static inspection of pinned bip-wayscript.md and src/script/interpreter.cpp only; nothing upstream was executed."
evidence: "bip-wayscript.md L169-170 gates key_data length checking on `if t is a defined key type and sig is not empty`; empty sig proceeds to L195-199 as unsatisfied. bitcoin-dev src/script/interpreter.cpp L419-420 states explicitly 'a public key of a known type with the wrong size fails the script, whether or not the signature is empty', and L441-442 returns set_error(serror, SCRIPT_ERR_P2MR_PUBKEY_SIZE) on P2MRKeyType::MALFORMED without checking success (!sig.empty())."
finder_confidence: 0.98
prior_art: "Dupcheck returned duplicate: false. Prior accepted finding FND-000969 documented this same eager-abort rule comparing bitcoin-dev against CHECKSIGMUX; this finding records the divergence specifically against BitcoinWaystone bip-wayscript.md L169-170."
pins:
  - pin: "PIN-EXT-ext-waystone-pr1-wayscript"
    path: "bip-wayscript.md"
    blob: "bbe36819e707c2c717e83e26086d982b05427224"
    lines: "169-171"
    symbol: "Step 1.3 lazy key_data length check"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/411ae09456b249a0410ce0a06d2600cd4137f228/bip-wayscript.md#L169-L171"
  - pin: "PIN-R4-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "414-443"
    symbol: "EvalChecksigP2MR eager MALFORMED abort"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L414-L443"
links:
  - type: "about"
    target: "SPC-waystone-pr1-key-types"
    note: "Records consensus divergence between Wayscript lazy key_data length check and bitcoin-dev eager abort."
  - type: "cites"
    target: "FND-000969"
    note: "Earlier finding comparing bitcoin-dev empty-sig malformed-key abort against CHECKSIGMUX; this record compares against Wayscript L169-170."
---

# Wayscript lazy key_data check diverges from bitcoin-dev eager abort

## What the text says
The Wayscript draft validates the byte length of a defined public key's data only when the accompanying signature is non-empty, allowing an empty signature to evaluate as an unsatisfied check and continue. The bitcoin-dev prototype instead classifies any known key type with the wrong length as malformed and aborts unconditionally, whether or not the signature is empty.

## The issue
A witness providing an empty signature for a wrong-length defined key type behaves oppositely on the two rulesets: it continues as an unsatisfied check under Wayscript (useful in threshold branches) but aborts script execution under bitcoin-dev.

## Does it matter
Beyond disagreeing on edge-case consensus validity, eager checking breaks soft-fork forward compatibility for future key types: activating a new key type with an eager length rule can make previously valid empty-signature threshold scripts start failing.

## What would fix it
Align node implementations with Wayscript's lazy check by validating public-key length only inside the non-empty signature branch, keeping empty-signature behavior invariant across future key-type soft forks.

## Words I introduce
- **Eager key-size abort**: rejecting a malformed defined-type public key even when the accompanying signature is empty.

## Detailed evidence
- `bip-wayscript.md` L169-170: `If t is a defined key type and sig is not empty: - If the byte length of key_data does not equal the expected key_data size for t, fail.`
- `src/script/interpreter.cpp` L419-420 and L441-442: aborts with `SCRIPT_ERR_P2MR_PUBKEY_SIZE` on `P2MRKeyType::MALFORMED` without checking `success` (`!sig.empty()`).
- Prior context: `FND-000969` documented the same bitcoin-dev behavior relative to `CHECKSIGMUX`.
