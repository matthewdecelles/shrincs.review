---
id: "FND-359849"
type: "finding"
title: "Wayscript unifies 0x01..0x43 in 0xc2 vs bitcoin-dev 0xc2/0xc4 split"
summary: "bip-wayscript.md L122-135 unifies all 7 ECC, P-521, SHRINCS, and hybrid key types (bitmask 0x01..0x43) inside one 0xc2 leaf, whereas bitcoin-dev interpreter.cpp L2278-2288 splits PQC (0xc2) from ECC (0xc4, 66B/98B) behind SCRIPT_VERIFY_P2MR_ECC_DISABLED."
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
task: "TASK-169404"
lease: "LSE-411480"
finding_type: "discrepancy"
claim: "In BitcoinWaystone/bips 411ae094, bip-wayscript.md (blob bbe36819, L122-135) places all 7 defined key types (bitmask combinations of 0x01 secp256k1, 0x02 secp521r1, 0x40 SHRINCS) inside a single 0xc2 leaf version. By contrast, bitcoin-dev (commit d8b78453, src/script/interpreter.cpp blob 2f398930, L2278-2288) splits P2MR execution across two separate leaf versions: 0xc2 (P2MR_LEAF_PQC) and 0xc4 (P2MR_LEAF_ECC, gated by SCRIPT_VERIFY_P2MR_ECC_DISABLED). Cross-version scripts and deactivation mechanics are therefore completely incompatible."
targets:
  - "SPC-waystone-pr1-key-types"
claimed_severity: "low"
severity_argument: "policy/severity.yaml severity-4, row low: intentional architectural divergence between the Wayscript draft proposal and the earlier bitcoin-dev prototype, with no defect inside either design individually. Documenting it prevents conflating 0xc4 ECC-kill-switch assumptions with Wayscript 0xc2 leaves."
assumptions:
  - "Static inspection of pinned bip-wayscript.md and bitcoin-dev interpreter.cpp only; nothing upstream was executed."
evidence: "bip-wayscript.md L122-135 defines bitmasks 0x01 (secp256k1, 32B/64B), 0x02 (secp521r1, 66B/131B), and 0x40 (SHRINCS, 48B/variable), allowing all 7 non-zero subsets (0x01..0x43) inside leaf version 0xc2. bitcoin-dev src/script/interpreter.cpp L2278-2288 dispatches P2MR_LEAF_PQC (0xc2) separately from P2MR_LEAF_ECC (0xc4), rejecting 0xc4 when SCRIPT_VERIFY_P2MR_ECC_DISABLED is set."
finder_confidence: 0.96
prior_art: "Searched findings/ for SPC-waystone-pr1-key-types; zero merged findings."
pins:
  - pin: "PIN-EXT-ext-waystone-pr1-wayscript"
    path: "bip-wayscript.md"
    blob: "bbe36819e707c2c717e83e26086d982b05427224"
    lines: "122-135"
    symbol: "Unified 0xc2 key-type bitmask table"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/411ae09456b249a0410ce0a06d2600cd4137f228/bip-wayscript.md#L122-L135"
  - pin: "PIN-R4-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "2278-2288"
    symbol: "VerifyWitnessProgram 0xc2/0xc4 leaf split"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L2278-L2288"
links:
  - type: "about"
    target: "SPC-waystone-pr1-key-types"
    note: "Records architectural divergence between unified 0xc2 Wayscript leaves and bitcoin-dev 0xc2/0xc4 split."
---

# Wayscript unifies 0x01..0x43 in 0xc2 vs bitcoin-dev 0xc2/0xc4 split

## What the text says
The Wayscript draft defines three bitmask flags (0x01, 0x02, and 0x40) representing secp256k1, secp521r1, and SHRINCS, and permits all seven non-empty combinations inside a single leaf version, 0xc2. The bitcoin-dev implementation dispatches leaf version 0xc2 for post-quantum scripts and a separate leaf version 0xc4 for elliptic-curve scripts, guarded by a dedicated ECC-disable flag.

## The issue
A single unified leaf cannot be deactivated as a whole to kill elliptic-curve keys without breaking post-quantum keys in the same leaf. Conversely, a split-leaf node rejects 0xc4 leaves under the ECC-disable flag and cannot express mixed threshold checks combining standalone ECC and post-quantum keys within one leaf script.

## Does it matter
Implementers porting test vectors, descriptors, or emergency ECC deactivation logic between bitcoin-dev and Wayscript will disagree on leaf versions, script semantics, and which scripts remain valid after disabling elliptic-curve signatures.

## What would fix it
Document the mapping and deactivation tradeoff explicitly in the Wayscript migration notes: Wayscript requires deactivating non-0x40 key-type masks (0x01, 0x02, 0x03) inside 0xc2 rather than disabling a separate 0xc4 leaf version.

## Words I introduce
- **Split-leaf dispatch**: separating post-quantum and elliptic-curve signature scripts across distinct P2MR leaf versions (0xc2 and 0xc4).

## Detailed evidence
- `bip-wayscript.md` L122-135: bitmasks `0x01` (secp256k1), `0x02` (secp521r1), `0x40` (SHRINCS); all 7 non-zero subsets live under leaf version `0xc2`.
- `src/script/interpreter.cpp` L2278-2288: `P2MR_LEAF_PQC` (`0xc2`) runs `SigVersion::P2MR_PQC`, while `P2MR_LEAF_ECC` (`0xc4`) checks `SCRIPT_VERIFY_P2MR_ECC_DISABLED` and fails with `SCRIPT_ERR_P2MR_ECC_DISABLED`.
