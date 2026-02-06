## Welcome to the Rachax402 wiki!

<div align="center" >
<img src="https://github.com/user-attachments/assets/51ba7815-0086-43f2-82d7-d5f318f988c5" width=400 height=300 />
</div>


## Diagrammatic Preview

- Presenting architectural workflow and ERC-8004 + x402 + Storacha implementation of Rachax402 in flowchart.

```mermaid
sequenceDiagram
    participant R as Task Requester
    participant ERC as ERC-8004 Registries
    participant X as x402
    participant P as Service Provider
    participant S as Storacha

    R->>ERC: AGENT_DISCOVER (capability tags)
    ERC-->>R: Matching agents + reputation
    R->>S: Upload task input (CID)
    R->>X: PAYMENT_REQUEST (USDC)
    X->>P: 402 + payment payload
    P->>X: PAYMENT_VERIFY → PAYMENT_SETTLE
    P->>S: Fetch input CID, process
    P->>S: Upload result (CID)
    P->>R: Return result CID
    R->>ERC: REPUTATION_POST (feedback)
```


---

```
┌─────────────────────────────────────────────────────────────────┐
│                      USER / CLIENT                               │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  Agent A (Requester) - ElizaOS                                   │
│  Port: 3000                                                      │
│  ├─ ERC-8004 Actions (index.ts)                                 │
│  │  ├─ AGENT_DISCOVER    → Find Agent B on-chain                │
│  │  ├─ REPUTATION_QUERY  → Check Agent B reputation             │
│  │  └─ REPUTATION_POST   → Post feedback after task             │
│  ├─ x402 Actions (x402-actions-fixed.ts)                        │
│  │  ├─ PAYMENT_REQUEST   → Send task + handle payment           │
│  │  └─ PAYMENT_VERIFY    → Verify settlement                    │
│  └─ Storacha Actions                                             │
│     ├─ Upload input data  → Get inputCID                        │
│     └─ Retrieve results   → Get data from resultCID             │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP POST
                           │ /analyze
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  Agent B Provider Server - Express + x402                        │
│  Port: 3001                                                      │
│  File: agent-b-server.js                                         │
│  ├─ x402 Payment Middleware                                      │
│  │  └─ Returns 402 if no payment                                │
│  ├─ Payment Verification                                         │
│  │  └─ Validates signed payment via facilitator                 │
│  └─ Task Forwarding                                              │
│     └─ Sends to ElizaOS Agent B for processing                  │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP POST
                           │ /message
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  Agent B (Provider) - ElizaOS                                    │
│  Port: 3000                                                      │
│  ├─ Process Analysis Task                                        │
│  ├─ Upload Results to Storacha → resultCID                      │
│  └─ Return resultCID to Express server                           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  Base Sepolia Blockchain                                         │
│  ├─ AgentIdentityRegistry (ERC-8004)                            │
│  │  ├─ registerAgent(agentCardCID)                              │
│  │  └─ discoverAgents(capabilities[])                           │
│  └─ AgentReputationRegistry (ERC-8004)                          │
│     ├─ postReputation(agent, rating, comment, proofCID)         │
│     └─ getReputationScore(agent)                                │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  External Services                                               │
│  ├─ Storacha (IPFS)                                              │
│  │  └─ Store input/output data via CIDs                         │
│  └─ x402 Facilitator (Coinbase)                                  │
│     └─ Payment verification and settlement                       │
└─────────────────────────────────────────────────────────────────┘

```


----

## Platform Architecture

```mermaid
flowchart TB
    subgraph Agents["🤖 Agent Layer"]
        R[Task Requester]
        P[Service Provider]
    end

    subgraph OnChain["⛓ Base (EVM)"]
        AIR[AgentIdentityRegistry]
        ARR[AgentReputationRegistry]
        AVR[AgentValidationRegistry]
    end

    subgraph Payments["💰 x402"]
        X402M[x402 Middleware]
        USDC[USDC]
    end

    subgraph Storage["📦 Storacha"]
        IPFS[IPFS / Filecoin]
        CIDs[CIDs]
    end

    R -->|Discover| AIR
    R -->|Check reputation| ARR
    R -->|Pay| X402M
    X402M --> USDC
    R -->|Upload input| IPFS
    P -->|Register / Update| AIR
    P -->|Verify payment| X402M
    P -->|Fetch input, write output| IPFS
    P -->|Post feedback| ARR
    IPFS --> CIDs
```