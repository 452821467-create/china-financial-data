# 🇨🇳 China Financial Data — 中国金融市场统一数据接口

> 一个 Skill 覆盖 A 股量化研究全场景数据需求

## 八大免费/开源数据源

| 数据源 | 类型 | 门槛 | 核心场景 |
|--------|------|------|----------|
| **AkShare** | Python 库 | 零门槛 | 5分钟K线、日线、资金流向、龙虎榜、ETF — 主力源 |
| **mootdx** | Python 库 | 零门槛 | 通达信离线/在线数据读取 |
| **Tushare Pro** | Python 库 | 需 Token | 财务报表（三大表+指标）、基本面分析 |
| **pywencai** | Python 库 | 需 Cookie | 同花顺 i 问财自然语言选股 |
| **THSDK** | Python 库 | 需账号 | 3秒 Tick 级数据、Level2 深度 |
| **腾讯财经** | HTTP API | 零门槛 | 轻量级实时行情批量查询 |
| **巨潮资讯** | HTTP API | 零门槛 | 官方公告、年报、研报下载 |
| **Anthropic FSI** | 工作流框架 | Apache 2.0 | DCF/LBO/Comps 建模、投行/研究/PE 流程 |

## 华尔街金融工作流

整合 [Anthropic Financial Services](https://github.com/anthropics/financial-services) 开源项目：
- 🏦 **投行**：Pitch Deck、CIM、Teaser、并购模型、交易追踪
- 📊 **股权研究**：财报分析、首次覆盖、晨会纪要、选股筛选
- 💼 **私募股权**：交易寻源、尽调、IRR/MOIC、投委会备忘录
- 📈 **财富管理**：客户评审、财务规划、组合再平衡
- 🔌 **MCP 数据连接器**：S&P Global、FactSet、LSEG、Morningstar 等 11 个

## 快速使用

在 WorkBuddy / Claude Cowork 中：
```bash
# 加载技能
Skill load china-financial-data

# 获取 513180 ETF 5分钟K线
import akshare as ak
df = ak.stock_zh_a_hist_min_em(symbol="513180", period="5", ...)

# 自然语言选股
import pywencai
df = pywencai.get(query="市盈率小于20，ROE大于15%", cookie="...")

# 腾讯财经实时行情
curl "http://qt.gtimg.cn/q=sh513180,sh600519,hk00700"
```

## 许可证

本 Skill 包含两部分：
- **自编代码**：MIT License
- **Anthropic FSI 工作流**：[Apache 2.0](https://github.com/anthropics/financial-services)

## 免责声明

数据仅供学术研究，不构成投资建议。投资有风险，决策需谨慎。
