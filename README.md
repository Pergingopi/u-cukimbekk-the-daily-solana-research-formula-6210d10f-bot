# The Daily Solana Research Formula

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A practical AI workflow formula for automating daily Solana market
research and alerting: named sources, an ordered daily loop, threshold
alerts with tiered routing and dedup, and failure handling that fails
loud.

`main.py` writes that formula (585 characters) to `/output/entry.txt`,
deterministically, on every run.

## The entry

> SOL DAILY, cron 06:00 UTC: 1) CoinGecko price/volume, Helius whale flows + new pairs via webhooks, Birdeye DEX volume, LunarCrush sentiment, Solscan verifies whale wallets; 2) GPT-5 scores momentum, whale moves, funding vs 7d baseline; 3) Telegram alert if SOL ±5%/24h, whale >$1M, funding >0.1%/8h, or new pair +200% volume — whale >$5M or SOL ±10% also pages PagerDuty; 4) Redis dedup 6h per signal, single digest 18:00 UTC, every score logged to Postgres; 5) retry 3x exponential backoff on 429, cache last-good, PagerDuty page if any feed missing twice. Weekends run the same loop.

## Run

```sh
python3 main.py /output
```

## License

MIT — see [LICENSE](LICENSE).
