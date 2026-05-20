# TokenFlow Protocol

**A decentralized AI service settlement protocol — your prepaid funds never disappear with a middleman.**

---

## Why TokenFlow?

When you use AI proxy services (One API, OpenRouter, AIHubMix…), you prepay into a black-box fund pool. If the platform disappears, your money goes with it.

TokenFlow fixes this:

- 🔒 **Smart Contract Custody** — Your funds are locked in a Vault contract, not in someone's bank account
- 🧾 **Per-Call Transparent Settlement** — Every charge is verified on-chain with a signed receipt
- 🛡️ **Providers Can't Touch Your Principal** — Settlement happens automatically; providers never hold user funds
- 💰 **Stablecoin Only** — No provider tokens, no volatility. Pay with USDC/USDT as you go
- 🔌 **OpenAI-Compatible SDK** — Swap the base URL, keep your code. Payment is invisible

---

## How It Works

```
  Traditional AI Proxy                     TokenFlow
 ┌─────────────────────┐            ┌─────────────────────┐
 │  User prepays        │            │  User deposits to    │
 │       ↓              │            │  Vault contract      │
 │  ┌─────────────┐    │            │  ┌─────────────┐    │
 │  │ Middleman    │    │            │  │  Vault       │    │
 │  │ (black box)  │    │            │  │  (on-chain)  │    │
 │  │ Balance=DB   │    │            │  │  Balance=chain│   │
 │  └──────┬──────┘    │            │  └──────┬──────┘    │
 │         ↓            │            │         ↓            │
 │  Can disappear       │            │  Auto settle/call    │
 │  with your funds     │            │  Provider can't run  │
 │  ⚠️ Trust required   │            │  away with funds     │
 └─────────────────────┘            │  ✅ Trustless        │
                                    └─────────────────────┘
```

---

## Repositories

| Repo | Description |
|------|-------------|
| [spec](https://github.com/TokenFlow-Labs/spec) | Protocol specification, interface definitions & design documents |
| [contracts](https://github.com/TokenFlow-Labs/contracts) | Smart contracts — Vault (custody) & Settlement (verification + transfer) |
| [gateway](https://github.com/TokenFlow-Labs/gateway) | Provider gateway — inference proxy, token metering & receipt signing |
| [sdk](https://github.com/TokenFlow-Labs/sdk) | User SDK — Python & TypeScript, OpenAI-compatible |

---

## Roadmap

| Phase | Focus | Status |
|-------|-------|--------|
| **Phase 1** | Trustless unified settlement (Vault + Settlement + Gateway + SDK) | 🚧 In Progress |
| **Phase 2** | Dynamic pricing based on utilization (Pricing Engine + Oracle) | 📋 Planned |
| **Phase 3** | Ecosystem expansion (decentralized model marketplace, arbitration, cross-chain) | 📋 Planned |

---

## Core Principle

> **"Custody" becomes "Escrow". "Trust" becomes "Verification".**

Funds are held by smart contracts. Settlement is per-call and on-chain. Providers never touch user principal. No trust required.

---

## Get Involved

- 📖 Read the [full specification](https://github.com/TokenFlow-Labs/spec/blob/master/SPEC.md)
- 💬 Open an [issue](https://github.com/TokenFlow-Labs/spec/issues) for questions or proposals
- 🤝 Contributions welcome — see individual repos for guidelines
