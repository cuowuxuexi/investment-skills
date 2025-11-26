---
name: alpha-vantage
description: "获取美股基本面数据：公司信息、财务报表（20年历史）、估值指标。用于长期投资研究，弥补 yfinance 数据范围限制。"
---

# 参考文档

- [api-reference.md](reference/api-reference.md) - API 完整参考
- [financial-fields.md](reference/financial-fields.md) - 财务报表字段说明

# 与 yfinance 对比

| 维度 | Alpha Vantage | yfinance |
|------|---------------|----------|
| **季度财务数据** | **20 年（~80 条）** | 仅 5 个季度 |
| **年度财务数据** | **20+ 年** | 仅 5 年 |
| **API 密钥** | **需要**（免费申请） | 不需要 |
| **调用限制** | 5 次/分钟，500 次/天（免费版） | 无明确限制 |
| **数据延迟** | 15 分钟 | 15-20 分钟 |

**建议**：需要长历史财务数据时用 Alpha Vantage，快速查询用 yfinance。

# 适用场景

- 获取 **长历史** 财务报表（2005 年至今）
- 分析营收/利润的长期趋势
- 计算多年同比/环比增长
- 公司估值指标查询

# 不适用

- 短线交易（调用频率受限）
- A 股/港股数据
- 实时行情

# 重要限制

| 限制类型 | 免费版额度 |
|---------|-----------|
| API 调用频率 | **5 次/分钟** |
| 每日调用次数 | **500 次/天** |
| 高级数据 | 需付费 |

# 安装与配置

```bash
pip install alpha_vantage pandas
```

**获取 API 密钥**：https://www.alphavantage.co/support/#api-key

# 核心 API

## 1. 初始化

```python
from alpha_vantage.fundamentaldata import FundamentalData
from alpha_vantage.timeseries import TimeSeries

API_KEY = '9S9JS6M7GIPUTCQ1'

# 基本面数据（返回 pandas DataFrame）
fd = FundamentalData(key=API_KEY, output_format='pandas')

# 价格数据
ts = TimeSeries(key=API_KEY, output_format='pandas')
```

## 2. 公司概览

```python
data, _ = fd.get_company_overview('AAPL')
```

**返回 55 个字段**，包括：

| 字段 | 说明 |
|------|------|
| `Symbol` | 股票代码 |
| `Name` | 公司名称 |
| `Sector` | 所属行业 |
| `Industry` | 细分行业 |
| `MarketCapitalization` | 市值 |
| `PERatio` | 市盈率 |
| `PEGRatio` | PEG 比率 |
| `BookValue` | 每股账面价值 |
| `DividendYield` | 股息率 |
| `EPS` | 每股收益 |
| `ProfitMargin` | 利润率 |
| `ReturnOnEquityTTM` | ROE（TTM） |
| `RevenuePerShareTTM` | 每股营收（TTM） |
| `52WeekHigh` | 52 周最高价 |
| `52WeekLow` | 52 周最低价 |
| `AnalystTargetPrice` | 分析师目标价 |
| `AnalystRatingBuy` | 买入评级数 |
| `AnalystRatingHold` | 持有评级数 |
| `AnalystRatingSell` | 卖出评级数 |

## 3. 财务报表

### 损益表（Income Statement）

```python
# 年度
annual_income, _ = fd.get_income_statement_annual('AAPL')

# 季度（约 80 条，20 年历史）
quarterly_income, _ = fd.get_income_statement_quarterly('AAPL')
```

### 资产负债表（Balance Sheet）

```python
annual_balance, _ = fd.get_balance_sheet_annual('AAPL')
quarterly_balance, _ = fd.get_balance_sheet_quarterly('AAPL')
```

### 现金流量表（Cash Flow）

```python
annual_cashflow, _ = fd.get_cash_flow_annual('AAPL')
quarterly_cashflow, _ = fd.get_cash_flow_quarterly('AAPL')
```

### 盈利数据（Earnings）

```python
annual_earnings, _ = fd.get_earnings_annual('AAPL')
quarterly_earnings, _ = fd.get_earnings_quarterly('AAPL')
```

## 4. 股息与拆股

```python
dividends, _ = fd.get_dividends('AAPL')
splits, _ = fd.get_splits('AAPL')
```

## 5. 历史价格

```python
# 日线（compact=最近100天，full=全部历史）
daily, _ = ts.get_daily('AAPL', outputsize='full')

# 周线
weekly, _ = ts.get_weekly('AAPL')

# 月线
monthly, _ = ts.get_monthly('AAPL')

# 复权数据
daily_adj, _ = ts.get_daily_adjusted('AAPL', outputsize='full')
```

## 6. 搜索股票

```python
results, _ = ts.get_symbol_search('Apple')
```

# 常见问题处理

## API 频率限制

```python
import time

symbols = ['AAPL', 'MSFT', 'GOOG']
for sym in symbols:
    data, _ = fd.get_company_overview(sym)
    # 处理数据...
    time.sleep(12)  # 每分钟最多 5 次，间隔 12 秒
```

## 数据格式

Alpha Vantage 返回的 DataFrame 索引可能异常，建议重置：

```python
data, _ = fd.get_income_statement_quarterly('AAPL')
data = data.reset_index(drop=True)
data['fiscalDateEnding'] = pd.to_datetime(data['fiscalDateEnding'])
data = data.sort_values('fiscalDateEnding')
```

## 数值类型转换

财务数据返回为字符串，需要转换：

```python
data['totalRevenue'] = pd.to_numeric(data['totalRevenue'], errors='coerce')
```

# 代码模板

## 获取 2020-2025 季度营收

```python
from alpha_vantage.fundamentaldata import FundamentalData
import pandas as pd

API_KEY = '9S9JS6M7GIPUTCQ1'
fd = FundamentalData(key=API_KEY, output_format='pandas')

data, _ = fd.get_income_statement_quarterly('AAPL')
data['fiscalDateEnding'] = data['fiscalDateEnding'].astype(str)
data = data[(data['fiscalDateEnding'] >= '2020-01-01') & 
            (data['fiscalDateEnding'] <= '2025-12-31')]
data = data.sort_values('fiscalDateEnding')

for _, row in data.iterrows():
    revenue = float(row['totalRevenue']) / 1e9
    print(f"{row['fiscalDateEnding']}: ${revenue:.2f}B")
```

## 公司基本信息概览

```python
from alpha_vantage.fundamentaldata import FundamentalData

API_KEY = '9S9JS6M7GIPUTCQ1'
fd = FundamentalData(key=API_KEY, output_format='pandas')

data, _ = fd.get_company_overview('AAPL')
print(f"公司: {data['Name'].values[0]}")
print(f"行业: {data['Sector'].values[0]} - {data['Industry'].values[0]}")
print(f"市值: ${float(data['MarketCapitalization'].values[0])/1e9:.0f}B")
print(f"PE: {data['PERatio'].values[0]}")
print(f"ROE: {float(data['ReturnOnEquityTTM'].values[0])*100:.1f}%")
```
