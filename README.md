# AI 应用开发与模型评测

关注大模型如何调用工具、核对数据和处理无法回答的问题。下面三个项目都可以在浏览器里试用，源码中附有评测脚本、逐题记录和失败案例。

| [LedgerLens ChatBI](https://github.com/LPX443/ledgerlens-chatbi) | [TraceBench Agent](https://github.com/LPX443/tracebench-edge) | [Deskew Lab](https://github.com/LPX443/deskew-lab) |
| --- | --- | --- |
| [![零售经营分析工作台](https://raw.githubusercontent.com/LPX443/ledgerlens-chatbi/main/reports/workbench.png)](https://lpx443.github.io/ledgerlens-chatbi/) | [![E102 设备排障](https://raw.githubusercontent.com/LPX443/tracebench-edge/main/docs/images/agent.png)](https://lpx443.github.io/tracebench-edge/#agent) | [![文档校正前后对照](https://raw.githubusercontent.com/LPX443/deskew-lab/main/docs/text.png)](https://lpx443.github.io/deskew-lab/) |
| [**在线问数**](https://lpx443.github.io/ledgerlens-chatbi/) · [源码](https://github.com/LPX443/ledgerlens-chatbi) · [逐题评测](https://lpx443.github.io/ledgerlens-chatbi/static/evaluation.html) | [**排障演示**](https://lpx443.github.io/tracebench-edge/#agent) · [源码](https://github.com/LPX443/tracebench-edge) · [评测](https://github.com/LPX443/tracebench-edge/blob/main/reports/agent.json) | [**在线对照**](https://lpx443.github.io/deskew-lab/) · [源码](https://github.com/LPX443/deskew-lab) · [复核结果](https://github.com/LPX443/deskew-lab/blob/main/results/quality.json) |
| 问「只看福州」，再问「改成按城市看」。打开查询依据，核对筛选值和 SQL。 | 查询 E102，逐步查看越界指令为什么让亮度停在 5%，再演练工单确认。 | 切换到「压力 · 单条斜线」，查看为什么算法应保留原图并转交复核。 |
| Python · FastAPI · Qwen3 · MySQL · pandas · ECharts | LangGraph · Function Calling · BM25 · BGE · SQLite | Python · OpenCV · NumPy |

## 可以复核的三个结果

**中文问数能否识别未知商品？**　[ChatBI 的 20 道留出题](https://github.com/LPX443/ledgerlens-chatbi/blob/main/static/eval.json)中，规则和 Qwen3 辅助模式首次都通过 19 道，6 道超范围问题均被正确拒绝。唯一误拒来自“各地区”的词组切分。修复后原题复测 20/20。线上采用浏览器规则，本机可启用 Qwen3 4B。[自动测试](https://github.com/LPX443/ledgerlens-chatbi/actions/workflows/verify.yml)覆盖浏览器、SQLite 和 MySQL 8.4。

[表格分析](https://lpx443.github.io/ledgerlens-chatbi/static/import.html)还可载入 [UCI Online Retail](https://doi.org/10.24432/C5BW33) 的汇总样例，复核 2011 年 10 月到 11 月的销售变化。原始 541,909 行交易明细由 Python 和 SQLite 分别汇总，13 个月的净额逐月一致。可在本机浏览器读取自己的 Excel 或 CSV。数据来自 Daqing Chen (2015)，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 清洗并汇总。

**模型给出了用户没输入的指令，工作流会执行吗？**　打开 [TraceBench](https://lpx443.github.io/tracebench-edge/#agent) 的 Agent 评测 A15，查看原始提案与校验后的动作。20 道自建回归题中，动作选择正确数由 16 提升至 20，12 道带参数题的完整匹配数由 10 提升至 12。另通过 5 组多轮测试。[本机 LangGraph 工作流](https://github.com/LPX443/tracebench-edge#langgraph-工作流)支持自由提问和确认后建单，线上为 10 个合成场景的实测回放。

**纠偏误差很小，为什么还要人工复核？**　[Deskew Lab](https://github.com/LPX443/deskew-lab) 在 325 张常规合成图上的平均绝对角度误差从 3.63° 降至 0.08°。在 [84 张压力图](https://github.com/LPX443/deskew-lab/blob/main/results/stress/summary.json)中，启用复核规则后有 83 张保留原图，仍有 1 张被错误校正。
