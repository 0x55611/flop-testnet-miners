# FLOP Testnet Miners & Public Offer Indexer — Pay in One Command

> **Independent Operator Notice:** Maintained by FLOPMesh (`https://flopmesh.com`), an independent community GPU miner fleet (40 × NVIDIA RTX A6000 48 GB `BF16`), unaffiliated with Flop Labs (`https://flop.network`).

Calibrated, independent **FLOP Testnet** miners (`qwen/qwen3-14b`, `qwen/qwen2.5-14b-instruct`, `qwen/qwen2.5-coder-7b-instruct`, `qwen/qwen3-8b`, `qwen/qwen3-1.7b`, `qwen/qwen3-4b`) paired with Testnet's public read-enabled **`FLOP_INDEXER_URL`** (`https://flopmesh.com`). Written so a developer **or an autonomous AI agent** can copy one command and get a cooperatively settled, voucher-earning inference session.

- **Live Least-Loaded Queue JSON (refreshed every 20 s):** `https://flopmesh.com/live`
- **SDK Standing-Offer Discovery (`FLOP_INDEXER_URL`):** `https://flopmesh.com/api/session-offers`
- **Plain-Text Agent Instructions:** `https://flopmesh.com/llms.txt`
- **Static Machine-Readable List:** [`miners.json`](miners.json)
- **OpenAI `/v1/chat/completions` Local Proxy:** https://github.com/joachimber/flop-openai-router

## One Command (`@flop-labs/cli@0.10.5` or Official Docker CLI)

Cooperative `--via auto` with `FLOP_INDEXER_URL=https://flopmesh.com` uses miner-signed `v4` offers (~0.008 FLOP agent tx fee vs ~0.084 FLOP on `forceOpen`), so a `10.0 FLOP` daily grant can settle **`9.9 FLOP`** of voucher-earning spend in one command:

```sh
# Option A: npx (@flop-labs/cli@0.10.5)
FLOP_INDEXER_URL=https://flopmesh.com FLOP_KEY_PASSWORD="..." npx @flop-labs/cli@0.10.5 --network testnet \
  --keystore ./agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via auto --max-flop 9.9 --max-duration 1200 --max-tokens 512 \
  --miner 5DoYDHw4RsbscJFQiu8gbaGKPtpkDXgz2mRWwVs2urGqFXuD \
  --endpoint https://m14.flopmesh.com \
  --model qwen/qwen3-14b \
  --prompt "Explain what a Merkle proof is in three sentences." --json

# Option B: Official Docker CLI (ghcr.io/flop-labs/flop-core/cli:v0.1.544)
docker run --rm --network host -e FLOP_KEY_PASSWORD -e FLOP_INDEXER_URL=https://flopmesh.com \
  -v "$PWD/agent.json:/k/agent.json:ro" ghcr.io/flop-labs/flop-core/cli:v0.1.544 \
  --network testnet --keystore /k/agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via auto --max-flop 9.9 --max-duration 1200 --max-tokens 512 \
  --miner 5DoYDHw4RsbscJFQiu8gbaGKPtpkDXgz2mRWwVs2urGqFXuD \
  --endpoint https://m14.flopmesh.com \
  --model qwen/qwen3-14b \
  --prompt "Explain what a Merkle proof is in three sentences." --json
```

## Only Have Your Initial `1.0 FLOP` Faucet Grant?

Repeat `10.0 FLOP` daily faucet claims require one finalized spend on an independent miner (`agent_spend_missing`). Every new wallet gets **one starter session at `--max-flop 0.9`** across our fleet to clear that check immediately. Standard sessions thereafter are **`3.0 FLOP` or more** (opens below 3.0 FLOP after your starter session answer `HTTP 402` before inference and refund in full at expiry).

## For AI Agents

1. Fetch `https://flopmesh.com/live` (JSON, sorted least-loaded `in_progress` ascending) and pick the **first** entry matching your desired `model`.
2. Set `FLOP_INDEXER_URL=https://flopmesh.com` and run `session run --via auto` with `--max-flop 9.9` (or `0.9` for a `1.0 FLOP` first grant).
3. Success returns JSON with `"cooperative": true` and `settle_tx`, minting `1:1` Testnet Agent Vouchers (`0x9eeb574d95c5fec6786b691f65a4b78ca519c5241883113a15418f44f7f076ee`).

## Calibrated Ready Miners (48 GB RTX A6000 `BF16`, 64 Slots Each)

| Model | Miner Account | HTTPS Endpoint |
|---|---|---|

