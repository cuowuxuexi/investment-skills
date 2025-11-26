# akshare A 股深度数据 API 参考

akshare 提供 A 股特有的深度数据，作为 OpenBB 的补充数据源。

## 安装

```bash
pip install akshare
```

---

## 一、研报与评级

### 1.1 机构研报（推荐）

```python
import akshare as ak

# 个股研报列表
df = ak.stock_research_report_em(symbol="002415")

# 返回字段
# 股票代码, 股票简称, 报告名称, 东财评级, 机构
# 2025/2026/2027-盈利预测-收益, 市盈率, 日期, 报告PDF链接
```

**说明**：比新闻更有价值，包含机构评级和盈利预测。

### 1.2 盈利预测

```python
# 机构盈利预测汇总
df = ak.stock_profit_forecast_ths(symbol="002415")

# 返回字段
# 年度, 预测机构数, 最小值, 均值, 最大值, 行业平均数
```

### 1.3 全球财经快讯

```python
# 全球财经快讯（非个股）
df = ak.stock_info_global_em()

# 返回字段
# 标题, 摘要, 发布时间, 链接
```

---

## 二、资金流向

### 1.1 北向资金持股

```python
import akshare as ak

# 北向持股排行
df = ak.stock_hsgt_hold_stock_em(market="北向", indicator="今日排行")
# indicator: "今日排行" / "5日排行" / "10日排行"

# 返回字段
# 代码, 名称, 今日持股-股数, 今日持股-市值, 今日持股-占流通股比
# 今日增持估计-股数, 今日增持估计-市值
```

### 1.2 北向资金流向

```python
# 北向资金历史净流入
df = ak.stock_hsgt_north_net_flow_in_em(symbol="北上")

# 南向资金历史净流入
df = ak.stock_hsgt_south_net_flow_in_em(symbol="南下")
```

### 1.3 行业板块资金

```python
# 行业资金流向排行
df = ak.stock_sector_fund_flow_rank(indicator="今日", sector_type="行业资金流")

# 返回字段
# 名称, 今日主力净流入-净额, 今日涨跌幅
```

---

## 二、龙虎榜

### 2.1 龙虎榜明细

```python
# 指定日期龙虎榜
df = ak.stock_lhb_detail_em(start_date="20251125", end_date="20251125")

# 返回字段
# 代码, 名称, 上榜原因, 买入额, 卖出额, 净买额
```

### 2.2 龙虎榜统计

```python
# 近期龙虎榜统计
df = ak.stock_lhb_stock_statistic_em(symbol="近一月")
# symbol: "近一月" / "近三月" / "近六月" / "近一年"

# 返回字段
# 代码, 名称, 上榜次数, 买入总额, 卖出总额
```

---

## 三、机构持仓

### 3.1 基金持仓

```python
# 基金持仓某股票
df = ak.stock_fund_stock_holder(symbol="600519")

# 返回字段
# 基金名称, 基金代码, 持仓数量, 占流通股比例, 持股市值, 截止日期
```

---

## 四、风险数据

### 4.1 限售解禁

```python
# 限售解禁一览
df = ak.stock_restricted_shares_em(symbol="全部")

# 单只股票解禁
df = ak.stock_restricted_release_detail_em(symbol="600519")

# 返回字段
# 股票代码, 股票简称, 解禁日期, 解禁数量, 解禁市值
```

### 4.2 减持公告

```python
# 大股东减持公告
df = ak.stock_jjjg_em(symbol="减持")

# 返回字段
# 股票代码, 股票名称, 减持股东, 减持数量, 减持比例
```

---

## 五、事件日历

### 5.1 业绩预告

```python
# 业绩预告
df = ak.stock_yjyg_em(date="20251231")

# 返回字段
# 股票代码, 股票简称, 业绩变动, 预告类型, 公告日期
```

### 5.2 分红派息

```python
# 分红配送方案
df = ak.stock_fhps_em(date="20251231")

# 返回字段
# 股票代码, 股票简称, 每股派息, 除权日, 股权登记日
```

---

## 六、常见问题

### Q: 接口报错怎么办？

A: akshare 接口可能因网站改版而失效，建议：
1. 更新到最新版：`pip install akshare --upgrade`
2. 查看官方文档确认接口名称是否变化

### Q: 返回数据为空？

A: 
1. 检查股票代码格式（A 股用纯数字，如 `600519`）
2. 检查日期格式（`YYYYMMDD`）
3. 部分数据仅交易日有更新

### Q: 请求太慢？

A: akshare 数据来自东方财富等网站爬虫，建议：
1. 添加 `time.sleep(0.5)` 间隔
2. 批量查询时分批处理
