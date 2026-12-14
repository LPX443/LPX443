# AI 应用开发与评测

两个可以直接在浏览器里试用的项目，分别探索**如何核对问答依据**和**如何发现图像处理失败**。仓库中提供源码、复现实验和逐条结果。

| [TraceBench · 设备问答](https://github.com/LPX443/tracebench-edge) | [Deskew Lab · 文档纠偏](https://github.com/LPX443/deskew-lab) |
| --- | --- |
| [![设备问答和状态模拟](https://raw.githubusercontent.com/LPX443/tracebench-edge/main/docs/images/ask.png)](https://lpx443.github.io/tracebench-edge/) | [![文档校正结果对照](https://raw.githubusercontent.com/LPX443/deskew-lab/main/docs/text.png)](https://lpx443.github.io/deskew-lab/) |
| [**在线提问 ↗**](https://lpx443.github.io/tracebench-edge/)　[源码](https://github.com/LPX443/tracebench-edge)　[检索评测](https://github.com/LPX443/tracebench-edge/blob/main/reports/bge.json) | [**在线对照 ↗**](https://lpx443.github.io/deskew-lab/)　[源码](https://github.com/LPX443/deskew-lab)　[压力测试](https://github.com/LPX443/deskew-lab/blob/main/results/stress/summary.json) |
| 将 `SET 27 60` 改成 `SET 26 60`，观察灯色和鸣响次数。打开“检索评测”，查看 D02 为什么缺少一条关键依据。 | 先看“纯文本”，再切换到“压力 · 单条斜线”。对比校正前后的残差，看看何时需要保留原图。 |
| Python · FastAPI · SQLite · BGE · ONNX Runtime | Python · OpenCV · NumPy |

## 实验记录

- **检索问答**　12 道可回答的设备回归题中，混合检索有 10 道在前三条结果里找齐全部依据。设备规则补入依赖章节后覆盖 12 道。网页提供浏览器 BM25 与规则计算，BGE 检索和文档上传在本机服务中运行。
- **计算机视觉**　以剩余倾斜误差不超过 1° 为标准，改进算法在 325 张常规合成图上全部通过，但在 84 张压力样本上只通过 8 张。[复核实验](https://github.com/LPX443/deskew-lab/blob/main/results/quality.json)记录了自动放行的错误和被拦下的正常样本。
