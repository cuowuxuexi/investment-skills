# OpenBB API 参考

OpenBB 是统一金融数据平台，封装了 100+ 数据源。本 Skill 主要使用 `yfinance` provider。

## 安装

```bash
pip install openbb
```

## 初始化

```python
from openbb import obb

# 首次运行会构建扩展（约 10 秒）
# 无需 API Key
```

---

## 股票代码格式

| 市场 | 格式 | 示例 |
|------|------|------|
| 美股 | 直接代码 | `AAPL`, `PDD` |
| 港股 | `代码.HK` | `0700.HK` |
| A股 | `代码.SS`（沪）/ `代码.SZ`（深）| `600519.SS` |

---

## 常用 API

### 1. 行情快照

```python
result = obb.equity.price.quote(symbol="AAPL", provider="yfinance")

# 返回字段
r = result.results[0]
r.symbol        # 代码
r.last_price    # 最新价
r.change_percent # 涨跌幅
```

### 2. 公司新闻

```python
result = obb.news.company(symbol="AAPL", provider="yfinance", limit=10)

# 返回字段
for n in result.results:
    n.title      # 标题
    n.date       # 日期
    n.source     # 来源
    n.url        # 链接
```

### 3. 分析师评级

```python
result = obb.equity.estimates.consensus(symbol="AAPL", provider="yfinance")

# 返回字段
r = result.results[0]
r.recommendation  # buy / hold / sell
r.target_price    # 目标价（可能为 None）
```

### 4. 公司信息

```python
result = obb.equity.profile(symbol="AAPL", provider="yfinance")

# 返回字段
r = result.results[0]
r.name         # 公司名称
r.sector       # 行业
r.market_cap   # 市值
```

### 5. 历史数据

```python
result = obb.equity.price.historical(
    symbol="AAPL",
    provider="yfinance",
    start_date="2025-01-01",
    end_date="2025-11-25"
)

# 返回字段
for r in result.results:
    r.date   # 日期
    r.open   # 开盘
    r.high   # 最高
    r.low    # 最低
    r.close  # 收盘
    r.volume # 成交量
```

---

## Provider 支持情况

| 功能 | yfinance | fmp | intrinio |
|------|----------|-----|----------|
| 行情 | ✅ 免费 | ✅ 需 Key | ✅ 需 Key |
| 新闻 | ✅ 免费 | ✅ 需 Key | ❌ |
| 评级 | ✅ 免费 | ✅ 需 Key | ✅ 需 Key |
| 机构持仓 | ❌ | ✅ 需 Key | ✅ 需 Key |

**注**：本 Skill 主要使用 `yfinance` provider（免费）。

---

## 错误处理

```python
try:
    result = obb.news.company(symbol="AAPL", provider="yfinance", limit=5)
    if result.results:
        # 处理数据
        pass
    else:
        print("无数据")
except Exception as e:
    print(f"查询失败: {e}")
```

---

## 限流说明

OpenBB 本身无限流，但底层数据源（如 yfinance）有限制：

- yfinance：频繁请求可能被封 IP
- 建议：`time.sleep(1)` 间隔请求
