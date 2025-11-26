---
name: market-intelligence
description: "市场情报追踪 Skill：标的信息周报、行业热点、风险预警、事件日历。覆盖 A 股、港股、美股。"
version: 2.0
---

# 参考文档

- [openbb-apis.md](reference/openbb-apis.md) - OpenBB 统一接口（主数据源）
- [akshare-apis.md](reference/akshare-apis.md) - A 股深度接口（补充数据源）

---

# 核心理念

## 渐进式查询

**不要一次性倾倒所有信息**。按以下层级逐步展示：

```
第1层：摘要概览 → 用户选择感兴趣的部分 → 第2层：详细内容
```

## 职责边界

| ✅ 本 Skill 负责 | ❌ 不负责（交给基本面 Skill） |
|------------------|------------------------------|
| 新闻动态 | 财务报表详情 |
| 分析师评级变动 | 估值计算 |
| 资金流向 | 历史价格分析 |
| 机构持仓变动 | 技术指标 |
| 事件日历 | |

---

# 数据源

## 分层架构

```
┌─────────────────────────────────────────────────┐
│  Layer 1: OpenBB（主数据源）                     │
│  ├─ 统一支持：美股 / 港股 / A股                  │
│  ├─ 新闻、分析师评级                            │
│  └─ 稳定性好，免费无限制                        │
├─────────────────────────────────────────────────┤
│  Layer 2: akshare（A股深度补充）                 │
│  ├─ 北向/南向资金                               │
│  ├─ 龙虎榜、大宗交易                           │
│  ├─ 机构持仓、限售解禁                         │
│  └─ 行业板块资金流向                           │
└─────────────────────────────────────────────────┘
```

## 股票代码格式

| 市场 | 格式 | 示例 |
|------|------|------|
| A 股 | `代码.SS`（沪）/ `代码.SZ`（深）| `600519.SS`（茅台）|
| 港股 | `代码.HK` | `0700.HK`（腾讯）|
| 美股 | 直接代码 | `PDD`（拼多多）|

---

# 查询模式

## 模式一：标的信息周报

### 用途
定期检视持仓公司的信息动态，发现需要关注的变化。

### 第1层：信息摘要

**输入**：股票列表

**输出**：各股本周信息概要 + 可展开选项

```python
from openbb import obb
import akshare as ak

def get_weekly_summary(symbols: list) -> dict:
    """
    获取持仓股票的周度信息摘要
    symbols: [("002415.SZ", "海康威视"), ("PDD", "拼多多"), ("0700.HK", "腾讯")]
    """
    summary = {}
    
    for code, name in symbols:
        stock_info = {"name": name, "code": code}
        
        # A股：使用研报代替新闻（更有价值）
        if code.endswith(".SS") or code.endswith(".SZ"):
            symbol = code[:6]
            
            # 研报
            try:
                reports = ak.stock_research_report_em(symbol=symbol)
                stock_info["report_count"] = len(reports) if not reports.empty else 0
                if not reports.empty:
                    latest = reports.iloc[0]
                    stock_info["latest_report"] = {
                        "title": latest['报告名称'],
                        "rating": latest['东财评级'],
                        "org": latest['机构'],
                        "date": str(latest['日期'])
                    }
            except:
                stock_info["report_count"] = 0
            
            # 北向资金
            try:
                north = ak.stock_hsgt_hold_stock_em(market="北向", indicator="今日排行")
                match = north[north['代码'] == symbol]
                if not match.empty:
                    stock_info["north_change"] = match.iloc[0]['今日增持估计-股数']
            except:
                pass
        
        # 美股/港股：使用 OpenBB
        else:
            try:
                news = obb.news.company(symbol=code.replace(".HK", ""), 
                                        provider="yfinance", limit=10)
                stock_info["news_count"] = len(news.results) if news.results else 0
            except:
                stock_info["news_count"] = 0
            
            try:
                result = obb.equity.estimates.consensus(symbol=code.replace(".HK", ""), 
                                                        provider="yfinance")
                if result.results:
                    stock_info["rating"] = result.results[0].recommendation
            except:
                stock_info["rating"] = None
        
        summary[code] = stock_info
    
    return summary
```

**展示格式**：

```
📋 本周持仓情报 (11.18-11.25)

【海康威视 002415】
  � 研报 2篇 (最新: 增持-国信证券) | 💰 北向 -73万股 ⚠️

【拼多多 PDD】⚡ 
  📰 新闻 5条 | 📊 评级: Buy | 🎯 目标价 $146

【腾讯 0700.HK】
  📰 新闻 3条 | 📊 评级: Strong Buy

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📌 展开详情：
  [1] 茅台  [2] 拼多多  [3] 腾讯
  [A] 全部新闻  [B] 全部评级  [C] 全部资金
```

---

### 第2层：单股详情

**输入**：用户选择某只股票

**输出**：该股票的详细信息

```python
from openbb import obb
import akshare as ak
from datetime import datetime, timedelta

def get_stock_detail(code: str, name: str) -> dict:
    """获取单只股票的详细情报"""
    detail = {"name": name, "code": code}
    
    # 1. 新闻详情
    try:
        news = obb.news.company(symbol=code.replace(".SS", "").replace(".SZ", "").replace(".HK", ""),
                                provider="yfinance", limit=10)
        if news.results:
            detail["news"] = [
                {"date": n.date, "title": n.title, "source": n.source}
                for n in news.results
            ]
    except:
        detail["news"] = []
    
    # 2. 评级变动（美股/港股）
    if not code.endswith(".SS") and not code.endswith(".SZ"):
        try:
            result = obb.equity.estimates.consensus(symbol=code.replace(".HK", ""),
                                                    provider="yfinance")
            if result.results:
                r = result.results[0]
                detail["rating"] = {
                    "recommendation": r.recommendation,
                    "target_price": getattr(r, 'target_price', None)
                }
        except:
            pass
    
    # 3. A股特有数据
    if code.endswith(".SS") or code.endswith(".SZ"):
        symbol = code[:6]
        
        # 北向资金
        try:
            north = ak.stock_hsgt_hold_stock_em(market="北向", indicator="今日排行")
            match = north[north['代码'] == symbol]
            if not match.empty:
                row = match.iloc[0]
                detail["north_holding"] = {
                    "shares": row['今日持股-股数'],
                    "value": row['今日持股-市值'],
                    "ratio": row['今日持股-占流通股比'],
                    "change": row['今日增持估计-股数']
                }
        except:
            pass
        
        # 基金持仓
        try:
            holders = ak.stock_fund_stock_holder(symbol=symbol)
            detail["fund_count"] = len(holders) if not holders.empty else 0
        except:
            pass
    
    return detail
```

**展示格式**：

```
【拼多多 PDD】本周详情

📰 新闻动态 (5条)
  [11-24] Q3财报超预期，营收增长44%
  [11-23] 分析师：低估值+高增长，维持买入
  [11-22] Temu美国市场份额持续扩大
  [11-21] 管理层回应关税风险
  [11-20] 第三季度活跃买家数创新高

📊 分析师评级
  当前共识：Buy
  目标价：$146.35 (当前 $113.49，上涨空间 29%)

🏦 机构动态
  本周无重大持仓变动披露

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📌 更多：[a] 财报日历  [b] 风险提示  [c] 返回摘要
```

---

## 模式二：市场扫描

### 2A. 行业热点

**用途**：发现市场资金流向，捕捉行业机会。

```python
import akshare as ak

def scan_industry_flow():
    """扫描行业资金流向"""
    # 行业板块资金流向
    df = ak.stock_sector_fund_flow_rank(indicator="今日", sector_type="行业资金流")
    
    # 取流入前5
    top_inflow = df.nlargest(5, '今日主力净流入-净额')
    
    return {
        "top_inflow": top_inflow[['名称', '今日主力净流入-净额', '今日涨跌幅']].to_dict('records'),
        "scan_time": datetime.now().strftime("%Y-%m-%d %H:%M")
    }
```

**展示格式**：

```
🔥 行业热点 (本周)

资金流入 TOP5:
  1. 人工智能  +58亿  ▲3.2%
     → 相关：科大讯飞、寒武纪、商汤
  2. 新能源车  +32亿  ▲1.8%
     → 相关：比亚迪、宁德时代
  3. 半导体    +28亿  ▲2.1%
     → 相关：中芯国际、北方华创
  4. 医药生物  +15亿  ▲0.9%
  5. 消费电子  +12亿  ▲1.5%

资金流出 TOP3:
  1. 房地产    -25亿  ▼2.3%
  2. 银行      -18亿  ▼0.8%
  3. 煤炭      -12亿  ▼1.1%

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📌 展开：[1] 人工智能详情  [2] 新能源车详情 ...
```

---

### 2B. 风险预警

**用途**：监控持仓或关注股票的风险事件。

```python
import akshare as ak
from datetime import datetime, timedelta

def scan_risks(watch_list: list = None):
    """
    扫描风险事件
    watch_list: 可选，只关注特定股票，格式 ["600519", "000001"]
    """
    risks = {"unlock": [], "reduction": [], "regulatory": []}
    
    # 1. 限售解禁（未来30天）
    try:
        unlock = ak.stock_restricted_shares_em(symbol="全部")
        # 筛选未来30天
        today = datetime.now()
        future_30 = today + timedelta(days=30)
        # 处理数据...
        risks["unlock"] = unlock.head(10).to_dict('records')
    except:
        pass
    
    # 2. 减持公告
    try:
        reduction = ak.stock_jjjg_em(symbol="减持")
        risks["reduction"] = reduction.head(10).to_dict('records')
    except:
        pass
    
    return risks
```

**展示格式**：

```
⚠️ 风险预警

【限售解禁】未来30天
  11-28  XX科技 (300XXX)  解禁 2.3亿股 (占总股本 15%) ⚠️
  12-05  XX医药 (600XXX)  解禁 0.8亿股 (占总股本 5%)
  12-10  XX电子 (002XXX)  解禁 1.2亿股

【减持公告】近7天
  11-24  XX公司  大股东拟减持不超过 3%
  11-22  XX集团  高管减持 50万股

【其他风险】
  XX公司  收到交易所问询函

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📌 筛选：[A] 仅看持仓  [B] 按解禁规模排序
📌 展开：[1] 解禁详情  [2] 减持详情
```

---

### 2C. 事件日历

**用途**：提前掌握重要事件，做好准备。

```python
from openbb import obb
import akshare as ak

def get_event_calendar(watch_list: list = None):
    """
    获取事件日历
    watch_list: 可选，只关注特定股票
    """
    events = {"earnings": [], "dividends": [], "meetings": []}
    
    # 美股/港股财报日历
    if watch_list:
        for code in watch_list:
            if not code.endswith(".SS") and not code.endswith(".SZ"):
                try:
                    result = obb.equity.price.quote(symbol=code.replace(".HK", ""),
                                                    provider="yfinance")
                    # 获取 calendar 信息
                except:
                    pass
    
    # A股业绩预告
    try:
        forecast = ak.stock_yjyg_em(date="20251231")
        events["earnings_forecast"] = forecast.head(10).to_dict('records')
    except:
        pass
    
    # A股分红派息
    try:
        dividends = ak.stock_fhps_em(date="20251231")
        events["dividends"] = dividends.head(10).to_dict('records')
    except:
        pass
    
    return events
```

**展示格式**：

```
📅 事件日历 (未来2周)

【财报发布】
  11-26  拼多多 PDD    Q3财报 (盘前)  ⭐ 持仓
  11-28  美团 3690.HK  Q3财报
  12-02  茅台 600519   业绩预告截止

【分红除息】
  12-02  茅台 600519   派息 ¥21.91/股  ⭐ 持仓
  12-05  腾讯 0700.HK  派息 HK$3.40/股  ⭐ 持仓

【股东大会】
  11-30  XX公司  临时股东大会

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📌 筛选：[A] 仅看持仓  [B] 按类型筛选
📌 导出：[C] 导出为日历提醒
```

---

# 安装依赖

```bash
pip install openbb akshare
```

# 初始化

```python
from openbb import obb
import akshare as ak

# OpenBB 首次运行会自动构建扩展，可能需要几秒钟
# 无需 API Key，免费使用
```

---

# 常见问题

## Q: OpenBB 和直接用 yfinance 有什么区别？

A: OpenBB 封装了 yfinance 并提供统一接口，且支持自动切换数据源。当一个源失败时可以尝试其他源。

## Q: A 股数据用 OpenBB 还是 akshare？

A: 
- **行情数据**：OpenBB（`600519.SS` 格式）
- **深度数据**（北向、龙虎榜、资金流向）：akshare

## Q: 遇到限流怎么办？

A: 
1. 添加 `time.sleep(1)` 延迟
2. 减少单次查询的股票数量
3. 缓存已查询的数据
