# 投资 Skills

适用于 AI 编程助手的投资分析技能集合，通过 [OpenSkills](https://github.com/numman-ali/openskills) 安装使用。

## 包含技能

| 技能 | 描述 |
|------|------|
| **akshare** | A股数据获取，基于 AKShare 库 |
| **alpha-vantage** | 美股数据，使用 Alpha Vantage API |
| **market-intelligence** | 市场情报追踪：周报、热点、风险预警、事件日历 |
| **yfinance** | 全球股票数据，基于 Yahoo Finance |

## 安装

```bash
# 安装 OpenSkills（如果还没装）
npm i -g openskills

# 安装本技能集
openskills install cuowuxuexi/investment-skills --global

# 同步到 AGENTS.md
openskills sync
```

## 使用

安装后，在 Windsurf/Cursor 等 AI 编程助手中直接说：
- "帮我查询贵州茅台的最新资讯"
- "获取 AAPL 的财务数据"
- "生成本周市场情报周报"

AI 会自动调用对应技能完成任务。

## 许可证

MIT
