# GRUSH Mainnet Closure Pack — 2026-03-08

## Executive status

**Current verdict:** deployment and source verification are complete. Operational closure is **not yet complete**.

Reason:
- Public explorer evidence shows all three contracts are verified.
- Token-side public activity exists after handover.
- Registry-side public evidence does not yet show a visible `publishAttestation(...)` execution.
- Gateway-side public evidence does not yet show a visible redemption lifecycle execution.

## Scope

Contracts covered:
- **GRUSHToken** — `0xD7e5B5A9D25879661F7DE92245fE61a6ACB864a5`
- **ReserveRegistry** — `0xf29b88e7e4086D648a6ee68803e9D402302cce54`
- **RedemptionGateway** — `0xeaB372518CAD1C0f030868f03C34E1125ABA4bfF`

## 1) Verification pack

### A. GRUSHToken
Explorer anchors:
- Address page: `https://etherscan.io/address/0xD7e5B5A9D25879661F7DE92245fE61a6ACB864a5`
- Code page: `https://etherscan.io/address/0xD7e5B5A9D25879661F7DE92245fE61a6ACB864a5#code`

Screenshot evidence:
![GRUSHToken code verified](./evidence/01-grushtoken-code-verified.png)

Assessment:
- Contract page shows **Contract Source Code Verified (Exact Match)**.
- Address-page transaction ordering is consistent with role handover followed by token activity.

### B. ReserveRegistry
Explorer anchors:
- Address page: `https://etherscan.io/address/0xf29b88e7e4086D648a6ee68803e9D402302cce54`
- Code page: `https://etherscan.io/address/0xf29b88e7e4086D648a6ee68803e9D402302cce54#code`

Screenshot evidence:
![ReserveRegistry code verified](./evidence/02-reserve-registry-code-verified.png)

Assessment:
- Contract page shows **Contract Source Code Verified (Exact Match)**.
- Public explorer history shows handover activity.
- Public explorer history does **not** yet show a visible `publishAttestation(...)` execution.

### C. RedemptionGateway
Explorer anchors:
- Address page: `https://etherscan.io/address/0xeaB372518CAD1C0f030868f03C34E1125ABA4bfF`
- Code page: `https://etherscan.io/address/0xeaB372518CAD1C0f030868f03C34E1125ABA4bfF#code`

Screenshot evidence:
![RedemptionGateway code verified](./evidence/03-redemption-gateway-code-verified.png)

Assessment:
- Contract page shows **Contract Source Code Verified (Exact Match)**.
- Public explorer history shows handover activity.
- Public explorer history does **not** yet show a visible redemption lifecycle transaction.

## 2) Functional smoke-test pack

### Token-side evidence exists
Public explorer history shows post-handover token activity including multiple `Mint` transactions and a later `Transfer`.

Candidate txs:
- Mint: `0xc69128c67f13da68dcdd289b552681efd6dd640b29cb184f53f1cb95ef4f50a9`
- Mint: `0x919d8d3b8891ee5e0fd9cbe11cc49c11d66109256e52813e9e8d1f7f5c14a126`
- Mint: `0x7adbb6b5b928333f28e41919ce28eeb51503f05c5e8e073bcfa0edb05ba9963e`
- Transfer: `0x671efb2d3726de32d7f7ee796d3d18b72585d1996ec27c93aa408d727dbbcc8c`

Screenshot evidence:
![GRUSHToken transactions](./evidence/04-grushtoken-transactions.png)

Assessment:
- Token address page shows visible `Mint` and `Transfer` rows.
- This is useful smoke evidence, but it is not enough to close the full system.

### Registry-side evidence is missing
Public explorer history for `ReserveRegistry` shows **9 total transactions**, all consistent with deployment and handover pattern such as `Grant Role`, `Set Allowed Signers`, and `Renounce Role`.

Screenshot evidence:
![ReserveRegistry transactions](./evidence/05-reserve-registry-transactions.png)

Assessment:
- No public `publishAttestation(...)` execution is visible in the address transaction list.
- Registry smoke evidence remains incomplete.

### Gateway-side evidence is missing
Public explorer history for `RedemptionGateway` shows **6 total transactions**, all consistent with deployment and handover pattern such as `Grant Role` and `Renounce Role`.

Screenshot evidence:
![RedemptionGateway transactions](./evidence/06-redemption-gateway-transactions.png)

Assessment:
- No public `requestRedemption`, `cancelRedemption`, `rejectRedemption`, or `fulfillRedemption` execution is visible in the address transaction list.
- Gateway smoke evidence remains incomplete.

## 3) Registry attestation receipt pack

### A. Objective
Prove that a real mainnet attestation was published by an authorized path and that the published value is readable after confirmation.

### B. Required evidence
- Small controlled mainnet smoke test only
- Tx hash
- Etherscan tx link
- Receipt status
- Emitted event / log proof
- Readback proof after confirmation

### C. publishAttestation transaction
- Network: Ethereum Mainnet
- Contract: `ReserveRegistry`
- Contract address: `0xf29b88e7e4086D648a6ee68803e9D402302cce54`
- Method: `publishAttestation(...)`
- Tx hash: `<TX_HASH>`
- Etherscan tx link: `https://etherscan.io/tx/<TX_HASH>`
- Submitted by: `<EOA_OR_SAFE_MODULE_ADDRESS>`
- Effective signer / authority: `<SIGNER_ADDRESS_OR_SAFE>`
- Receipt status: `<SUCCESS_OR_FAIL>`
- Block number: `<BLOCK_NUMBER>`
- Timestamp (UTC): `<TIMESTAMP_UTC>`
- Gas used: `<GAS_USED>`
- Notes: `Controlled smoke test on mainnet`

### D. Event / log proof
- Expected emitted event(s): `<EVENT_NAME>`
- Log count observed in receipt: `<LOG_COUNT>`
- Indexed subjects / keys: `<KEY_FIELDS>`
- Decoded event excerpt: `<PASTE_DECODED_EVENT_OR_LOG_SUMMARY>`
- Verification note: `Event/log is present in the confirmed receipt`

### E. Readback proof
- Read method used after publish: `<READ_FUNCTION_NAME>`
- Read call target: `ReserveRegistry`
- Read input key / id: `<KEY_OR_ID>`
- Read result summary: `<SHORT_RESULT>`
- Proof artifact: `<SCREENSHOT_PATH_OR_NOTE>`
- Verification note: `Published attestation is readable after tx confirmation`

### F. Attachments
- Transaction screenshot: `./evidence/07-registry-publish-attestation-tx.png`
- Readback screenshot: `./evidence/08-registry-readback-proof.png`

### G. Acceptance
- Pass / Fail: `<PASS_OR_FAIL>`
- Reason: `<ONE_LINE_REASON>`

## 4) Gateway redemption lifecycle receipt pack

### A. Objective
Prove that the gateway lifecycle works on mainnet with controlled test size and that post-transaction state can be read back correctly.

### B. Required evidence
- Small controlled mainnet smoke test only
- Tx hash per lifecycle step
- Etherscan tx link per lifecycle step
- Receipt status per lifecycle step
- Event / log proof per lifecycle step
- Final state verification after execution

### C. requestRedemption transaction
- Network: Ethereum Mainnet
- Contract: `RedemptionGateway`
- Contract address: `0xeaB372518CAD1C0f030868f03C34E1125ABA4bfF`
- Method: `requestRedemption(...)`
- Tx hash: `<TX_HASH_REQUEST>`
- Etherscan tx link: `https://etherscan.io/tx/<TX_HASH_REQUEST>`
- Caller: `<CALLER_ADDRESS>`
- Test amount: `<SMALL_AMOUNT>`
- Receipt status: `<SUCCESS_OR_FAIL>`
- Block number: `<BLOCK_NUMBER>`
- Timestamp (UTC): `<TIMESTAMP_UTC>`
- Gas used: `<GAS_USED>`
- Request id / redemption id: `<REQUEST_ID_IF_ANY>`
- Event / log proof: `<DECODED_EVENT_OR_LOG_SUMMARY>`

### D. cancelRedemption transaction
- Method: `cancelRedemption(...)`
- Tx hash: `<TX_HASH_CANCEL>`
- Etherscan tx link: `https://etherscan.io/tx/<TX_HASH_CANCEL>`
- Caller: `<CALLER_ADDRESS>`
- Target request id: `<REQUEST_ID>`
- Receipt status: `<SUCCESS_OR_FAIL>`
- Block number: `<BLOCK_NUMBER>`
- Timestamp (UTC): `<TIMESTAMP_UTC>`
- Gas used: `<GAS_USED>`
- Event / log proof: `<DECODED_EVENT_OR_LOG_SUMMARY>`

### E. rejectRedemption transaction
- Method: `rejectRedemption(...)`
- Tx hash: `<TX_HASH_REJECT>`
- Etherscan tx link: `https://etherscan.io/tx/<TX_HASH_REJECT>`
- Caller / operator: `<OPERATOR_OR_SAFE>`
- Target request id: `<REQUEST_ID>`
- Receipt status: `<SUCCESS_OR_FAIL>`
- Block number: `<BLOCK_NUMBER>`
- Timestamp (UTC): `<TIMESTAMP_UTC>`
- Gas used: `<GAS_USED>`
- Event / log proof: `<DECODED_EVENT_OR_LOG_SUMMARY>`

### F. fulfillRedemption transaction
- Method: `fulfillRedemption(...)`
- Tx hash: `<TX_HASH_FULFILL>`
- Etherscan tx link: `https://etherscan.io/tx/<TX_HASH_FULFILL>`
- Caller / operator: `<OPERATOR_OR_SAFE>`
- Target request id: `<REQUEST_ID>`
- Receipt status: `<SUCCESS_OR_FAIL>`
- Block number: `<BLOCK_NUMBER>`
- Timestamp (UTC): `<TIMESTAMP_UTC>`
- Gas used: `<GAS_USED>`
- Event / log proof: `<DECODED_EVENT_OR_LOG_SUMMARY>`

### G. State verification
- Read method(s) used: `<FUNCTION_NAMES>`
- Checked request id(s): `<IDS>`
- Final observed states:
  - request tx state: `<STATE>`
  - cancel tx state: `<STATE>`
  - reject tx state: `<STATE>`
  - fulfill tx state: `<STATE>`
- Verification note: `Lifecycle transitions confirmed by readback`

### H. Attachments
- Request tx screenshot: `./evidence/09-gateway-request-redemption-tx.png`
- Cancel tx screenshot: `./evidence/10-gateway-cancel-redemption-tx.png`
- Reject tx screenshot: `./evidence/11-gateway-reject-redemption-tx.png`
- Fulfill tx screenshot: `./evidence/12-gateway-fulfill-redemption-tx.png`
- Final state screenshot: `./evidence/13-gateway-state-verification.png`

### I. Acceptance
- Pass / Fail: `<PASS_OR_FAIL>`
- Reason: `<ONE_LINE_REASON>`

## 5) Closure blockers

The following items are still open before operational closure can honestly be marked complete:
- Receipt pack for registry attestation flow
- Receipt pack for gateway redemption lifecycle flow
- Final role snapshot with tx hashes and explorer anchors
- Explicit deployer-key retirement record
- Release/tag record tied to the deployed state

## 6) Minimum evidence required to close

Produce these artifacts and append them to this pack:
- One successful registry attestation receipt
- One successful redemption request receipt
- One successful cancel, reject, or fulfill receipt for the gateway path
- One role snapshot table covering final admin and operator assignments
- One deployer retirement note with date, owner, and repository release/tag reference

## 7) Closure decision gate

### Exit criteria
- `ReserveRegistry.publishAttestation(...)` receipt exists and passes
- Published attestation is readable after confirmation
- `requestRedemption(...)` receipt exists and passes
- At least the intended lifecycle path receipt(s) exist and pass
- Final state readback matches expected lifecycle outcome

### Decision
- Closure status: `<READY_OR_NOT_READY>`
- Blocking gaps: `<NONE_OR_LIST>`
- Final note: `Do not mark operational closure complete until receipt pack is filled with real tx evidence`

## 8) Final conclusion

**Mainnet deployment is live and verified. Mainnet closure is not finished.**

The verification story is complete. The operational proof story is not.