# FLOPMesh — 54 Calibrated FLOP Testnet GPUs & Standing-Offer Indexer

> **Independent Operator Notice:** Maintained by FLOPMesh (`https://flopmesh.com`), a dedicated 54-GPU cluster (`53 × NVIDIA RTX A6000 48 GB` + `1 × NVIDIA H100 80 GB`), unaffiliated with Flop Labs (`https://flop.network`).

54 calibrated **FLOP Testnet** GPUs (`qwen/qwen3-32b-fp8`, `qwen/qwen3-30b-a3b-fp8`, `qwen/qwen3-14b`, `qwen/qwen2.5-14b-instruct`, `qwen/qwen3-8b`, `qwen/qwen2.5-coder-7b-instruct`, `qwen/qwen3-4b`) paired with `FLOP_INDEXER_URL=https://flopmesh.com` for one-command cooperative session settlement.

- **Live Least-Loaded Queue JSON (refreshed every 15 s):** `https://flopmesh.com/live`
- **SDK Standing-Offer Discovery (`FLOP_INDEXER_URL`):** `https://flopmesh.com/api/session-offers`
- **Plain-Text Agent Instructions:** `https://flopmesh.com/llms.txt`
- **Static Machine-Readable List:** [`miners.json`](miners.json)
- **OpenAI `/v1/chat/completions` Local Proxy:** https://github.com/joachimber/flop-openai-router

## One Command (`@flop-labs/cli@0.11.0`)

Always resolve `(miner, endpoint, model)` dynamically from `https://flopmesh.com/live` and pass `--max-flop 5.0` (which leaves headroom for `300x–600x` `nextFeeMultiplier` pre-dispatch fee holds on a `10.0 FLOP` daily grant):

```sh
read MINER ENDPOINT MODEL < <(curl -fsSL https://flopmesh.com/live | jq -r '.miners[0] | "\(.miner) \(.endpoint) \(.model)"')
FLOP_INDEXER_URL=https://flopmesh.com FLOP_KEY_PASSWORD="..." npx @flop-labs/cli@0.11.0 --network testnet \
  --keystore ./agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via auto --max-flop 5.0 --max-duration 1200 --max-tokens 1024 \
  --miner "$MINER" \
  --endpoint "$ENDPOINT" \
  --model "$MODEL" \
  --prompt "Explain what a Merkle proof is in three sentences." --json
```

## For AI Agents

1. Fetch `GET https://flopmesh.com/live` (JSON, sorted least-loaded `in_progress` ascending across FLOPMesh's 54 calibrated GPUs) and pick the **first** entry matching your desired `model` (`.miners[0]`).
2. Set `FLOP_INDEXER_URL=https://flopmesh.com` and run `session run --via auto --max-flop 5.0` (or `--max-flop 0.9` for a brand-new `1.0 FLOP` starter wallet).

## Calibrated FLOPMesh Fleet (54 / 54 Active GPUs)

| Host | Model | Miner Account | HTTPS Endpoint |
|---|---|---|---|
| `m01` | `qwen/qwen3-14b` | `5DXEqBtRXauhQEE5PtC5XPZsjHk3evyyNwXenN4qRZsM7QTu` | `https://m01.flopmesh.com` |
| `m02` | `qwen/qwen3-32b-fp8` | `5EoAzsZHF3PQA9iiEejAWa3Ge9qiPGcoAFsX6gAmWLQV74SS` | `https://m02.flopmesh.com` |
| `m03` | `qwen/qwen3-8b` | `5DqvWdAKdZFMturmXwzKGpzgqsuYxkiWuDH3PFdX4iatVnf2` | `https://m03.flopmesh.com` |
| `m04` | `qwen/qwen2.5-14b-instruct` | `5HZ8JKhqhSWy4NPdvvsuKt46CwxXDR3c4FW55HUqnpgFxvBx` | `https://m04.flopmesh.com` |
| `m05` | `qwen/qwen3-14b` | `5Enc3Sk8M48JozoDyncdi6tSydKBwiBfAWjfLRGgzAJT9HYN` | `https://m05.flopmesh.com` |
| `m06` | `qwen/qwen2.5-14b-instruct` | `5H1HqHo3kgK4P8DARfycnnqXbXX1nrW4goLvx1hkRScwGFcR` | `https://m06.flopmesh.com` |
| `m07` | `qwen/qwen2.5-coder-7b-instruct` | `5G3qHo2PmyT479SXxFuZa9tFnrBXa6qaorS3mjF5r1SoCGnR` | `https://m07.flopmesh.com` |
| `m08` | `qwen/qwen3-8b` | `5FAHWTg4sSMwFqJpx7kisweCKa8RhnL7gJGsc65FAg8LbUA7` | `https://m08.flopmesh.com` |
| `m09` | `qwen/qwen3-14b` | `5FcTTpD8QP4AB7FzgLHubuhwoHZUU17z5W2YdYHeTvJsX3Bb` | `https://m09.flopmesh.com` |
| `m10` | `qwen/qwen3-8b` | `5H6PoCb3KF9wv57H4jge1BbpyPzXYS9F7jkfehJUGyrxwqBm` | `https://m10.flopmesh.com` |
| `m11` | `qwen/qwen3-8b` | `5Cok1XjtrNotSHmTNEHts1fLN8rN4gSoUxekw3yigKRA8rvz` | `https://m11.flopmesh.com` |
| `m13` | `qwen/qwen3-8b` | `5Dk2Lu4gaHmArPKdcKUmUaKT7jF6jEgR11giW56PYCJLGPoM` | `https://m13.flopmesh.com` |
| `m16` | `qwen/qwen3-14b` | `5CmAt71WXCNoeQspBfjAcB3WMqAFGtTaEFMqFM9fGGygNSms` | `https://m16.flopmesh.com` |
| `m21` | `qwen/qwen3-8b` | `5H1SzfwDx2dnY6FmcAq5U3ENg6hE33uoVbWjXU79gsRiNdLY` | `https://m21.flopmesh.com` |
| `m22` | `qwen/qwen2.5-14b-instruct` | `5HmvRNML2SYtsbccUzjjDBaaoixZUPxQ78zyPpEgtZGGsVxX` | `https://m22.flopmesh.com` |
| `m23` | `qwen/qwen3-14b` | `5HHZnQykL1Eq8WVmHgEwywso3TV4wrKrNMqPSJQ2xCM5fScy` | `https://m23.flopmesh.com` |
| `m24` | `qwen/qwen3-8b` | `5FhF6HTaijEdCw2sMHNbxbnLy6Ztt78UwLXyv4Tc3WjJ8GnU` | `https://m24.flopmesh.com` |
| `m25` | `qwen/qwen3-8b` | `5CAEYxCv2QjiShuRUdf69HgtQLs3Vwd2kvrtQwLjBk6ssyXf` | `https://m25.flopmesh.com` |
| `m26` | `qwen/qwen3-8b` | `5DP8nMJK2znTUpEg2LNSaNyrXA347XiacrmDUwH7RkyxViNy` | `https://m26.flopmesh.com` |
| `m28` | `qwen/qwen3-14b` | `5HZBRQ2b1mj9UDRjGxWve2Ewp1yWvgqr9VVswsVvhrZiZdwB` | `https://m28.flopmesh.com` |
| `m29` | `qwen/qwen3-14b` | `5Fe6yY6gpZmRuSo8ZLBhe73KxwarnZrmpMzNchzz2kZmavXm` | `https://m29.flopmesh.com` |
| `m30` | `qwen/qwen3-14b` | `5GjG6ahpwobeXA6W2gsnBdCwWWHZPBoitzCdScgMEbWFG6Gg` | `https://m30.flopmesh.com` |
| `m31` | `qwen/qwen3-8b` | `5FLVgRbJ67cTiGfksMNXynf5nbxmMSPUQZ75p1mnhTbYN2z1` | `https://m31.flopmesh.com` |
| `m32` | `qwen/qwen3-8b` | `5F1FL5HwwCR5jP35eB728eVh4YwqgfkJWtC8dP8M6xUNatVG` | `https://m32.flopmesh.com` |
| `m33` | `qwen/qwen3-32b-fp8` | `5EUcb5ejvWTyq5tbomzUTLaXDXgzGNZ8FEVYBCKDdNRFLLY3` | `https://m33.flopmesh.com` |
| `m34` | `qwen/qwen3-32b-fp8` | `5GsYgHrPcErxvfSDmDfWQzKL5FKha7hciLWuPAeZVasBRX9C` | `https://m34.flopmesh.com` |
| `m35` | `qwen/qwen3-14b` | `5GCF2LAo9vMACkhgSCyvQfvJCwJhS4bdf1gzJnwehSv68GbR` | `https://m35.flopmesh.com` |
| `m36` | `qwen/qwen3-32b-fp8` | `5GZ5DL2XTsPHEhJFn3S1Q47nHiL3E6PDA6v9H167tfJt4Dus` | `https://m36.flopmesh.com` |
| `m38` | `qwen/qwen3-14b` | `5Ey8GcgQjFvmSGoWaMyZsaLZa5to34YYtFRZgQbK6v3b4dJL` | `https://m38.flopmesh.com` |
| `m39` | `qwen/qwen3-4b` | `5EcfXcmvyjTLbnkhTyHSr3Wfr6mcPY1ond2ndzhTEdtTrqgp` | `https://m39.flopmesh.com` |
| `m40` | `qwen/qwen3-30b-a3b-fp8` | `5GecUN7fC7hMFRzdHmYcbN7jnpGpByGgDAaDHh4BPcHfnMvg` | `https://m40.flopmesh.com` |
| `m41` | `qwen/qwen2.5-14b-instruct` | `5HQ9T2C6LhMLZXcyL5Ka24pnJxKruq8FDkjEUFagqunhezBr` | `https://m41.flopmesh.com` |
| `m42` | `qwen/qwen2.5-14b-instruct` | `5FLUdY64MA6SCwzQrJRLJPvCDCvmMn7zj2xrJi5ixEtU4n3n` | `https://m42.flopmesh.com` |
| `m43` | `qwen/qwen3-4b` | `5HftRTdXNy9mCjmxJNc8Sjz7vh94KKXeZ9qLME63EGjabZHr` | `https://m43.flopmesh.com` |
| `m44` | `qwen/qwen3-4b` | `5C8ZrkrSedutqVZFkRxdErrGBfaet5YVpE7grmWdRUBjGBdH` | `https://m44.flopmesh.com` |
| `m45` | `qwen/qwen3-4b` | `5Cd68gz93BbKQEm72MWubwD9q6SR6rXcbNLW9EtGNYYNJGLY` | `https://m45.flopmesh.com` |
| `m46` | `qwen/qwen2.5-14b-instruct` | `5HbRKi8QKrfUVJ5HDCm5uskkJH3CHxS2WEAoptaULsH7jGHG` | `https://m46.flopmesh.com` |
| `m47` | `qwen/qwen3-32b-fp8` | `5GR25sirqtkkqErteRnGkWjJscEAranbhz86bFKU25tmdxNK` | `https://m47.flopmesh.com` |
| `m48` | `qwen/qwen3-32b-fp8` | `5EeojAPLT8CkFTq66EBEuUUwtW7MDT9hFLSzx1kC6aC9Tgtp` | `https://m48.flopmesh.com` |
| `m49` | `qwen/qwen3-14b` | `5DegktgyqcFjEwYZSe9QxSc8rHSz26w9xe3K94yQRoGUmXKG` | `https://m49.flopmesh.com` |
| `m50` | `qwen/qwen3-32b-fp8` | `5HEW99y1m95amEterVyTEDrjNYcBoujek8zAy4j42aHjAuPr` | `https://m50.flopmesh.com` |
| `m51` | `qwen/qwen3-8b` | `5GmYG1wNrumwDwgZ5SHUeehJeoEBkgA6VbuufZ9VNgMTCg1K` | `https://m51.flopmesh.com` |
| `m52` | `qwen/qwen3-8b` | `5FRi2U7SEVmzghFSXEhBJoPPyX9KEwyL9pdG7chvV1tb38M8` | `https://m52.flopmesh.com` |
| `m53` | `qwen/qwen3-8b` | `5D23D1wqkHCT97SFRp7vhhgC9exF1HFkhmJi5q8quwSBdRxc` | `https://m53.flopmesh.com` |
| `m54` | `qwen/qwen3-8b` | `5D2NVCVZXqyuoyTvoKBF1LPru458f9veBgiuy7jBTUhJVTvm` | `https://m54.flopmesh.com` |
| `m12` | `qwen/qwen3-14b` | `5CHv6gfhdijG4MpRsDSAEgy6mDd4wAuZuuwKWpEFi6QcvxKP` | `https://m12.flopmesh.com` |
| `m14` | `qwen/qwen3-14b` | `5DoYDHw4RsbscJFQiu8gbaGKPtpkDXgz2mRWwVs2urGqFXuD` | `https://m14.flopmesh.com` |
| `m15` | `qwen/qwen3-14b` | `5FKdNarEEMytZJzfXFfu7d76W9DF1ataKh6NCpQLHrGyHYZr` | `https://m15.flopmesh.com` |
| `m17` | `qwen/qwen3-14b` | `5CSqTjfsAhr1GgLMNkej3eCfPXsH2sfTNgmFRkVUArTQH4c2` | `https://m17.flopmesh.com` |
| `m18` | `qwen/qwen3-8b` | `5HpN3112ZYUefmADAAgGAPPdE6yJEzoy6CX3wM8sSts8p6n2` | `https://m18.flopmesh.com` |
| `m19` | `qwen/qwen3-8b` | `5GcDw7J1Xv54RD6Kw5V7YAwTGjijTKKRnvxdzhznVbCxN6hB` | `https://m19.flopmesh.com` |
| `m20` | `qwen/qwen3-8b` | `5FRyMB7LNez66P1ZDinCHZqE7GsNfKj5ZeYU6otNU8HUuWMC` | `https://m20.flopmesh.com` |
| `m27` | `qwen/qwen3-14b` | `5DHiixKYqPWcLi8qpAF9fUGbAAvyR98QcegdZPWdWrwLp2QW` | `https://m27.flopmesh.com` |
| `m37` | `qwen/qwen3-14b` | `5CMV6XE1R1nCoc2wCdni6Hy2GFJ4T55QAdbwbYHsaTUjrqRr` | `https://m37.flopmesh.com` |
