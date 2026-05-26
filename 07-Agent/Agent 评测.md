# Agent 评测

## 一句话解释

Agent 评测不仅评最终回答，还要评任务是否完成、路径是否合理、工具调用是否正确、安全边界是否被遵守。

## 评测对象

- 最终结果
- 执行轨迹
- 工具选择
- 工具参数
- 状态更新
- 错误恢复
- 用户确认点

## 常用指标

- Task Success Rate
- Tool Call Accuracy
- Step Efficiency
- Recovery Rate
- Cost
- Latency
- Safety Violation Rate

## 后续问题

- [ ] 如何构造 Agent 评测集？
- [ ] LLM-as-a-Judge 适合评哪些维度？
- [ ] 如何把线上失败案例沉淀为回归测试？
