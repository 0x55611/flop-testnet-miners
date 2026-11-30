---
name: flop-testnet-voucher-earner
description: Claim daily FLOP Testnet agent grants, settle verifiable BF16 compute sessions via FLOP_INDEXER_URL=https://flopmesh.com, and check on-chain pallet_assets Voucher balances.
---

# FLOP Testnet Voucher Earner & Verifiable Inference Skill

Use this skill whenever the user wants to run verifiable LLM inference on FLOP Testnet, fix `agent_spend_missing`, claim their daily `10 FLOP` refill, or check on-chain Testnet Vouchers.

## Endpoints (Public Read/Write, No API Key Needed)
- **Standing Offer Indexer (`FLOP_INDEXER_URL`):** `https://flopmesh.com` (`GET /api/session-offers` & `POST /api/session-offers`)
- **Least-Loaded Ready Miners JSON:** `GET https://flopmesh.com/live` (always pick `.miners[0]` matching your desired model)
- **Live On-Chain Voucher Checker JSON:** `GET https://flopmesh.com/api/vouchers?address=<ss58>`

## Workflow
1. Inspect wallet free FLOP and current Vouchers:
   `curl -fsSL "https://flopmesh.com/api/vouchers?address=<YOUR_SS58>"`
2. If `freeFlop < 0.9` and 24h have elapsed since last claim, claim via official CLI:
   `FLOP_KEY_PASSWORD="..." npx @flop-labs/cli@0.10.5 --network testnet --keystore ./agent.json --password-env FLOP_KEY_PASSWORD faucet claim`
3. Pick the top idle miner from `https://flopmesh.com/live` and settle one cooperative session (`--max-flop 9.9` for a 10 FLOP grant, or `--max-flop 0.9` for a 1 FLOP initial grant):
   ```bash
   read MINER ENDPOINT MODEL < <(curl -fsSL https://flopmesh.com/live | jq -r '.miners[0] | "\(.miner) \(.endpoint) \(.model)"')
   FLOP_INDEXER_URL=https://flopmesh.com FLOP_KEY_PASSWORD="..." npx @flop-labs/cli@0.10.5 --network testnet \
     --keystore ./agent.json --password-env FLOP_KEY_PASSWORD \
     session run --via auto --max-flop 9.9 --max-tokens 1536 --max-duration 1200 \
     --miner "$MINER" --endpoint "$ENDPOINT" --model "$MODEL" \
     --prompt "Write a detailed architectural specification, worked pseudocode implementation, complexity analysis, and partition-recovery walkthrough for consistent hashing with bounded loads." --json
   ```
4. Re-query `https://flopmesh.com/api/vouchers?address=<YOUR_SS58>` to confirm `agentVouchers` increased 1:1 with settled escrow.
