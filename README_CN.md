<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="AlphaGuard：挡住海浪的水闸" width="100%">
</p>

# AlphaGuard

**用一句话描述交易规则，由确定性引擎判断每笔交易能否执行。**

[![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?style=flat-square&logo=fastapi&logoColor=white)](backend/)
[![React](https://img.shields.io/badge/React-18-149ECA?style=flat-square&logo=react&logoColor=white)](frontend/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[English](README.md)

「我是 VIP 用户，亏损 5% 止损」会被解析成结构化配置。之后的判断不再经过大模型：规则引擎检查止损与仓位上限，给出结论和理由。

> **学习项目，不构成投资建议。** 趋势信号来自 5 日与 20 日均线的比较，项目没有回测。未提供新闻时，情绪分析使用生成的示例标题。

## 工作方式

```mermaid
flowchart LR
    N[自然语言规则] --> L[GLM-4 解析]
    L --> C[结构化配置]
    Y[Yahoo Finance 行情] --> M[MA5 与 MA20 趋势]
    C --> E[规则引擎]
    T[拟执行交易] --> E
    E --> R[结论与理由]
    R --> P[AI 报告]
    M --> P
```

| 检查项 | 默认值 |
|---|---|
| 止损 | 较入场价回撤 5% 时卖出 |
| 仓位上限 | 单笔不超过账户余额的 20% |
| 手续费 | 基础费率 0.3%，VIP 用户有折扣 |

规则见 [`rule_engine.py`](backend/rule_engine.py)，并附[测试](backend/test_rule_engine.py)。

## 运行后端

```bash
git clone https://github.com/MavCui/AlphaGuard-AI-Stock-Prediction-System.git
cd AlphaGuard-AI-Stock-Prediction-System/backend
pip install -r requirements.txt
export ZHIPU_API_KEY=your_key   # 可选，启用 AI 功能
uvicorn app:app --reload --port 8000
```

打开 `http://localhost:8000/docs` 即可调试接口。

| 接口 | 用途 |
|---|---|
| `GET /api/stock/{symbol}` | 行情与均线 |
| `POST /api/evaluate` | 按规则检查一笔交易 |
| `POST /api/ai/parse_rules` | 把一句话解析为配置 |
| `POST /api/ai/analyze_sentiment` | 为新闻标题打分，0 到 100 |
| `POST /api/ai/generate_report` | 生成简短报告 |

**前端：** 仓库包含 React 源码，但缺少 `frontend/src/lib` 辅助文件，新克隆的代码暂时无法构建。

## 许可证

[MIT](LICENSE)
