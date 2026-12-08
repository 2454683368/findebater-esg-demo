# 智绿审 FinDebater-ESG · 在线演示（DEMO）

**欧盟 CBAM 合规筛查与多智能体分析平台** 的离线交互演示。

🔗 在线体验：https://kind-mushroom-0c5db6f00.8.azurestaticapps.net

[![界面截图](docs/screenshot.png)](https://kind-mushroom-0c5db6f00.8.azurestaticapps.net)

## 这是什么
针对碳合规材料复杂、结论难追溯的痛点，智绿审把流程拆成：资料接入 → 参数确认 → 六阶段多智能体分析 → 原文页码核验 → 情景比较 → 导出。

核心设计原则：
- **模型不算金额**：LLM 只负责语义理解与质询，碳成本等数值全部由 Python 确定性规则 / 蒙特卡洛情景计算。
- **过程可见**：LangGraph 编排六阶段工作流，通过 SSE 实时展示节点状态与工具调用，并支持回放。
- **结论审慎**：输出为“待人工复核”，不等于合规通过。

## 关于本演示
- 单页离线版本：内置 3 套合成案卷，6 节点工作流与事件流确定性回放。
- 零后端、零 API Key；页面中的 LIVE 模式在本演示中仅提示不可用。
- 完整版技术栈：Python / FastAPI · LangGraph · Next.js · SSE · OpenAI 兼容 LLM API。

作者：鲍相宇（Xiangyu Bao）· 2026
