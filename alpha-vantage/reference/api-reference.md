# Alpha Vantage API 完整参考

## FundamentalData 类

基本面数据，适用于长期投资研究。

```python
from alpha_vantage.fundamentaldata import FundamentalData
fd = FundamentalData(key='API_KEY', output_format='pandas')
```

| 方法 | 说明 | 返回数据量 |
|------|------|-----------|
| `get_company_overview(symbol)` | 公司概览（55 字段） | 1 条 |
| `get_income_statement_annual(symbol)` | 年度损益表 | ~20 年 |
| `get_income_statement_quarterly(symbol)` | 季度损益表 | ~80 季度 |
| `get_balance_sheet_annual(symbol)` | 年度资产负债表 | ~20 年 |
| `get_balance_sheet_quarterly(symbol)` | 季度资产负债表 | ~80 季度 |
| `get_cash_flow_annual(symbol)` | 年度现金流量表 | ~20 年 |
| `get_cash_flow_quarterly(symbol)` | 季度现金流量表 | ~80 季度 |
| `get_earnings_annual(symbol)` | 年度盈利 | ~20 年 |
| `get_earnings_quarterly(symbol)` | 季度盈利（含预期） | ~80 季度 |
| `get_dividends(symbol)` | 股息历史 | 全部历史 |
| `get_splits(symbol)` | 拆股历史 | 全部历史 |

---

## TimeSeries 类

价格数据。

```python
from alpha_vantage.timeseries import TimeSeries
ts = TimeSeries(key='API_KEY', output_format='pandas')
```

| 方法 | 说明 | 参数 |
|------|------|------|
| `get_intraday(symbol, interval, outputsize)` | 分钟级数据 | interval: 1min/5min/15min/30min/60min |
| `get_daily(symbol, outputsize)` | 日线 | outputsize: compact(100条)/full(全部) |
| `get_daily_adjusted(symbol, outputsize)` | 日线（复权） | |
| `get_weekly(symbol)` | 周线 | |
| `get_weekly_adjusted(symbol)` | 周线（复权） | |
| `get_monthly(symbol)` | 月线 | |
| `get_monthly_adjusted(symbol)` | 月线（复权） | |
| `get_quote_endpoint(symbol)` | 最新报价 | |
| `get_symbol_search(keywords)` | 搜索股票 | |
| `get_market_status()` | 市场状态 | |

---

## 其他类

### TechIndicators - 技术指标

```python
from alpha_vantage.techindicators import TechIndicators
ti = TechIndicators(key='API_KEY', output_format='pandas')
```

50+ 技术指标，包括 SMA, EMA, MACD, RSI, BBANDS 等。

### CryptoCurrencies - 加密货币

```python
from alpha_vantage.cryptocurrencies import CryptoCurrencies
cc = CryptoCurrencies(key='API_KEY', output_format='pandas')
```

### ForeignExchange - 外汇

```python
from alpha_vantage.foreignexchange import ForeignExchange
fx = ForeignExchange(key='API_KEY')
```

### Commodities - 大宗商品

```python
from alpha_vantage.commodities import Commodities
cm = Commodities(key='API_KEY', output_format='pandas')
```

支持：WTI 原油、布伦特原油、天然气、铜、铝、小麦、玉米、棉花、糖、咖啡等。

### EconIndicators - 经济指标

```python
from alpha_vantage.econindicators import EconIndicators
ei = EconIndicators(key='API_KEY', output_format='pandas')
```

支持：GDP、通胀率、失业率、利率、CPI 等宏观经济数据。

---

## 初始化参数

```python
FundamentalData(
    key='API_KEY',           # API 密钥（必需）
    output_format='pandas',  # 输出格式：json/pandas
    indexing_type='date',    # 索引类型：date/integer
    retries=5                # 重试次数
)
```

---

## 异步支持

```python
from alpha_vantage.async_support.timeseries import TimeSeries

async def get_data(symbol):
    ts = TimeSeries(key='API_KEY')
    data, _ = await ts.get_quote_endpoint(symbol)
    await ts.close()
    return data
```
