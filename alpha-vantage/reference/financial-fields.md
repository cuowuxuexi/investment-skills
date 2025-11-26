# Alpha Vantage 财务报表字段说明

## 损益表 (Income Statement)

```python
fd.get_income_statement_quarterly('AAPL')
fd.get_income_statement_annual('AAPL')
```

| 字段 | 说明 |
|------|------|
| `fiscalDateEnding` | 财报截止日期 |
| `reportedCurrency` | 报告货币 |
| `totalRevenue` | 总营收 |
| `costOfRevenue` | 营业成本 |
| `grossProfit` | 毛利润 |
| `operatingExpenses` | 营业费用 |
| `operatingIncome` | 营业利润 |
| `incomeBeforeTax` | 税前利润 |
| `incomeTaxExpense` | 所得税费用 |
| `netIncome` | 净利润 |
| `netIncomeFromContinuingOperations` | 持续经营净利润 |
| `ebit` | 息税前利润 |
| `ebitda` | 息税折旧摊销前利润 |
| `researchAndDevelopment` | 研发费用 |
| `sellingGeneralAndAdministrative` | 销售及管理费用 |
| `interestExpense` | 利息支出 |
| `interestIncome` | 利息收入 |
| `depreciation` | 折旧 |
| `depreciationAndAmortization` | 折旧摊销 |

---

## 资产负债表 (Balance Sheet)

```python
fd.get_balance_sheet_quarterly('AAPL')
fd.get_balance_sheet_annual('AAPL')
```

### 资产

| 字段 | 说明 |
|------|------|
| `totalAssets` | 总资产 |
| `totalCurrentAssets` | 流动资产合计 |
| `cashAndCashEquivalentsAtCarryingValue` | 现金及等价物 |
| `cashAndShortTermInvestments` | 现金及短期投资 |
| `shortTermInvestments` | 短期投资 |
| `currentNetReceivables` | 应收款项净额 |
| `inventory` | 存货 |
| `otherCurrentAssets` | 其他流动资产 |
| `totalNonCurrentAssets` | 非流动资产合计 |
| `propertyPlantEquipment` | 固定资产 |
| `accumulatedDepreciationAmortizationPPE` | 累计折旧 |
| `goodwill` | 商誉 |
| `intangibleAssets` | 无形资产 |
| `intangibleAssetsExcludingGoodwill` | 无形资产（不含商誉） |
| `longTermInvestments` | 长期投资 |
| `otherNonCurrentAssets` | 其他非流动资产 |

### 负债

| 字段 | 说明 |
|------|------|
| `totalLiabilities` | 总负债 |
| `totalCurrentLiabilities` | 流动负债合计 |
| `currentAccountsPayable` | 应付账款 |
| `shortTermDebt` | 短期借款 |
| `currentLongTermDebt` | 一年内到期长期负债 |
| `otherCurrentLiabilities` | 其他流动负债 |
| `totalNonCurrentLiabilities` | 非流动负债合计 |
| `longTermDebt` | 长期借款 |
| `longTermDebtNoncurrent` | 非流动长期负债 |
| `capitalLeaseObligations` | 融资租赁负债 |
| `otherNonCurrentLiabilities` | 其他非流动负债 |

### 股东权益

| 字段 | 说明 |
|------|------|
| `totalShareholderEquity` | 股东权益合计 |
| `commonStock` | 普通股 |
| `commonStockSharesOutstanding` | 流通股数 |
| `retainedEarnings` | 留存收益 |
| `treasuryStock` | 库存股 |
| `accumulatedOtherComprehensiveIncomeLoss` | 累计其他综合收益 |

---

## 现金流量表 (Cash Flow)

```python
fd.get_cash_flow_quarterly('AAPL')
fd.get_cash_flow_annual('AAPL')
```

### 经营活动

| 字段 | 说明 |
|------|------|
| `operatingCashflow` | 经营活动现金流 |
| `netIncome` | 净利润 |
| `depreciationDepletionAndAmortization` | 折旧摊销 |
| `changeInReceivables` | 应收款变动 |
| `changeInInventory` | 存货变动 |
| `changeInAccountPayables` | 应付款变动 |
| `changeInOperatingAssets` | 经营性资产变动 |
| `changeInOperatingLiabilities` | 经营性负债变动 |
| `stockBasedCompensation` | 股份支付 |

### 投资活动

| 字段 | 说明 |
|------|------|
| `cashflowFromInvestment` | 投资活动现金流 |
| `capitalExpenditures` | 资本支出 |
| `paymentsForOperatingActivities` | 经营性支出 |
| `proceedsFromOperatingActivities` | 经营性收入 |

### 融资活动

| 字段 | 说明 |
|------|------|
| `cashflowFromFinancing` | 融资活动现金流 |
| `dividendPayout` | 股息支付 |
| `dividendPayoutCommonStock` | 普通股股息 |
| `dividendPayoutPreferredStock` | 优先股股息 |
| `paymentsForRepurchaseOfCommonStock` | 回购普通股 |
| `paymentsForRepurchaseOfEquity` | 回购权益 |
| `paymentsForRepurchaseOfPreferredStock` | 回购优先股 |
| `proceedsFromIssuanceOfCommonStock` | 发行普通股收入 |
| `proceedsFromIssuanceOfLongTermDebtAndCapitalSecuritiesNet` | 发行长期债务收入 |
| `proceedsFromIssuanceOfPreferredStock` | 发行优先股收入 |
| `proceedsFromRepurchaseOfEquity` | 权益回购收入 |
| `proceedsFromSaleOfTreasuryStock` | 出售库存股收入 |

### 汇总

| 字段 | 说明 |
|------|------|
| `changeInCash` | 现金变动 |
| `changeInCashAndCashEquivalents` | 现金及等价物变动 |
| `changeInExchangeRate` | 汇率变动影响 |

---

## 盈利数据 (Earnings)

```python
fd.get_earnings_quarterly('AAPL')
fd.get_earnings_annual('AAPL')
```

### 年度数据

| 字段 | 说明 |
|------|------|
| `fiscalDateEnding` | 财年截止日期 |
| `reportedEPS` | 报告每股收益 |

### 季度数据

| 字段 | 说明 |
|------|------|
| `fiscalDateEnding` | 季度截止日期 |
| `reportedDate` | 报告发布日期 |
| `reportedEPS` | 报告每股收益 |
| `estimatedEPS` | 预期每股收益 |
| `surprise` | 超预期金额 |
| `surprisePercentage` | 超预期百分比 |

---

## 公司概览 (Company Overview)

```python
fd.get_company_overview('AAPL')
```

### 基本信息

| 字段 | 说明 |
|------|------|
| `Symbol` | 股票代码 |
| `AssetType` | 资产类型 |
| `Name` | 公司名称 |
| `Description` | 公司描述 |
| `CIK` | SEC CIK 编号 |
| `Exchange` | 交易所 |
| `Currency` | 货币 |
| `Country` | 国家 |
| `Sector` | 行业板块 |
| `Industry` | 细分行业 |
| `Address` | 地址 |
| `OfficialSite` | 官网 |
| `FiscalYearEnd` | 财年结束月份 |
| `LatestQuarter` | 最新季度 |
| `FullTimeEmployees` | 全职员工数 |

### 估值指标

| 字段 | 说明 |
|------|------|
| `MarketCapitalization` | 市值 |
| `EBITDA` | EBITDA |
| `PERatio` | 市盈率 |
| `PEGRatio` | PEG 比率 |
| `BookValue` | 每股账面价值 |
| `DividendPerShare` | 每股股息 |
| `DividendYield` | 股息率 |
| `EPS` | 每股收益 |
| `PriceToSalesRatioTTM` | 市销率 |
| `PriceToBookRatio` | 市净率 |
| `EVToRevenue` | EV/营收 |
| `EVToEBITDA` | EV/EBITDA |
| `Beta` | Beta 系数 |

### 盈利能力

| 字段 | 说明 |
|------|------|
| `ProfitMargin` | 利润率 |
| `OperatingMarginTTM` | 营业利润率 |
| `ReturnOnAssetsTTM` | ROA |
| `ReturnOnEquityTTM` | ROE |

### 财务数据

| 字段 | 说明 |
|------|------|
| `RevenueTTM` | 营收（TTM） |
| `GrossProfitTTM` | 毛利润（TTM） |
| `RevenuePerShareTTM` | 每股营收 |
| `DilutedEPSTTM` | 稀释每股收益 |
| `QuarterlyEarningsGrowthYOY` | 季度盈利同比增长 |
| `QuarterlyRevenueGrowthYOY` | 季度营收同比增长 |

### 分析师评级

| 字段 | 说明 |
|------|------|
| `AnalystTargetPrice` | 目标价 |
| `AnalystRatingStrongBuy` | 强烈买入数 |
| `AnalystRatingBuy` | 买入数 |
| `AnalystRatingHold` | 持有数 |
| `AnalystRatingSell` | 卖出数 |
| `AnalystRatingStrongSell` | 强烈卖出数 |

### 股价信息

| 字段 | 说明 |
|------|------|
| `52WeekHigh` | 52 周最高 |
| `52WeekLow` | 52 周最低 |
| `50DayMovingAverage` | 50 日均线 |
| `200DayMovingAverage` | 200 日均线 |
| `SharesOutstanding` | 总股本 |
