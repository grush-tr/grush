# GRUSH Mainnet Deployment Record

## Deployment Summary

- Project: GRUSH
- Network: Ethereum Mainnet
- Deployment status: Completed
- Deployment date: 2026-03-07
- Deployment time (UTC): ~22:41:00
- Deployment operator: Hasan Sezer
- Git commit: `e61076c`
- Git branch: `main`
---

## Final Contract Addresses

### GRUSHToken
- Address: `0xD7e5B5A9D25879661F7DE92245fE61a6ACB864a5`
- Source: `contracts/src/GRUSHToken.sol:GRUSHToken`
- Explorer: `https://etherscan.io/address/0xD7e5B5A9D25879661F7DE92245fE61a6ACB864a5#code`

### ReserveRegistry
- Address: `0xf29b88e7e4086D648a6ee68803e9D402302cce54`
- Source: `contracts/src/ReserveRegistry.sol:ReserveRegistry`
- Explorer: `https://etherscan.io/address/0xf29b88e7e4086D648a6ee68803e9D402302cce54#code`

### RedemptionGateway
- Address: `0xeaB372518CAD1C0f030868f03C34E1125ABA4bfF`
- Source: `contracts/src/RedemptionGateway.sol:RedemptionGateway`
- Explorer: `https://etherscan.io/address/0xeaB372518CAD1C0f030868f03C34E1125ABA4bfF#code`

---

## Operational Addresses

- Deployer: `0x1754d4495E17889b34b8973c2A225e50a9a3431e`
- Multisig / Admin target: `0x1008ef3C4CC9aDd383CaBC9433C0E44B08E4f04D`

### Registry Allowed Signers
1. `0xfbf57dFeF1543248Ceb394a15A0826a4A1E40d89`
2. `0x8ba2F05564AB736A5Fdf2381f3A48fCB6178aF34`

---

## Deployment Sequence

### Step 1 — GRUSHToken
- Deploy tx hash: `0x92d4a4257ecab48b599c7057404423da64afdac159d65306b1e10dc93f87f973`
- Block number: `24608622`
- Receipt status: `1`
- Notes:
  - Deployment succeeded on-chain.
  - Script-side provider parsing issue occurred after broadcast.
  - Address was recovered from receipt and recorded manually into `tools/addresses.json`.

### Step 2 — ReserveRegistry
- Deploy tx hash: `0xe4824a6393f51dd3e3c1a813d79fecc047a28a23801f1bcf2de3ef24ec996633`
- Block number: `24608670`
- Receipt status: `1`
- Notes:
  - Deployment succeeded on-chain.
  - Script-side provider parsing issue occurred after broadcast.
  - Address was recovered from receipt and recorded manually into `tools/addresses.json`.

### Step 3 — RedemptionGateway
- Deploy tx hash: `0x5f03a860265b834f21e3ff8eaa716aa1ace017d4ad319325703e7d99ab339b76`
- Block number: `24608697`
- Receipt status: `1`
- Notes:
  - Deployment succeeded on-chain.
  - Script-side provider parsing issue occurred after broadcast.
  - Address was recovered from receipt and recorded manually into `tools/addresses.json`.

### Step 4 — Post-deploy handover
- Handover status: Completed
- Notes:
  - Roles granted to multisig.
  - Registry signer allowlist enabled.
  - Gateway burner role fixed during handover.
  - Deployer roles renounced.

### Step 5 — Mainnet verification
- Verification status: Completed
- Verified on Etherscan: Yes

---

## Handover Transaction Record

### GRUSHToken role grants
- DEFAULT_ADMIN_ROLE -> multisig: `0x013b6d2d11b41101cfcd4e982c2b7ca520ec1fb6c0ef42703757433f58856d75`
- MINTER_ROLE -> multisig: `0xb570195aeeebe31780baa3a48bef00e7794408ceda71bbf533db096b46c70745`
- BURNER_ROLE -> multisig: `0x0b21b61d84a7326a5cdeb7dd16a386e7365d2632b0673af26bb94838afb97022`
- PAUSER_ROLE -> multisig: `0x1a5bcc20d0bc8454a4c7f6b9d930d17c85778ca595210be41f1ce83cea118e0d`

### GRUSHToken gateway burner fix
- BURNER_ROLE -> gateway: `0x04038afc2e020b5e60dbad8fc7e2b55c290abd2be5afa2e3bea26818c4671f0a`

### GRUSHToken deployer renounce
- MINTER_ROLE renounce: `0x9a1377318bb9a98f2af6a8c00f89642a9fdd9e22ced752cc10b3edf5741447a3`
- BURNER_ROLE renounce: `0x27a06e13a50cea5891d0a7d4ead30146d2ae06f3f1172f01b89dfdb123d639b3`
- PAUSER_ROLE renounce: `0xd8e6e5291b7031fb6b865f678b3564d89fc146f4b29b573172efd86b53275a68`
- DEFAULT_ADMIN_ROLE renounce: `0xeaebd252a7d4cffae36f1f7f0f4ddde6dcbab5d476584acbf548e17c5be7fe0c`

---

### ReserveRegistry role grants
- DEFAULT_ADMIN_ROLE -> multisig: `0xaed62c2f28f191c1a68e9029b3d26431443fce4126ea6ac7c7ccb46cd4145b22`
- SIGNER_ADMIN_ROLE -> multisig: `0x0b9737bb6c905f5cc5e2341f2b660f67e1a5b04d73996b83b359494503560659`
- PUBLISHER_ROLE -> multisig: `0x0ca50040278b3e4ebc2bb101d665e0936253172a66ef8ca77745daf0f5aeacc6`
- PAUSER_ROLE -> multisig: `0x3a2d0a84342dd240082d4817783889c2e413e8cf661bfac223300865633e2527`

### ReserveRegistry allowlist
- Enabled signers tx: `0x94173591cafa636b5f01fa53d1f35646f2b22e8791d220e4494c46eacb772d2d`

### ReserveRegistry deployer renounce
- PUBLISHER_ROLE renounce: `0x68a1a46c12dfd1c65c64cec36f12e401e8076ad112350927813c3c53b0523c72`
- PAUSER_ROLE renounce: `0x8acbb144d7ebdbd518eb08b967bda84e1ca1b47a1003445541d32aac765fc656`
- SIGNER_ADMIN_ROLE renounce: `0x5c002f83653e5a02c48eb2d63d2badf91bd658e6ec3b77d46c6593ed05ddcd49`
- DEFAULT_ADMIN_ROLE renounce: `0x456c16ff6e665ea4555ed27c07febe01ff759142242ebc97d1a187e573c543b4`

---

### RedemptionGateway role grants
- DEFAULT_ADMIN_ROLE -> multisig: `0x1e7567f6c930c914579252d086ef6569b90fad875eaccfabbe96b7ac4ece95f5`
- OPERATOR_ROLE -> multisig: `0x5f6ad3354f84e0b45c9e4d81e3d0ed32a87ef845fea6c325606e7d4e9ec8ce8e`
- PAUSER_ROLE -> multisig: `0xf5d598c274959c53d576fabdd136120845b0607b15277bc3dc643a5a30da8efd`

### RedemptionGateway deployer renounce
- OPERATOR_ROLE renounce: `0xf1b8848458a90ab33fa557f6c520aa835251c1d3e01da2180f64dd8838484001`
- PAUSER_ROLE renounce: `0x17c9605781e30d3be37ff19d75544e429439139f47813e3085c07a06e18972ce`
- DEFAULT_ADMIN_ROLE renounce: `0x6aa561f4094fa58e13f58343d701684f0f6fafa707681bb7d6a8f8fa09b72363`

---

## Verification Record

### Mainnet Verify Command
```bash
npx hardhat run --build-profile default contracts/scripts/verify_mainnet.ts --network mainnet