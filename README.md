# Crypto signal bot (GitHub Actions + website)

Scans the top Binance USDT coins every 5 minutes, sends Telegram signals, tracks every trade to its stop-loss or target,
and publishes a dashboard. Analysis only: it never places orders and gives no financial advice.

## Files
| File | Purpose |
|---|---|
| `signal_once.py` | The bot (one run per scheduled job) |
| `config.json` | Settings you can edit without touching code (see Help page) |
| `backtest.py` | 1h crypto backtest: ATR vs SMC exits, score bands, concept scorecard |
| `history.py` | Multi-market study on daily candles (crypto, forex, indices, stocks, commodities) |
| `index.html` | Dashboard (open trades, record, market, performance) |
| `live.html` | Scanner and live analyzer |
| `help.html` | Glossary, settings and troubleshooting |
| `.github/workflows/signals.yml` | Runs the bot every 5 minutes |
| `.github/workflows/backtest.yml`, `history.yml` | Manual studies (Actions > Run workflow) |

## Setup
1. Repository secrets: `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`. Optional: `TELEGRAM_STATUS_TOKEN` (separate bot for status and reports), `TELEGRAM_STATUS_CHAT_ID`.
2. Settings > Pages: deploy from branch `main`, folder `/ (root)`.
3. Run **Crypto signals** once from the Actions tab. The `data` branch (record and dashboard data) is created automatically.
4. Optional exact 5-minute timing: a cron-job.org job that POSTs `{"ref":"main"}` to
   `https://api.github.com/repos/<owner>/<repo>/actions/workflows/signals.yml/dispatches`
   with a fine-grained token that has Actions read and write on this repository.

The repository name is detected automatically (website and Telegram links), so renaming or copying the repository needs no code change.
