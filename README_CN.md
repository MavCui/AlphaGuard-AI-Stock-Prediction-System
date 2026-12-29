<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="AlphaGuard：挡住海水的水闸" width="100%">
</p>

# AlphaGuard

[English](README.md)

**模型可以读懂你的规则，但不能替你做交易决定。**

用一句话说清你怎么交易。语言模型把这句话变成几个数字，随后离场；此后的每个判断都由一段确定性的规则代码完成，并给出理由。

<p align="center">
  <img src="./assets/figure-verdicts-zh.svg" alt="三张交易单和引擎判定：VIP 用户、占仓位 10% 的交易为 BUY，手续费 1.50 美元；浮亏 5% 的持仓为 SELL；占仓位 25% 的交易为 REJECT。" width="100%">
</p>

## 一句话，一条边界

```text
“我是 VIP 用户，止损 5%”

      │  语言模型：负责读
      ▼
{ "user_level": "VIP", "stop_loss_threshold": -0.05 }

══════╪═══════════════════════════  模型到此为止
      ▼
  规则引擎：负责判  →  BUY · SELL · REJECT，并附理由
```

引擎按固定顺序检查，顺序本身就是策略：

1. **止损。** 持仓较入场价下跌 5%，卖出。没有任何规则能越过它。
2. **仓位上限。** 单笔超过账户余额的 20%，拒绝。
3. **手续费。** 前两关都通过才是买入，费率 0.3%，VIP 减半。

同一笔交易永远得到同一个答案，因此容易测试。[四个测试](backend/test_rule_engine.py)覆盖了这些路径，全部策略写在[一个短文件](backend/rule_engine.py)里。

## 运行

```bash
git clone https://github.com/MavCui/AlphaGuard-AI-Stock-Prediction-System.git
cd AlphaGuard-AI-Stock-Prediction-System/backend
pip install -r requirements.txt
export ZHIPU_API_KEY=your_key   # 可选，用于启用 AI 功能
uvicorn app:app --reload --port 8000
```

打开 `http://localhost:8000/docs` 即可调试。规则引擎不需要 API Key。

<details>
<summary><b>接口列表</b></summary>

| 接口 | 用途 |
|---|---|
| `GET /api/stock/{symbol}` | 行情与 5 日、20 日均线 |
| `POST /api/evaluate` | 用规则检查一笔交易 |
| `POST /api/ai/parse_rules` | 把一句话转成配置 |
| `POST /api/ai/analyze_sentiment` | 给新闻标题打 0 到 100 分 |
| `POST /api/ai/generate_report` | 生成简短报告 |

</details>

## 使用前须知

这是学习项目，不构成投资建议。趋势信号只是均线比较，没有做过回测；不自行提供新闻时，情绪分析使用生成的示例标题。React 源码已包含在内，但缺少 `frontend/src/lib`，新克隆的仓库暂时无法构建前端。

## 许可证

[MIT](LICENSE)
