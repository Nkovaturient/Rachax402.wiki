# Welcome to the Rachax402 wiki!

- Revvin' up my engine and starting today _(27/01/2026)_ , will document here my progress, issues, blockers, approach and inter-alia on building this A2A system x402. ❤️‍🔥🚀🌟

<div align="center">
<img width="500" height="370" alt="A2A" src="https://github.com/user-attachments/assets/703f0097-b083-4be0-bea3-9b24ae41be22" />
</div>


## Roadmap (Condensed)

| Phase | Focus |
|-------|--------|
| **1** | Storacha + ElizaOS + `@storacha/elizaos-plugin`; agent DID, delegation, `.env`; verify upload/retrieve and CIDs. |
| **2** | Base Sepolia: RPC, test wallets, testnet ETH/USDC, Hardhat/Foundry, BaseScan. |
| **3** | ERC-8004: deploy & verify AgentIdentityRegistry, AgentReputationRegistry, AgentValidationRegistry; registry client + events. |
| **4** | x402: `@x402/core`, `@x402/evm`, `@x402/express`; payment middleware, 402 handler, signed payloads; testnet USDC; receipt storage on Storacha. |
| **5** | Plugins: `@rachax402/erc8004-plugin` (register, discover, update, reputation), `@rachax402/x402-plugin` (request, verify, settle). |
| **6** | Agents: Requester (discovery, trust, upload task, pay, verify result, feedback) vs Provider (ERC-8004 self-register, Express + x402, CSV/JSON/stats, Storacha results, reputation). |
| **7–9** | Agent cards, capability taxonomy, discovery; inter-agent protocol (CID-based); trust & validation (reputation, attestations, disputes). |
| **10–12** | Data pipeline (sharding, manifests, caching, GC); observability (logging, tracing, metrics, alerts); tests (unit, integration, contracts, payments, load). |
| **13–18** | CLI/SDK, optional dashboard, security harden, mainnet migration, economic design, ecosystem tooling. |

---
<div align="center">
<img width="800" height="570" alt="A2A" src="https://github.com/user-attachments/assets/b2a399f9-2874-4a06-8049-888b8eb3b73a" />
</div>

### Imp Links

- https://www.x402.org/
- https://github.com/coinbase/x402
- https://eips.ethereum.org/EIPS/eip-8004
- https://docs.storacha.network/
- https://github.com/storacha/upload-service
