# 财务报表字段完整列表

> 来源：yfinance/const.py `fundamentals_keys`

## 损益表 (Income Statement)

```python
ticker.income_stmt
ticker.quarterly_income_stmt
ticker.ttm_income_stmt
```

### 收入相关
- `TotalRevenue` - 总营收
- `OperatingRevenue` - 营业收入
- `CostOfRevenue` - 营业成本
- `GrossProfit` - 毛利润
- `ExciseTaxes` - 消费税

### 营业费用
- `TotalExpenses` - 总费用
- `OperatingExpense` - 营业费用
- `SellingGeneralAndAdministration` - 销售及管理费用
- `GeneralAndAdministrativeExpense` - 管理费用
- `SellingAndMarketingExpense` - 销售费用
- `ResearchAndDevelopment` - 研发费用
- `DepreciationAndAmortizationInIncomeStatement` - 折旧摊销
- `OtherOperatingExpenses` - 其他营业费用

### 营业利润
- `OperatingIncome` - 营业利润
- `TotalOperatingIncomeAsReported` - 报告营业利润

### 利息与其他收支
- `NetInterestIncome` - 净利息收入
- `InterestIncome` - 利息收入
- `InterestExpense` - 利息支出
- `InterestExpenseNonOperating` - 非营业利息支出
- `OtherIncomeExpense` - 其他收支
- `OtherNonOperatingIncomeExpenses` - 其他非营业收支

### 税前利润
- `PretaxIncome` - 税前利润
- `EBIT` - 息税前利润
- `EBITDA` - 息税折旧摊销前利润
- `NormalizedEBITDA` - 调整后 EBITDA

### 所得税
- `TaxProvision` - 所得税费用
- `TaxRateForCalcs` - 计算税率

### 净利润
- `NetIncome` - 净利润
- `NetIncomeCommonStockholders` - 归属普通股东净利润
- `NetIncomeContinuousOperations` - 持续经营净利润
- `NetIncomeFromContinuingOperationNetMinorityInterest` - 扣除少数股东净利润
- `MinorityInterests` - 少数股东权益

### 每股收益
- `BasicEPS` - 基本每股收益
- `DilutedEPS` - 稀释每股收益
- `NormalizedBasicEPS` - 调整后基本 EPS
- `NormalizedDilutedEPS` - 调整后稀释 EPS
- `BasicAverageShares` - 基本股份数
- `DilutedAverageShares` - 稀释股份数
- `DividendPerShare` - 每股股息

### 特殊项目
- `TotalUnusualItems` - 异常项目合计
- `SpecialIncomeCharges` - 特殊收入/费用
- `RestructuringAndMergernAcquisition` - 重组与并购费用
- `ImpairmentOfCapitalAssets` - 资产减值
- `WriteOff` - 核销

---

## 资产负债表 (Balance Sheet)

```python
ticker.balance_sheet
ticker.quarterly_balance_sheet
```

### 流动资产
- `CurrentAssets` - 流动资产合计
- `CashAndCashEquivalents` - 现金及等价物
- `CashCashEquivalentsAndShortTermInvestments` - 现金及短期投资
- `OtherShortTermInvestments` - 其他短期投资
- `AccountsReceivable` - 应收账款
- `GrossAccountsReceivable` - 应收账款总额
- `AllowanceForDoubtfulAccountsReceivable` - 坏账准备
- `Receivables` - 应收款项
- `NotesReceivable` - 应收票据
- `Inventory` - 存货
- `RawMaterials` - 原材料
- `WorkInProcess` - 在制品
- `FinishedGoods` - 产成品
- `PrepaidAssets` - 预付资产
- `RestrictedCash` - 受限现金

### 非流动资产
- `TotalNonCurrentAssets` - 非流动资产合计
- `NetPPE` - 固定资产净值
- `GrossPPE` - 固定资产总额
- `AccumulatedDepreciation` - 累计折旧
- `LandAndImprovements` - 土地及改良
- `BuildingsAndImprovements` - 建筑及改良
- `MachineryFurnitureEquipment` - 机器设备
- `ConstructionInProgress` - 在建工程
- `Goodwill` - 商誉
- `OtherIntangibleAssets` - 其他无形资产
- `GoodwillAndOtherIntangibleAssets` - 商誉及无形资产
- `LongTermEquityInvestment` - 长期股权投资
- `InvestmentsAndAdvances` - 投资及垫款
- `InvestmentProperties` - 投资性房产

### 总资产
- `TotalAssets` - 总资产

### 流动负债
- `CurrentLiabilities` - 流动负债合计
- `AccountsPayable` - 应付账款
- `Payables` - 应付款项
- `CurrentDebt` - 短期借款
- `CurrentDebtAndCapitalLeaseObligation` - 短期债务及租赁
- `CommercialPaper` - 商业票据
- `CurrentNotesPayable` - 应付短期票据
- `IncomeTaxPayable` - 应交所得税
- `CurrentDeferredRevenue` - 递延收入（流动）
- `CurrentAccruedExpenses` - 应计费用

### 非流动负债
- `TotalNonCurrentLiabilitiesNetMinorityInterest` - 非流动负债合计
- `LongTermDebt` - 长期借款
- `LongTermDebtAndCapitalLeaseObligation` - 长期债务及租赁
- `LongTermCapitalLeaseObligation` - 长期融资租赁
- `NonCurrentDeferredTaxesLiabilities` - 递延税负债
- `NonCurrentDeferredRevenue` - 递延收入（非流动）
- `EmployeeBenefits` - 员工福利负债
- `NonCurrentPensionAndOtherPostretirementBenefitPlans` - 养老金负债

### 总负债
- `TotalLiabilitiesNetMinorityInterest` - 总负债

### 股东权益
- `StockholdersEquity` - 股东权益合计
- `CommonStockEquity` - 普通股权益
- `CommonStock` - 普通股
- `AdditionalPaidInCapital` - 资本公积
- `RetainedEarnings` - 留存收益
- `TreasuryStock` - 库存股
- `MinorityInterest` - 少数股东权益
- `TotalEquityGrossMinorityInterest` - 总权益（含少数股东）

### 关键指标
- `TotalDebt` - 总债务
- `NetDebt` - 净债务
- `TangibleBookValue` - 有形账面价值
- `NetTangibleAssets` - 净有形资产
- `WorkingCapital` - 营运资本
- `InvestedCapital` - 投入资本
- `TotalCapitalization` - 总资本
- `ShareIssued` - 已发行股份
- `OrdinarySharesNumber` - 普通股数量

---

## 现金流量表 (Cash Flow)

```python
ticker.cashflow
ticker.quarterly_cashflow
ticker.ttm_cashflow
```

### 经营活动现金流
- `OperatingCashFlow` - 经营活动现金流
- `CashFlowFromContinuingOperatingActivities` - 持续经营现金流
- `NetIncomeFromContinuingOperations` - 持续经营净利润
- `DepreciationAmortizationDepletion` - 折旧摊销
- `Depreciation` - 折旧
- `AmortizationOfIntangibles` - 无形资产摊销
- `DeferredIncomeTax` - 递延所得税
- `StockBasedCompensation` - 股份支付
- `ChangeInWorkingCapital` - 营运资本变动
- `ChangeInReceivables` - 应收款变动
- `ChangesInAccountReceivables` - 应收账款变动
- `ChangeInInventory` - 存货变动
- `ChangeInPayable` - 应付款变动
- `ChangeInAccountPayable` - 应付账款变动
- `ChangeInPrepaidAssets` - 预付资产变动

### 投资活动现金流
- `InvestingCashFlow` - 投资活动现金流
- `CashFlowFromContinuingInvestingActivities` - 持续投资现金流
- `CapitalExpenditure` - 资本支出
- `PurchaseOfPPE` - 购买固定资产
- `SaleOfPPE` - 出售固定资产
- `NetPPEPurchaseAndSale` - 固定资产净购买
- `PurchaseOfBusiness` - 收购企业
- `SaleOfBusiness` - 出售企业
- `PurchaseOfInvestment` - 购买投资
- `SaleOfInvestment` - 出售投资
- `NetInvestmentPurchaseAndSale` - 投资净购买
- `PurchaseOfIntangibles` - 购买无形资产

### 融资活动现金流
- `FinancingCashFlow` - 融资活动现金流
- `CashFlowFromContinuingFinancingActivities` - 持续融资现金流
- `IssuanceOfDebt` - 发行债务
- `RepaymentOfDebt` - 偿还债务
- `NetIssuancePaymentsOfDebt` - 债务净发行
- `LongTermDebtIssuance` - 发行长期债务
- `LongTermDebtPayments` - 偿还长期债务
- `ShortTermDebtIssuance` - 发行短期债务
- `ShortTermDebtPayments` - 偿还短期债务
- `IssuanceOfCapitalStock` - 发行股票
- `RepurchaseOfCapitalStock` - 回购股票
- `CommonStockIssuance` - 发行普通股
- `CommonStockPayments` - 回购普通股
- `CashDividendsPaid` - 支付股息
- `CommonStockDividendPaid` - 支付普通股股息
- `PreferredStockDividendPaid` - 支付优先股股息

### 现金变动汇总
- `FreeCashFlow` - 自由现金流
- `ChangesInCash` - 现金变动
- `BeginningCashPosition` - 期初现金
- `EndCashPosition` - 期末现金
- `EffectOfExchangeRateChanges` - 汇率变动影响

### 补充信息
- `InterestPaidSupplementalData` - 支付利息
- `IncomeTaxPaidSupplementalData` - 支付所得税
