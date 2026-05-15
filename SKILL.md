---
name: china-financial-data
description: 统一中国金融市场数据接口，整合 AkShare、mootdx(通达信)、Tushare Pro、pywencai(同花顺i问财)、THSDK(同花顺SDK)、腾讯财经、巨潮资讯(CNINFO) 七大免费/开源数据源。覆盖A股/港股/期货/基金/指数的实时行情、历史K线（含5分钟/15分钟/30分钟/60分钟）、财务数据、板块分析、资金流向、龙虎榜、技术指标、公告研报、ETF数据、自然语言选股等全维度量化数据需求。
metadata:
  agent_created: true
  version: "1.1.0"
  created: "2026-05-13"
  target: A股指数ETF量化策略（恒生科技ETF 513180）
---

# 🇨🇳 中国金融市场统一数据接口

> 七大免费/开源数据源一站式覆盖 A 股量化研究全场景

---

## 🎯 数据源速查决策表

根据你的需求快速定位最佳数据源：

| 需求场景 | 首选 | 备选 | 说明 |
|---------|------|------|------|
| **5分钟K线（ETF）** | AkShare | THSDK | AkShare东方财富源最稳定，THSDK需要账号 |
| **日线/周线/月线历史** | AkShare | Tushare > mootdx | AkShare零门槛，mootdx需本地通达信 |
| **实时行情快照** | THSDK | AkShare | THSDK延迟最低（3秒Tick），AkShare ~5秒 |
| **财务报表（三大表）** | Tushare | AkShare > 巨潮 | Tushare财报字段最全 |
| **资金流向（主力/北向）** | AkShare | mootdx | 东方财富资金数据最常用 |
| **龙虎榜** | AkShare | Tushare | AkShare龙虎榜数据最及时 |
| **技术指标（MACD/RSI等）** | 自行计算 | THSDK | 建议原始K线+自己算指标 |
| **自然语言选股** | pywencai | THSDK.wencai_nlp | pywencai零门槛，THSDK需登录 |
| **板块/行业分析** | AkShare | THSDK | 东方财富板块分类更细分 |
| **ETF持仓/净值** | AkShare | Tushare | AkShare覆盖ETF数据全面 |
| **公司公告/研报** | 巨潮资讯 | AkShare | 巨潮是官方披露源，最权威 |
| **期货数据** | AkShare | THSDK > Tushare | AkShare免费期货数据丰富 |
| **港股数据** | AkShare | THSDK | AkShare港股免费，THSDK更实时 |
| **离线K线（通达信格式）** | mootdx | - | 独有场景：读取本地通达信数据 |
| **批量下载历史数据** | AkShare | Tushare | AkShare无需token，适合大规模采集 |

---

## 📦 安装一览

```bash
# 核心三大件（建议全装）
pip install akshare              # 免费开源金融数据（东方财富/新浪/腾讯源）
pip install tushare              # Tushare Pro 专业金融数据（需注册token）
pip install pywencai             # 同花顺i问财自然语言选股（需cookie）

# 扩展数据源
pip install 'mootdx[all]'        # 通达信数据接口（离线+在线）
pip install thsdk                # 同花顺官方Python SDK（需账号密码）

# 辅助工具
pip install pandas numpy requests
```

| 库 | 门槛 | 覆盖市场 | 分钟K线 | 最佳场景 |
|---|------|---------|--------|---------|
| **AkShare** | 零门槛 | A股/港股/期货/基金/债券/外汇 | ✅ 1/5/15/30/60min | 每日量化研究主力 |
| **mootdx** | 零门槛（在线） | A股/指数/期货 | ✅ | 通达信数据读取、离线数据分析 |
| **Tushare Pro** | 需要注册token | A股/港股/期货/基金/指数 | ❌ 仅日线+ | 财务报表分析、基本面研究 |
| **pywencai** | 需要浏览器cookie | A股/港股/美股/基金/期货/债券 | ❌ | 自然语言选股、条件筛选 |
| **THSDK** | 需要同花顺账号 | A股/港股/美股/期货/外汇/债券 | ✅ 1/5/15/30/60/120min | 实时行情、Tick级数据 |
| **腾讯财经** | 零门槛 | A股/港股/美股 | ✅ 5/15/30/60min | 轻量级HTTP实时行情 |
| **巨潮资讯** | 零门槛 | A股/港股 | ❌ | 官方公告/年报/研报下载 |

---

## 1. AkShare（东方财富/新浪/腾讯源）

> 主力免费数据源，零门槛，数据覆盖最广

### 1.1 ETF 5分钟K线（核心场景）

```python
import akshare as ak

# 恒生科技ETF 5分钟K线
df = ak.stock_zh_a_hist_min_em(
    symbol="513180",
    period="5",
    start_date="2024-01-01 09:30:00",
    end_date="2024-12-31 15:00:00",
    adjust="qfq"
)
# 返回: 时间,开盘,收盘,最高,最低,成交量,成交额,振幅,涨跌幅,涨跌额,换手率

# 通用分钟K线接口
df = ak.stock_zh_a_hist_min_em(
    symbol="513180",     # ETF代码
    period="5",           # 1/5/15/30/60
    start_date="20250101",
    end_date="20251231",
    adjust="qfq"          # qfq=前复权/hfq=后复权/空=不复权
)
```

### 1.2 日线历史K线

```python
# 日线（前复权）
df = ak.stock_zh_a_hist(
    symbol="513180",
    period="daily",
    start_date="20240101",
    end_date="20241231",
    adjust="qfq"
)

# 周线/月线
df = ak.stock_zh_a_hist(symbol="513180", period="weekly", ...)
df = ak.stock_zh_a_hist(symbol="513180", period="monthly", ...)
```

### 1.3 实时行情

```python
# A股全市场实时行情
df = ak.stock_zh_a_spot_em()  # 5000+只A股实时快照

# 板块行情
df = ak.stock_board_industry_name_em()      # 行业板块
df = ak.stock_board_concept_name_em()       # 概念板块
df = ak.stock_board_industry_cons_em(symbol="半导体")  # 板块成份股
```

### 1.4 资金流向

```python
# 个股资金流向
df = ak.stock_individual_fund_flow(stock="513180", market="sh")
# 大单净流入/中单/小单
df = ak.stock_individual_fund_flow(stock="513180", market="sh", symbol="大单净流入")

# 北向资金
df = ak.stock_hsgt_north_net_flow_in_em(symbol="北上")
df = ak.stock_hsgt_north_acc_flow_in_em(symbol="北上")

# 市场总资金流向
df = ak.stock_market_fund_flow()
```

### 1.5 龙虎榜

```python
df = ak.stock_lhb_detail_em(date="20240930")          # 当日龙虎榜明细
df = ak.stock_lhb_stock_statistic_em(symbol="近一月")  # 龙虎榜统计
df = ak.stock_lhb_hyyyb_em(date="20240930")           # 营业部买入
```

### 1.6 财务数据

```python
df = ak.stock_financial_abstract_ths(symbol="600519", indicator="按报告期")   # 财务摘要
df = ak.stock_financial_analysis_indicator(symbol="600519")                    # 财务指标
df = ak.stock_profit_sheet_by_report_em(symbol="600519")                       # 利润表
df = ak.stock_balance_sheet_by_report_em(symbol="600519")                      # 资产负债表
df = ak.stock_cash_flow_sheet_by_report_em(symbol="600519")                    # 现金流量表
```

### 1.7 ETF专项数据

```python
df = ak.fund_etf_fund_info_em(fund="513180")                # ETF基本信息
df = ak.fund_etf_hist_em(symbol="513180", period="daily")   # ETF历史净值
df = ak.fund_etf_category_sina(symbol="ETF基金")            # ETF分类列表
df = ak.fund_etf_spot_em()                                   # ETF实时行情
```

---

## 2. mootdx（通达信数据接口）

> 读取本地通达信数据文件或在线获取行情，支持离线模式

### 2.1 离线读取本地通达信数据

```python
from mootdx.reader import Reader

# 初始化（指向通达信安装目录）
reader = Reader.factory(market='std', tdxdir='/path/to/new_tdx')  # macOS示例
# Windows: tdxdir='C:/new_tdx'

# 日K线
df = reader.daily(symbol='600036')

# 分钟K线
df = reader.minute(symbol='600036')

# 分时线
df = reader.fzline(symbol='600036')
```

### 2.2 在线实时行情

```python
from mootdx.quotes import Quotes

client = Quotes.factory(market='std', multithread=True, heartbeat=True)

# K线数据 (frequency: 0=5分钟, 1=15分钟, 2=30分钟, 3=60分钟, 4=日线, 5=周线, 6=月线)
df = client.bars(symbol='600036', frequency=4, offset=100)  # 日线，最近100条

# 指数数据
df = client.index(symbol='000001', frequency=4)             # 上证指数

# 分钟数据
df = client.minute(symbol='000001')                         # 分时数据
```

### 2.3 财务数据下载

```python
from mootdx.affair import Affair

# 列出可下载的财务文件
files = Affair.files()

# 下载并解析全部财务数据
Affair.parse(downdir='./financial_data')
```

### 2.4 K线周期对照表

| frequency | 周期 | frequency | 周期 |
|-----------|------|-----------|------|
| 0 | 5分钟 | 4 | 日线 |
| 1 | 15分钟 | 5 | 周线 |
| 2 | 30分钟 | 6 | 月线 |
| 3 | 60分钟 | - | - |

---

## 3. Tushare Pro（专业金融数据）

> 需注册账号获取token，财务报表数据最全面

### 3.1 初始化

```python
import tushare as ts

# 设置token（在 https://tushare.pro 注册获取）
ts.set_token('dd4f9a4de6aa23186d1f681c1056ab2e8dab6e7c919edeb7ca90329e')
pro = ts.pro_api()
```

### 3.2 行情数据

```python
# 日线行情
df = pro.daily(ts_code='513180.SH', start_date='20240101', end_date='20241231')

# 周线/月线
df = pro.weekly(ts_code='513180.SH', start_date='20240101', end_date='20241231')
df = pro.monthly(ts_code='513180.SH', start_date='20240101', end_date='20241231')

# 复权因子
df = pro.adj_factor(ts_code='513180.SH', trade_date='20240930')

# 停复牌信息
df = pro.suspend_d(ts_code='513180.SH', trade_date='20240930')

# 每日指标（换手率/量比/市盈率等）
df = pro.daily_basic(ts_code='513180.SH', trade_date='20240930')
```

### 3.3 股票基础信息

```python
# 股票列表
df = pro.stock_basic(exchange='', list_status='L', fields='ts_code,symbol,name,area,industry,list_date')

# 交易日历
df = pro.trade_cal(exchange='SSE', start_date='20240101', end_date='20241231')

# 沪深港通成份股
df = pro.hs_const(hs_type='SH')   # 沪股通
df = pro.hs_const(hs_type='SZ')   # 深股通

# 新股上市
df = pro.new_share(start_date='20240101', end_date='20241231')
```

### 3.4 财务数据（三大报表）

```python
# 利润表
df = pro.income(ts_code='600519.SH', start_date='20240101', end_date='20241231',
                fields='ts_code,ann_date,f_ann_date,end_date,revenue,total_cogs,oper_exp,n_income')

# 资产负债表
df = pro.balancesheet(ts_code='600519.SH', start_date='20240101', end_date='20241231',
                      fields='ts_code,ann_date,f_ann_date,end_date,total_assets,total_liab,total_hldr_eqy')

# 现金流量表
df = pro.cashflow(ts_code='600519.SH', start_date='20240101', end_date='20241231')

# 财务指标（ROE/ROA/EPS等）
df = pro.fina_indicator(ts_code='600519.SH', start_date='20240101', end_date='20241231')

# 业绩预告
df = pro.forecast(ts_code='600519.SH', period='20241231')

# 分红送股
df = pro.dividend(ts_code='600519.SH', ex_date='20240101')
```

### 3.5 指数数据

```python
# 指数基本信息
df = pro.index_basic(market='SSE')

# 指数日线
df = pro.index_daily(ts_code='000001.SH', start_date='20240101', end_date='20241231')

# 指数成份股
df = pro.index_weight(ts_code='000001.SH', trade_date='20240930')
```

### 3.6 资金与情绪

```python
# 个股资金流向
df = pro.moneyflow(ts_code='513180.SH', start_date='20240101', end_date='20241231')

# 沪深港通资金流向
df = pro.moneyflow_hsgt(start_date='20240101', end_date='20241231')

# 融资融券
df = pro.margin(ts_code='513180.SH', start_date='20240101', end_date='20241231')

# 大宗交易
df = pro.block_trade(ts_code='513180.SH', start_date='20240101', end_date='20241231')

# 股东人数
df = pro.stk_holdernumber(ts_code='600519.SH', start_date='20240101', end_date='20241231')
```

### 3.7 基金数据

```python
df = pro.fund_basic(market='E')                          # ETF基金列表
df = pro.fund_nav(ts_code='513180.SH')                    # 基金净值
df = pro.fund_portfolio(ts_code='513180.SH')              # 基金持仓
df = pro.fund_daily(ts_code='513180.SH', start_date='20240101', end_date='20241231')  # 基金日线
```

---

## 4. pywencai（同花顺i问财自然语言选股）

> 用中文自然语言查询股票/基金/债券数据，零代码选股

### 4.1 前置准备

```bash
pip install pywencai
```
⚠️ **需要 Node.js v16+**（pywencai内部执行JavaScript）
⚠️ **需要浏览器Cookie**：登录 http://www.iwencai.com → F12 → Network → 复制Cookie值

### 4.2 自然语言查询

```python
import pywencai

COOKIE = "your_cookie_string"

# 基础选股
df = pywencai.get(
    query='今日涨停个股',
    cookie=COOKIE
)

# 多条件组合
df = pywencai.get(
    query='上证50成分股，市盈率小于20，连续3年净利润增长',
    sort_key='市盈率',
    sort_order='asc',
    cookie=COOKIE
)

# 技术面选股
df = pywencai.get(
    query='MACD金叉，成交量放大，收盘价站上5日均线',
    cookie=COOKIE
)

# ETF筛选
df = pywencai.get(
    query='近1月涨幅最大的ETF基金',
    query_type='fund',
    cookie=COOKIE
)

# 翻页获取全部结果
df = pywencai.get(
    query='融资融券标的',
    loop=True,              # 自动翻页获取全部
    cookie=COOKIE
)
```

### 4.3 支持的查询类型

| query_type | 说明 | 示例 |
|-----------|------|------|
| `stock` | A股（默认） | 今日涨停 |
| `zhishu` | 指数 | 上证50成分股 |
| `fund` | 基金 | 近1年收益率 |
| `hkstock` | 港股 | 港股通标的 |
| `usstock` | 美股 | 中概股涨幅 |
| `futures` | 期货 | 主力合约 |
| `conbond` | 可转债 | 可转债价格低于100 |
| `threeboard` | 新三板 | - |

### 4.4 常用选股句式

```python
# 基本面选股
"市盈率小于15，市净率小于2，ROE大于15%"
"营业收入连续3年增长超过20%"
"每股收益大于1，资产负债率小于50%"

# 技术面选股
"5日均线上穿20日均线"
"RSI小于30，KDJ金叉"
"成交量创20日新高"

# 资金面选股
"主力资金净流入，外资持续买入"
"融资余额增加，融券余额减少"

# 事件驱动
"最近有回购公告"
"最近有机构调研"
"业绩预增超过50%"
```

---

## 5. THSDK（同花顺官方Python SDK）

> 需要同花顺账号密码，支持分钟级/Tick级实时数据，覆盖多市场

### 5.1 初始化

```bash
pip install thsdk
```

```python
from thsdk import THS

# 方式1: 直接传参
ths = THS({
    "username": "your_username",
    "password": "your_password",
    "mac": "3e:8c:40:3e:0a:14"  # 绑定的MAC地址
})

# 方式2: 环境变量（推荐）
# export THS_USERNAME=xxx
# export THS_PASSWORD=xxx
# export THS_MAC=xxx

# 方式3: 游客模式（功能受限）
ths = THS()  # 自动生成临时游客账号

# 推荐使用上下文管理器
with THS() as ths:
    # 所有API调用...
```

### 5.2 K线数据（含分钟级）

```python
with THS() as ths:
    # 5分钟K线
    resp = ths.klines(
        ths_code="USZA300033",       # 同花顺代码格式
        start_time="2024-01-01",
        end_time="2024-12-31",
        interval="5m",                # 1m/5m/15m/30m/60m/120m/day/week/month/quarter/year
        adjust="forward",             # forward=前复权/backward=后复权/""=不复权
        count=500
    )
    df = resp.df  # 直接获取DataFrame
```

### 5.3 K线周期对照表

| interval | 含义 | interval | 含义 |
|----------|------|----------|------|
| `1m` | 1分钟 | `60m` | 60分钟 |
| `5m` | 5分钟 | `120m` | 120分钟 |
| `15m` | 15分钟 | `day` | 日线 |
| `30m` | 30分钟 | `week` | 周线 |

### 5.4 代码搜索与补齐

```python
with THS() as ths:
    # 搜索股票
    result = ths.search_symbols("同花顺")
    thscode = result.data[0]["THSCODE"]  # "USZA300033"
    
    # 批量补齐代码
    codes = ths.complete_ths_code(["300033", "600519", "513180", "TSLA"])
```

### 5.5 实时行情

```python
with THS() as ths:
    # A股实时行情
    resp = ths.market_data_cn("USZA300033", query_key="基础数据")
    
    # 美股
    resp = ths.market_data_us("UNUSAPPL", query_key="基础数据")
    
    # 港股
    resp = ths.market_data_hk("UNHK00700", query_key="基础数据")
    
    # 期货
    resp = ths.market_data_future("xxxx", query_key="基础数据")
    
    # 外汇
    resp = ths.market_data_forex("UFXBGBPUSD", query_key="基础数据")
```

### 5.6 深度数据

```python
with THS() as ths:
    # 五档深度
    resp = ths.depth("USZA300033")
    
    # Tick级数据（3秒）
    resp = ths.tick_level1("USZA300033")
    
    # 超级Level2（逐笔委托）
    resp = ths.tick_super_level1("USZA300033", date="2024-09-30")
```

### 5.7 板块与指数

```python
with THS() as ths:
    # 行业板块
    resp = ths.ths_industry()
    
    # 概念板块
    resp = ths.ths_concept()
    
    # 板块成份股
    resp = ths.block_constituents("URFI883404")  # 同花顺情绪指数成份
    
    # 指数成份
    resp = ths.index_list()
```

### 5.8 自然语言选股

```python
with THS() as ths:
    resp = ths.wencai_nlp("今日涨停个股")
    df = resp.df
```

---

## 6. 腾讯财经（HTTP直接接口）

> 零门槛HTTP GET请求，适合轻量级实时数据

### 6.1 实时行情（批量）

```python
import requests

# 批量获取实时行情（逗号分隔）
# sh=上海, sz=深圳, hk=港股, us=美股
url = "http://qt.gtimg.cn/q=sh513180,sh600519,sz000001,hk00700"
resp = requests.get(url)
print(resp.text)  # 返回 ~ 分隔的字符串

# 解析函数
def parse_tencent_quote(raw_text):
    """解析腾讯财经行情数据"""
    import re
    results = {}
    for line in raw_text.strip().split('\n'):
        if '=' not in line:
            continue
        name = line.split('=')[0].replace('v_', '')
        data_str = re.findall(r'"(.*)"', line)
        if data_str:
            fields = data_str[0].split('~')
            results[name] = {
                'name': fields[1],
                'code': fields[2],
                'current': float(fields[3]) if fields[3] else 0,
                'prev_close': float(fields[4]) if fields[4] else 0,
                'open': float(fields[5]) if fields[5] else 0,
                'volume': int(fields[6]) if fields[6] else 0,
                'high': float(fields[33]) if fields[33] else 0,
                'low': float(fields[34]) if fields[34] else 0,
            }
    return results
```

### 6.2 K线数据

```python
# 日K线
# 格式: http://web.ifzq.gtimg.cn/appstock/app/fqkline/get?param=sh513180,day,,,320,qfq
def get_tencent_kline(code, market, period='day', limit=320, adjust='qfq'):
    """
    code: 股票代码
    market: sh/sz/hk/us
    period: day/week/month/5/15/30/60 (分钟)
    adjust: qfq=前复权/hfq=后复权/空=不复权
    """
    url = f"http://web.ifzq.gtimg.cn/appstock/app/fqkline/get"
    params = {
        'param': f'{market}{code},{period},,,{limit},{adjust}'
    }
    resp = requests.get(url, params=params)
    data = resp.json()
    
    # 解析K线数据
    klines = data.get('data', {}).get(f'{market}{code}', {}).get(adjust or 'qfq', {}).get(period, [])
    if klines:
        import pandas as pd
        df = pd.DataFrame(klines, columns=['time', 'open', 'close', 'high', 'low', 'volume'])
        for col in ['open', 'close', 'high', 'low']:
            df[col] = df[col].astype(float)
        df['volume'] = df['volume'].astype(float)
        return df
    return None

# 获取恒生科技ETF日线
df = get_tencent_kline('513180', 'sh', period='day', limit=100)

# 获取5分钟K线
df = get_tencent_kline('513180', 'sh', period='5', limit=320)
```

### 6.3 分时数据

```python
# 获取分时图数据
url = f"http://ifzq.gtimg.cn/appstock/app/minute/query?_var=min_data&code=sh513180"
resp = requests.get(url)
```

---

## 7. 巨潮资讯（官方披露平台）

> 上市公司公告、年报、研报的官方来源，数据最权威

### 7.1 公告查询与下载

```python
import requests
import pandas as pd

def query_cninfo_announcements(stock_code, start_date, end_date, page_size=30):
    """
    查询巨潮资讯网公告
    
    stock_code: 6位数字代码，如 '600519'
    """
    url = "http://www.cninfo.com.cn/new/hisAnnouncement/query"
    headers = {
        'User-Agent': 'Mozilla/5.0',
        'Referer': 'http://www.cninfo.com.cn/',
    }
    params = {
        'pageNum': 1,
        'pageSize': page_size,
        'column': 'szse',           # 板块: szse=深市, sse=沪市, hke=港股
        'tabName': 'fulltext',
        'plate': '',
        'stock': f'{stock_code},',
        'searchkey': '',
        'secid': '',
        'category': '',
        'trade': '',
        'seDate': f'{start_date}~{end_date}',
        'sortName': 'code',
        'sortType': 'asc',
        'isHLtitle': 'true',
    }
    resp = requests.post(url, headers=headers, data=params)
    data = resp.json()
    return pd.DataFrame(data.get('announcements', []))

# 查询茅台2024年公告
df = query_cninfo_announcements('600519', '2024-01-01', '2024-12-31')
print(df[['announcementTitle', 'announcementTime', 'adjunctUrl']].head())
```

### 7.2 公告PDF下载

```python
def download_cninfo_pdf(adjunct_url, save_path):
    """下载巨潮资讯PDF公告"""
    base_url = "http://static.cninfo.com.cn/"
    full_url = base_url + adjunct_url
    resp = requests.get(full_url, headers={'User-Agent': 'Mozilla/5.0'})
    with open(save_path, 'wb') as f:
        f.write(resp.content)
    return save_path
```

### 7.3 AKShare 巨潮接口（更便捷）

```python
import akshare as ak

# AKShare封装了巨潮资讯的部分接口
# 公司公告
df = ak.stock_notice_report(symbol="600519")

# 财报披露时间
df = ak.stock_report_disclosure(market="沪深京", period="2024年报")
```

---

## 8. 备注

> ✅ 已确认 **skshare** 为 **akshare** 的输入错误（`sk` 与 `ak` 键盘相邻），AkShare 已在第1节完整覆盖。无需额外处理。

---

## 🔄 数据源交叉验证策略

量化策略开发中建议使用双源交叉验证：

```python
import akshare as ak
from mootdx.quotes import Quotes

# 以恒生科技ETF 513180 日线为例
symbol = "513180"

# 源1: AkShare（东方财富源）
df_ak = ak.stock_zh_a_hist(symbol=symbol, period="daily", 
                           start_date="20240101", end_date="20241231", adjust="qfq")

# 源2: mootdx（通达信源）
client = Quotes.factory(market='std')
df_mt = client.bars(symbol=f'{symbol[:1]}{symbol[1:]}', frequency=4, offset=250)

# 交叉验证
# merge on date, compare close prices
```

---

## ⚙️ 推荐工作流

### 日常量化研究流程

```
┌──────────────────────────────────────────────────┐
│  1. 获取数据                                       │
│     ├─ 5分钟K线 → AkShare (stock_zh_a_hist_min_em) │
│     ├─ 日线回测 → AkShare + mootdx 交叉验证         │
│     └─ 财务分析 → Tushare Pro (财务报表+指标)        │
├──────────────────────────────────────────────────┤
│  2. 选股/筛选                                      │
│     ├─ 自然语言选股 → pywencai                       │
│     ├─ 条件筛选 → AkShare 数据 + pandas             │
│     └─ 板块轮动 → AkShare 行业板块排行               │
├──────────────────────────────────────────────────┤
│  3. 策略回测                                       │
│     ├─ 数据准备 → 统一DataFrame格式                  │
│     ├─ 回测引擎 → backtrader / 自研                  │
│     └─ 资金流向确认 → AkShare fund_flow             │
├──────────────────────────────────────────────────┤
│  4. 结果验证                                       │
│     ├─ 基本面验证 → Tushare 财务数据                 │
│     ├─ 公告核实 → 巨潮资讯 (官方源)                  │
│     └─ 分时确认 → THSDK Level2数据                  │
└──────────────────────────────────────────────────┘
```

### 恒生科技ETF 513180 完整数据管线

```python
import akshare as ak
import pandas as pd

# 1. 日线数据
daily = ak.stock_zh_a_hist(
    symbol="513180", period="daily",
    start_date="20230101", end_date="20251231", adjust="qfq"
)

# 2. 5分钟K线
min5 = ak.stock_zh_a_hist_min_em(
    symbol="513180", period="5",
    start_date="2025-01-01 09:30:00",
    end_date="2025-12-31 15:00:00", adjust="qfq"
)

# 3. ETF资金流向
fund_flow = ak.stock_individual_fund_flow(stock="513180", market="sh")

# 4. ETF持仓（通过Tushare获取）
# import tushare as ts
# pro = ts.pro_api()
# holdings = pro.fund_portfolio(ts_code='513180.SH')

# 5. 港股关联数据（恒生指数）
hsi = ak.stock_hk_index_daily_em(symbol="恒生指数")
```

---

## 🛡️ 注意事项

1. **数据仅供学术研究**，不构成投资建议
2. **频率限制**：AkShare/min级接口避免高频调用（建议间隔 ≥ 0.5秒）
3. **复权方式**：
   - 日线回测 → 前复权（qfq）
   - 分钟K线计算 → 不复权（原始价格更准确）
   - 跨周期比较 → 后复权（hfq）
4. **Tushare积分限制**：免费用户部分接口有调用次数限制
5. **pywencai Cookie** 过期需重新获取（有效期通常24小时）
6. **macOS M芯片**：mootdx 遇到 PyMiniRacer 问题属于已知问题
7. **THSDK** 游客模式功能受限，建议正式账号
8. **交易日历**：使用 Tushare `trade_cal` 或 AkShare `tool_trade_date_hist_sina`

---

## 📚 相关技能

| 技能 | 说明 |
|------|------|
| `akshare-stock` | AkShare A股量化分析专项技能 |
| `NeoData金融搜索服务` | 金融数据自然语言搜索 |
| `Stock Analysis` | 美股8维评分分析 |
| `WeStock Data` | 腾讯自选股多市场数据查询 |

---

## 🏦 华尔街金融工作流（Anthropic FSI）

> 来源：[github.com/anthropics/financial-services](https://github.com/anthropics/financial-services)
> Apache 2.0 开源，可直接安装为 Claude Cowork 插件或 Managed Agent

### 9.1 概览

Anthropic 开源的 Claude 金融服务工作流，覆盖投行、股权研究、私募股权、财富管理四大领域。包含 **10 个 Named Agent** 和 **9 个垂直插件**，每个 Agent 封装了完整的系统提示和技能集。

### 9.2 安装方式

```bash
# Claude Code CLI 安装
claude plugin marketplace add anthropics/claude-for-financial-services

# 核心技能 + 数据连接器（先装这个）
claude plugin install financial-analysis@claude-for-financial-services

# 按需安装垂直包
claude plugin install equity-research@claude-for-financial-services
claude plugin install investment-banking@claude-for-financial-services
claude plugin install private-equity@claude-for-financial-services
```

### 9.3 建模与分析技能（可直接用于A股数据）

| 技能 | 命令 | A股适配场景 |
|------|------|-----------|
| **DCF 估值模型** | `/dcf` | 基于 A 股财报数据构建 DCF，接入 Tushare 财务数据 |
| **可比公司分析** | `/comps` | A 股同行业公司估值对比，数据来自 AkShare |
| **LBO 杠杆收购模型** | `/lbo` | 适配 A 股并购重组场景 |
| **三表联动模型** | `/3-statement-model` | Tushare 利润表+资产负债表+现金流联动 |
| **Excel 模型审计** | `/debug-model` | 公式追踪、硬编码检测、平衡检查 |
| **Excel 数据清洗** | — | 标准化金融表格数据 |
| **竞品分析** | `/competitive-analysis` | A 股行业竞争格局分析 |
| **PPT 质检** | — | 检查投行级演示文稿错误和一致性 |

### 9.4 投行工作流

| 技能 | 命令 | 说明 |
|------|------|------|
| 公司一页纸概览 | `/one-pager` | 公司画像，适合 pitch book |
| Pitch Deck 填充 | — | 将数据填入 pitch deck 模板 |
| CIM 构建 | `/cim` | 起草保密信息备忘录 |
| Teaser | `/teaser` | 匿名一页公司 teaser |
| 买家列表 | `/buyer-list` | 战略+财务买方 universe |
| 并购模型 | `/merger-model` | Accretion/Dilution 分析 |
| 交易追踪 | `/deal-tracker` | 跟踪实时交易里程碑 |

### 9.5 股权研究工作流

| 技能 | 命令 | 说明 |
|------|------|------|
| 财报分析 | `/earnings` | 季度财报更新报告 |
| 财报预览 | `/earnings-preview` | 财报前情景分析 |
| 首次覆盖 | `/initiate` | 机构级首次覆盖报告 |
| 模型更新 | `/model-update` | 新数据驱动模型更新 |
| 晨会纪要 | `/morning-note` | 晨会交易想法 |
| 行业概览 | `/sector` | 行业景观与主题报告 |
| 投资论点追踪 | `/thesis` | 维护和更新投资论点 |
| 催化剂日历 | `/catalysts` | 追踪覆盖范围内的催化剂 |
| 选股筛选 | `/screen` | 股票筛选和想法生成 |

### 9.6 私募股权工作流

| 技能 | 命令 | 说明 |
|------|------|------|
| 交易寻源 | `/source` | 发现公司、CRM 检查、创始人 Outreach |
| 交易初筛 | `/screen-deal` | 快速 pass/fail 入站 CIM/Teaser |
| 尽调清单 | `/dd-checklist` | 按工作流分尽调清单 |
| 尽调会议准备 | `/dd-prep` | 管理层演示和专家访谈准备 |
| 单位经济学 | `/unit-economics` | ARR 队列、LTV/CAC、净留存 |
| 回报分析 | `/returns` | IRR/MOIC 敏感性表 |
| 投委会备忘录 | `/ic-memo` | 投资委员会备忘录起草 |
| 组合监控 | `/portfolio` | 追踪投资组合公司 KPI |
| 价值创造计划 | `/value-creation` | 交易后 100 日计划 |

### 9.7 财富管理工作流

| 技能 | 命令 | 说明 |
|------|------|------|
| 客户评审 | `/client-review` | 客户会议准备 |
| 财务规划 | `/financial-plan` | 退休/教育/遗产/现金流预测 |
| 组合再平衡 | `/rebalance` | 配置漂移分析和税务优化 |
| 投资提案 | `/proposal` | 潜在客户提案 |

### 9.8 专业数据源连接（MCP 协议）

以下为 Anthropic FSI 预置的 11 个 MCP 数据连接器，多为付费专业源：

| 数据提供商 | 类别 | MCP 端点 |
|-----------|------|---------|
| **S&P Global** | 市场数据 | `https://kfinance.kensho.com/integrations/mcp` |
| **FactSet** | 基本面 | `https://mcp.factset.com/mcp` |
| **Morningstar** | 基金/ESG | `https://mcp.morningstar.com/mcp` |
| **LSEG (Refinitiv)** | 市场数据 | `https://api.analytics.lseg.com/lfa/mcp` |
| **Daloopa** | 财报数据 | `https://mcp.daloopa.com/server/mcp` |
| **Moody's** | 信用评级 | `https://api.moodys.com/genai-ready-data/m1/mcp` |
| **PitchBook** | PE/VC 数据 | `https://premium.mcp.pitchbook.com/mcp` |
| **Chronograph** | PE 组合管理 | `https://ai.chronograph.pe/mcp` |
| **Aiera** | 事件/电话会 | `https://mcp-pub.aiera.com` |
| **MT Newswires** | 实时新闻 | `https://vast-mcp.blueskyapi.com/mtnewswires` |
| **Egnyte** | 文档管理 | `https://mcp-server.egnyte.com/mcp` |

> ⚠️ 以上数据源多为付费企业级 API，需单独订阅。A 股量化场景优先使用本技能前 7 节的中国本地数据源。

### 9.9 A股适配策略

将华尔街工作流与中国本地数据对接：

```
华尔街工作流          中国本地数据替代方案
──────────────────────────────────────────────
DCF 模型 (/dcf)     → Tushare 财务数据 (income/balancesheet/cashflow)
可比分析 (/comps)    → AkShare 行业板块排行 + 东方财务数据
财报分析 (/earnings) → AkShare stock_financial_analysis_indicator
选股筛选 (/screen)   → pywencai 自然语言选股 + AkShare 条件筛选
行业概览 (/sector)   → AkShare 行业/概念板块分析
组合监控 (/portfolio) → 自建 A 股 ETF 组合追踪 + AkShare 资金流向
催化剂 (/catalysts)   → 巨潮资讯公告 + 东方财富新闻接口
```

---

## 📝 版本历史

| 版本 | 日期 | 说明 |
|------|------|------|
| v1.1.0 | 2026-05-13 | 整合 Anthropic FSI 华尔街金融工作流（DCF/LBO/Comps/投行/研究/PE/财富管理） |
| v1.0.1 | 2026-05-13 | 修正 skshare→akshare 拼写；写入 Tushare 永久 token |
