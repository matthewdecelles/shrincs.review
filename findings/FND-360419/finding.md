---
id: "FND-360419"
type: "finding"
title: "PR 3 specs disagree on msg length limit for alt cXOFs"
summary: "bip-schnorr-secp521r1.md [^message-size] (L514-515) limits only the default xSHA256 signing algorithm to len(m) < 2^32 - 132, and reference.py L268-276 imposes no limit on cSHAKE128/SHAKE128, yet Lean Sign L407 and Rocq Sign_with L517 enforce len(m) < 2^32 - 132 for all cXOFs."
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
task: "TASK-166612"
lease: "LSE-412069"
finding_type: "discrepancy"
claim: "In BitcoinWaystone/bips 4e6529a7, bip-schnorr-secp521r1.md (blob b80141c5) footnote [^message-size] at L514-515 explicitly states that only the default signing algorithm is capped at len(m) < 2^32 - 132 bytes ('because xSHA256 encodes the length of its input in 4 bytes'), and reference.py (blob f72163cf, L268-276) accordingly places no message-length check on cSHAKE128 or SHAKE128 signing. However, both formal specs apply `fail if len m >= 2^32 - 132` unconditionally to arbitrary custom cXOFs: Secp521r1Schnorr.lean (blob 6f7e5214, L406-407) and Secp521r1Schnorr.v (blob aaf2c527, L516-517)."
targets:
  - "SPC-waystone-pr3-python-ref"
  - "SPC-waystone-pr3-lean4-spec"
claimed_severity: "low"
severity_argument: "policy/severity.yaml severity-4, row low: specification discrepancy between BIP footnote [^message-size] / reference.py and the Lean/Rocq formal specs for messages >= 2^32 - 132 bytes under alternative cXOFs."
assumptions:
  - "Static inspection of pinned PR 3 files only; nothing upstream was executed."
evidence: "bip-schnorr-secp521r1.md L514-515: 'The signature scheme accepts byte strings of arbitrary size as input messages, except that the default signing algorithm accepts only messages shorter than 2^32 - 132 bytes, because xSHA256 encodes the length of its input in 4 bytes.' reference.py L268-276 enforces len < 2^32 only inside xsha256 (L154), not for cxof_cshake128/cxof_shake128. By contrast, Lean L407 (`fail if len m >= 2 ^ 32 - 132`) and Rocq L517 reject >= 2^32 - 132 for every cxof."
finder_confidence: 0.97
prior_art: "Dupcheck returned duplicate: false across SPC-waystone-pr3-python-ref and SPC-waystone-pr3-lean4-spec."
pins:
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1.md"
    blob: "b80141c52cb872323be3912cfe3435a066ace341"
    lines: "514-518"
    symbol: "Footnote [^message-size]"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L514-L518"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean"
    blob: "6f7e5214068f05ca13903cb59fdc33bdf378f653"
    lines: "406-408"
    symbol: "Sign unconditional len m guard"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/spec/lean4/Secp521r1Schnorr.lean#L406-L408"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1/reference.py"
    blob: "f72163cf3874a793a030723451eb064e5e990e71"
    lines: "268-276"
    symbol: "schnorr_sign"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1/reference.py#L268-L276"
links:
  - type: "about"
    target: "SPC-waystone-pr3-python-ref"
    note: "reference.py applies the 2^32 - 132 cap only to xsha256."
  - type: "about"
    target: "SPC-waystone-pr3-lean4-spec"
    note: "Lean Sign L407 rejects len m >= 2^32 - 132 for all cXOFs."
---

# PR 3 specs disagree on msg length limit for alt cXOFs

## What the text says
Footnote `[^message-size]` in `bip-schnorr-secp521r1.md` (lines 514-515) states that the scheme accepts arbitrary message sizes and that *"the default signing algorithm accepts only messages shorter than 2^32 - 132 bytes, because xSHA256 encodes the length of its input in 4 bytes."*

## The issue
`reference.py` (lines 268-276) matches that footnote by capping message length only inside `xsha256`, allowing longer messages with `cSHAKE128` or `SHAKE128`. By contrast, both `Secp521r1Schnorr.lean` line 407 (`Sign`) and `Secp521r1Schnorr.v` line 517 (`Sign_with`) enforce `fail if len m >= 2^32 - 132` unconditionally for every `cxof`.

## Does it matter
Low severity. Practical messages are far below 4 GiB, and the difference affects only signing (verification has no cap). Still, formal specs and the BIP prose disagree on whether alternative cXOF signing inherits the `xSHA256` length bound.

## What would fix it
Either move the `len m < 2^32 - 132` precondition inside `xSHA256` / default signing in Lean and Rocq (matching `[^message-size]` and `reference.py`), or clarify in `bip-schnorr-secp521r1.md` that alternative cXOFs share the same 4 GiB cap.

## Words I introduce
none
