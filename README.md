<p align="center">
  <img src="./assets/readme-cover.webp" alt="AlphaGuard: a sluice gate holding back the sea" width="100%">
</p>

# AlphaGuard

**Describe a trading rule in plain language. A deterministic engine decides whether each trade is allowed.**

[![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?style=flat-square&logo=fastapi&logoColor=white)](backend/)
[![React](https://img.shields.io/badge/React-18-149ECA?style=flat-square&logo=react&logoColor=white)](frontend/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[中文](README_CN.md)

"I'm a VIP user, stop loss at 5%" becomes a structured configuration. From there the language model steps aside: a rule engine checks the trade against the stop-loss and position limits and gives its reason.

> **Learning project, not investment advice.** The trend signal is a 5-day and 20-day moving-average comparison. There is no backtest, and sentiment uses generated sample headlines unless you supply your own.

## How It Works

```mermaid
flowchart LR
    N[Plain-language rule] --> L[GLM-4 parser]
    L --> C[Structured config]
    Y[Yahoo Finance prices] --> M[MA5 and MA20 trend]
    C --> E[Rule engine]
    T[Proposed trade] --> E
    E --> R[Decision and reason]
    R --> P[AI-written report]
    M --> P
```

| Check | Default |
|---|---|
| Stop loss | Sell at a 5% drawdown from entry |
| Position limit | 20% of account balance per trade |
| Fees | 0.3% base rate, with a discount for VIP users |

The rules live in [`rule_engine.py`](backend/rule_engine.py), with [tests](backend/test_rule_engine.py).

## Run the Backend

```bash
git clone https://github.com/MavCui/AlphaGuard-AI-Stock-Prediction-System.git
cd AlphaGuard-AI-Stock-Prediction-System/backend
pip install -r requirements.txt
export ZHIPU_API_KEY=your_key   # optional, enables the AI features
uvicorn app:app --reload --port 8000
```

Open `http://localhost:8000/docs` for the interactive API.

| Endpoint | Purpose |
|---|---|
| `GET /api/stock/{symbol}` | Prices and moving averages |
| `POST /api/evaluate` | Check a trade against the rules |
| `POST /api/ai/parse_rules` | Turn a sentence into a configuration |
| `POST /api/ai/analyze_sentiment` | Score headlines from 0 to 100 |
| `POST /api/ai/generate_report` | Write a short report |

**Frontend:** the React source is included, but its `frontend/src/lib` helpers are missing from the repository, so a fresh clone does not build yet.

## License

[MIT](LICENSE)
