# AKShare API 参考

## 股票行情

| 函数 | 说明 | 参数 |
|------|------|------|
| `stock_zh_a_hist()` | A 股历史行情 | symbol, period, start_date, end_date, adjust |
| `stock_zh_a_spot_em()` | A 股实时行情 | 无 |
| `stock_zh_a_hist_min_em()` | A 股分钟行情 | symbol, period, start_date, end_date, adjust |
| `stock_zh_b_spot()` | B 股实时行情 | 无 |
| `stock_hk_spot_em()` | 港股实时行情 | 无 |
| `stock_us_spot_em()` | 美股实时行情 | 无 |

---

## 财务数据

### 财务报表（新浪）

| 函数 | 说明 |
|------|------|
| `stock_financial_report_sina(stock, symbol)` | 三大报表 |

**参数**：
- `stock`: 股票代码，格式 `sh600519` 或 `sz000001`
- `symbol`: `"利润表"` / `"资产负债表"` / `"现金流量表"`

### 财务指标（新浪）

| 函数 | 说明 |
|------|------|
| `stock_financial_abstract(symbol)` | 财务指标摘要（7类80+指标） |
| `stock_financial_analysis_indicator(symbol, start_year)` | 财务分析指标 |

### 财务指标（东方财富）

| 函数 | 说明 |
|------|------|
| `stock_financial_analysis_indicator_em(symbol, indicator)` | 主要财务指标 |

**参数**：
- `symbol`: 股票代码，格式 `600519.SH` 或 `000001.SZ`
- `indicator`: `"按报告期"` / `"按单季度"`

---

## 股票信息

| 函数 | 说明 |
|------|------|
| `stock_info_a_code_name()` | A 股代码名称列表 |
| `stock_info_sh_name_code()` | 上证股票列表 |
| `stock_info_sz_name_code()` | 深证股票列表 |
| `stock_info_bj_name_code()` | 北交所股票列表 |
| `stock_profile_cninfo(symbol)` | 公司简介（巨潮） |

---

## 行业板块

| 函数 | 说明 |
|------|------|
| `stock_board_industry_name_em()` | 行业板块列表 |
| `stock_board_industry_cons_em(symbol)` | 行业板块成分股 |
| `stock_board_industry_hist_em(symbol, period, start_date, end_date, adjust)` | 行业板块历史行情 |

---

## 概念板块

| 函数 | 说明 |
|------|------|
| `stock_board_concept_name_em()` | 概念板块列表 |
| `stock_board_concept_cons_em(symbol)` | 概念板块成分股 |
| `stock_board_concept_hist_em(symbol, period, start_date, end_date, adjust)` | 概念板块历史行情 |

---

## 股东与持仓

| 函数 | 说明 |
|------|------|
| `stock_hold_num_cninfo(date)` | 股东人数统计 |
| `stock_hold_control_cninfo(symbol)` | 实际控制人 |
| `stock_fund_stock_holder(symbol)` | 基金持股 |

---

## 分红与拆股

| 函数 | 说明 |
|------|------|
| `stock_dividend_cninfo(symbol)` | 分红配送 |
| `stock_fhps_em(symbol)` | 分红配送（东方财富） |
| `stock_history_dividend_detail(symbol, date)` | 历史分红明细 |

---

## 指数数据

| 函数 | 说明 |
|------|------|
| `stock_zh_index_spot_em()` | A 股指数实时行情 |
| `stock_zh_index_daily_em(symbol)` | 指数历史行情 |
| `index_stock_cons_csindex(symbol)` | 中证指数成分股 |

**常用指数代码**：
- `000001` - 上证指数
- `399001` - 深证成指
- `399006` - 创业板指
- `000300` - 沪深300
- `000905` - 中证500
- `000852` - 中证1000

---

## 基金数据

| 函数 | 说明 |
|------|------|
| `fund_etf_spot_em()` | ETF 实时行情 |
| `fund_etf_hist_em(symbol, period, start_date, end_date, adjust)` | ETF 历史行情 |
| `fund_open_fund_info_em(symbol, indicator)` | 开放基金信息 |

---

## 宏观经济

| 函数 | 说明 |
|------|------|
| `macro_china_gdp()` | 中国 GDP |
| `macro_china_cpi()` | 中国 CPI |
| `macro_china_ppi()` | 中国 PPI |
| `macro_china_pmi()` | 中国 PMI |
| `macro_china_money_supply()` | 货币供应量 |

---

## 期货数据

| 函数 | 说明 |
|------|------|
| `futures_zh_spot()` | 期货实时行情 |
| `futures_main_sina(symbol)` | 期货主力合约 |
| `futures_zh_daily_sina(symbol)` | 期货日线行情 |

---

## 港股

| 函数 | 说明 |
|------|------|
| `stock_hk_spot_em()` | 港股实时行情 |
| `stock_hk_hist(symbol, period, start_date, end_date, adjust)` | 港股历史行情 |
| `stock_hk_valuation_baidu(symbol, indicator, period)` | 港股估值 |

---

## 沪深港通（北向/南向资金）

| 函数 | 说明 |
|------|------|
| `stock_hsgt_north_net_flow_in_em(symbol)` | 北向资金净流入 |
| `stock_hsgt_north_acc_flow_in_em(symbol)` | 北向资金累计流入 |
| `stock_hsgt_south_net_flow_in_em(symbol)` | 南向资金净流入 |
| `stock_hsgt_south_acc_flow_in_em(symbol)` | 南向资金累计流入 |
| `stock_hsgt_hold_stock_em(market, indicator)` | 北向/南向持股明细 |
| `stock_hsgt_hist_em(symbol)` | 沪深港通历史数据 |

**参数说明**：
- `symbol`: `"北上"` / `"沪股通"` / `"深股通"` / `"南下"` / `"港股通沪"` / `"港股通深"`
- `market`: `"北向"` / `"沪股通"` / `"深股通"`
- `indicator`: `"今日排行"` / `"5日排行"` / `"10日排行"`

---

## 美股

| 函数 | 说明 |
|------|------|
| `stock_us_spot_em()` | 美股实时行情 |
| `stock_us_hist(symbol, period, start_date, end_date, adjust)` | 美股历史行情 |
| `stock_us_daily(symbol, adjust)` | 美股日线 |
