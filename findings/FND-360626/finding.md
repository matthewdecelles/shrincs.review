---
id: "FND-360626"
type: "finding"
title: "bip-schnorr-secp521r1.md retains 4 unresolved TODO markers"
summary: "bip-schnorr-secp521r1.md contains four literal TODO markers (L273-274 on MuSig2/FROST security proofs and L417-418 on x-only citations in footnote [^x-only]), leaving proof-impact guidance for adapted threshold protocols incomplete."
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
task: "TASK-166309"
lease: "LSE-412279"
finding_type: "docs"
claim: "In BitcoinWaystone/bips 4e6529a7, bip-schnorr-secp521r1.md (blob b80141c5) leaves four literal `TODO` markers unresolved: L273-274 in Alternative Signing (security proofs for MuSig2, FROST, and MuSig2* reduction) and L417-418 in footnote `[^x-only]` (citations for x-only format confusion and rewritten FROST security proofs). While the full-point encoding removes conditional key/nonce negation complexity, the BIP prose does not yet finish documenting those citations or adapted-protocol proof obligations."
targets:
  - "SPC-waystone-pr3-sign-verify-batch"
claimed_severity: "low"
severity_argument: "policy/severity.yaml severity-4, row low: incomplete draft documentation and unresolved TODO markers in the secp521r1 Schnorr BIP; does not affect single-signer consensus behavior."
assumptions:
  - "Static inspection of pinned bip-schnorr-secp521r1.md only."
evidence: "bip-schnorr-secp521r1.md L273: 'TODO Update this once we have had a closer look at the security proofs of MuSig2, FROST, and other protocols.'; L274: 'TODO Mention some specific examples...'; L417: 'TODO: more citations'; L418: 'TODO: citation (e.g., a FROST security proof that had to be rewritten to cover x-only keys)'."
finder_confidence: 0.97
prior_art: "Dupcheck returned duplicate: false across SPC-waystone-pr3-sign-verify-batch."
pins:
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1.md"
    blob: "b80141c52cb872323be3912cfe3435a066ace341"
    lines: "272-275"
    symbol: "Alternative Signing TODO markers"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L272-L275"
  - pin: "PIN-EXT-ext-waystone-pr3-secp521r1"
    path: "bip-schnorr-secp521r1.md"
    blob: "b80141c52cb872323be3912cfe3435a066ace341"
    lines: "416-419"
    symbol: "Footnote [^x-only] TODO markers"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/4e6529a7e412a38498730c7822c78ea8332fe367/bip-schnorr-secp521r1.md#L416-L419"
links:
  - type: "about"
    target: "SPC-waystone-pr3-sign-verify-batch"
    note: "Unresolved TODO markers at L273-274 and L417-418 of bip-schnorr-secp521r1.md."
---

# bip-schnorr-secp521r1.md retains 4 unresolved TODO markers

## What the text says
`bip-schnorr-secp521r1.md` includes four literal `TODO` markers: lines 273-274 in Alternative Signing and lines 417-418 in footnote `[^x-only]`.

## The issue
Those markers defer examples and citations explaining how moving from x-only keys to full-point 66-byte encodings affects MuSig2, MuSig2*, and FROST security proofs, leaving implementers of adapted multi-party protocols without complete rationale or references.

## Does it matter
Low severity. Single-signer signing and verification are unaffected. However, multi-party signing protocol authors rely on those citations and proof notes before deploying secp521r1 MuSig2 or FROST.

## What would fix it
Resolve the four `TODO` lines with concrete citations and proof-adaptation guidance before moving the BIP beyond preliminary draft status.

## Words I introduce
none
