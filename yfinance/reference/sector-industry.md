# 行业分类映射

> 来源：yfinance/const.py `SECTOR_INDUSTY_MAPPING`

## 行业分类结构

Yahoo Finance 使用两级分类：**Sector（板块）** → **Industry（行业）**

```python
import yfinance as yf

ticker = yf.Ticker("AAPL")
info = ticker.info

print(info.get("sector"))    # Technology
print(info.get("industry"))  # Consumer Electronics
```

---

## 完整分类列表

### Basic Materials（基础材料）

- Agricultural Inputs - 农业投入品
- Aluminum - 铝
- Building Materials - 建筑材料
- Chemicals - 化工
- Coking Coal - 焦煤
- Copper - 铜
- Gold - 黄金
- Lumber & Wood Production - 木材生产
- Other Industrial Metals & Mining - 其他工业金属
- Other Precious Metals & Mining - 其他贵金属
- Paper & Paper Products - 纸及纸制品
- Silver - 白银
- Specialty Chemicals - 特种化学品
- Steel - 钢铁

### Communication Services（通信服务）

- Advertising Agencies - 广告代理
- Broadcasting - 广播
- Electronic Gaming & Multimedia - 电子游戏与多媒体
- Entertainment - 娱乐
- Internet Content & Information - 互联网内容与信息
- Publishing - 出版
- Telecom Services - 电信服务

### Consumer Cyclical（可选消费）

- Apparel Manufacturing - 服装制造
- Apparel Retail - 服装零售
- Auto & Truck Dealerships - 汽车经销商
- Auto Manufacturers - 汽车制造
- Auto Parts - 汽车零部件
- Department Stores - 百货商店
- Footwear & Accessories - 鞋类及配饰
- Furnishings, Fixtures & Appliances - 家具与家电
- Gambling - 博彩
- Home Improvement Retail - 家装零售
- Internet Retail - 电商零售
- Leisure - 休闲
- Lodging - 住宿
- Luxury Goods - 奢侈品
- Packaging & Containers - 包装容器
- Personal Services - 个人服务
- Recreational Vehicles - 休闲车辆
- Residential Construction - 住宅建筑
- Resorts & Casinos - 度假村与赌场
- Restaurants - 餐饮
- Specialty Retail - 专业零售
- Textile Manufacturing - 纺织制造
- Travel Services - 旅游服务

### Consumer Defensive（必需消费）

- Beverages - Brewers - 啤酒
- Beverages - Non-Alcoholic - 非酒精饮料
- Beverages - Wineries & Distilleries - 葡萄酒与烈酒
- Confectioners - 糖果
- Discount Stores - 折扣店
- Education & Training Services - 教育培训
- Farm Products - 农产品
- Food Distribution - 食品分销
- Grocery Stores - 杂货店
- Household & Personal Products - 家居及个护
- Packaged Foods - 包装食品
- Tobacco - 烟草

### Energy（能源）

- Oil Gas Drilling - 油气钻探
- Oil Gas E P - 油气勘探生产
- Oil Gas Equipment Services - 油气设备服务
- Oil Gas Integrated - 综合油气
- Oil Gas Midstream - 油气中游
- Oil Gas Refining Marketing - 油气炼化销售
- Thermal Coal - 动力煤
- Uranium - 铀

### Financial Services（金融服务）

- Asset Management - 资产管理
- Banks Diversified - 综合银行
- Banks Regional - 区域银行
- Capital Markets - 资本市场
- Credit Services - 信贷服务
- Financial Conglomerates - 金融集团
- Financial Data Stock Exchanges - 金融数据与交易所
- Insurance Brokers - 保险经纪
- Insurance Diversified - 综合保险
- Insurance Life - 人寿保险
- Insurance Property Casualty - 财产险
- Insurance Reinsurance - 再保险
- Insurance Specialty - 专业保险
- Mortgage Finance - 抵押贷款
- Shell Companies - 壳公司

### Healthcare（医疗保健）

- Biotechnology - 生物技术
- Diagnostics Research - 诊断研究
- Drug Manufacturers General - 药品制造（通用）
- Drug Manufacturers Specialty Generic - 药品制造（专科/仿制）
- Health Information Services - 医疗信息服务
- Healthcare Plans - 医疗保险计划
- Medical Care Facilities - 医疗机构
- Medical Devices - 医疗器械
- Medical Distribution - 医药分销
- Medical Instruments Supplies - 医疗器材供应
- Pharmaceutical Retailers - 药品零售

### Industrials（工业）

- Aerospace Defense - 航空航天与国防
- Airlines - 航空公司
- Airports Air Services - 机场与航空服务
- Building Products Equipment - 建筑产品设备
- Business Equipment Supplies - 商业设备
- Conglomerates - 综合企业
- Consulting Services - 咨询服务
- Electrical Equipment Parts - 电气设备
- Engineering Construction - 工程建设
- Farm Heavy Construction Machinery - 农业与工程机械
- Industrial Distribution - 工业分销
- Infrastructure Operations - 基础设施运营
- Integrated Freight Logistics - 综合货运物流
- Marine Shipping - 海运
- Metal Fabrication - 金属加工
- Pollution Treatment Controls - 环保治理
- Railroads - 铁路
- Rental Leasing Services - 租赁服务
- Security Protection Services - 安保服务
- Specialty Business Services - 专业商业服务
- Specialty Industrial Machinery - 专用工业机械
- Staffing Employment Services - 人力资源服务
- Tools Accessories - 工具与配件
- Trucking - 公路运输
- Waste Management - 废物管理

### Real Estate（房地产）

- Real Estate Development - 房地产开发
- Real Estate Diversified - 综合房地产
- Real Estate Services - 房地产服务
- Reit Diversified - 多元化 REIT
- Reit Healthcare Facilities - 医疗 REIT
- Reit Hotel Motel - 酒店 REIT
- Reit Industrial - 工业 REIT
- Reit Mortgage - 抵押 REIT
- Reit Office - 办公 REIT
- Reit Residential - 住宅 REIT
- Reit Retail - 零售 REIT
- Reit Specialty - 专业 REIT

### Technology（科技）

- Communication Equipment - 通信设备
- Computer Hardware - 计算机硬件
- Consumer Electronics - 消费电子
- Electronic Components - 电子元器件
- Electronics Computer Distribution - 电子产品分销
- Information Technology Services - IT 服务
- Scientific Technical Instruments - 科学仪器
- Semiconductor Equipment Materials - 半导体设备材料
- Semiconductors - 半导体
- Software Application - 应用软件
- Software Infrastructure - 基础软件
- Solar - 太阳能

### Utilities（公用事业）

- Utilities Diversified - 综合公用事业
- Utilities Independent Power Producers - 独立发电商
- Utilities Regulated Electric - 受监管电力
- Utilities Regulated Gas - 受监管燃气
- Utilities Regulated Water - 受监管供水
- Utilities Renewable - 可再生能源公用事业

---

## 按行业筛选股票

```python
import yfinance as yf

# 使用 Sector 和 Industry 类
sector = yf.Sector("technology")
print(sector.top_companies)

industry = yf.Industry("semiconductors")
print(industry.top_companies)
```
