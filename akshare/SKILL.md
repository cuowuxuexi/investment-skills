---
name: akshare
description: "获取 A 股/港股通市场数据：股票行情、财务报表、财务指标、南北向资金。用于 A 股长期投资研究。"
---

# 参考文档

- [api-reference.md](reference/api-reference.md) - 核心 API 参考
- [financial-fields.md](reference/financial-fields.md) - 财务报表字段说明

# 核心优势

| 维度 | AKShare |
|------|---------|
| **数据范围** | A 股、港股、美股、期货、基金、债券、宏观经济 |
| **财务数据历史** | **1998 年至今（27 年）** |
| **API 密钥** | **不需要** |
| **调用限制** | **无明确限制** |
| **数据源** | 东方财富、新浪、同花顺等 |

# 适用场景

- A 股历史行情查询
- 财务报表分析（三大报表）
- 财务指标对比（ROE、毛利率等）
- 行业/板块数据
- 基金、ETF 数据
- **港股通/沪深港通** 资金流向

# 不适用

- 实时行情（有延迟）
- 高频交易数据

# 安装

```bash
# 国内镜像（推荐）
pip install akshare -i https://mirrors.aliyun.com/pypi/simple/ --trusted-host=mirrors.aliyun.com

# 或直接安装
pip install akshare --upgrade
```

# 核心 API

## 1. 导入

```python
import akshare as ak
```

## 2. A 股历史行情

```python
# 获取历史日线（前复权）
df = ak.stock_zh_a_hist(
    symbol="000001",           # 股票代码（不带市场前缀）
    period="daily",            # daily/weekly/monthly
    start_date="20200101",     # 开始日期
    end_date="20241125",       # 结束日期
    adjust="qfq"               # qfq前复权/hfq后复权/空字符串不复权
)
```

**返回字段**：

| 字段 | 说明 |
|------|------|
| `日期` | 交易日期 |
| `股票代码` | 股票代码 |
| `开盘` | 开盘价 |
| `收盘` | 收盘价 |
| `最高` | 最高价 |
| `最低` | 最低价 |
| `成交量` | 成交量（股） |
| `成交额` | 成交额（元） |
| `振幅` | 振幅（%） |
| `涨跌幅` | 涨跌幅（%） |
| `涨跌额` | 涨跌额 |
| `换手率` | 换手率（%） |

## 3. 财务报表（三大报表）

```python
# 利润表
df = ak.stock_financial_report_sina(stock="sh600519", symbol="利润表")

# 资产负债表
df = ak.stock_financial_report_sina(stock="sh600519", symbol="资产负债表")

# 现金流量表
df = ak.stock_financial_report_sina(stock="sh600519", symbol="现金流量表")
```

**注意**：`stock` 参数需要带市场前缀（sh/sz）

**数据范围**：1998 年至今，约 100+ 期报表

## 4. 财务指标摘要

```python
df = ak.stock_financial_abstract(symbol="600519")
```

**返回指标分类**：
- 常用指标
- 每股指标
- 盈利能力
- 成长能力
- 收益质量
- 财务风险
- 营运能力

## 5. 财务分析-主要指标（东方财富）

```python
# 按报告期
df = ak.stock_financial_analysis_indicator_em(symbol="600519.SH", indicator="按报告期")

# 按单季度
df = ak.stock_financial_analysis_indicator_em(symbol="600519.SH", indicator="按单季度")
```

**注意**：`symbol` 需要带市场后缀（.SH/.SZ）

## 6. 股票列表

```python
# A 股列表
df = ak.stock_info_a_code_name()

# 获取所有 A 股代码
codes = df['code'].tolist()
```

## 7. 实时行情

```python
# A 股实时行情
df = ak.stock_zh_a_spot_em()
```

## 8. 行业板块

```python
# 行业板块列表
df = ak.stock_board_industry_name_em()

# 行业板块成分股
df = ak.stock_board_industry_cons_em(symbol="小金属")
```

## 9. 概念板块

```python
# 概念板块列表
df = ak.stock_board_concept_name_em()

# 概念板块成分股
df = ak.stock_board_concept_cons_em(symbol="华为概念")
```

# 港股通/沪深港通数据

## 10. 北向资金（沪股通+深股通）

```python
# 北向资金净流入（每日）
df = ak.stock_hsgt_north_net_flow_in_em(symbol="北上")

# 北向资金累计流入
df = ak.stock_hsgt_north_acc_flow_in_em(symbol="沪股通")  # 或 "深股通"

# 北向持股明细（个股）
df = ak.stock_hsgt_hold_stock_em(market="北向", indicator="今日排行")
```

## 11. 南向资金（港股通）

```python
# 南向资金净流入
df = ak.stock_hsgt_south_net_flow_in_em(symbol="南下")

# 南向资金累计流入
df = ak.stock_hsgt_south_acc_flow_in_em(symbol="港股通沪")  # 或 "港股通深"

# 港股通持股明细
df = ak.stock_hsgt_hold_stock_em(market="沪股通", indicator="今日排行")
```

## 12. 港股行情

```python
# 港股实时行情
df = ak.stock_hk_spot_em()

# 港股历史行情
df = ak.stock_hk_hist(
    symbol="00700",           # 腾讯（不带 .HK）
    period="daily",
    start_date="20200101",
    end_date="20241125",
    adjust="qfq"
)
```

**港股代码规则**（akshare）：
- 格式：纯数字，5 位（如 `00700` 腾讯）
- 不需要 `.HK` 后缀

# 股票代码格式

| 场景 | 格式 | 示例 |
|------|------|------|
| `stock_zh_a_hist` | 纯数字 | `000001` |
| `stock_financial_report_sina` | sh/sz + 代码 | `sh600519` |
| `stock_financial_analysis_indicator_em` | 代码 + .SH/.SZ | `600519.SH` |

**A 股代码规则**：
- 上海主板：600xxx, 601xxx, 603xxx, 605xxx
- 深圳主板：000xxx, 001xxx
- 创业板：300xxx, 301xxx
- 科创板：688xxx
- 北交所：8xxxxx, 4xxxxx

# 常见问题处理

## 批量获取需加延迟

```python
import time

codes = ['000001', '000002', '000858']
for code in codes:
    df = ak.stock_zh_a_hist(symbol=code, period="daily", start_date="20240101", end_date="20241125")
    # 处理数据...
    time.sleep(0.5)  # 避免请求过快
```

## 数据类型转换

```python
# 数值列可能是字符串，需要转换
df['营业收入'] = pd.to_numeric(df['营业收入'], errors='coerce')
```

## 日期格式

AKShare 返回的日期格式通常为 `YYYYMMDD` 字符串：

```python
df['报告日'] = pd.to_datetime(df['报告日'], format='%Y%m%d')
```

# 代码模板

## 获取茅台近 5 年季度营收

```python
import akshare as ak
import pandas as pd

df = ak.stock_financial_report_sina(stock="sh600519", symbol="利润表")

# 转换日期
df['报告日'] = pd.to_datetime(df['报告日'], format='%Y%m%d')

# 筛选近 5 年
df = df[df['报告日'] >= '2020-01-01']
df = df.sort_values('报告日')

# 显示营业收入
for _, row in df.iterrows():
    revenue = float(row['营业收入']) / 1e8
    print(f"{row['报告日'].strftime('%Y-%m-%d')}: {revenue:.2f} 亿元")
```

## 获取股票基本信息

```python
import akshare as ak

# 获取 A 股列表
df = ak.stock_info_a_code_name()
print(df.head())

# 搜索包含"茅台"的股票
df[df['name'].str.contains('茅台')]
```

## 对比多只股票的 ROE

```python
import akshare as ak
import pandas as pd

codes = ['600519', '000858', '002304']  # 茅台、五粮液、洋河
names = ['贵州茅台', '五粮液', '洋河股份']

for code, name in zip(codes, names):
    df = ak.stock_financial_abstract(symbol=code)
    roe = df[df['指标'] == '加权净资产收益率(%)'].iloc[:, 2:7]
    print(f"{name}: {roe.values}")
```
