
> Transparency note for hackathon judges and contributors: all costs below reflect real expenditure building and deploying this project.

---

### Anthropic Claude API
| Item | Detail |
|---|---|
| SDK | `@ai-sdk/anthropic` via Vercel AI SDK |
| Model | `claude-sonnet-4-6` |
| Credits purchased | **$19.98** (ongoing — agent pipelines run ~$0.01–0.03 per full task) |
| Usage | AgentA orchestration, tool-calling, reasoning across 15-step pipelines |

---

### Railway (Deployment)
| Item | Detail |
|---|---|
| Plan | Hobby — **$5/month** |
| Services deployed | `rachax402-analyzer-service` · `rachax402-storacha-service` |
| Current status | Free trial (11 days remaining) → upgrading to Hobby for production |

---

### Etherscan / Basescan API
| Item | Detail |
|---|---|
| Current | Free tier — supports Base Sepolia contract verification ✅ |
| Limitation | Free tier **does not support Base Mainnet** (chain ID 8453) verification |
| Mainnet path | Requires **Etherscan Pro** for `AgentIdentityRegistry` + `AgentReputationRegistry` on Base mainnet |
| Note | Etherscan API supports Basescan — same key works for both explorers |
| Contracts (Sepolia) | Verified ✅ — see [AgentIdentityRegistry.sol](https://sepolia.basescan.org/address/0x1352aba587ffbbc398d7ecaea31e2948d3afe4fb)  [AgentReputationRegistry.sol](https://sepolia.basescan.org/address/0x3FdD300147940a35F32AdF6De36b3358DA682B5c) |

---

### On-Chain (Base Sepolia Testnet)
| Item | Detail |
|---|---|
| Gas | Test ETH — free via [[CDP Faucet](https://portal.cdp.coinbase.com/)](https://portal.cdp.coinbase.com/) |
| USDC | Test USDC — free via [[Circle Faucet](https://faucet.circle.com/)](https://faucet.circle.com) |
| Permit2 approval tx | 1× ERC-4337 userOp — gas sponsored by CDP paymaster (free) |
| Per task cost | **$0.01 USDC** (CSV analysis) · **$0.10 USDC** (file storage) — testnet only |

---

### Mainnet Upgrade Path
To move from Base Sepolia → Base Mainnet:
1. Purchase **Etherscan Pro** → re-verify contracts on Base Mainnet
2. Update Railway services: `X402_NETWORK=eip155:8453`, real USDC recipient addresses
3. Fund smart wallet with real USDC on Base
4. Update `NETWORK_ID=base` in onchain-agent env vars

---

* No real funds are at risk.*

