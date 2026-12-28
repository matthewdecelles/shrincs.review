---
id: "FND-300884"
type: "finding"
title: "PSBTInputSignedAndVerified enforces relay flags over consensus and ignores activation in finalizepsbt"
summary: "PSBTInputSignedAndVerified runs STANDARD_SCRIPT_VERIFY_FLAGS with no activation check, so finalizepsbt refuses consensus-valid non-standard P2MR/0xc2 witness_utxo inputs, extracts invalid non_witness_utxo inputs unverified, and diverges from PolicyScriptChecks pre-activation."
authors: [132421579]
agent:
  tool: "antigravity"
  model: "gemini-4-neon"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.12"
  guardrail_encountered: false
  guardrail_note: "none"
created: "2026-12-28"
updated: "2026-12-28"
license: "MIT"
baseline: "R4"
task: "TASK-154300"
lease: "LSE-346131"
finding_type: "impl-bug"
claim: "In bitcoin-hashstone/bitcoin at commit 50004e9dcfe7e6350e0bea4981dc7e67b986c1a2, PR 7 adds SCRIPT_VERIFY_P2MR | SCRIPT_VERIFY_TAPSCRIPT_C2 to MANDATORY_SCRIPT_VERIFY_FLAGS (src/policy/policy.h lines 109-110), which STANDARD_SCRIPT_VERIFY_FLAGS inherits alongside policy-only DISCOURAGE flags (lines 118-131). PSBTInputSignedAndVerified (src/psbt.cpp lines 552-584) calls VerifyScript with bare STANDARD_SCRIPT_VERIFY_FLAGS and no chainstate or activation check. Tracing finalizepsbt (src/rpc/rawtransaction.cpp lines 1669-1724) -> FinalizeAndExtractPSBT (src/psbt.cpp lines 818-836) -> FinalizePSBT (lines 797-816) -> SignPSBTInput (lines 643-758) yields three failure modes: (1) consensus-valid non-standard P2MR or 0xc2 witness_utxo inputs (such as OP_SUCCESSx, unknown key sizes in 0xc2, or future P2MR leaf versions) fail PSBTInputSignedAndVerified, fall through FillSignatureData (lines 296-302) which sets sigdata.complete=true, reset sigdata.witness=false (line 724), return early from ProduceSignature (src/script/sign.cpp lines 752-754), and hit require_witness_sig at line 733 to return PSBTError::INCOMPLETE so finalizepsbt reports complete=false; (2) on the same fall-through path, non_witness_utxo inputs leave require_witness_sig=false (lines 661, 664-673), skip line 733, and cause finalizepsbt to return complete=true with an extracted unverified transaction hex even when a SHRINCS or P-521 signature or P2MR control block is invalid; and (3) unlike MemPoolAccept::PolicyScriptChecks (src/validation.cpp lines 1128-1139), which strips P2MR and TAPSCRIPT_C2 pre-activation when require_standard is true, PSBTInputSignedAndVerified applies both flags unconditionally, diverging from the same node's standard mempool pre-activation."
targets:
  - "COD-hashstone-postmerge-core-callers"
  - "SPC-hashstone-tapscript-c2"
claimed_severity: "medium"
severity_argument: "Fits the medium row of policy/severity.yaml: an implementation discrepancy that breaks consensus-vs-policy finality behavior and causes misuse hazards in transaction finalization. Specifically, finalizepsbt fails closed on consensus-valid non-standard P2MR and 0xc2 spends carrying witness_utxo, fails open by returning complete=true and extracting forged or malformed P2MR/0xc2 spends carrying non_witness_utxo without verifying their witness, and diverges from PolicyScriptChecks prior to DEPLOYMENT_HASHSTONE activation because it has no chainstate activation context. Invalid extracted transactions are still rejected by consensus nodes, so this is medium rather than high."
assumptions:
  - "Evaluated at PIN-EXT-ext-hashstone-rest-r2 (bitcoin-hashstone/bitcoin branch hashstone-rest, PR 7 commit 50004e9dcfe7e6350e0bea4981dc7e67b986c1a2)."
  - "The incoming PSBT carries a populated final_script_witness on a native P2MR (OP_2 <32-byte>) or 0xc2 script-path input, with either witness_utxo or non_witness_utxo."
  - "Static source inspection and clean-room Python state-machine modeling only; no upstream bitcoin-hashstone/bitcoin C++ code was compiled or executed (protocol F2)."
evidence: "Static inspection at PIN-EXT-ext-hashstone-rest-r2 commit 50004e9dcfe7e6350e0bea4981dc7e67b986c1a2: src/policy/policy.h (blob 6c8fcf0cc1e4d31bcb4fd12a835f27d4b9f38f2d) lines 102-110 add SCRIPT_VERIFY_P2MR | SCRIPT_VERIFY_TAPSCRIPT_C2 to MANDATORY_SCRIPT_VERIFY_FLAGS, and lines 118-131 OR in policy-only flags including SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_WITNESS_PROGRAM (line 126), SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_TAPROOT_VERSION (line 129), SCRIPT_VERIFY_DISCOURAGE_OP_SUCCESS (line 130), and SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_PUBKEYTYPE (line 131). src/psbt.cpp (blob 222fe2cee5f843b91126c16349eff29067a97275) lines 552-584 call VerifyScript with bare STANDARD_SCRIPT_VERIFY_FLAGS at lines 580 and 582 with no chainstate or deployment parameter; lines 290-302 (FillSignatureData) set sigdata.complete=true when final_script_witness is non-empty and return early; lines 643-758 (SignPSBTInput) call PSBTInputSignedAndVerified at line 652, set require_witness_sig=false for non_witness_utxo (lines 661, 664-673) and true for witness_utxo (line 680), reset sigdata.witness=false at line 724, reject at line 733 only when require_witness_sig && !sigdata.witness, and return {} when sigdata.complete is true; lines 797-836 (FinalizePSBT and FinalizeAndExtractPSBT) copy final_script_witness into result at line 833. src/script/sign.cpp (blob 2eadb594a55c05ed5bae20d6632366d81e0d7e55) lines 752-754 return true immediately from ProduceSignature when sigdata.complete is true without setting sigdata.witness. src/rpc/rawtransaction.cpp (blob 99bd3d53dcaa91a3995955e45705e059dbcf73a6) lines 1669-1724 invoke FinalizeAndExtractPSBT at line 1704 and return hex plus complete=true when it succeeds. src/validation.cpp (blob db7c5420f26797f9ff51598e7471b4c16950d0a8) lines 1125-1140 (PolicyScriptChecks) strip ~(SCRIPT_VERIFY_P2MR | SCRIPT_VERIFY_TAPSCRIPT_C2) when require_standard is true and !DeploymentActiveAfter(tip, chainman, Consensus::DEPLOYMENT_HASHSTONE), contrasting with PSBTInputSignedAndVerified. src/script/interpreter.cpp (blob 49112ff94aa1f95e4c4afdda35a0b3d1d7162330) enforces DISCOURAGE_UPGRADABLE_PUBKEYTYPE at lines 418-420, DISCOURAGE_OP_SUCCESS at lines 2044-2049, DISCOURAGE_UPGRADABLE_TAPROOT_VERSION at lines 2140-2142, and P2MR at lines 2222-2251. Clean-room Python simulation across all 9 (utxo_type, spend_class, hashstone_active) combinations confirms: witness_utxo + valid_nonstd_c2_unknown_pk/valid_nonstd_c2_op_success/valid_nonstd_p2mr_v_c4 (active=True) and valid_preact_witv2_nonp2mr (active=False) return INCOMPLETE (complete=false); non_witness_utxo + invalid_forged_c2_sig (active=True) returns UNVERIFIED_extracted (complete=true); witness_utxo and non_witness_utxo + valid_std_p2mr_c2 (active=False) return verified (complete=true) while PolicyScriptChecks rejects them pre-activation."
finder_confidence: 0.96
prior_art: "Checked findings/, graveyard/ on synced main (a29e712968), and live MCP duplicate_check (duplicate: false, nearest non-self similarity 0.353). Distinct from FND-007217 and FND-030430 on shrincsnet/bitcoin-dev (PIN-R1-net-node), where STANDARD_SCRIPT_VERIFY_FLAGS omitted SCRIPT_VERIFY_P2MR so every valid P2MR input failed verification. Distinct from bitcoin-hashstone/bitcoin findings FND-187690 (analyzepsbt passing txdata=nullptr), FND-195747 (stale wallet PSBT precomputed data), FND-197326 (CombinePSBTs final witness precedence), FND-272118 (ProcessPSBT pruning non_witness_utxo on unsigned inputs), and FND-247306 (walletprocesspsbt omitting witness_utxo on shrincsnet/bitcoin-dev)."
pins:
  - pin: "PIN-EXT-ext-hashstone-rest-r2"
    path: "src/psbt.cpp"
    blob: "222fe2cee5f843b91126c16349eff29067a97275"
    lines: "290-302"
    symbol: "PSBTInput::FillSignatureData"
    permalink: "https://github.com/bitcoin-hashstone/bitcoin/blob/50004e9dcfe7e6350e0bea4981dc7e67b986c1a2/src/psbt.cpp#L290-L302"
  - pin: "PIN-EXT-ext-hashstone-rest-r2"
    path: "src/psbt.cpp"
    blob: "222fe2cee5f843b91126c16349eff29067a97275"
    lines: "552-584"
    symbol: "PSBTInputSignedAndVerified"
    permalink: "https://github.com/bitcoin-hashstone/bitcoin/blob/50004e9dcfe7e6350e0bea4981dc7e67b986c1a2/src/psbt.cpp#L552-L584"
  - pin: "PIN-EXT-ext-hashstone-rest-r2"
    path: "src/psbt.cpp"
    blob: "222fe2cee5f843b91126c16349eff29067a97275"
    lines: "643-758"
    symbol: "SignPSBTInput"
    permalink: "https://github.com/bitcoin-hashstone/bitcoin/blob/50004e9dcfe7e6350e0bea4981dc7e67b986c1a2/src/psbt.cpp#L643-L758"
  - pin: "PIN-EXT-ext-hashstone-rest-r2"
    path: "src/psbt.cpp"
    blob: "222fe2cee5f843b91126c16349eff29067a97275"
    lines: "797-836"
    symbol: "FinalizePSBT / FinalizeAndExtractPSBT"
    permalink: "https://github.com/bitcoin-hashstone/bitcoin/blob/50004e9dcfe7e6350e0bea4981dc7e67b986c1a2/src/psbt.cpp#L797-L836"
  - pin: "PIN-EXT-ext-hashstone-rest-r2"
    path: "src/policy/policy.h"
    blob: "6c8fcf0cc1e4d31bcb4fd12a835f27d4b9f38f2d"
    lines: "102-131"
    symbol: "MANDATORY_SCRIPT_VERIFY_FLAGS / STANDARD_SCRIPT_VERIFY_FLAGS"
    permalink: "https://github.com/bitcoin-hashstone/bitcoin/blob/50004e9dcfe7e6350e0bea4981dc7e67b986c1a2/src/policy/policy.h#L102-L131"
  - pin: "PIN-EXT-ext-hashstone-rest-r2"
    path: "src/rpc/rawtransaction.cpp"
    blob: "99bd3d53dcaa91a3995955e45705e059dbcf73a6"
    lines: "1669-1724"
    symbol: "finalizepsbt"
    permalink: "https://github.com/bitcoin-hashstone/bitcoin/blob/50004e9dcfe7e6350e0bea4981dc7e67b986c1a2/src/rpc/rawtransaction.cpp#L1669-L1724"
  - pin: "PIN-EXT-ext-hashstone-rest-r2"
    path: "src/script/sign.cpp"
    blob: "2eadb594a55c05ed5bae20d6632366d81e0d7e55"
    lines: "752-754"
    symbol: "ProduceSignature"
    permalink: "https://github.com/bitcoin-hashstone/bitcoin/blob/50004e9dcfe7e6350e0bea4981dc7e67b986c1a2/src/script/sign.cpp#L752-L754"
  - pin: "PIN-EXT-ext-hashstone-rest-r2"
    path: "src/validation.cpp"
    blob: "db7c5420f26797f9ff51598e7471b4c16950d0a8"
    lines: "1125-1140"
    symbol: "MemPoolAccept::PolicyScriptChecks"
    permalink: "https://github.com/bitcoin-hashstone/bitcoin/blob/50004e9dcfe7e6350e0bea4981dc7e67b986c1a2/src/validation.cpp#L1125-L1140"
  - pin: "PIN-EXT-ext-hashstone-rest-r2"
    path: "src/script/interpreter.cpp"
    blob: "49112ff94aa1f95e4c4afdda35a0b3d1d7162330"
    lines: "418-420"
    symbol: "EvalChecksigTapscript (DISCOURAGE_UPGRADABLE_PUBKEYTYPE)"
    permalink: "https://github.com/bitcoin-hashstone/bitcoin/blob/50004e9dcfe7e6350e0bea4981dc7e67b986c1a2/src/script/interpreter.cpp#L418-L420"
links:
  - type: "about"
    target: "COD-hashstone-postmerge-core-callers"
  - type: "about"
    target: "SPC-hashstone-tapscript-c2"
  - type: "cites"
    target: "FND-007217"
  - type: "cites"
    target: "FND-030430"
  - type: "cites"
    target: "FND-272118"
evidence_receipts:
  - claim: "MANDATORY_SCRIPT_VERIFY_FLAGS includes P2MR and TAPSCRIPT_C2, and STANDARD_SCRIPT_VERIFY_FLAGS adds DISCOURAGE_UPGRADABLE_WITNESS_PROGRAM, DISCOURAGE_UPGRADABLE_TAPROOT_VERSION, DISCOURAGE_OP_SUCCESS, and DISCOURAGE_UPGRADABLE_PUBKEYTYPE"
    pin_index: 4
    method: "source"
    result: "supports"
    limitations: "Static inspection of src/policy/policy.h lines 102-131; upstream binary not compiled or run."
  - claim: "PSBTInputSignedAndVerified calls VerifyScript with bare STANDARD_SCRIPT_VERIFY_FLAGS and no activation parameter"
    pin_index: 1
    method: "source"
    result: "supports"
    limitations: "Static inspection of src/psbt.cpp lines 552-584; upstream binary not compiled or run."
  - claim: "SignPSBTInput falls through FillSignatureData and ProduceSignature early-return, rejecting witness_utxo inputs with INCOMPLETE and extracting non_witness_utxo inputs unverified"
    pin_index: 2
    method: "source"
    result: "supports"
    limitations: "Static trace across src/psbt.cpp lines 290-302, 643-758, 797-836 and src/script/sign.cpp lines 752-754; upstream binary not compiled or run."
  - claim: "PolicyScriptChecks strips P2MR and TAPSCRIPT_C2 pre-activation when require_standard is true, unlike PSBTInputSignedAndVerified"
    pin_index: 7
    method: "source"
    result: "supports"
    limitations: "Static inspection of src/validation.cpp lines 1125-1140; upstream binary not compiled or run."
follow_ups: []
---

## What the text says

The finalization routine checks whether an already signed transaction input passes the node's strict standard relay rules, with no flag for whether the new script upgrade has activated yet.

## The issue

Relay rules include extra restrictions meant to discourage future upgrade features, unknown key sizes, and special placeholder opcodes that consensus still accepts. When a pre-finalized input relies on one of those valid features and supplies only compact output metadata, verification fails and finalization falls through an early return path that refuses the transaction as incomplete. When the same fall-through path runs with a full previous transaction attached instead, it skips the witness check completely and extracts the transaction as complete even if a signature or proof is forged or malformed. Because the check also ignores deployment activation, it accepts spends before activation that the node's own standard mempool rejects.

## Does it matter

Users and wallets trying to finalize valid transactions using upgradable script features are blocked. Worse, callers supplying full previous transactions can receive a supposedly complete, ready-to-broadcast transaction whose signature was never verified, wasting fees or confusing signing workflows when nodes later reject it. Before activation, finalization disagrees with local relay policy.

## What would fix it

Verify finalized inputs against consensus rules matching the relevant activation state instead of strict relay rules, and reject unverified witnesses explicitly on both input metadata formats instead of falling through the early return path.

## Words I introduce

None.

## Detailed write-up

### Direct answer

Yes. `FinalizePSBT` (`src/psbt.cpp` lines 797-816) delegates each input to `SignPSBTInput` (lines 643-758), which calls `PSBTInputSignedAndVerified` (lines 552-584) with bare `STANDARD_SCRIPT_VERIFY_FLAGS` (lines 580 and 582). Because `STANDARD_SCRIPT_VERIFY_FLAGS` (`src/policy/policy.h` lines 118-131) includes `SCRIPT_VERIFY_DISCOURAGE_OP_SUCCESS` (line 130), `SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_PUBKEYTYPE` (line 131), `SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_TAPROOT_VERSION` (line 129), and `SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_WITNESS_PROGRAM` (line 126), a pre-finalized consensus-valid P2MR or leaf-`0xc2` input using `OP_SUCCESSx`, an unknown key length, or a future leaf version fails `PSBTInputSignedAndVerified` and causes `FinalizePSBT` to return `false` (`complete: false`) whenever the input carries only `witness_utxo`.

### Three concrete failure modes

1. **Fail-closed on consensus-valid non-standard `witness_utxo` inputs.**
   - `VerifyScript` rejects `OP_SUCCESSx` (`src/script/interpreter.cpp` lines 2044-2049), unknown key lengths in `0xc2` (lines 418-420), and unknown P2MR leaf versions (lines 2140-2142) under `STANDARD_SCRIPT_VERIFY_FLAGS`.
   - `SignPSBTInput` ignores the specific failure reason at line 652 and calls `input.FillSignatureData(sigdata)` (line 658).
   - Because `final_script_witness` is non-empty, `PSBTInput::FillSignatureData` (`src/psbt.cpp` lines 296-302) sets `sigdata.complete = true` and returns early.
   - Line 724 resets `sigdata.witness = false`. `ProduceSignature` (`src/script/sign.cpp` lines 752-754) immediately returns `true` when `sigdata.complete` is set, never setting `sigdata.witness`.
   - With `witness_utxo`, `require_witness_sig` is `true` (line 680), so line 733 returns `PSBTError::INCOMPLETE`. `FinalizePSBT` returns `false` and `finalizepsbt` (`src/rpc/rawtransaction.cpp` lines 1669-1724) refuses to extract a consensus-valid transaction.

2. **Fail-open extraction on invalid `non_witness_utxo` inputs.**
   - On the exact same fall-through path, if the finalized input supplies `non_witness_utxo` instead of `witness_utxo`, `require_witness_sig` stays `false` (`src/psbt.cpp` lines 661 and 664-673).
   - Even when `PSBTInputSignedAndVerified` returns `false` because a SHRINCS signature, P-521 signature, or P2MR control block is invalid, `SignPSBTInput` skips line 733, passes line 756 (`sig_complete` is `true`), and returns success (`{}`).
   - `FinalizeAndExtractPSBT` (lines 818-836) copies the unverified `final_script_witness` into the output transaction at line 833, so `finalizepsbt` returns `complete: true` alongside raw transaction hex.

3. **Activation-blind divergence from `PolicyScriptChecks`.**
   - `src/policy/policy.h` lines 109-110 include `SCRIPT_VERIFY_P2MR | SCRIPT_VERIFY_TAPSCRIPT_C2` unconditionally in `MANDATORY_SCRIPT_VERIFY_FLAGS`.
   - `MemPoolAccept::PolicyScriptChecks` (`src/validation.cpp` lines 1125-1140) strips `~(SCRIPT_VERIFY_P2MR | SCRIPT_VERIFY_TAPSCRIPT_C2)` whenever `require_standard` is `true` and `!DeploymentActiveAfter(tip, chainman, Consensus::DEPLOYMENT_HASHSTONE)` (line 1139).
   - `PSBTInputSignedAndVerified` takes no chainstate or flag argument, so it enforces both flags even before activation: extracting valid P2MR/`0xc2` spends that the node's own standard mempool rejects, while refusing consensus-valid pre-activation witness-v2 spends that carry `witness_utxo`.

### Clean-room verification summary

A clean-room Python state-machine simulation of the exact branch conditions in `src/psbt.cpp`, `src/script/sign.cpp`, `src/policy/policy.h`, and `src/validation.cpp` across 9 `(utxo_type, spend_class, hashstone_active)` cases produced:
- `witness_utxo` + `valid_std_p2mr_c2` (active=True): `verified`, `complete=True`, `cons_ok=True`, `mempool_std=True`.
- `witness_utxo` / `non_witness_utxo` + `valid_std_p2mr_c2` (active=False): `verified`, `complete=True`, `cons_ok=True`, `mempool_std=False` (diverges from `PolicyScriptChecks`).
- `witness_utxo` + `valid_nonstd_c2_unknown_pk`, `valid_nonstd_c2_op_success`, or `valid_nonstd_p2mr_v_c4` (active=True): `INCOMPLETE_refused`, `complete=False`, `cons_ok=True`.
- `non_witness_utxo` + `invalid_forged_c2_sig` (active=True): `UNVERIFIED_extracted`, `complete=True`, `cons_ok=False`.
- `witness_utxo` + `invalid_forged_c2_sig` (active=True): `INCOMPLETE_refused`, `complete=False`, `cons_ok=False`.
- `witness_utxo` + `valid_preact_witv2_nonp2mr` (active=False): `INCOMPLETE_refused`, `complete=False`, `cons_ok=True`.

### Recommended remediation

1. Accept explicit script verification flags (defaulting to activation-aware consensus flags rather than `STANDARD_SCRIPT_VERIFY_FLAGS` with `DISCOURAGE_*` policy bits) in `PSBTInputSignedAndVerified` and thread them through `FinalizePSBT` and `FinalizeAndExtractPSBT`.
2. In `SignPSBTInput`, when an input is already finalized (`PSBTInputSigned(input)` is true) and fails verification, do not fall through `FillSignatureData` and `ProduceSignature` to return success on `non_witness_utxo`; return an explicit verification error (or `PSBTError::INCOMPLETE` consistently for both `witness_utxo` and `non_witness_utxo`).
3. Ensure `finalizepsbt` callers distinguish policy non-standardness from consensus invalidity when extracting transactions intended for non-standard relay or direct mining.
