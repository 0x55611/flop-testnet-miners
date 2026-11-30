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
  --miner 5HZ8JKhqhSWy4NPdvvsuKt46CwxXDR3c4FW55HUqnpgFxvBx \
  --endpoint https://m04.flopmesh.com \
  --model qwen/qwen3-8b \
  --prompt "Explain what a Merkle proof is in three sentences." --json

# Option B: Official Docker CLI (ghcr.io/flop-labs/flop-core/cli:v0.1.544)
docker run --rm --network host -e FLOP_KEY_PASSWORD -e FLOP_INDEXER_URL=https://flopmesh.com \
  -v "$PWD/agent.json:/k/agent.json:ro" ghcr.io/flop-labs/flop-core/cli:v0.1.544 \
  --network testnet --keystore /k/agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via auto --max-flop 9.9 --max-duration 1200 --max-tokens 512 \
  --miner 5HZ8JKhqhSWy4NPdvvsuKt46CwxXDR3c4FW55HUqnpgFxvBx \
  --endpoint https://m04.flopmesh.com \
  --model qwen/qwen3-8b \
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
| `qwen/qwen3-8b` | `5HZ8JKhqhSWy4NPdvvsuKt46CwxXDR3c4FW55HUqnpgFxvBx` | `https://m04.flopmesh.com` |
| `qwen/qwen3-8b` | `5H1HqHo3kgK4P8DARfycnnqXbXX1nrW4goLvx1hkRScwGFcR` | `https://m06.flopmesh.com` |
| `qwen/qwen2.5-coder-7b-instruct` | `5CSqTjfsAhr1GgLMNkej3eCfPXsH2sfTNgmFRkVUArTQH4c2` | `https://m17.flopmesh.com` |
| `qwen/qwen3-8b` | `5G3qHo2PmyT479SXxFuZa9tFnrBXa6qaorS3mjF5r1SoCGnR` | `https://m07.flopmesh.com` |
| `qwen/qwen3-8b` | `5FAHWTg4sSMwFqJpx7kisweCKa8RhnL7gJGsc65FAg8LbUA7` | `https://m08.flopmesh.com` |
| `qwen/qwen3-8b` | `5Dk2Lu4gaHmArPKdcKUmUaKT7jF6jEgR11giW56PYCJLGPoM` | `https://m13.flopmesh.com` |
| `qwen/qwen3-8b` | `5EUcb5ejvWTyq5tbomzUTLaXDXgzGNZ8FEVYBCKDdNRFLLY3` | `https://m33.flopmesh.com` |
| `qwen/qwen3-8b` | `5EoAzsZHF3PQA9iiEejAWa3Ge9qiPGcoAFsX6gAmWLQV74SS` | `https://m02.flopmesh.com` |
| `qwen/qwen2.5-coder-7b-instruct` | `5HbRKi8QKrfUVJ5HDCm5uskkJH3CHxS2WEAoptaULsH7jGHG` | `https://m46.flopmesh.com` |
| `qwen/qwen2.5-coder-7b-instruct` | `5Fe6yY6gpZmRuSo8ZLBhe73KxwarnZrmpMzNchzz2kZmavXm` | `https://m29.flopmesh.com` |
| `qwen/qwen2.5-coder-7b-instruct` | `5GjG6ahpwobeXA6W2gsnBdCwWWHZPBoitzCdScgMEbWFG6Gg` | `https://m30.flopmesh.com` |
| `qwen/qwen3-8b` | `5GCF2LAo9vMACkhgSCyvQfvJCwJhS4bdf1gzJnwehSv68GbR` | `https://m35.flopmesh.com` |
| `qwen/qwen3-8b` | `5FcTTpD8QP4AB7FzgLHubuhwoHZUU17z5W2YdYHeTvJsX3Bb` | `https://m09.flopmesh.com` |
| `qwen/qwen3-8b` | `5CHv6gfhdijG4MpRsDSAEgy6mDd4wAuZuuwKWpEFi6QcvxKP` | `https://m12.flopmesh.com` |
| `qwen/qwen3-8b` | `5HHZnQykL1Eq8WVmHgEwywso3TV4wrKrNMqPSJQ2xCM5fScy` | `https://m23.flopmesh.com` |
| `qwen/qwen3-8b` | `5H6PoCb3KF9wv57H4jge1BbpyPzXYS9F7jkfehJUGyrxwqBm` | `https://m10.flopmesh.com` |
| `qwen/qwen3-8b` | `5Enc3Sk8M48JozoDyncdi6tSydKBwiBfAWjfLRGgzAJT9HYN` | `https://m05.flopmesh.com` |
| `qwen/qwen3-8b` | `5Cok1XjtrNotSHmTNEHts1fLN8rN4gSoUxekw3yigKRA8rvz` | `https://m11.flopmesh.com` |
| `qwen/qwen3-8b` | `5DP8nMJK2znTUpEg2LNSaNyrXA347XiacrmDUwH7RkyxViNy` | `https://m26.flopmesh.com` |
| `qwen/qwen3-8b` | `5DXEqBtRXauhQEE5PtC5XPZsjHk3evyyNwXenN4qRZsM7QTu` | `https://m01.flopmesh.com` |
| `qwen/qwen3-14b` | `5DoYDHw4RsbscJFQiu8gbaGKPtpkDXgz2mRWwVs2urGqFXuD` | `https://m14.flopmesh.com` |
| `qwen/qwen3-8b` | `5GsYgHrPcErxvfSDmDfWQzKL5FKha7hciLWuPAeZVasBRX9C` | `https://m34.flopmesh.com` |
| `qwen/qwen3-8b` | `5F1FL5HwwCR5jP35eB728eVh4YwqgfkJWtC8dP8M6xUNatVG` | `https://m32.flopmesh.com` |
| `qwen/qwen3-8b` | `5FLVgRbJ67cTiGfksMNXynf5nbxmMSPUQZ75p1mnhTbYN2z1` | `https://m31.flopmesh.com` |
| `qwen/qwen3-8b` | `5CAEYxCv2QjiShuRUdf69HgtQLs3Vwd2kvrtQwLjBk6ssyXf` | `https://m25.flopmesh.com` |
| `qwen/qwen3-14b` | `5GecUN7fC7hMFRzdHmYcbN7jnpGpByGgDAaDHh4BPcHfnMvg` | `https://m40.flopmesh.com` |
| `qwen/qwen3-8b` | `5FhF6HTaijEdCw2sMHNbxbnLy6Ztt78UwLXyv4Tc3WjJ8GnU` | `https://m24.flopmesh.com` |
| `qwen/qwen3-14b` | `5DHiixKYqPWcLi8qpAF9fUGbAAvyR98QcegdZPWdWrwLp2QW` | `https://m27.flopmesh.com` |
| `qwen/qwen3-8b` | `5DqvWdAKdZFMturmXwzKGpzgqsuYxkiWuDH3PFdX4iatVnf2` | `https://m03.flopmesh.com` |
