# 全球交易所代码映射

> 来源：yfinance/const.py `_MIC_TO_YAHOO_SUFFIX`

Yahoo Finance 使用特定后缀标识不同交易所。例如 `AAPL`（无后缀）为美股，`0700.HK` 为港股。

## 使用方式

```python
import yfinance as yf

# 美股（无后缀）
apple = yf.Ticker("AAPL")

# 港股（.HK 后缀）
tencent = yf.Ticker("0700.HK")

# 日股（.T 后缀）
toyota = yf.Ticker("7203.T")

# 德股（.DE 后缀）
siemens = yf.Ticker("SIE.DE")
```

## 交易所后缀对照表

### 美洲

| 国家 | 交易所 | MIC | Yahoo 后缀 | 示例 |
|------|--------|-----|-----------|------|
| 美国 | NYSE/NASDAQ | XNYS/XNAS | （无） | AAPL |
| 美国 | CME | XCME | .CME | |
| 加拿大 | Toronto | XTSE | .TO | RY.TO |
| 加拿大 | TSX Venture | XTSX | .V | |
| 加拿大 | NEO | NEOE | .NE | |
| 巴西 | B3 | BVMF | .SA | PETR4.SA |
| 墨西哥 | BMV | XMEX | .MX | |
| 阿根廷 | BCBA | XBUE | .BA | |
| 智利 | Santiago | XSGO | .SN | |
| 哥伦比亚 | BVC | XBOG | .CL | |
| 委内瑞拉 | BVC | XCAR | .CR | |

### 欧洲

| 国家 | 交易所 | MIC | Yahoo 后缀 | 示例 |
|------|--------|-----|-----------|------|
| 英国 | LSE | XLON | .L | HSBA.L |
| 德国 | XETRA | XETR | .DE | SAP.DE |
| 德国 | Frankfurt | XFRA | .F | |
| 德国 | Munich | XMUN | .MU | |
| 德国 | Stuttgart | XSTU | .SG | |
| 法国 | Euronext Paris | XPAR | .PA | MC.PA |
| 荷兰 | Euronext Amsterdam | XAMS | .AS | ASML.AS |
| 比利时 | Euronext Brussels | XBRU | .BR | |
| 西班牙 | BME | BMEX | .MC | ITX.MC |
| 意大利 | Milan | MTAA | .MI | ENI.MI |
| 瑞士 | SIX | XSWX | .SW | NESN.SW |
| 瑞典 | Stockholm | XSTO | .ST | VOLV-B.ST |
| 挪威 | Oslo | XOSL | .OL | EQNR.OL |
| 丹麦 | Copenhagen | XCSE | .CO | NOVO-B.CO |
| 芬兰 | Helsinki | XHEL | .HE | NOKIA.HE |
| 奥地利 | Vienna | XVIE | .VI | |
| 葡萄牙 | Lisbon | XLIS | .LS | |
| 爱尔兰 | Dublin | XDUB | .IR | |
| 希腊 | Athens | XATH | .AT | |
| 波兰 | Warsaw | XWAR | .WA | |
| 匈牙利 | Budapest | XBUD | .BD | |
| 捷克 | Prague | XPRA | .PR | |
| 罗马尼亚 | Bucharest | XBSE | .RO | |
| 土耳其 | Istanbul | XIST | .IS | |
| 冰岛 | Iceland | XICE | .IC | |
| 爱沙尼亚 | Tallinn | XTAL | .TL | |
| 拉脱维亚 | Riga | XRIS | .RG | |
| 立陶宛 | Vilnius | XVIL | .VS | |

### 亚太

| 国家 | 交易所 | MIC | Yahoo 后缀 | 示例 |
|------|--------|-----|-----------|------|
| 中国 | 上海 | XSHG | .SS | 600519.SS |
| 中国 | 深圳 | XSHE | .SZ | 000001.SZ |
| 香港 | HKEX | XHKG | .HK | 0700.HK |
| 日本 | 东京 | XTKS | .T | 7203.T |
| 韩国 | KRX | XKRX | .KS | 005930.KS |
| 韩国 | KOSDAQ | KQKS | .KQ | |
| 台湾 | TWSE | XTAI | .TW | 2330.TW |
| 台湾 | OTC | ROCO | .TWO | |
| 新加坡 | SGX | XSES | .SI | D05.SI |
| 印度 | NSE | XNSE | .NS | RELIANCE.NS |
| 印度 | BSE | XBOM | .BO | |
| 印尼 | IDX | XIDX | .JK | |
| 马来西亚 | Bursa | XKLS | .KL | |
| 泰国 | SET | XBKK | .BK | |
| 菲律宾 | PSE | XPHS | .PS | |
| 越南 | HOSE | XSTC | .VN | |
| 澳大利亚 | ASX | XASX | .AX | BHP.AX |
| 新西兰 | NZX | XNZE | .NZ | |

### 中东与非洲

| 国家 | 交易所 | MIC | Yahoo 后缀 | 示例 |
|------|--------|-----|-----------|------|
| 以色列 | TASE | XTAE | .TA | |
| 沙特 | Tadawul | XTAD | .SAU | |
| 阿联酋 | DFM | XDFM | .AE | |
| 卡塔尔 | QSE | XQAT | .QA | |
| 科威特 | KSE | XKFE | .KW | |
| 埃及 | EGX | XCAI | .CA | |
| 南非 | JSE | XJSE | .JO | |

## 常见问题

### 如何找到正确的股票代码？

```python
import yfinance as yf

# 使用 Search 功能
search = yf.Search("腾讯")
print(search.quotes)  # 查看搜索结果
```

### A股代码规则

- 上海：6 开头 → `.SS` 后缀（如 600519.SS 茅台）
- 深圳：0/3 开头 → `.SZ` 后缀（如 000001.SZ 平安）
- 创业板：300 开头 → `.SZ` 后缀
- 科创板：688 开头 → `.SS` 后缀

**注意**：Yahoo Finance 对 A 股数据支持有限，部分数据可能缺失或延迟。
