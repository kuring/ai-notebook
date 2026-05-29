# OpenSpec

## 一句话解释

OpenSpec 是一套面向 AI Coding Assistant 的规格驱动开发工具。它让人和 Coding Agent 在写代码前，先把“为什么改、改什么、怎么验收”写成可审查的文档，再让 Agent 按任务清单实现。

更通俗地说：平时我们可能直接对 Codex 说“帮我加一个功能”，OpenSpec 则要求先把这句话拆成一组能检查的文件，避免需求只留在聊天记录里。

## 它解决什么问题

Coding Agent 最大的问题不是不会写代码，而是容易在需求不清楚时自己补全细节：

- 需求只在聊天里，过几轮以后上下文变散。
- Agent 可能按自己的理解扩大范围。
- 实现完成后，很难判断“这次改动是否符合最初意图”。
- 多次迭代后，项目当前能力和历史决策缺少稳定记录。

OpenSpec 的做法是把一次变更变成一个独立目录。这个目录里同时保存意图、规格、设计和任务，等变更完成后，再把规格合并进主规格目录。

## 核心思想

OpenSpec 不是让你在编码前写厚厚的 PRD，而是给 Coding Agent 加一个轻量约束层：

1. 先对齐意图：这个变更到底解决什么问题。
2. 再写规格：系统应该表现出什么行为。
3. 再拆任务：实现时要做哪些小步骤。
4. 最后归档：完成后把规格同步到项目当前状态。

它强调的是“可审查的意图”，不是“流程越复杂越好”。

![[attachments/openspec-change-lifecycle-20260529.svg]]

## 项目结构

执行 `openspec init` 后，项目里通常会出现类似结构：

```text
openspec/
  specs/
    <domain>/
      spec.md
  changes/
    <change-name>/
      proposal.md
      design.md
      tasks.md
      specs/
        <domain>/
          spec.md
    archive/
  config.yaml
AGENTS.md
```

![[attachments/openspec-file-map-20260529.svg]]

几个关键文件的作用：

| 文件 | 作用 |
| --- | --- |
| `openspec/specs/` | 当前系统已经具备的能力，类似“现状说明书” |
| `openspec/changes/<change>/proposal.md` | 这次为什么要改、范围是什么、准备怎么做 |
| `openspec/changes/<change>/specs/` | 这次变更带来的规格增量 |
| `openspec/changes/<change>/design.md` | 技术方案、权衡、架构影响 |
| `openspec/changes/<change>/tasks.md` | Agent 实现时要逐项完成的任务清单 |
| `openspec/changes/archive/` | 已完成变更的历史记录 |
| `AGENTS.md` | 给 AI Coding Assistant 的项目内指令 |

## Delta Spec 是什么

OpenSpec 里最重要的概念是 delta spec，也就是“相对当前规格，这次要改变什么”。

一个简化例子：

```markdown
# Delta for Auth

## ADDED Requirements

### Requirement: Two-Factor Authentication
系统必须支持用户开启两步验证。

#### Scenario: 登录时要求 OTP
- GIVEN 用户已经开启两步验证
- WHEN 用户输入正确的账号密码
- THEN 系统要求用户继续输入一次性验证码

## MODIFIED Requirements

### Requirement: Session Timeout
系统必须在 30 分钟无操作后让会话失效。

## REMOVED Requirements

### Requirement: Remember Me
移除“长期记住登录状态”的能力。
```

这比“帮我加 2FA”更适合交给 Coding Agent，因为它明确了可验证行为。

## 常用功能

### 1. 初始化项目

在一个代码仓库里安装 OpenSpec 的目录和 AI 工具配置。

```bash
openspec init
```

如果只想配置 Codex，可以用非交互方式：

```bash
openspec init --tools codex
```

### 2. 创建变更

默认 core 工作流里，常见入口是：

```text
/opsx:propose add-dark-mode
```

它会让 Agent 创建一个变更目录，并生成 proposal、spec、design、tasks 等规划文件。

如果需求还比较模糊，可以先用：

```text
/opsx:explore
```

它更像“先一起想清楚问题”，不急着创建完整 change。

### 3. 实现变更

```text
/opsx:apply
```

Agent 会读取当前变更下的 `tasks.md`，按任务清单实现，并在过程中更新任务状态。

### 4. 同步规格

OpenSpec 的新工作流里有 sync 概念：把变更里的 delta specs 同步进主规格，让 `openspec/specs/` 反映项目完成后的真实状态。

是否有单独的 `/opsx:sync` 命令，取决于你当前 OpenSpec profile 和 Codex prompt 是否生成了对应文件。可以这样检查：

```bash
ls ~/.codex/prompts | grep '^opsx-'
```

如果没有 `opsx-sync.md`，通常在 `/opsx:archive` 时让 Codex 根据提示完成同步或询问是否同步即可。

### 5. 归档变更

```text
/opsx:archive
```

变更完成后，把 `openspec/changes/<change-name>/` 移到 `openspec/changes/archive/`，保留完整历史。

### 6. 查看和校验

这些命令在终端里执行，适合让 Codex 在实现前后帮你跑：

```bash
openspec list
openspec show <change-name>
openspec validate <change-name>
openspec view
```

- `openspec list`：查看当前有哪些未完成变更。
- `openspec show`：查看某个变更的 proposal、tasks 和规格更新。
- `openspec validate`：检查规格格式和结构。
- `openspec view`：打开交互式视图查看 specs 和 changes。

## 在 Codex 中怎么使用

![[attachments/openspec-codex-loop-20260529.svg]]

### 第一步：在目标代码仓库安装 OpenSpec

OpenSpec 是给具体代码项目用的，不是给这个笔记仓库本身用的。假设你要在 `/Users/kuring/my_git/ikki` 里使用：

```bash
cd /Users/kuring/my_git/ikki
npm install -g @fission-ai/openspec@latest
openspec init --tools codex
```

官方文档要求 Node.js 20.19.0 或更高版本。安装方式也可以换成 `pnpm`、`yarn` 或 `bun`，但在 Codex 里最直接的方式通常是先用 `npm` 全局安装。

### 第二步：重启或刷新 Codex

OpenSpec 会为 Codex 生成提示词/命令文件。官方支持工具说明里写到，Codex 的命令文件会放在 `$CODEX_HOME/prompts/`，如果没有设置 `$CODEX_HOME`，通常就是 `~/.codex/prompts/`。

如果你发现 slash command 没出现，先做三件事：

```bash
openspec update
ls ~/.codex/prompts | grep opsx
openspec list
```

然后重启 Codex，让它重新加载这些提示词。

### 第三步：让 Codex 先提案，不要马上改代码

推荐对 Codex 这样说：

```text
/opsx:propose 给 Ikki 增加一次命令执行前的权限确认机制
```

或者如果 slash command 在当前 Codex 版本里没有识别，就直接用自然语言调用 OpenSpec 工作流：

```text
请按 OpenSpec 的 propose 流程来处理这个需求：
给 Ikki 增加一次命令执行前的权限确认机制。
先不要修改代码，只创建或更新 openspec/changes 下的 proposal、spec、design、tasks，
完成后让我审阅。
```

这一步的重点是：先让 Codex 产出可审查的变更文件，而不是直接动代码。

### 第四步：审阅 proposal、spec、design、tasks

让 Codex 展示重点：

```text
请总结这个 OpenSpec change 的范围、非目标、风险和验收标准。
```

你重点看这些问题：

- 这个 change 是否太大，是否应该拆小。
- `proposal.md` 有没有写清楚意图和范围。
- delta spec 是否描述了用户可观察行为，而不是只写实现细节。
- `tasks.md` 是否能逐项验证。
- 有没有测试、回滚或兼容性说明。

如果不满意，继续让 Codex 改 OpenSpec 文档，不要急着进入实现。

### 第五步：确认后再让 Codex 实现

确认方案后再说：

```text
/opsx:apply
```

如果 slash command 不可用，可以说：

```text
请按当前 OpenSpec change 的 tasks.md 实现。
实现时保持每一步可验证，遇到设计与代码不一致时先更新 OpenSpec 文档，再继续编码。
```

实现过程中，Codex 应该：

- 读取 `openspec/changes/<change-name>/tasks.md`。
- 按任务顺序修改代码。
- 运行相关测试或检查。
- 勾选已完成任务。
- 如果发现原设计不合理，回头更新 `design.md` 或 spec。

### 第六步：验证和归档

实现完成后，让 Codex 跑：

```bash
openspec validate <change-name>
```

再让它总结：

```text
请对照 OpenSpec proposal、delta specs 和 tasks，检查这次实现是否满足验收标准。
```

确认没问题后：

```text
/opsx:archive
```

或者自然语言说：

```text
请按 OpenSpec 流程检查 delta specs 是否需要同步，并归档这个 change。
```

## Codex 里的推荐使用节奏

对小改动，不一定要完整走 OpenSpec。适合直接让 Codex 做。

对中大型改动，建议这样走：

```text
想法
  -> /opsx:propose
  -> 人审 proposal/spec/design/tasks
  -> /opsx:apply
  -> 跑测试和 openspec validate
  -> /opsx:archive
```

我的个人用法建议：

- 一句话能说清楚的小修复：不用 OpenSpec。
- 涉及多个文件、多个模块、权限、安全、数据结构变化：用 OpenSpec。
- 需求还没想清楚：先让 Codex 用 OpenSpec propose，不要 apply。
- 对线上系统或危险操作：OpenSpec 只负责规划，真实执行仍然要保留人工确认点。

## 适合使用的场景

- 新功能开发。
- 跨模块重构。
- Agent 工具权限、状态机、记忆、评测这类容易失控的功能。
- 需要保留设计决策和验收标准的改动。
- 多轮迭代、多人协作、以后可能复盘的项目。

## 不太适合的场景

- 改一个错别字。
- 调整几行样式。
- 一次性实验代码。
- 需求本身还只是闲聊，没有进入可实现阶段。
- 你已经有非常成熟的 Issue、ADR、PRD 和测试流程，而且团队不想再加一层文档。

## 和其他文档的区别

| 文档     | 主要回答          | OpenSpec 的区别                 |
| ------ | ------------- | ---------------------------- |
| README | 这个项目现在是什么、怎么用 | OpenSpec 更关注一次变更如何被规划、实现和归档  |
| Issue  | 有什么问题或需求      | OpenSpec 会进一步写规格增量、设计和任务     |
| PRD    | 产品想要什么        | OpenSpec 更贴近代码仓库和可验证行为       |
| ADR    | 为什么做某个技术决策    | OpenSpec 可以包含设计决策，但还会连到任务和验收 |
| 测试用例   | 系统是否按预期工作     | OpenSpec 先定义预期行为，再推动测试和实现    |

## 注意事项

- 不要把 OpenSpec 当成“让 Agent 自动做所有决定”的工具。它的价值在于让决定更容易被审阅。
- `specs/` 应该描述系统行为，不要写成代码实现细节清单。
- `tasks.md` 要能被逐项检查，不要写“优化代码质量”这种空泛任务。
- 变更太大时，先拆成多个 change。
- Codex 的 slash command 支持可能随版本变化。如果命令不可用，用自然语言明确要求“按 OpenSpec propose/apply/archive 流程处理”，并让 Codex 读取 `openspec/AGENTS.md`。

## 参考资料

- [OpenSpec 官方网站](https://openspec.pro/)
- [OpenSpec GitHub README](https://github.com/Fission-AI/OpenSpec)
- [OpenSpec Getting Started](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md)
- [OpenSpec Commands](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md)
- [OpenSpec Supported Tools](https://github.com/Fission-AI/OpenSpec/blob/main/docs/supported-tools.md)
