---
id: "FND-360623"
type: "finding"
title: "PR 3 Verify prose omits wrong-length failure behavior"
summary: "bip-schnorr-secp521r1.md L278-288 lists 66B pk and 131B sig as input preconditions without stating whether wrong-length inputs return failure or are undefined. As a result, reference.py L288-291 raises ValueError while Lean and Rocq Verify return false."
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
task: "TASK-166603"
lease: "LSE-412276"
finding_type: "docs"
claim: "In BitcoinWaystone/bips 4e6529a7, bip-schnorr-secp521r1.md (blob b80141c5, L278-288) states `Verify(pk, m, sig)` inputs as 'a 66-byte array' and 'a 131-byte array' without an explicit 'Fail if len(pk) != 66 or len(sig) != 131' algorithm step. This leaves out-of-length behavior unspecified between returning failure (as in Lean Verify L394-396 and Rocq Verify L502-509) and raising an exception (as in reference.py L288-291)."
targets:
  - "SPC-waystone-pr3-python-ref"
  - "SPC-waystone-pr3-sign-verify-batch"
claimed_severity: "low"
severity_argument: "policy/severity.yaml severity-4, row low: under-specified input-length rejection wording in BIP prose matching the implementation split already noted in FND-360513."
assumptions:
  - "Static inspection of pinned PR 3 files only."
evidence: "bip-schnorr-secp521r1.md L280-288 lists length only under Inputs and jumps straight to point_from_bytes(pk) / sig_from_bytes(sig). reference.py L288-291 raises ValueError; Lean L344/L395 and Rocq L452/L504 return false."
finder_confidence: 0.97
prior_art: "Dupcheck returned duplicate: false. Sibling finding FND-360513 covers reference.py raising ValueError; this finding covers the missing normative rule in bip-schnorr-secp521r1.md L278-288."
pins:
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1.md"
    blob: "b80141c52cb872323be3912cfe3435a066ace341"
    lines: "278-289"
    symbol: "Verify algorithm specification"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L278-L289"
links:
  - type: "about"
    target: "SPC-waystone-pr3-python-ref"
    note: "Verify prose leaves wrong-length input behavior implicit."
  - type: "about"
    target: "SPC-waystone-pr3-sign-verify-batch"
    note: "Secondary target on TASK-166603."
---

# PR 3 Verify prose omits wrong-length failure behavior

## What the text says
`bip-schnorr-secp521r1.md` lines 278-288 specify `Verify(pk, m, sig)` with `pk` described under Inputs as a 66-byte array and `sig` as a 131-byte array, then immediately call `point_from_bytes(pk)` and `sig_from_bytes(sig)`.

## The issue
The algorithm body never explicitly states whether non-66-byte `pk` or non-131-byte `sig` must return failure (`false`) or represent undefined/exceptional inputs. Consequently, `reference.py` lines 288-291 raise `ValueError` while Lean and Rocq return `false`.

## Does it matter
Low severity. Valid callers pass 66-byte keys and 131-byte signatures, and invalid lengths are rejected everywhere. Still, stating the rule explicitly prevents incompatible API contracts across implementations.

## What would fix it
Add explicit `Fail if len(pk) != 66` and `Fail if len(sig) != 131` steps (or clarify that callers must validate lengths before calling `Verify`).

## Words I introduce
none
