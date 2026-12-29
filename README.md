<p align="center">
  <img src="./assets/readme-cover.webp" alt="AlphaGuard: a sluice gate holding back the sea" width="100%">
</p>

# AlphaGuard

[中文](README_CN.md)

**The model may read your rule. It may not decide your trade.**

Tell AlphaGuard how you trade, in a sentence. A language model turns that sentence into numbers, then leaves the room. A small deterministic engine takes every decision from there, and says why.

<p align="center">
  <img src="./assets/figure-verdicts.svg" alt="Three trade tickets and their verdicts. A VIP trade at 10 percent of balance is a BUY with a $1.50 fee. A position down 5 percent is a SELL. A trade at 25 percent of balance is a REJECT." width="100%">
</p>

## One sentence, one boundary

```text
"I'm a VIP user, stop loss at 5%"

      │  language model: reads
      ▼
{ "user_level": "VIP", "stop_loss_threshold": -0.05 }

══════╪═══════════════════════════  no model past this line
      ▼
  rule engine: decides  →  BUY · SELL · REJECT, with a reason
```

The engine checks in a fixed order, and the order is the policy:

1. **Stop loss.** A position down 5% from entry is sold. Nothing overrides this.
2. **Position limit.** A trade above 20% of the balance is rejected.
3. **Fee.** What remains is a buy, at 0.3%, or half that for VIP users.

The same trade always gets the same answer. That is easy to test, and [four tests](backend/test_rule_engine.py) do. The whole policy fits in [one short file](backend/rule_engine.py).

## Run it

```bash
git clone https://github.com/MavCui/AlphaGuard-AI-Stock-Prediction-System.git
cd AlphaGuard-AI-Stock-Prediction-System/backend
pip install -r requirements.txt
export ZHIPU_API_KEY=your_key   # optional, enables the AI features
uvicorn app:app --reload --port 8000
```

Then open `http://localhost:8000/docs`. The rule engine works without an API key.

<details>
<summary><b>API endpoints</b></summary>

| Endpoint | Purpose |
|---|---|
| `GET /api/stock/{symbol}` | Prices with 5-day and 20-day moving averages |
| `POST /api/evaluate` | Check a trade against the rules |
| `POST /api/ai/parse_rules` | Turn a sentence into a configuration |
| `POST /api/ai/analyze_sentiment` | Score headlines from 0 to 100 |
| `POST /api/ai/generate_report` | Write a short report |

</details>

## Before you rely on it

This is a learning project, not investment advice. The trend signal is a plain moving-average comparison, there is no backtest, and sentiment uses generated sample headlines unless you supply your own. The React source is included, but its `frontend/src/lib` helpers are missing, so the frontend does not build from a fresh clone.

## Licence

[MIT](LICENSE)
