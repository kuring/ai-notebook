# Agent

这个目录是整份笔记的主线，记录 AI Agent 的架构、工具调用、规划执行、记忆、反思、评测和工程化方法。

## 实践主线

- Ikki：从零开发 Coding Agent
  - 代码仓库：`/Users/kuring/my_git/ikki`
  - 项目路线：`/Users/kuring/my_git/ikki/docs/roadmap.md`

`07-Agent/` 只保留 Agent 通用概念笔记；和 `ikki` 代码强绑定的路线、阶段拆解、里程碑和复盘放在代码仓库的 `docs/` 下。

## 核心问题

- Agent 和普通 Chatbot 有什么区别？
- Agent 和固定 Workflow 有什么区别？
- Agent 什么时候应该自主规划，什么时候应该走确定性流程？
- Agent 如何选择工具、调用工具、解释工具结果？
- Agent 如何记忆用户偏好、项目状态和历史轨迹？
- Agent 如何在失败后恢复，而不是无限重试？
- Agent 如何被评测、观测和安全约束？

## 基础概念

- Agent 与 Workflow
- Planning
- Memory
- Tool Use
- Reflection
- Multi-Agent
- Human-in-the-loop
- Environment
- Trajectory

## 工具与环境

- 工具 schema 设计
- 权限与安全边界
- 浏览器操作
- 文件操作
- 代码执行
- 长任务与状态恢复
- API 调用
- 数据库查询
- 本地和远程环境差异

## 典型架构

- ReAct
- Plan-and-Execute
- Supervisor
- Critic / Reviewer
- Human-in-the-loop
- Router
- State Machine
- Event-driven Agent
- Multi-Agent Collaboration

## 典型场景

- Coding Agent
- Browser Agent
- Research Agent
- Data Analysis Agent
- RAG Agent
- Ops Agent
- Personal Assistant Agent

## 评测

- 任务完成率
- 工具调用正确率
- 轨迹评估
- 成本与延迟
- 可控性和可解释性
- 安全边界
- 用户确认点

## 待补笔记

- [ ] [[ReAct]]
- [ ] [[Agent Memory]]
- [ ] [[Tool Use]]
- [ ] [[Agent 与 Workflow]]
- [ ] [[Tool Calling]]
- [ ] [[Agent 评测]]
- [ ] [[Coding Agent]]
- [ ] [[Browser Agent]]
