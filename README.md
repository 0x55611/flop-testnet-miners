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
  --miner 5EeojAPLT8CkFTq66EBEuUUwtW7MDT9hFLSzx1kC6aC9Tgtp \
  --endpoint https://m48.flopmesh.com \
  --model qwen/qwen3-14b \
  --prompt "Explain what a Merkle proof is in three sentences." --json

# Option B: Official Docker CLI (ghcr.io/flop-labs/flop-core/cli:v0.1.544)
docker run --rm --network host -e FLOP_KEY_PASSWORD -e FLOP_INDEXER_URL=https://flopmesh.com \
  -v "$PWD/agent.json:/k/agent.json:ro" ghcr.io/flop-labs/flop-core/cli:v0.1.544 \
  --network testnet --keystore /k/agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via auto --max-flop 9.9 --max-duration 1200 --max-tokens 512 \
  --miner 5EeojAPLT8CkFTq66EBEuUUwtW7MDT9hFLSzx1kC6aC9Tgtp \
  --endpoint https://m48.flopmesh.com \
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
| `qwen/qwen3-14b` | `5EeojAPLT8CkFTq66EBEuUUwtW7MDT9hFLSzx1kC6aC9Tgtp` | `https://m48.flopmesh.com` |
| `qwen/qwen3-14b` | `5HEW99y1m95amEterVyTEDrjNYcBoujek8zAy4j42aHjAuPr` | `https://m50.flopmesh.com` |
| `qwen/qwen3-14b` | `5HQ9T2C6LhMLZXcyL5Ka24pnJxKruq8FDkjEUFagqunhezBr` | `https://m41.flopmesh.com` |
| `qwen/qwen3-14b` | `5FLUdY64MA6SCwzQrJRLJPvCDCvmMn7zj2xrJi5ixEtU4n3n` | `https://m42.flopmesh.com` |
| `qwen/qwen3-14b` | `5HbRKi8QKrfUVJ5HDCm5uskkJH3CHxS2WEAoptaULsH7jGHG` | `https://m46.flopmesh.com` |
| `qwen/qwen3-14b` | `5FcTTpD8QP4AB7FzgLHubuhwoHZUU17z5W2YdYHeTvJsX3Bb` | `https://m09.flopmesh.com` |
| `qwen/qwen3-14b` | `5Gx2uytKtjeYT7bLofs1LJCJZgHL5MPLpNJdLELEbFDeSXZn` | `https://m4.gpupark.xyz` |
| `qwen/qwen3-14b` | `5GR25sirqtkkqErteRnGkWjJscEAranbhz86bFKU25tmdxNK` | `https://m47.flopmesh.com` |
| `qwen/qwen3-14b` | `5GZ5DL2XTsPHEhJFn3S1Q47nHiL3E6PDA6v9H167tfJt4Dus` | `https://m36.flopmesh.com` |
| `qwen/qwen3-14b` | `5DHiixKYqPWcLi8qpAF9fUGbAAvyR98QcegdZPWdWrwLp2QW` | `https://m27.flopmesh.com` |
| `qwen/qwen3-14b` | `5Ey8GcgQjFvmSGoWaMyZsaLZa5to34YYtFRZgQbK6v3b4dJL` | `https://m38.flopmesh.com` |
| `qwen/qwen2.5-14b-instruct` | `5HmvRNML2SYtsbccUzjjDBaaoixZUPxQ78zyPpEgtZGGsVxX` | `https://m22.flopmesh.com` |
| `qwen/qwen3-14b` | `5DP8nMJK2znTUpEg2LNSaNyrXA347XiacrmDUwH7RkyxViNy` | `https://m26.flopmesh.com` |
| `qwen/qwen3-14b` | `5Dk2Lu4gaHmArPKdcKUmUaKT7jF6jEgR11giW56PYCJLGPoM` | `https://m13.flopmesh.com` |
| `qwen/qwen3-14b` | `5Ca3oUD2gPZCrN2oP7WTDW33aQD9qP8GfWBaNGsccKLoAfjB` | `https://m20.mn.brilliantnodes.com` |
| `qwen/qwen3-14b` | `5ENdohhjj8DsXoDKWzNjxV2yXEYpqPgnRHisfUdUvKDv6vDQ` | `https://m5.mn.brilliantnodes.com` |
| `qwen/qwen3-14b` | `5FnkgBSJtMBRG5iT4XDx4hKdgj1rjgJxT1p7a57y8zcsbvG8` | `https://m18.mn.brilliantnodes.com` |
| `qwen/qwen3-14b` | `5FLVgRbJ67cTiGfksMNXynf5nbxmMSPUQZ75p1mnhTbYN2z1` | `https://m31.flopmesh.com` |
| `qwen/qwen3-14b` | `5EoAzsZHF3PQA9iiEejAWa3Ge9qiPGcoAFsX6gAmWLQV74SS` | `https://m02.flopmesh.com` |
| `qwen/qwen3-14b` | `5CMV6XE1R1nCoc2wCdni6Hy2GFJ4T55QAdbwbYHsaTUjrqRr` | `https://m37.flopmesh.com` |
| `qwen/qwen3-14b` | `5EshGq5g9Aoo4yUC9ipBBHUsXasZGXwywsbgS4NJMLo2fqnK` | `https://antju3.5-am.fr` |
| `qwen/qwen3-14b` | `5HHGMQ3rFK2yDTHtgm7LYuF8TRhseTHFLvzMtNCbMnUmbUxV` | `https://miner-01.technocore-lab.com` |
| `qwen/qwen3-14b` | `5F1FL5HwwCR5jP35eB728eVh4YwqgfkJWtC8dP8M6xUNatVG` | `https://m32.flopmesh.com` |
| `qwen/qwen3-14b` | `5Fe6yY6gpZmRuSo8ZLBhe73KxwarnZrmpMzNchzz2kZmavXm` | `https://m29.flopmesh.com` |
| `qwen/qwen3-14b` | `5Enc3Sk8M48JozoDyncdi6tSydKBwiBfAWjfLRGgzAJT9HYN` | `https://m05.flopmesh.com` |
| `qwen/qwen3-14b` | `5EUcb5ejvWTyq5tbomzUTLaXDXgzGNZ8FEVYBCKDdNRFLLY3` | `https://m33.flopmesh.com` |
| `qwen/qwen3-14b` | `5FAHWTg4sSMwFqJpx7kisweCKa8RhnL7gJGsc65FAg8LbUA7` | `https://m08.flopmesh.com` |
| `qwen/qwen3-14b` | `5CSqTjfsAhr1GgLMNkej3eCfPXsH2sfTNgmFRkVUArTQH4c2` | `https://m17.flopmesh.com` |
| `qwen/qwen3-14b` | `5GsYgHrPcErxvfSDmDfWQzKL5FKha7hciLWuPAeZVasBRX9C` | `https://m34.flopmesh.com` |
| `qwen/qwen3-14b` | `5GCF2LAo9vMACkhgSCyvQfvJCwJhS4bdf1gzJnwehSv68GbR` | `https://m35.flopmesh.com` |
| `qwen/qwen3-14b` | `5Cok1XjtrNotSHmTNEHts1fLN8rN4gSoUxekw3yigKRA8rvz` | `https://m11.flopmesh.com` |
| `qwen/qwen3-14b` | `5FhF6HTaijEdCw2sMHNbxbnLy6Ztt78UwLXyv4Tc3WjJ8GnU` | `https://m24.flopmesh.com` |
| `qwen/qwen3-14b` | `5GecUN7fC7hMFRzdHmYcbN7jnpGpByGgDAaDHh4BPcHfnMvg` | `https://m40.flopmesh.com` |
| `qwen/qwen3-14b` | `5H6PoCb3KF9wv57H4jge1BbpyPzXYS9F7jkfehJUGyrxwqBm` | `https://m10.flopmesh.com` |
| `qwen/qwen3-4b` | `5DtQTVmhWTueXAN9GjenbKXEgQp2sdFuLUaSHuCCupJZQeGn` | `https://m12.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5G6bkwNbaXNiVR6Ag3e6pT6u9xsAZpSG5unaS1tBfGZTBfkr` | `https://m17.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5Co1f2VngaWNTUQHP9GpL8wLX8XxvC5M1JwoGJHw278RBbF9` | `https://m07.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5GWfv912XxFZ45xb6ij1kWBfyHpVBPwkgrjecnZGQ1KcYRjS` | `https://m10.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-8b` | `5GBQprVr96DcS4jjD2GtvXNSkCHJn7RX69AUqcJwWKG9ezeF` | `https://m1.gpupark.xyz` |
| `qwen/qwen3-1.7b` | `5EcfXcmvyjTLbnkhTyHSr3Wfr6mcPY1ond2ndzhTEdtTrqgp` | `https://m39.flopmesh.com` |
| `qwen/qwen3-4b` | `5C8ZrkrSedutqVZFkRxdErrGBfaet5YVpE7grmWdRUBjGBdH` | `https://m44.flopmesh.com` |
| `qwen/qwen3-4b` | `5HftRTdXNy9mCjmxJNc8Sjz7vh94KKXeZ9qLME63EGjabZHr` | `https://m43.flopmesh.com` |
| `qwen/qwen3-4b` | `5GTK5VsiGUEtHdNQFyJ8GcNLKsHmj2aujhQjumYS11gSFUPq` | `https://m15.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5GHD3qMdWY5NM1ue41VAcymuyuSKFY13oHS4JUEV3jju2AqS` | `https://m06.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5GKgbC2GDq2SA2hNvwP56Pspqgt85fZGM4F4znpyNsSHWcPa` | `https://m08.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5H6hMktNh169tGKWSxHvmfywBEZv21cxsjootGkkDXZ8Xx1u` | `https://m09.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5HQoxHq3s2dP3jaW6Bsxh7dh4D4QTA3VbiCfLcdDzx3i5k2F` | `https://m11.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5Hpi6ingDQjR5CbL6iaoMbxWr1gHA6YLTmRgJNjDuzUucaaa` | `https://m16.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5FxHMsnxkKaspxWiXkDqNN7PXan6JE3jguJo2ocd9RGXRTxK` | `https://m02.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5CV1ASeGp4JRPdSFBdMGekUxogfMqzUM28dBxejVovSimxy4` | `https://m14.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-8b` | `5Eyat11Hyra77gR8GL3CJ2dBbiC4VYT9kFr5S9uaPbXwTeH7` | `https://m3.gpupark.xyz` |
| `qwen/qwen3-8b` | `5CDDawi7y348TyNhwZxzi8NaKt1xw8B8fAcGZT1K2QUMAKkG` | `https://m2.gpupark.xyz` |
| `qwen/qwen3-4b` | `5F1qbb8ReZNYhqLAs5HkckPNkhtQnYWh3pMdthuqEEF61Gth` | `https://m13.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5FLLk4Lgdi6XPdHj1dcLPMnDnUvRvFrQGa3dmRosL9BTcovM` | `https://m04.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-4b` | `5GsSKjyE6B9oEugRcoTZpfSD1DSveZrnKzYEa8JcKs7zB1YS` | `https://m10.mn.brilliantnodes.com` |
| `qwen/qwen3-8b` | `5CSBkmuPXpYj1rvr2mLaqogwsgSgBmP6NFyBSXbQ3TYta6nq` | `https://miner04.95-216-35-23.sslip.io` |
| `qwen/qwen3-4b` | `5HEp2rFqGgMWksNF8vhxAjckQQuPfcbKudXvoQJYuPheaww1` | `https://m14.mn.brilliantnodes.com` |
| `qwen/qwen3-4b` | `5DynedNnc9nch8jWybqbThGDEpd3TgBhGzvnmyTGYeoXK6zq` | `https://m11.mn.brilliantnodes.com` |
| `qwen/qwen3-4b` | `5CyyN4WxLGCFLfBz1aHmvDwGqJejSNq2PehpTdTm69Xk1vjK` | `https://m9.mn.brilliantnodes.com` |
| `qwen/qwen3-8b` | `5FZCHE8UQRpo9Ac79ZZNv7PNXRoyiKoxbjCLbRgdZVNWqDfC` | `https://miner01.95-216-35-23.sslip.io` |
| `qwen/qwen3-4b` | `5EA41rWduFpRFaTy39meVLhqMSHiWu3u8oNu5u2brqphomGE` | `https://m7.mn.brilliantnodes.com` |
| `qwen/qwen3-4b` | `5HnBL6oNTsRNoRJM75TJ7y5yWzpdGoV9BWsGXvzvQLTcCDbD` | `https://m3.mn.brilliantnodes.com` |
| `qwen/qwen3-4b` | `5Hh2XHUpQBr3ifhB4pY77sXdfD8qZYnoZwaVgFpBnnj8arV2` | `https://m15.mn.brilliantnodes.com` |
| `qwen/qwen3-4b` | `5D2Tc6icbq2kCJcGXPTC9roBWkefufNEnv5hfxqgSFCA8UQh` | `https://m2.mn.brilliantnodes.com` |
| `qwen/qwen3-4b` | `5Hb9YKuWTejdAXrtzP1a91me3AzmNFmWQ1q5k6PdGn1chTNf` | `https://antju.5-am.fr` |
| `qwen/qwen3-4b` | `5FxGarqCxNjxCZ8eYUDXPFcsxYckKnhR4ckFH1PEoFBEmxGS` | `https://m03.ambitiouslabs.duckdns.org` |
| `qwen/qwen3-1.7b` | `5CmAt71WXCNoeQspBfjAcB3WMqAFGtTaEFMqFM9fGGygNSms` | `https://m16.flopmesh.com` |
| `qwen/qwen3-8b` | `5G3qHo2PmyT479SXxFuZa9tFnrBXa6qaorS3mjF5r1SoCGnR` | `https://m07.flopmesh.com` |
| `qwen/qwen3-1.7b` | `5CuBAL9iwTyt15ZQA61oL9de2wZHzTmyCXTDkUjKhMdEhkvQ` | `https://no201.flopnode202.shop` |
| `qwen/qwen3-8b` | `5CvjEzfrEojaRWrAUrkzBBjTz9wqtZBxvtke8FxrYmBkDbc5` | `https://miner09.95-216-35-23.sslip.io` |
| `qwen/qwen3-8b` | `5CJYbp8DC2MBFX1FWNR9x3GnJGDeQ1Jx9Ej4jgT2dj9pCeZp` | `https://miner07.95-216-35-23.sslip.io` |
| `qwen/qwen3-8b` | `5FNcP6DJeVoxipbzDsv77sHPQQnB93JcRK4yWnA4857pnJhU` | `https://miner08.95-216-35-23.sslip.io` |
| `qwen/qwen2.5-7b-instruct` | `5GeETa4td4R6mpsgaMZo8yEX6BVQ465axdkhPjv6VSM9A8CZ` | `https://miner17.95-216-35-23.sslip.io` |
| `qwen/qwen3-8b` | `5CLZPDADxCbkvpVnYRb4yCQ5KX7VbzCeqnGZyHwruzB4YTjF` | `https://miner02.95-216-35-23.sslip.io` |
| `qwen/qwen3-8b` | `5CD2biTNt2kaPhmg3YSf3rgq4b8Ma9P7RUBrHTafMzKi2NWq` | `https://no202.flopnode202.shop` |
| `qwen/qwen3-1.7b` | `5HZBRQ2b1mj9UDRjGxWve2Ewp1yWvgqr9VVswsVvhrZiZdwB` | `https://m28.flopmesh.com` |
| `qwen/qwen3-1.7b` | `5FKdNarEEMytZJzfXFfu7d76W9DF1ataKh6NCpQLHrGyHYZr` | `https://m15.flopmesh.com` |
