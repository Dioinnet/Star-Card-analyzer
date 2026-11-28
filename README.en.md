# Star Card Analyzer (球星卡价值分析系统)

<p align="center">
  <a href="README.md">中文</a> | <b>English</b>
</p>

<p align="center">
  <img src="assets/app_icon.png" alt="Star Card Analyzer" width="160">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/Streamlit-Web%20UI-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/XGBoost-Pricing%20Engine-189AB4?logo=xgboost&logoColor=white" alt="XGBoost">
  <img src="https://img.shields.io/badge/SHAP-Explainability-1E88E5" alt="SHAP">
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="MIT License">
</p>

An XGBoost-powered sports card pricing system: it parses card attributes
(player / product / refraction / autograph / memorabilia / grading), trains a
pricing model on real market data from eBay and CardHobby, and provides a web
UI for valuation, real CardHobby sold-listing references, and an AI assistant.

## Preview

<p align="center">
  <img src="docs/ui_preview.png" alt="UI Preview" width="720">
</p>

## Features

- 🃏 **Card valuation**: fill in card attributes (player / product / year / refraction / autograph / memorabilia / grading); XGBoost + SHAP return an estimated price, confidence interval, and feature attribution
- 📊 **Real CardHobby sold listings**: browse recent genuine CardHobby sales on the right — flip pages to see what you could actually buy at similar prices
- 🔄 **One-click data refresh**: click a button in the left sidebar to scrape the latest sold data online and retrain the model, with live progress — no command line needed
- 🔑 **Quick API key setup**: paste your key in the sidebar panel (effective immediately) or run a single PowerShell command
- 🖥️ **Desktop quick launch**: double-click the desktop icon / `scripts\start_app.bat` to open the app
- 🤖 **AI valuation assistant**: chat to evaluate cards (one-click sync of the card in the form — just ask "what's this card worth?"), identify obscure players, and look up CardHobby sales (optionally powered by any OpenAI-compatible LLM such as DeepSeek)
- 🔌 **REST API**: `/evaluate` for valuation and `/api/agent/chat` for the AI assistant — easy to integrate with other apps

## How It Works

1. **Pick a card**: one-click fill from a real CardHobby sold-listing sample in the left sidebar, or enter attributes manually (player / product / year / refraction / serial number / autograph / memorabilia / grading)
2. **Evaluate**: click "🔍 开始评估" — the model returns a USD estimate, confidence interval, and SHAP feature attribution
3. **Compare**: check real CardHobby sales in CNY on the right (≈ ×7.25 conversion), then keep chatting with the AI assistant for follow-ups

## Quick Start (pretrained model included — no scraping or training required)

> The repo ships with a pretrained model (`models/`) and real sold data (`data/`) — you can evaluate cards right after cloning.

**Requirements**: Python 3.10+, [download here](https://www.python.org/downloads/) (on Windows, check "Add python.exe to PATH" during installation)

```bash
# 1. Clone the repo
git clone https://github.com/Dioinnet/Star-Card-analyzer.git
cd Star-Card-analyzer

# 2. Install (Windows: double-click scripts\install.bat; macOS/Linux: bash scripts/install.sh)
#    Equivalent manual steps:
python -m venv venv
venv\Scripts\python -m pip install -r requirements.txt   # macOS/Linux: venv/bin/python
venv\Scripts\python -m playwright install chromium       # only needed for data scraping; skip for valuation

# 3. Launch the web UI
streamlit run app.py
```

Open **http://localhost:8501** in your browser.

### Desktop Quick Launch (Windows)

Double-click `scripts\start_app.bat` to start. For daily use, create a desktop
shortcut (right-click the file → Send to → Desktop), and set its icon to
`assets\app_icon.ico`.

### Refreshing Data (one click in the UI)

Open the "🔄 更新数据（采集 + 重训）" panel in the left sidebar and click
"🚀 开始更新数据" to scrape the latest CardHobby / eBay sales and retrain the
model, with live progress and no command line. For the CLI approach, see
"Optional: Refreshing Data & Retraining" below.

## Enabling the AI Assistant (optional, requires your own LLM API key)

The app works without it — the assistant automatically falls back to a
configuration-guidance mode.

**Quick setup (choose one)**:

- UI: launch the app → "🔑 AI 助手 API Key" panel in the left sidebar → pick a provider, paste your key → save (effective immediately, no restart)
- PowerShell: run `powershell -File scripts\set_api_key.ps1` and paste the key when prompted (or pass `-Key` directly)

The traditional way (edit `agent.env` manually):

```bash
# Copy the template (Windows: copy agent.env.example agent.env)
cp agent.env.example agent.env
# Edit agent.env, uncomment and fill in your LLM API key, then restart the app
```

Any **OpenAI-compatible API** is supported (DeepSeek / Qwen / Kimi / Zhipu GLM / OpenAI):

| Variable | Required | Default | Notes |
|----------|----------|---------|-------|
| `OPENAI_API_KEY` | Yes | - | Your LLM API key |
| `OPENAI_BASE_URL` | No | `https://api.deepseek.com` | Endpoint URL — check your provider's docs on whether `/v1` is needed |
| `AGENT_MODEL` | No | `deepseek-chat` | Model name |

Environment variables (which take precedence over agent.env) also work:
`$env:OPENAI_API_KEY = "sk-..."` (PowerShell) or `export OPENAI_API_KEY=sk-...` (bash).

> Currency note: model estimates are in USD; CardHobby references are in CNY
> (≈ ×7.25). The assistant labels currencies explicitly in its replies.

## Optional: Refreshing Data & Retraining

The pretrained model works out of the box; refresh the data and retrain
whenever you want to track the latest market.

### Data Collection

```bash
python scripts\build_comps_db.py --players 15     # scrape 15 top players (default)
python scripts\build_comps_db.py --skip-ebay      # CardHobby only (recommended for networks in China)
python scripts\build_comps_db.py --ebay-pages 2 --cardhobby-pages 30
python scripts\build_comps_db.py --ebay-login     # log in to eBay to unlock sold data (optional)
```

Outputs: `data/ebay_comps_database.csv` (USD) and `data/cardhobby_comps_database.csv` (CNY).

### Training

```bash
python train.py
```

### Platform Notes

- **CardHobby**: public endpoints `/market/auction` (live auctions) and
  `/market/timeout` (ending soon); only records **with bids (bids>0)** are kept
  as genuine price signals
- **eBay**: the web frontend is protected by Akamai anti-bot (plain requests get
  403 instantly); the scraper has a three-tier fallback chain
  `requests → curl_cffi → playwright (headed browser)`. Sold-listing filters
  trigger a login wall for China-region IPs and automatically fall back to
  regular search (active listings). Run `--ebay-login` first to persist a login
  session if you need sold data
- For networks in China, CardHobby-first collection (`--skip-ebay`) is
  recommended; refresh eBay manually on demand

## REST API

```bash
# Start the API server
uvicorn src.api.main:app --host 0.0.0.0 --port 8000
```

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health check (is the model ready) |
| POST | `/evaluate` | Card valuation (18 fields: player / product / year / refraction / serial / autograph / memorabilia / grading, etc.) |
| POST | `/api/agent/chat` | AI assistant chat (OpenAI-compatible message format with tool calling; degrades gracefully without an LLM key) |

## Tech Stack

- **Model**: XGBoost regression (pricing) + SHAP (feature attribution)
- **UI**: Streamlit (custom glaze-gradient + glassmorphism design system)
- **Data**: CardHobby / eBay real sold-data scraping (Playwright + curl_cffi fallback chain)
- **API**: FastAPI + Uvicorn
- **AI assistant**: OpenAI-compatible API + function calling (player identification / CardHobby reference lookup)

## Running Tests

```bash
python scripts\verify_bouknight_form.py    # form fill + valuation regression (needs the pretrained model)
python scripts\verify_cardhobby_only.py    # CardHobby-only rendering + degraded chat panel
python scripts\verify_agent_api.py         # /api/agent/chat endpoint behavior
python scripts\verify_ai_lookup.py         # AI online player identification (needs network)
```

> Do NOT set OPENAI_API_KEY in the test environment (the verification scripts
> intentionally exercise the degraded path to avoid real LLM calls).

## Project Structure

```
app.py                            # Streamlit UI (branded header + valuation form + results + AI assistant)
train.py                          # End-to-end training script
assets/                           # App icon (app_icon.png / app_icon.ico)
docs/                             # UI preview screenshots
scripts/build_comps_db.py         # Real sold-data scraper (title → attribute parsing)
scripts/update_all.py             # One-click data refresh + model retraining
scripts/set_api_key.ps1           # Quick API key setup (PowerShell)
scripts/start_app.bat             # One-click Windows launcher
scripts/install.bat / install.sh  # One-click installer (cross-platform)
src/scrapers/                     # Scrapers (eBay three-tier fallback / cardhobby)
src/scrapers/data_pipeline.py     # Data cleaning pipeline (title parsing / dedup / outlier removal)
src/features/card_encoder.py      # Feature encoder
src/models/pricing_engine.py      # XGBoost pricing engine (with SHAP attribution)
src/services/pricing_service.py   # Single source of truth for evaluation (reused by API / Agent / UI)
src/assistant/                    # AI assistant (player identification + CardHobby reference + LLM agent)
src/api/main.py                   # FastAPI: /health /evaluate /api/agent/chat
data/                             # Sold-listing database (CSV, includes real data used for pretraining)
models/                           # Pretrained models (joblib)
agent.env.example                 # LLM config template (copy to agent.env and fill in)
```

## Disclaimer

The scraping module is for learning and research purposes only. eBay's Terms of
Service prohibit unauthorized automated scraping — please throttle your request
rate; consider the official eBay API or a data provider in production.
Valuation results are for entertainment and reference only and do not
constitute investment advice.

## License

[MIT](LICENSE)