# RAG

这个目录记录 Retrieval-Augmented Generation 的设计、实现和评测，重点关注 RAG 如何成为 Agent 的外部知识、长期资料和可追溯引用来源。

## 数据处理

- 文档解析
- 清洗与切分
- Chunk Size
- Metadata
- 增量更新

## 检索

- Embedding
- 向量数据库
- 稀疏检索
- 混合检索
- Rerank
- Query Rewrite

## 生成

- Context Packing
- 引用来源
- 答案约束
- 拒答策略
- 多轮检索
- Agent 检索决策
- 工具调用后的二次检索

## 评测

- 检索召回率
- 上下文相关性
- 答案正确性
- 忠实性
- 延迟与成本

## 待补笔记

- [ ] [[Chunk Size]]
- [ ] [[Embedding]]
- [ ] [[Rerank]]
- [ ] [[RAG评测]]
- [ ] [[RAG Agent]]
