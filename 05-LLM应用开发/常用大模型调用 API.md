# 常用大模型调用 API

更新时间：2026-05-28

大模型 API 可以先按“接口风格”来理解，而不是一上来背厂商名。真正写代码时，最常遇到的是这几个概念：

```text
base_url + api_key + model + input/messages + stream + tools/function calling
```

换句话说，调用大模型很像“给不同快递公司寄件”：寄件地址、账号密钥、服务类型不一样，但包裹里通常都有收件内容、期望格式、是否实时返回、是否允许调用外部工具这些信息。

## 常见 API 类型

| 类型          | 常见代表                                        | 适合什么                                         |
| ----------- | ------------------------------------------- | -------------------------------------------- |
| OpenAI 系    | OpenAI Responses API / Chat Completions     | 通用文本、多模态、结构化输出、工具调用、Agent 开发                 |
| Anthropic 系 | Claude Messages API                         | 长文本分析、代码任务、对话式任务、较复杂的推理和写作                   |
| Google 系    | Gemini generateContent / Live API           | 多模态、长上下文、Google 生态、实时语音或视频类能力                |
| OpenAI 兼容接口 | DeepSeek、Qwen/阿里百炼、智谱 GLM、火山方舟、百度千帆等        | 初学和工程接入最友好，通常只改 `base_url`、`api_key`、`model` |
| 聚合平台 API    | OpenRouter、Together、SiliconFlow、Replicate 等 | 一个入口调用多个模型，适合评测、试验和模型切换                      |

## OpenAI 系：最常见的调用方式

OpenAI 现在最值得优先学习的是 `Responses API`。如果把大模型调用理解成“给模型一个任务，让它返回结果”，`Responses API` 就是更统一的新入口：文本、图片、文件、流式输出、工具调用、结构化输出都往这个入口靠。

### Responses API

API 定义：

```text
POST https://api.openai.com/v1/responses
Authorization: Bearer $OPENAI_API_KEY
Content-Type: application/json
```

最小请求体可以先只记住三个字段：

| 字段 | 作用 |
| --- | --- |
| `model` | 选择使用哪个模型 |
| `instructions` | 给模型的全局要求，类似“你应该以什么身份、什么规则回答” |
| `input` | 用户输入，可以是字符串，也可以是包含文本、图片、文件等内容的数组 |

下面的模型名只是示例，实际开发时以官方模型列表和你账号可用权限为准。

最小例子：

```bash
curl https://api.openai.com/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-5.5",
    "instructions": "你是一个适合初学者的 AI 学习助手。",
    "input": "用三句话解释什么是大模型 API。"
  }'
```

返回结果里最重要的是：

```json
{
  "id": "resp_xxx",
  "status": "completed",
  "output": [
    {
      "type": "message",
      "role": "assistant",
      "content": [
        {
          "type": "output_text",
          "text": "这里是模型生成的回答"
        }
      ]
    }
  ],
  "usage": {
    "input_tokens": 36,
    "output_tokens": 87,
    "total_tokens": 123
  }
}
```

可以把它理解成：

- `output` 是模型真正返回的内容。
- `output_text` 是文本结果。
- `usage` 是本次调用消耗了多少 token，用来估算成本。

### 流式输出格式

如果要流式输出，加上 `stream: true`：

```bash
curl https://api.openai.com/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-5.5",
    "instructions": "你是一个适合初学者的 AI 学习助手。",
    "input": "解释一下 Agent 为什么需要工具调用。",
    "stream": true
  }'
```

流式输出时，服务端会不断返回事件。聊天产品里“字一个个冒出来”的效果，通常就是靠这种方式做的。

Responses API 的流式输出本质上是 Server-Sent Events，简称 SSE。它不是等整段回答生成完再返回一个 JSON，而是边生成边返回一小块事件。

如果直接看原始 HTTP 响应，大致会长这样。实际字段可能更多，但最重要的是 `type` 和 `delta`：

```text
event: response.created
data: {"type":"response.created","response":{"id":"resp_abc","status":"in_progress"}}

event: response.output_text.delta
data: {"type":"response.output_text.delta","item_id":"msg_abc","output_index":0,"content_index":0,"delta":"Agent","sequence_number":1}

event: response.output_text.delta
data: {"type":"response.output_text.delta","item_id":"msg_abc","output_index":0,"content_index":0,"delta":" 需要","sequence_number":2}

event: response.output_text.delta
data: {"type":"response.output_text.delta","item_id":"msg_abc","output_index":0,"content_index":0,"delta":"工具调用","sequence_number":3}

event: response.output_text.done
data: {"type":"response.output_text.done","item_id":"msg_abc","output_index":0,"content_index":0,"text":"Agent 需要工具调用","sequence_number":4}

event: response.completed
data: {"type":"response.completed","response":{"id":"resp_abc","status":"completed"}}
```

可以把它理解成：

- `response.created`：这次回答开始了。
- `response.output_text.delta`：新增了一小段文本，真正要实时显示的通常就是这里的 `delta`。
- `response.output_text.done`：文本片段结束了，里面的 `text` 是拼好的完整文本。
- `response.completed`：这次回答整体完成了。
- `error`：如果中途失败，会返回错误事件。

所以前端或命令行程序通常不是等 `response.completed`，而是一看到 `response.output_text.delta` 就把 `delta` 追加到屏幕上。

如果用 SDK，通常已经帮你把 SSE 拆成了事件对象，代码会更像这样：

```python
from openai import OpenAI

client = OpenAI()

stream = client.responses.create(
    model="gpt-5.5",
    input="解释一下 Agent 为什么需要工具调用。",
    stream=True,
)

for event in stream:
    if event.type == "response.output_text.delta":
        print(event.delta, end="")
```

如果你用的是旧的 `Chat Completions API`，流式格式会不太一样。它返回的是一段段 `chunk`，文本通常在 `choices[0].delta.content` 里：

```text
data: {"choices":[{"delta":{"role":"assistant","content":""}}]}

data: {"choices":[{"delta":{"content":"Agent"}}]}

data: {"choices":[{"delta":{"content":" 需要"}}]}

data: {"choices":[{"delta":{"content":"工具调用"}}]}

data: {"choices":[{"delta":{},"finish_reason":"stop"}]}
```

对应的读取代码一般是：

```python
from openai import OpenAI

client = OpenAI()

stream = client.chat.completions.create(
    model="gpt-5.5",
    messages=[
        {"role": "user", "content": "解释一下 Agent 为什么需要工具调用。"}
    ],
    stream=True,
)

for chunk in stream:
    text = chunk.choices[0].delta.content or ""
    print(text, end="")
```

如果要让模型调用工具，可以给它传 `tools`：

```json
{
  "model": "gpt-5.5",
  "input": "北京今天适合穿什么衣服？",
  "tools": [
    {
      "type": "function",
      "name": "get_weather",
      "description": "查询某个城市的天气",
      "parameters": {
        "type": "object",
        "properties": {
          "city": {
            "type": "string",
            "description": "城市名称"
          }
        },
        "required": ["city"]
      }
    }
  ],
  "tool_choice": "auto"
}
```

这时模型不一定直接回答天气，而可能先返回一个 `function_call`，意思是：“我需要调用 `get_weather`，参数是某个城市”。真正查询天气的代码仍然由你的程序执行，模型只是决定该调用哪个工具、传什么参数。

### Chat Completions API

`Chat Completions API` 是更早也更常见的聊天接口。很多教程、旧项目、OpenAI 兼容平台仍然使用它。新项目可以优先学 `Responses API`，但理解 `Chat Completions` 很有必要，因为国内外很多平台都按这个格式做兼容。

API 定义：

```text
POST https://api.openai.com/v1/chat/completions
Authorization: Bearer $OPENAI_API_KEY
Content-Type: application/json
```

核心字段：

| 字段 | 作用 |
| --- | --- |
| `model` | 选择模型 |
| `messages` | 对话历史，按 `role + content` 组织 |
| `stream` | 是否流式返回 |
| `tools` | 可选，给模型声明可调用工具 |

最小例子：

```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-5.5",
    "messages": [
      {
        "role": "developer",
        "content": "你是一个适合初学者的 AI 学习助手。"
      },
      {
        "role": "user",
        "content": "用三句话解释什么是大模型 API。"
      }
    ]
  }'
```

返回结果里最重要的是：

```json
{
  "id": "chatcmpl_xxx",
  "object": "chat.completion",
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "这里是模型生成的回答"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 19,
    "completion_tokens": 10,
    "total_tokens": 29
  }
}
```

可以把它理解成：

- `messages` 是你发给模型的上下文。
- `choices[0].message.content` 是模型这次生成的回答。
- `prompt_tokens` 是输入消耗，`completion_tokens` 是输出消耗。

`Responses API` 和 `Chat Completions API` 最大的直觉区别是：

| 对比点  | Responses API            | Chat Completions API |
| ---- | ------------------------ | -------------------- |
| 设计目标 | 更统一的新入口，适合多模态、工具、Agent   | 经典聊天接口，兼容生态很广        |
| 输入字段 | `input` + `instructions` | `messages`           |
| 输出位置 | `output[].content[]`     | `choices[].message`  |
| 学习建议 | 新项目优先学                   | 读旧代码、接国内兼容平台一定要懂     |

## Anthropic 系：Claude Messages API

Anthropic Claude 最常见的是 `Messages API`。它的直觉和 Chat Completions 很像：你传入一组 `messages`，Claude 生成下一条 assistant 消息。

API 定义：

```text
POST https://api.anthropic.com/v1/messages
x-api-key: $ANTHROPIC_API_KEY
anthropic-version: 2023-06-01
content-type: application/json
```

核心字段：

| 字段           | 作用                                       |
| ------------ | ---------------------------------------- |
| `model`      | 选择 Claude 模型                             |
| `max_tokens` | 限制最多输出多少 token，Anthropic API 通常需要显式传这个字段 |
| `messages`   | 对话历史，只包含 `user` 和 `assistant` 角色         |
| `system`     | 可选，全局系统指令，通常单独放在 `messages` 外面           |

最小例子：

```bash
curl https://api.anthropic.com/v1/messages \
  --header "x-api-key: $ANTHROPIC_API_KEY" \
  --header "anthropic-version: 2023-06-01" \
  --header "content-type: application/json" \
  --data '{
    "model": "claude-opus-4-7",
    "max_tokens": 1024,
    "system": "你是一个适合初学者的 AI 学习助手。",
    "messages": [
      {
        "role": "user",
        "content": "用三句话解释什么是大模型 API。"
      }
    ]
  }'
```

返回结果里最重要的是：

```json
{
  "id": "msg_xxx",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "这里是 Claude 生成的回答"
    }
  ],
  "model": "claude-opus-4-7",
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 12,
    "output_tokens": 6
  }
}
```

可以把它理解成：

- `content` 是一个数组，因为 Claude 的消息内容可以不只是纯文本，也可能包含图片等不同类型的块。
- `content[0].text` 通常就是你要展示给用户的回答。
- `stop_reason` 表示为什么停止生成，比如正常结束、达到 `max_tokens` 等。
- `usage` 用来估算成本。

多轮对话要注意：`Messages API` 是无状态的。也就是说，服务端不会自动记住上一次聊了什么，你需要每次把历史消息一起传过去。

```json
{
  "model": "claude-opus-4-7",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "什么是大模型 API？"
    },
    {
      "role": "assistant",
      "content": "大模型 API 是让程序调用大模型能力的接口。"
    },
    {
      "role": "user",
      "content": "那它和 Agent 有什么关系？"
    }
  ]
}
```

Claude 的工具调用也是通过在请求里声明工具 schema，让模型决定是否调用。学习时可以先把 `messages`、`system`、`max_tokens` 掌握牢，再进入工具调用。

## 服务端 Prompt Cache

Prompt Cache 用来复用请求中重复出现的输入前缀。它减少的通常是“输入 token 的计算成本和延迟”，不是让 token 从账单或上下文里彻底消失。

更准确地说，大模型服务端常见的 cache 叫 Prompt Caching。它缓存的是重复的输入前缀，例如：

- 很长的 system prompt。
- 固定的工具定义。
- 固定的输出格式说明。
- Few-shot 示例。
- 长文档、代码仓库摘要、项目背景。
- 多轮对话里前面没有变化的历史消息。

它通常不缓存最终回答。即使命中 cache，模型也会基于当前输入重新生成输出，所以输出 token 仍然会产生。

### OpenAI 的 Prompt Caching

OpenAI 的 Prompt Caching 通常是自动启用的，不需要你专门写一段“创建缓存”的代码。请求里如果有足够长、完全相同的输入前缀，服务端会尽量复用之前处理过的前缀。

可以先记住几个要点：

| 要点 | 说明 |
| --- | --- |
| 是否自动 | 通常自动生效 |
| 缓存对象 | 输入 prompt 的相同前缀 |
| 适用场景 | 长 system prompt、工具列表、固定示例、长上下文 |
| 命中条件 | 前缀要尽量完全一致 |
| 主要收益 | 降低输入 token 成本、降低延迟 |
| 不会改变什么 | 不会改变模型输出逻辑，输出仍然重新生成 |

最简单的优化方式是：把稳定内容放在前面，把每次变化的用户问题放在后面。

```json
{
  "model": "gpt-5.5",
  "instructions": "这里放很长但稳定的系统规则、工具使用约束、回答格式要求。",
  "input": "这里放每次变化的用户问题"
}
```

如果是 Agent，工具定义通常很长，而且很多轮都不变。把工具定义保持稳定，就更容易命中缓存：

```json
{
  "model": "gpt-5.5",
  "input": "帮我分析这个报错下一步该查什么。",
  "tools": [
    {
      "type": "function",
      "name": "search_logs",
      "description": "搜索服务日志",
      "parameters": {
        "type": "object",
        "properties": {
          "keyword": {
            "type": "string"
          }
        },
        "required": ["keyword"]
      }
    }
  ]
}
```

响应里的 `usage` 通常会告诉你有多少输入 token 命中了缓存，例如：

```json
{
  "usage": {
    "input_tokens": 2006,
    "output_tokens": 300,
    "total_tokens": 2306,
    "input_tokens_details": {
      "cached_tokens": 1920
    }
  }
}
```

这里的意思是：这次请求一共有 `2006` 个输入 token，其中 `1920` 个来自缓存命中。它们仍然算在输入上下文里，但计费和处理速度会更友好。

OpenAI 也提供和缓存相关的参数，例如：

```json
{
  "model": "gpt-5.5",
  "input": "你的请求内容",
  "prompt_cache_key": "agent-project-docs-v1",
  "prompt_cache_retention": "24h"
}
```

可以这样理解：

- `prompt_cache_key`：帮助服务端把相似请求路由到更容易命中缓存的位置。
- `prompt_cache_retention`：控制缓存保留策略，例如更长时间保留可复用前缀。具体是否支持要看模型。普通 in-memory 缓存通常是分钟级，扩展缓存最长可到约 24 小时。

### Anthropic 的 Prompt Caching

Anthropic Claude 也支持 Prompt Caching，但使用方式更显式：你需要在想缓存的内容块上加 `cache_control`。

一个典型例子是：把很长的背景资料放在前面缓存起来，后面的问题每次变化。

```json
{
  "model": "claude-opus-4-7",
  "max_tokens": 1024,
  "system": [
    {
      "type": "text",
      "text": "这里放很长但稳定的系统规则、项目背景、代码库说明。",
      "cache_control": {
        "type": "ephemeral"
      }
    }
  ],
  "messages": [
    {
      "role": "user",
      "content": "基于上面的项目背景，解释这个报错可能是什么原因。"
    }
  ]
}
```

如果希望缓存保留 1 小时，可以在 `cache_control` 里加 `ttl`：

```json
{
  "type": "text",
  "text": "这里放很长但稳定的系统规则、项目背景、代码库说明。",
  "cache_control": {
    "type": "ephemeral",
    "ttl": "1h"
  }
}
```

Anthropic 的返回里会把普通输入、缓存创建、缓存读取分开统计：

```json
{
  "usage": {
    "input_tokens": 21,
    "cache_creation_input_tokens": 188086,
    "cache_read_input_tokens": 0,
    "output_tokens": 393
  }
}
```

第二次命中缓存时，可能变成：

```json
{
  "usage": {
    "input_tokens": 21,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 188086,
    "output_tokens": 393
  }
}
```

可以这样理解：

- `cache_creation_input_tokens`：第一次写入缓存的输入 token。
- `cache_read_input_tokens`：后续从缓存读取的输入 token。
- `input_tokens`：没有走缓存的普通输入 token。
- `output_tokens`：模型生成回答消耗的 token。

### 缓存一般多久失效

Prompt Cache 不是一个永久缓存，更像是服务端为了连续请求做的“短期加速层”。不同平台和模型的保留时间不同，也可能受负载、请求频率、缓存策略影响。

| 平台                            | 常见失效时间                         | 说明                                                 |
| ----------------------------- | ------------------------------ | -------------------------------------------------- |
| OpenAI in-memory cache        | 通常空闲 5 到 10 分钟后可能失效，最长可到约 1 小时 | 默认短期缓存，保存在易失性的 GPU 内存里                             |
| OpenAI extended cache         | 最长约 24 小时                      | 需要模型支持，可通过 `prompt_cache_retention` 选择             |
| Anthropic Claude 默认 cache     | 5 分钟                           | 使用 `cache_control: {"type": "ephemeral"}` 时的默认 TTL |
| Anthropic Claude 1-hour cache | 1 小时                           | 需要显式设置 `ttl: "1h"`，通常有额外成本                         |

可以这样记：

- 如果用户连续追问，5 分钟内复用同一段长上下文，命中概率通常更高。
- 如果两次请求中间隔了几十分钟，普通短期 cache 很可能已经失效。
- 如果一个 Agent 子任务可能跑很久，或者用户可能隔一会儿才继续问，可以考虑 1 小时或 24 小时这类扩展缓存能力。
- cache 命中不是强保证，最好通过 `usage` 里的缓存字段观察实际效果。

### 怎么写更容易命中 cache

| 做法                   | 原因                     |
| -------------------- | ---------------------- |
| 把稳定内容放在 prompt 前面    | cache 通常匹配输入前缀         |
| 把用户每次变化的问题放在最后       | 避免前缀被变化内容打断            |
| 工具定义保持顺序和内容稳定        | 工具 schema 改一点也可能破坏缓存   |
| 固定示例不要频繁改写           | few-shot 示例通常很适合缓存     |
| 记录 usage 里的 cache 字段 | 不看指标很难知道有没有命中          |
| 不要为了 cache 牺牲上下文正确性  | 命中 cache 不是目标，回答正确才是目标 |

对 Agent 来说，最值得缓存的是“稳定而很长”的部分：系统规则、工具说明、项目背景、代码库摘要、RAG 检索到的固定长文档。最不适合指望缓存的是“每次都不一样”的用户问题、实时搜索结果、临时工具返回。

## 为什么 OpenAI 兼容接口很重要

很多平台会提供“OpenAI 兼容”的接口。它的意思不是这些平台都在用 OpenAI 的模型，而是请求格式尽量做得相似。

例如，原来代码可能长这样：

```python
from openai import OpenAI

client = OpenAI(
    api_key="你的 API Key",
    base_url="https://api.example.com/v1",
)

response = client.chat.completions.create(
    model="某个模型名",
    messages=[
        {"role": "user", "content": "解释一下什么是 Agent"}
    ],
)

print(response.choices[0].message.content)
```

如果另一个平台也兼容 OpenAI 接口，很多时候只需要换三处：

- `api_key`：换成新平台的密钥。
- `base_url`：换成新平台的 API 地址。
- `model`：换成新平台的模型名。

这对学习很有帮助：先学会一种调用方式，再切换模型平台，就不会每次都像重新开始。

## 国内常用平台

| 平台 | 常见用途 | 备注 |
| --- | --- | --- |
| 阿里云百炼 / DashScope | Qwen 系列、DeepSeek、Kimi、GLM 等模型服务 | 兼容 OpenAI 接口，适合中文应用、企业接入、RAG 和 Agent |
| DeepSeek API | 代码、推理、成本敏感场景 | 官方支持 OpenAI / Anthropic 兼容格式 |
| 智谱 BigModel / GLM | GLM 系列、智能体开发、长上下文任务 | 支持 HTTP API、SDK、OpenAI SDK 兼容和 LangChain 集成 |
| 火山方舟 | 企业模型服务、推理、评测、应用构建 | 偏企业云平台和模型服务管理 |
| 百度千帆 | 文心 / ERNIE 系列、企业云接入 | 偏百度智能云生态 |

## 学习顺序建议

1. 先学会一次最小调用：给模型发一句话，拿到返回文本。
2. 再学流式输出：让回答一边生成一边显示，聊天体验会好很多。
3. 再学结构化输出：让模型稳定返回 JSON，方便程序继续处理。
4. 再学工具调用：让模型不只回答文字，还能调用搜索、数据库、文件系统、代码执行等工具。
5. 最后把这些串起来，做一个简单 Agent：接收目标、选择工具、观察结果、继续推进任务。

## 和 Agent 的关系

Agent 的核心不是“多聊几轮天”，而是让模型能在任务中行动。API 是 Agent 和外部世界连接的入口：

- `messages/input` 负责告诉模型当前目标和上下文。
- `tools/function calling` 负责告诉模型有哪些动作可以做。
- `structured outputs` 负责让模型输出可被程序解析的结果。
- `stream` 负责改善实时交互体验。
- `usage/token` 负责估算成本和优化延迟。

所以学习大模型 API，本质上是在学习 Agent 的“神经接口”：模型靠它接收任务，也靠它把计划和动作交给程序执行。

## 参考资料

- [OpenAI Responses API](https://developers.openai.com/api/reference/resources/responses/methods/create)
- [OpenAI Streaming Responses](https://developers.openai.com/api/docs/guides/streaming-responses)
- [OpenAI Streaming Events](https://platform.openai.com/docs/api-reference/responses-streaming)
- [OpenAI Prompt Caching](https://platform.openai.com/docs/guides/prompt-caching)
- [OpenAI Chat Completions API](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)
- [Anthropic Messages API](https://docs.anthropic.com/en/api/messages)
- [Anthropic Messages API 示例](https://docs.anthropic.com/en/api/messages-examples)
- [Anthropic Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Gemini API 文档](https://ai.google.dev/gemini-api/docs)
- [DeepSeek API 文档](https://api-docs.deepseek.com/)
- [阿里云百炼文档](https://help.aliyun.com/zh/model-studio/what-is-model-studio)
- [智谱开放平台文档](https://docs.bigmodel.cn/)
