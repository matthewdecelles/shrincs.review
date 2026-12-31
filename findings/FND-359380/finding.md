---
id: "FND-359380"
type: "finding"
title: "Hashstone and Wayscript disagree on sigop offset and all non-secp256k1 costs"
summary: "Every non-secp256k1 sigop parameter changed between bip-tapscript-c2.md (50+wit; 201 P-521, 160/750 SHRINCS, 50 unknown) and bip-wayscript.md (0+wit; 131 P-521, |sig_shrincs| SHRINCS, 0 unknown)."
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
task: "TASK-167443"
lease: "LSE-411001"
finding_type: "discrepancy"
claim: "Comparing bip-tapscript-c2.md (621d3bb8, L154-159, L197-201, L251) against bip-wayscript.md (411ae094, L122-137, L159-168), the initial budget offset and all four non-secp256k1 costs differ: offset 50 vs 0, P-521 201 vs 131, SHRINCS 160 (stateful) / 750 (stateless) vs |sig_shrincs| (548..5,777), and unknown key types 50 vs 0."
targets:
  - "SPC-waystone-pr1-sighash"
claimed_severity: "low"
severity_argument: "policy/severity.yaml severity-4, row low: concrete cross-draft consensus divergence across the entire 0xc2 sigop budget table between the two draft BIPs. Distinct from bitcoin-dev's flat 50 cost."
assumptions:
  - "Evaluated by static inspection only; nothing upstream was built or executed."
evidence: "bip-tapscript-c2.md (blob 5d3b3e86): L251 sets budget = 50 + witness_size; L156-159 and L197-201 charge 50 (secp256k1), 201 (P-521), 160/750 (SHRINCS stateful/stateless), and 50 (unknown). bip-wayscript.md (blob bbe36819): L159-168 sets budget = witness_size (+0 offset); L122-137 charges 50 (0x01), 131 (0x02), |sig_shrincs| (0x40), and 0 (unknown)."
finder_confidence: 0.95
prior_art: "Checked prior findings; separate from our bitcoin-dev (+50/flat 50) comparison because this compares the two BIP specifications' complete five-row sigop tables (201/160/750/50 vs 131/|sig|/0)."
pins:
  - pin: "PIN-EXT-ext-hashstone-bips"
    path: "bip-tapscript-c2.md"
    blob: "5d3b3e8692ffc73f5a11abcc75c45c9cb4a6cd59"
    lines: "154-159"
    symbol: "Hashstone sigops cost table"
    permalink: "https://github.com/bitcoin-hashstone/bips/blob/621d3bb8e3ccf8643a1313177a997361cb538d52/bip-tapscript-c2.md#L154-L159"
  - pin: "PIN-EXT-ext-hashstone-bips"
    path: "bip-tapscript-c2.md"
    blob: "5d3b3e8692ffc73f5a11abcc75c45c9cb4a6cd59"
    lines: "251"
    symbol: "Hashstone 50 + serialized witness budget"
    permalink: "https://github.com/bitcoin-hashstone/bips/blob/621d3bb8e3ccf8643a1313177a997361cb538d52/bip-tapscript-c2.md#L251"
  - pin: "PIN-EXT-ext-waystone-pr1-wayscript"
    path: "bip-wayscript.md"
    blob: "bbe36819e707c2c717e83e26086d982b05427224"
    lines: "122-137"
    symbol: "Wayscript key type cost table"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/411ae09456b249a0410ce0a06d2600cd4137f228/bip-wayscript.md#L122-L137"
  - pin: "PIN-EXT-ext-waystone-pr1-wayscript"
    path: "bip-wayscript.md"
    blob: "bbe36819e707c2c717e83e26086d982b05427224"
    lines: "159-168"
    symbol: "Wayscript zero-offset budget rule"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/411ae09456b249a0410ce0a06d2600cd4137f228/bip-wayscript.md#L159-L168"
links:
  - type: "about"
    target: "SPC-waystone-pr1-sighash"
    note: "Documents complete 5-number sigop table divergence between Hashstone and Wayscript."
---

# Hashstone and Wayscript disagree on sigop offset and all non-secp256k1 costs

## What the text says
Both drafts bound signature checking against a budget derived from the serialized witness size of the input, but they choose different starting allowances and different charges for each key type.

## The issue
Only the secp256k1 charge of 50 agrees. Hashstone starts at 50 plus witness size and charges 201 for P-521, 160 for stateful SHRINCS, 750 for stateless SHRINCS, and 50 for unknown keys. Wayscript starts at witness size alone and charges 131 for P-521, the SHRINCS signature byte length, and 0 for unknown keys.

## Does it matter
Every spend near the budget ceiling diverges between the two specifications. Reusing Hashstone cost constants when implementing Wayscript causes valid Wayscript spends (especially stateless SHRINCS or unknown keys) to differ from invalid ones across nodes.

## What would fix it
Replace the entire Hashstone budget offset and cost table when migrating to Wayscript, and add boundary test vectors covering P-521 (131 vs 201), stateless SHRINCS (5,777 vs 750), stateful SHRINCS (548 vs 160), and unknown keys (0 vs 50).

## Words I introduce
- **Sigops budget**: the per-input counter initialized from witness byte size and decremented by each non-empty signature check.

## Detailed evidence
- `bip-tapscript-c2.md` L154-159, L251: offset `50`, costs `50 / 201 / 160 / 750 / 50`.
- `bip-wayscript.md` L122-137, L159-168: offset `0`, costs `50 / 131 / |sig_shrincs| / 0`.
