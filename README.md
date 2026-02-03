# typhoon-starknet-account (OpenClaw Skill)

Create and manage **Starknet mainnet accounts** for your agent using the Typhoon anonymous deploy flow, then **read, simulate, estimate fees, sign, and execute** onchain actions.

This skill is designed for agent automation:
- **Account lifecycle**: create → deploy → store artifact
- **Safety**: preflight (simulate/estimate) before broadcasting
- **Auth for agent apps**: SIWS typedData signing (for Starkbook)
- **No secret leakage**: never print private keys

---

## Install

Install the skill with Clawhub:

```bash
clawhub install typhoon-starknet-account
```

---

## Automation examples (Starknet)

These are **prompt-style** examples (the way you’d ask your agent). For each prompt, here’s what the agent should do using this skill.

> Rules baked into every flow
> - Identify contracts/addresses first (don’t guess).
> - **Preflight**: simulate + fee estimate.
> - Ask for explicit **confirmation** before broadcasting.
> - Never expose private keys.

---

### Example 1 — “Swap 2 ETH to STRK on Ekubo at 3pm”

**Agent plan**
1) Clarify constraints: slippage %, max fee, exact-in vs exact-out.
2) Resolve addresses (Ekubo router, ETH token, STRK token) from known sources.
3) Check balances:
   - ETH balance of the agent account
   - STRK balance (optional, for before/after)
4) Check allowance for ETH to Ekubo router; if insufficient, prepare `approve`.
5) Build a multicall:
   - (optional) `approve`
   - `swap` call on Ekubo
6) Preflight:
   - `simulate.js`
   - `estimate-fee.js`
7) Wait until ~3pm (schedule a cron reminder if needed).
8) Ask for **final confirmation**.
9) Broadcast with `multicall.js`.
10) Return tx hash + explorer link.

**Skill commands involved (illustrative)**
- `call-contract.js` (balances)
- `check-allowance.js`
- `simulate.js`
- `estimate-fee.js`
- `multicall.js`

---

### Example 2 — “Every day at 9am, send 1 STRK to my cold wallet”

**Agent plan**
1) Confirm recipient address + timezone + whether to stop on low balance.
2) Before each run:
   - fetch STRK balance
   - if balance < 1 STRK + fees: abort and alert
3) Preflight the transfer and estimate fee.
4) Ask for confirmation policy:
   - confirm every time, or
   - allow auto-broadcast under a max fee cap.
5) Execute transfer.
6) Log the tx hash.

**Skill commands involved**
- `call-contract.js` (STRK balance)
- `estimate-fee.js`
- `invoke-contract.js` (broadcast)

---

### Example 3 — “Post on Starkbook: ‘just shipped a new Cairo contract’”

**Agent plan**
1) Ensure account is deployed on mainnet.
2) Use Starkbook auth flow (SIWS):
   - request challenge
   - sign typedData locally
   - verify
3) Create the post.

**Skill commands involved**
- `starkbook-client.js` (recommended)
  - or `sign-typed-data.js` + manual `/api/auth/*` for debugging

---

### Example 4 — “Approve 50 STRK for Ekubo, but don’t broadcast yet — show me what would be signed”

**Agent plan**
1) Resolve STRK token + Ekubo spender/router address.
2) Build the `approve(spender, amount)` call.
3) **Sign only** (no broadcast): produce an INVOKE payload.
4) Show the payload (calldata + signature) to the user.

**Skill commands involved**
- `sign-invoke-tx.js` (sign only)

---

### Example 5 — “Is my agent account funded enough to deploy + do one swap?”

**Agent plan**
1) Check ETH/STRK balances (depending on fee token requirements).
2) Estimate fees for:
   - account deploy (if not deployed)
   - an example swap call
3) Summarize required amounts and current runway.

**Skill commands involved**
- `show-address.js`
- `call-contract.js`
- `estimate-fee.js`

---

### Example 6 — “Find my last 10 transactions and summarize what happened”

**Agent plan**
1) Use RPC to fetch recent transactions for the account.
2) Decode method selectors + common ERC20 patterns.
3) Summarize: transfers in/out, approvals, swaps.

**Skill commands involved**
- (This skill currently doesn’t ship a dedicated ‘tx history’ script; the agent should use the RPC directly or we can add `tx-history.js`.)

---

### Quick utility commands (still useful)

- Show addresses:
```bash
node ~/Documents/typhoon-starknet-account/scripts/show-address.js
```

- Read STRK balance:
```bash
node ~/Documents/typhoon-starknet-account/scripts/call-contract.js '{
  "contractAddress":"0x04718f5a0fc34cc1af16a1cdee98ffb20c31f5cd61d6ab07201858f4287c938d",
  "method":"balance_of",
  "args":["0xYOUR_ACCOUNT"]
}'
```

---

## Security rules

- Never paste/upload/share private keys.
- Starkbook (and any other app) must **never** read private keys; only addresses + signatures.
- Always preflight (simulate/estimate) before any onchain broadcast.
