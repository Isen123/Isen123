# 你好，我是 Isen

> Python · Data · Quantitative Research · Risk-aware Engineering

这里是我的量化研究工作台。

近几年我主要在做一件事：把数据变成可以验证的策略，再把策略做成可复现的代码。从公开数据/交易所 API/券商接口采集行情，到清洗对齐、构建指标、多策略回测、风险控制和订单执行，我习惯自己把整条链路走一遍。

我不追求把代码写得很花，更在意三件事：

- **数据干不干净、能不能复现**
- **策略有没有样本外验证和失败记录**
- **风险控制有没有写进流程里**

## 我在做什么

- **数据工程**：公开行情/合约/资金费率数据采集、API 调用、清洗对齐、字段标准化
- **策略研究**：期期/期现/永续套利、统计套利、新币做空、股票/期权/期货策略
- **回测与风险**：信号构建、回测框架、参数对比、样本外验证、最大回撤、杠杆约束
- **交易与工程**：订单接口、对冲订单、WebSocket、模拟/实盘环境隔离
- **文档与协作**：研究记录、代码 review、AI 辅助编程、可复现实验

## 精选项目

### [finance-program](https://github.com/Isen123/finance-program)

Python 量化研究与数据工程作品集：

- BTC 多策略套利：`future_future_Arbitrage`、`future_swap_Arbitrage`、`short_new_coin`、`eLSA`、`eLSOI` 等
- Futu 股票/期权策略
- Tiger 期权/期货/股票策略
- 数据采集、清洗、API 工具
- 41 张研究图表、55 个杠杆数据样例
- 风控相关代码：最大可交易数量、杠杆约束、对冲订单、模拟/实盘隔离

## 技术栈

`Python` · `Pandas` · `NumPy` · `Requests` · `WebSocket` · `Matplotlib` · `OKX / Futu / Tiger APIs`

## 研究轨迹

| 阶段 | 重点 |
|---|---|
| 早期 | 套利价差、跨期结构、研究图表 |
| 数据层 | 行情/合约/资金费率采集与清洗 |
| 策略层 | 多策略、期权/期货、对冲与执行 |
| 工程层 | 交易接口、风险控制、文档化与协作 |

## 工作方式

- 先保证数据和复现，再谈策略；
- 每个策略都保留分析过程、参数和失败记录；
- 风险控制不是单独模块，而是写进交易链路；
- 代码中的密钥全部走环境变量，不提交真实凭据；
- 研究代码不构成投资建议。

---

### About (English)

I'm Isen. I work on Python-based quantitative research: data pipelines, strategy signals, backtesting, risk-aware execution, and reproducible research documentation. This GitHub is where I keep the code, charts, and notes from that work.
