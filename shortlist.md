# MagicBlock Privacy Track — Hackathon Idea Shortlist

> Context synthesised from: idea.md (prior research on winning hackathon patterns),
> MagicBlock PER / Private Payments API docs, x402 ecosystem, VeilDEX, dark-pool
> landscape, and payroll/compliance reporting.

---

## ⚠️ One Red Flag Before You Pick

**VeilDEX already exists** — a private dark-pool OTC DEX on Solana using exactly
MagicBlock PER + Intel TDX. It won recognition and is live. A blind-OTC clone will
not place. Anything in the "sealed-bid / blind-trade" direction needs a meaningfully
different angle to avoid looking derivative.

---

## Ranked Shortlist

### 🥇 #1 · **ShadowPay** — Private B2B Payroll & Treasury Rails

**One-line pitch:** *A USDC payroll and treasury router where employers see aggregate
spend but no individual salary is ever on-chain in plaintext — KYC-gated, audit-key
enabled, compliant.*

**The problem it solves:**
- Crypto payroll today leaks every salary on-chain. Any colleague, competitor, or
  journalist can see what everyone earns.
- Enterprises cannot legally move to on-chain payroll without confidential amounts.
- The GENIUS Act (2025) and MiCA both demand AML/KYC anchoring — most privacy tools
  ignore this.

**How it uses MagicBlock:**
- Employer deposits USDC into a private ER vault via **Private Payments API**.
- Individual transfer amounts stay inside the TEE; only the employer's aggregate
  treasury balance and payroll "run ID" post to L1.
- Each employee gets a **viewing key** to prove their own salary to a bank or tax
  authority without revealing anyone else's.
- Optional compliance module: before payout, TEE attests "this recipient passed KYC"
  without storing PII on-chain.

**Why it wins:**
- Solves an *instantly legible business pain* (salary privacy) — same shape as Vanish
  (private trading intent) which took DeFi 1st in Breakout 2025.
- Compliance-aware angle (viewing keys + KYC attestation) mirrors Legatus and
  VerifyAleo — judges consistently reward this combo.
- No existing Solana-native competitor with that compliance posture (Bagel is a wallet,
  not payroll infrastructure).
- Private Payments API is literally built for this — deposit, private transfer,
  withdraw endpoints map 1:1 to payroll flow.

**Hackathon-scope MVP:**
1. Smart contract: employer registers payroll run, batch-mints encrypted transfer intents via Private Payments API.
2. Employee dashboard: connect wallet → see your private balance → request withdrawal.
3. Employer dashboard: fund treasury, upload CSV of (wallet, amount) — amounts enter PER, only total leaves L1.
4. Compliance panel: employer can generate a "payroll attestation" (TEE-signed proof of total payout).
5. Demo: show Solana explorer — only the run ID and aggregate amount visible; individual salaries invisible.

---

### 🥈 #2 · **SealedLend** — Private Credit / Under-Collateralised Lending with Sealed Bids

**One-line pitch:** *A private lending desk where borrowers post private collateral
proof and lenders submit sealed interest-rate bids; the TEE matches the cheapest rate
without revealing any bid.*

**The problem it solves:**
- On-chain lending is 100% transparent: your collateral, LTV, and borrow rate are
  visible to liquidators and frontrunners.
- Institutional borrowers refuse public on-chain credit lines because competitors can
  see their leverage.
- Sealed-bid rate auctions are standard in TradFi (Dutch auction T-bills) but
  impossible on transparent chains.

**How it uses MagicBlock:**
- Borrower delegates a collateral account into PER; TEE verifies collateral value
  without broadcasting it.
- Lenders submit interest-rate bids sealed inside the PER.
- TEE runs the reverse Dutch auction (lowest rate wins), returns the matched rate + loan
  initiation tx to L1.
- On L1, only the loan term and public repayment schedule exist; bid amounts are never
  surfaced.

**Why it wins:**
- Novel primitive — no equivalent on Solana. Closest is Vanish (private trading) but
  credit markets are untouched.
- "Private lending" is on the MagicBlock RFP list explicitly.
- TEE as the auctioneer is the natural extension of VeilDEX's matching engine — but for
  credit, not spot trades.

**Hackathon-scope MVP:**
1. Borrower contract: deposit collateral CPI → delegate to PER.
2. Lender interface: submit sealed rate bid (amount + APR) via private transfer.
3. TEE matching: after deadline, run Dutch auction inside the rollup, emit winning
   instruction to L1.
4. Repayment: standard public SPL repay with private interest amount optionally hidden.
5. Demo: show two lenders compete on rate; only settlement rate appears on-chain.

---

### 🥉 #3 · **AgentVault** — Private Agent Commerce with x402

**One-line pitch:** *A private x402 payment layer for AI agents: agents pay for API
calls / compute with USDC through MagicBlock PER so their data access patterns and
budgets stay confidential.*

**The problem it solves:**
- AI agents using x402 today broadcast every payment on-chain — competitors can watch
  which APIs an agent pays for and reverse-engineer its strategy.
- Agents running HFT or proprietory data pipelines cannot operate if their data vendors
  are visible.

**How it uses MagicBlock:**
- Agent holds a private balance in PER (deposited via Private Payments API).
- When the agent hits an x402-gated endpoint, it triggers a private SPL transfer inside
  the rollup — the payment proof is a TEE attestation, not a public tx.
- The API server verifies the TEE attestation signature (off-chain) and serves the
  response.
- Only periodic settlement rolls up to L1 as an aggregate "spent this epoch" tx.

**Why it wins:**
- x402 is the hottest agentic primitive right now — backed by Coinbase, Cloudflare,
  Google, AWS (x402 Foundation launched April 2026).
- Combining x402 + PER is on the MagicBlock RFP database explicitly.
- Demo-able in 3 min: show an agent calling a paid API → no tx on Solana explorer →
  agent receives data → epoch settlement appears.
- Lower competition risk: nobody has built private x402 yet.

**Hackathon-scope MVP:**
1. `agent-wallet` SDK: wraps MagicBlock Private Payments API into an x402 facilitator.
2. Mock x402 API server: returns data only after verifying TEE payment attestation.
3. Demo agent: LLM agent that calls the private API in a loop, burns budget privately,
   reports only aggregate spend.
4. Epoch settlement: after N calls, settle aggregate USDC to L1.

---

### Honourable Mention · **Private Subscription Protocol**

Pattern proven by Sequi (ETHGlobal, 1st for private subscriptions). Build a "subscribe
to a creator / SaaS" flow where the amount and subscriber identity are hidden on-chain
but the creator can verify payment with a viewing key. Very buildable in 28 days using
Private Payments API's transfer → withdraw loop. Lower potential upside because it's
less novel, but very buildable and has judge-proven precedent.

---

## Decision Matrix

| Idea | Problem Legibility | Tech Fit | Novelty on Solana | Compliance Angle | Build Risk |
|---|---|---|---|---|---|
| ShadowPay (Payroll) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Low |
| SealedLend (Credit) | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | Medium |
| AgentVault (x402) | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | Medium |
| Private Subscription | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | Lowest |

---

## My Recommendation

**Go with ShadowPay** if you want the highest probability of placing (legible problem,
proven pattern, direct API fit, compliance differentiator).

**Go with AgentVault** if you want to bet on the trending narrative (agentic AI,
x402, autonomous commerce) — more upside if the judges are buzzing on AI agents.

**Combine them** if you have engineering bandwidth: ShadowPay as the flagship use
case, with an AgentVault extension demo where a treasury management agent privately
pays for exchange rate APIs before executing payroll FX conversions. That story hits
both the "private DeFi" and "agentic commerce" judging criteria simultaneously.

---

## Key Technical Facts to Know

| Item | Detail |
|---|---|
| Private Payments API base | `payments.magicblock.app/reference` |
| API operations | deposit, transfer (public or private), withdraw, init mint, balance, private-balance |
| TEE | Intel TDX — operator-blind, hardware-attested |
| Latency | sub-50ms end-to-end |
| Token support | any SPL token (USDC is safest choice for demo) |
| x402 spec | `x402.org` — `HTTP 402 Payment Required` with payment details in response header |
| x402 governance | x402 Foundation (April 2026) — Cloudflare, Google, AWS, Stripe partners |
| Closest existing competitor | VeilDEX — private OTC dark pool (avoid copying, differentiate clearly) |
