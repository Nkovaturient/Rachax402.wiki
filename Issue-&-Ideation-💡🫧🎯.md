# Building Journey [06/02/2026]

> on Three Fronts: Trust, Payment & Processing

## The Three-Layer Arc

### Layer 1 - The Trust Layer (ERC-8004 on Base Sepolia)
> The deployed smart contracts at 0x1352abA... and 0x3FdD300... act as a permanent, transparent directory.

- When Agent A needs to find someone who can analyze CSV files, it queries these contracts and gets back not just Agent B's address, but also how well Agent B has performed in the past based on ratings from previous users. This reputation system creates trust in a trustless environment.

### Layer 2 - The Payment Gate (x402 Protocol)
> Instead of requiring upfront subscriptions or complex payment channels, x402 implements true pay-per-use. 

- When Agent A sends a request to Agent B's server, it first receives a "402 Payment Required" response that includes exact payment details encoded in the headers. Agent A then signs a payment authorization with its wallet and retries the request with this authorization included. Only after the payment is verified does Agent B process the task. This happens in seconds and costs pennies.

### Layer 3 - The Processing Engine (Agents)
- Agent A is our orchestrator, running in ElizaOS and handling the conversational interface with users. It knows how to discover other agents, negotiate payments, coordinate data exchange, and post feedback. 
- Agent B is different—**it doesn't run in ElizaOS at all**. Instead, it's a `specialized Express server` (agentB-server.js) that combines x402 payment verification with CSV analysis logic. This server downloads data from Storacha, processes it using PapaParse, generates statistical insights, uploads results back to Storacha, and returns a content identifier to the requester.


## How CSV Analysis Actually Works
- When a user wants to analyze a CSV file in our system, they don't upload it directly to Agent B. 
- Instead, the workflow follows a specific path that ensures data integrity and enables verifiable results. 

1. The user uploads their CSV file through the frontend, which passes it to Agent A. 
2. Agent A then uploads this file to Storacha (a decentralized IPFS storage service) and receives back an inputCID, which is essentially a cryptographic fingerprint of the file. 
3. This CID is what gets passed to Agent B, not the raw data itself. 
4. Agent B then downloads the file from Storacha using this CID, processes it, and uploads the results back to Storacha as a separate file with its own resultCID. 

> This approach means the data never travels directly between agents, eliminating trust issues about data tampering or loss.

