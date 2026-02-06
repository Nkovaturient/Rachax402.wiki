## feat(antiphon): Agent A/B wallet infra, shared WalletService, and runtime init fix

- Added shared/blockchain (WalletService, RPC config, tests) and per-agent keys (AGENT_A/AGENT_B).
- Merge character.plugins into runtime and get Storacha client from initialized runtime to fix getStorageClient crash.
- Refactor erc8004 and x402 to config-scoped actions and shared WalletService.
- Move Provider character to data-analyser; add config/client helpers.