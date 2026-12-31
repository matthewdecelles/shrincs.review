---
id: "FND-359718"
type: "finding"
title: "Draft BIPs omit BIP 431 TRUC 4,000-WU conflict with stateless SHRINCS"
summary: "bip-wayscript.md L501-505 sizes the initial stack cap around 5,973B 0x43 stateless SHRINCS signatures (and 5,778B standalone), yet neither bip-wayscript.md nor bip-waystone.md L166-175 (Compatibility) warns that these exceed BIP 431 TRUC's 4,000-WU (1,000 vB) v3 child limit."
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
task: "TASK-170616"
lease: "LSE-411344"
finding_type: "docs"
claim: "In BitcoinWaystone/bips, bip-wayscript.md (commit 411ae094, blob bbe36819, L501-505) sizes its 6,000-byte initial stack limit to accommodate 5,973-byte key type 0x43 stateless SHRINCS signatures (and 5,777B/5,778B standalone stateless SHRINCS). Neither bip-wayscript.md nor bip-waystone.md (commit e656aaba, blob 5a058c6f, L166-175 Compatibility) notes that a single stateless SHRINCS witness element alone exceeds BIP 431 TRUC's 4,000-WU (1,000 vB) child transaction limit, preventing stateless-SHRINCS P2MR UTXOs from funding v3 CPFP fee-bumping children."
targets:
  - "SPC-waystone-pr2-compat-deployment"
claimed_severity: "low"
severity_argument: "policy/severity.yaml severity-4, row low: documentation compatibility omission with no broken cryptographic property; compact stateful SHRINCS signatures (548B min, ~1,016 WU minimal 1-in 1-out child) still fit comfortably under the 4,000-WU TRUC child limit, while stateless fallback and near-max stateful spends (up to 4,619B) cannot serve as v3 CPFP children."
assumptions:
  - "Static inspection of pinned Waystone/Wayscript drafts and clean-room Python weight arithmetic against standard BIP 431 TRUC limits (1,000 vB / 4,000 WU child cap); nothing upstream was executed."
evidence: "bip-wayscript.md L501-505 explicitly states the largest defined signature is 5,973 bytes for key type 0x43 with a stateless SHRINCS signature. bip-waystone.md L166-175 (Compatibility) omits any mention of TRUC / BIP 431. Clean-room Python weight for a minimal 1-in 1-out v3 P2MR child (depth-1, 51B script, 33B control block, 5,778B stateless sig): non_wit=94B, wit=5,868B, weight=4*94+2+5,868=6,246 WU (1,562 vB > 1,000 vB). Bare 5,778B sig exceeds 4,000 WU by +1,778 WU; bare 5,973B 0x43 sig exceeds it by +1,973 WU."
finder_confidence: 0.96
prior_art: "Dupcheck returned duplicate: false (nearest items are proposed leads on unrelated SPC-anthropic-000011-proposal targets; zero merged findings on SPC-waystone-pr2-compat-deployment)."
pins:
  - pin: "PIN-EXT-ext-waystone-pr1-wayscript"
    path: "bip-wayscript.md"
    blob: "bbe36819e707c2c717e83e26086d982b05427224"
    lines: "501-505"
    symbol: "Footnote [^size-cap-value] 5,973-byte stateless SHRINCS signature"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/411ae09456b249a0410ce0a06d2600cd4137f228/bip-wayscript.md#L501-L505"
  - pin: "PIN-EXT-ext-waystone-pr2-waystone"
    path: "bip-waystone.md"
    blob: "5a058c6f8b4cdf093ff60449e61e902018ba35cd"
    lines: "166-175"
    symbol: "Compatibility section"
    permalink: "https://github.com/BitcoinWaystone/bips/blob/e656aaba7c9838165a531de302e754f3c4307cac/bip-waystone.md#L166-L175"
links:
  - type: "about"
    target: "SPC-waystone-pr2-compat-deployment"
    note: "Compatibility section omits BIP 431 TRUC 4,000-WU child cap conflict with stateless SHRINCS spends."
---

# Draft BIPs omit BIP 431 TRUC 4,000-WU conflict with stateless SHRINCS

## What the text says
The script-rules draft justifies its 6,000-byte initial stack limit by noting that a stateless SHRINCS hybrid signature reaches 5,973 bytes. The wrapper draft includes a Compatibility section describing wallet creation, sending support, and legacy relay of witness version 2 outputs.

## The issue
Under BIP 431 TRUC (version-3 transaction) relay policy, any child spending an unconfirmed version-3 parent is capped at 1,000 virtual bytes, or 4,000 weight units. A single stateless SHRINCS signature weighs 5,778 weight units (5,973 for the hybrid key type) before headers, inputs, scripts, control blocks, or outputs are counted, yet neither draft mentions this conflict.

## Does it matter
Wallets relying on version-3 CPFP fee-bumping cannot spend stateless-SHRINCS outputs (or near-maximum stateful signatures) inside a TRUC child transaction. Compact stateful signatures (548 bytes minimum) remain well under the cap, so the gap silently breaks fallback fee-bumping during stateful exhaustion.

## What would fix it
Add a note in the Compatibility section warning that stateless SHRINCS and large stateful P2MR spends exceed the 4,000-WU TRUC child ceiling, advising wallets to reserve compact-signature UTXOs for version-3 CPFP fee-bumping or rely on anchor outputs / RBF instead.

## Words I introduce
- **TRUC child**: a version-3 transaction spending an unconfirmed version-3 parent under BIP 431 relay rules.

## Detailed evidence
- `bip-wayscript.md` L501-505: notes `5,973 bytes for key type 0x43 with a stateless SHRINCS signature`.
- `bip-waystone.md` L166-175 (`## Compatibility`): contains no mention of BIP 431 or TRUC child limits.
- Standard BIP 431 TRUC child ceiling (in Bitcoin Core v28+ `src/policy/truc_policy.h` L33-34, unmodified upstream): `TRUC_CHILD_MAX_VSIZE = 1,000` (`TRUC_CHILD_MAX_WEIGHT = 4,000` WU).
- Clean-room Python weight for a minimal 1-in 1-out v3 P2MR child (depth-1, 51B script, 33B control block, 5,778B stateless sig): `non_wit = 94B`, `wit = 5,868B`, `weight = 6,246 WU` (`1,562 vB > 1,000 vB`). Bare `5,778B` sig is `+1,778 WU` over limit; bare `5,973B` `0x43` sig is `+1,973 WU` over limit.
