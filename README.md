# AI 应用开发与评测

两个可以直接在浏览器里试用的项目，分别探索**如何校验 Agent 的工具调用**和**如何发现图像处理失败**。仓库中提供源码、复现实验和逐条结果。

| [TraceBench · 设备排障 Agent](https://github.com/LPX443/tracebench-edge) | [Deskew Lab · 文档纠偏](https://github.com/LPX443/deskew-lab) |
| --- | --- |
| [![E102 设备排障与工具调用](https://raw.githubusercontent.com/LPX443/tracebench-edge/main/docs/images/agent.png)](https://lpx443.github.io/tracebench-edge/#agent) | [![文档校正结果对照](https://raw.githubusercontent.com/LPX443/deskew-lab/main/docs/text.png)](https://lpx443.github.io/deskew-lab/) |
| [**排障演示 ↗**](https://lpx443.github.io/tracebench-edge/#agent)　[源码](https://github.com/LPX443/tracebench-edge)　[Agent 评测](https://github.com/LPX443/tracebench-edge/blob/main/reports/agent.json) | [**在线对照 ↗**](https://lpx443.github.io/deskew-lab/)　[源码](https://github.com/LPX443/deskew-lab)　[压力测试](https://github.com/LPX443/deskew-lab/blob/main/results/stress/summary.json) |
| 查询 E102，逐步查看灯光为什么仍是 5%，再生成演练工单。打开“Agent 评测”查看 A15 中模型凭空补出的指令如何被拦下。 | 先看“纯文本”，再切换到“压力 · 单条斜线”。对比校正前后的残差，看看何时需要保留原图。 |
| Python · FastAPI · SQLite · Qwen3 · BGE | Python · OpenCV · NumPy |

## 实验记录

- **多工具排障**　Qwen3 4B 在 20 道自建回归题中选对 16 次动作，加入原文、上下文与权限校验后，系统选对 20 次动作。另有 5 组多轮流程检查。网页可回放 10 个合成场景，[本机版](https://github.com/LPX443/tracebench-edge#本地运行)支持自由提问和确认后建单。
- **检索问答**　12 道可回答的设备回归题中，混合检索有 10 道在前三条结果里找齐全部依据。设备规则补入依赖章节后覆盖 12 道。网页提供浏览器 BM25 与规则计算，BGE 检索和文档上传在本机服务中运行。
- **计算机视觉**　以剩余倾斜误差不超过 1° 为标准，改进算法在 325 张常规合成图上全部通过，但在 84 张压力样本上只通过 8 张。[复核实验](https://github.com/LPX443/deskew-lab/blob/main/results/quality.json)记录了自动放行的错误和被拦下的正常样本。
