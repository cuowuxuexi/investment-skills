---
name: yfinance
description: "获取美股/港股基本面数据：公司信息、财务报表、估值指标、分析师评级。用于长期投资研究。"
---

# 参考文档

- [financial-fields.md](reference/financial-fields.md) - 财务报表完整字段列表（300+ 字段）
- [exchange-codes.md](reference/exchange-codes.md) - 全球交易所代码映射
- [sector-industry.md](reference/sector-industry.md) - 行业分类完整列表

# 适用场景

- **美股** 基本面研究
- **港股** 基本面研究
- 获取历史财务报表（年度/季度）
- 查看估值指标和分析师评级
- 获取长期历史价格趋势

# 不适用

- 短线交易/技术分析
- 期权策略
- A 股数据（请用 akshare）
- 实时行情（数据有 15-20 分钟延迟）

# 重要限制：数据范围

| 数据类型 | 可用范围 | 说明 |
|---------|---------|------|
| `quarterly_income_stmt` | **仅最近 5 个季度** | 约 1 年多 |
| `quarterly_balance_sheet` | **仅最近 5 个季度** | |
| `quarterly_cashflow` | **仅最近 5 个季度** | |
| `income_stmt` (年度) | **最近 5 年** | |
| `balance_sheet` (年度) | **最近 5 年** | |
| `cashflow` (年度) | **最近 5 年** | |
| `history()` 价格数据 | **最长可追溯到上市日** | 历史价格无限制 |

**如需更长历史财务数据**：
- SEC EDGAR API（美股 10-K/10-Q 原始财报）
- 付费数据源（Bloomberg、FactSet、Capital IQ）

# 安装

```bash
pip install yfinance
```

# 核心 API

## 1. 创建 Ticker 对象

```python
import yfinance as yf

# 美股（无后缀）
ticker = yf.Ticker("AAPL")

# 港股（.HK 后缀）
ticker_hk = yf.Ticker("0700.HK")  # 腾讯
ticker_hk = yf.Ticker("9988.HK")  # 阿里巴巴
ticker_hk = yf.Ticker("1810.HK")  # 小米
ticker_hk = yf.Ticker("9618.HK")  # 京东
```

**港股代码规则**：
- 格式：`代码.HK`
- 代码前面的 0 不能省略（如腾讯是 `0700.HK` 不是 `700.HK`）

## 2. 公司基本信息

```python
info = ticker.info  # 返回 dict
```

**常用字段**：

| 字段 | 说明 |
|------|------|
| `shortName` | 公司简称 |
| `longName` | 公司全称 |
| `sector` | 所属行业 |
| `industry` | 细分行业 |
| `country` | 国家 |
| `fullTimeEmployees` | 员工数 |
| `marketCap` | 市值 |
| `enterpriseValue` | 企业价值 |
| `trailingPE` | 滚动市盈率 |
| `forwardPE` | 预期市盈率 |
| `priceToBook` | 市净率 |
| `dividendYield` | 股息率 |
| `profitMargins` | 利润率 |
| `returnOnEquity` | ROE |
| `debtToEquity` | 负债权益比 |
| `currentPrice` | 当前价格 |
| `fiftyTwoWeekHigh` | 52周最高 |
| `fiftyTwoWeekLow` | 52周最低 |

## 3. 财务报表

### 损益表（Income Statement）

```python
# 年度
income_stmt = ticker.income_stmt           # DataFrame，列为年份
# 季度
quarterly_income = ticker.quarterly_income_stmt
# TTM（过去12个月）
ttm_income = ticker.ttm_income_stmt
```

**主要行项目**：
- `Total Revenue` - 总营收
- `Gross Profit` - 毛利润
- `Operating Income` - 营业利润
- `Net Income` - 净利润
- `EBITDA` - 息税折旧摊销前利润
- `Basic EPS` - 基本每股收益

### 资产负债表（Balance Sheet）

```python
balance_sheet = ticker.balance_sheet
quarterly_balance = ticker.quarterly_balance_sheet
```

**主要行项目**：
- `Total Assets` - 总资产
- `Total Liabilities Net Minority Interest` - 总负债
- `Stockholders Equity` - 股东权益
- `Total Debt` - 总债务
- `Cash And Cash Equivalents` - 现金及等价物
- `Net Tangible Assets` - 净有形资产

### 现金流量表（Cash Flow）

```python
cashflow = ticker.cashflow
quarterly_cashflow = ticker.quarterly_cashflow
ttm_cashflow = ticker.ttm_cashflow
```

**主要行项目**：
- `Operating Cash Flow` - 经营活动现金流
- `Investing Cash Flow` - 投资活动现金流
- `Financing Cash Flow` - 融资活动现金流
- `Free Cash Flow` - 自由现金流
- `Capital Expenditure` - 资本支出

## 4. 分析师评级与目标价

```python
# 分析师目标价
targets = ticker.analyst_price_targets
# 返回 dict: {'current', 'low', 'high', 'mean', 'median'}

# 推荐评级汇总
recommendations = ticker.recommendations_summary
# 返回 DataFrame: strongBuy, buy, hold, sell, strongSell

# 评级变动历史
upgrades = ticker.upgrades_downgrades
```

## 5. 历史价格

```python
# 获取历史数据
hist = ticker.history(period="5y")  # 5年数据
hist = ticker.history(start="2020-01-01", end="2024-01-01")

# 返回 DataFrame，列: Open, High, Low, Close, Volume, Dividends, Stock Splits
```

**period 参数**：`1d`, `5d`, `1mo`, `3mo`, `6mo`, `1y`, `2y`, `5y`, `10y`, `ytd`, `max`

**interval 参数**：`1d`（日线，默认）, `1wk`（周线）, `1mo`（月线）

## 6. 股息与拆股

```python
dividends = ticker.dividends      # Series: 历史股息
splits = ticker.splits            # Series: 历史拆股
actions = ticker.actions          # DataFrame: 股息+拆股合并
```

## 7. 批量获取多只股票

```python
# 方式1：Tickers 对象
tickers = yf.Tickers("AAPL MSFT GOOG")
tickers.tickers["AAPL"].info

# 方式2：download 函数（仅获取价格）
data = yf.download(["AAPL", "MSFT", "GOOG"], period="1y")
```

# 常见问题处理

## 字段缺失/None 值

Yahoo 数据不保证所有字段都有值，访问前检查：

```python
pe = info.get("trailingPE")  # 用 get 避免 KeyError
if pe is not None:
    print(f"PE: {pe}")
```

## 请求频率限制

Yahoo 会对高频请求限流，建议：
- 批量获取时加入延迟：`time.sleep(0.5)`
- 使用 `yf.download()` 批量获取价格比循环 `Ticker.history()` 更高效

## 数据更新频率

- **价格数据**：延迟 15-20 分钟
- **财务数据**：财报发布后更新，可能有 1-2 天延迟
- **info 字段**：部分字段可能过期或缺失

## 时区问题

历史价格的 index 为 `DatetimeIndex`，默认带时区信息：

```python
hist.index = hist.index.tz_localize(None)  # 去除时区
```

# 代码模板

## 获取公司概览

```python
import yfinance as yf

def get_company_overview(symbol: str) -> dict:
    ticker = yf.Ticker(symbol)
    info = ticker.info
    return {
        "name": info.get("longName"),
        "sector": info.get("sector"),
        "industry": info.get("industry"),
        "market_cap": info.get("marketCap"),
        "employees": info.get("fullTimeEmployees"),
        "pe_ratio": info.get("trailingPE"),
        "price_to_book": info.get("priceToBook"),
        "dividend_yield": info.get("dividendYield"),
        "roe": info.get("returnOnEquity"),
    }
```

## 获取财务报表

```python
import yfinance as yf

def get_financials(symbol: str) -> dict:
    ticker = yf.Ticker(symbol)
    return {
        "income_stmt": ticker.income_stmt,
        "balance_sheet": ticker.balance_sheet,
        "cashflow": ticker.cashflow,
    }
```

## 对比多家公司估值

```python
import yfinance as yf
import pandas as pd

def compare_valuations(symbols: list) -> pd.DataFrame:
    data = []
    for sym in symbols:
        info = yf.Ticker(sym).info
        data.append({
            "symbol": sym,
            "name": info.get("shortName"),
            "market_cap": info.get("marketCap"),
            "pe": info.get("trailingPE"),
            "pb": info.get("priceToBook"),
            "dividend_yield": info.get("dividendYield"),
        })
    return pd.DataFrame(data)
```
