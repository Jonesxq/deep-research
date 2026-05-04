# Deep Research - 多智能体深度研究助手

基于 LangGraph 编排的多智能体深度研究系统，支持联网搜索（Bocha API）和本地知识库检索（Milvus RAG），使用通义千问（Qwen）作为 LLM。

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | Vue 3 + TypeScript + Vite |
| 后端 | FastAPI + Uvicorn |
| Agent 编排 | LangGraph + LangChain |
| LLM | 通义千问（DashScope） |
| 联网搜索 | Bocha Web Search API |
| 向量数据库 | Milvus |
| 关系数据库 | PostgreSQL |
| 缓存 | Redis |
| 开发回退 | SQLite + 内存 |

## 项目结构

```
deep_research/
├── main.py                          # CLI 入口
├── config.json                      # 运行时配置
├── .env / .env.example              # 环境变量
├── requirements.txt                 # Python 依赖
├── pyproject.toml                   # 项目元数据
├── app/
│   ├── app_main.py                  # FastAPI 应用入口
│   ├── backend/                     # Web 后端层
│   │   ├── config/settings.py       # Pydantic 应用配置
│   │   ├── router/
│   │   │   ├── health_router.py     # 健康检查路由
│   │   │   └── research_router.py   # 研究任务路由
│   │   ├── schemas/
│   │   │   ├── health.py            # 健康检查模型
│   │   │   └── research.py          # 请求/响应模型
│   │   └── service/
│   │       └── workflow_service.py  # FastAPI → LangGraph 桥接
│   ├── mult_agents/                 # 多智能体核心
│   │   ├── config.py                # AppConfig 配置加载
│   │   ├── graph.py                 # LangGraph StateGraph 定义
│   │   ├── nodes.py                 # 所有节点实现
│   │   ├── prompts.py               # Agent 系统提示词
│   │   ├── state.py                 # ResearchState 状态定义
│   │   ├── tools.py                 # 工具函数（搜索、RAG、计算等）
│   │   ├── memory/                  # 记忆子系统
│   │   │   ├── base.py              # BaseMemory 抽象基类
│   │   │   ├── short_term.py        # 短期记忆
│   │   │   ├── long_term.py         # 长期记忆（SQLite/PG+Milvus）
│   │   │   ├── manager.py           # MemoryManager 统一管理
│   │   │   └── utils.py             # 工具函数
│   │   └── rag/                     # RAG 子系统
│   │       ├── core.py              # RAGSystem（Milvus + DashScope 嵌入）
│   │       └── ingest.py            # 文档入库脚本
│   └── data/
│       └── memory.db                # SQLite 开发数据库
└── front/
    └── agent_front/                 # Vue 3 前端
        ├── package.json
        ├── vite.config.ts           # Vite 配置（含后端代理）
        └── src/
            ├── main.ts
            └── App.vue              # 主界面（聊天 + SSE 流式）
```

## 快速启动

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 配置环境变量

复制 `.env.example` 为 `.env`，填入必要配置：

```bash
DASHSCOPE_API_KEY=your_dashscope_api_key   # 必填
BOCHA_API_KEY=your_bocha_api_key           # 联网搜索需要
```

或直接编辑 `config.json`。

### 3. 启动后端

```bash
cd app
python app_main.py
# 默认监听 0.0.0.0:8000
```

### 4. 启动前端（可选）

```bash
cd front/agent_front
npm install
npm run dev
# 默认 localhost:5173，自动代理 /api 和 /health 到后端
```

### 5. CLI 模式（可选）

```bash
# 交互式
python main.py

# 单次查询
python main.py --once-query "2024年AI Agent领域的发展趋势"
```

## API 接口文档

### 健康检查

```
GET /health
```

响应：

```json
{
  "status": "ok",
  "service": "deepresearch-backend"
}
```

### 同步研究

```
POST /api/v1/research/run
Content-Type: application/json
```

请求体：

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `query` | string | 是 | - | 研究问题 |
| `user_id` | string | 否 | `"default_user"` | 用户标识 |
| `thread_id` | string | 否 | `"default_thread"` | 会话线程标识 |
| `tenant_id` | string | 否 | `"default_tenant"` | 租户标识 |
| `max_iterations` | int (1-6) | 否 | 3 | 最大研究迭代轮数 |
| `enable_memory` | bool | 否 | true | 是否启用跨会话记忆 |

示例请求：

```json
{
  "query": "2024年AI Agent领域的发展趋势",
  "user_id": "user_001",
  "max_iterations": 3
}
```

响应：

```json
{
  "query": "2024年AI Agent领域的发展趋势",
  "user_id": "user_001",
  "thread_id": "default_thread",
  "tenant_id": "default_tenant",
  "final": "# 2024年AI Agent领域深度研究报告\n\n## 核心摘要\n..."
}
```

### 流式研究（SSE）

```
POST /api/v1/research/stream
Content-Type: application/json
```

请求体同上。响应为 `text/event-stream`，逐条推送事件：

| 事件类型 | 字段 | 说明 |
|----------|------|------|
| `status` | `message` | 任务已接收 |
| `phase` | `node`, `message` | Agent 执行进度 |
| `route` | `message` | 路由结果（直接回答 / 多智能体研究） |
| `final` | `query`, `user_id`, `thread_id`, `tenant_id`, `final` | 最终研报 |
| `error` | `message` | 错误信息 |

SSE 事件示例：

```
data: {"type": "status", "message": "任务已接收，正在初始化多智能体链路"}
data: {"type": "phase", "node": "intent", "message": "Intent Router 正在识别问题意图"}
data: {"type": "phase", "node": "plan", "message": "Planner 正在拆解问题"}
data: {"type": "phase", "node": "web_search", "message": "Web Scout 正在检索网络证据"}
data: {"type": "phase", "node": "local_rag", "message": "Local Scout 正在检索本地知识库"}
data: {"type": "phase", "node": "deep_dive", "message": "Evidence Judge 正在进行证据裁判"}
data: {"type": "phase", "node": "analyze", "message": "Analyst 正在生成结论"}
data: {"type": "route", "message": "已走多智能体研究路径"}
data: {"type": "final", "query": "...", "final": "# 研究报告..."}
```

## 多智能体工作流

### 流程概览

```
用户输入
  │
  ▼
┌─────────┐
│  intent  │  意图路由（规则引擎 + LLM 双重判断）
└────┬─────┘
     │
     ├── direct ──────────────────┐
     │                            ▼
     │                   ┌──────────────┐
     │                   │ direct_answer │  直接回答简单问题
     │                   └──────┬───────┘
     │                          ▼ END
     │
     └── multiagent ─────────────┐
                                 ▼
                          ┌──────────┐
                          │   plan   │  拆解问题，生成大纲与搜索计划
                          └────┬─────┘
                               │
                    ┌──────────┴──────────┐
                    ▼                     ▼
            ┌──────────────┐      ┌───────────┐
            │  web_search  │      │ local_rag │  并行：联网搜索 + 本地知识库
            └──────┬───────┘      └─────┬─────┘
                   │                    │
                   └────────┬───────────┘
                            ▼
                    ┌──────────────┐
                    │  deep_dive   │  证据裁判：评分、去重、冲突检测
                    └──────┬───────┘
                           ▼
                    ┌──────────────┐
                    │   analyze    │  形成结论，评估证据完备性
                    └──────┬───────┘
                           │
              ┌────────────┴────────────┐
              │                         │
     needs_more_research            evidence enough
     && iteration < max                │
              │                         │
              ▼                         ▼
       ┌──────────┐              ┌──────────┐
       │ reflect  │              │   write  │  撰写最终 Markdown 研报
       └────┬─────┘              └────┬─────┘
            │                         ▼
            └──→ web_search           END
                 + local_rag
               （补搜循环）
```

### 各节点说明

#### 1. intent — 意图路由

- **规则引擎**：关键词匹配（"调研""趋势""分析" → multiagent；"你好""天气" → direct）
- **LLM 判断**：通义千问输出 `{"route":"direct|multiagent","reason":"..."}`
- LLM 判断优先，规则引擎作为 fallback

#### 2. direct_answer — 直接回答

- 仅在 `intent=direct` 时触发
- 将用户问题 + 跨会话记忆上下文发给 LLM，直接生成回答
- 流程直接到 END

#### 3. plan — 问题拆解与规划

- LLM 输出结构化 JSON：
  - `objective`：核心目标
  - `sub_questions`：核心原问题 + 2-3 个扩展子问题
  - `outline`：大纲章节（每章含 `search_queries`）
  - `budget`：资源预算（最大轮数、来源数、token、时间）
- 从大纲提取搜索词，加上原问题的直接检索词，生成 ≤6 条搜索计划

#### 4. web_search — 网络检索（WebScout）

- 遍历搜索计划中含 `web` 偏好的查询
- 调用 **Bocha Web Search API**，每条查询取 4 条结果
- 去重、过滤低相关性、LLM 整理结构化证据
- Source ID 格式：`WEB{轮次}_{查询序号}-{结果序号}`（如 `WEB1_1-3`）

#### 5. local_rag — 本地知识库检索（LocalRAGScout）

- 与 `web_search` 并行执行
- 查询 **Milvus 向量数据库**，通过 DashScope `text-embedding-v1` 嵌入
- 同样经过 LLM 整理、去重、过滤
- Source ID 格式：`LOC{轮次}_{查询序号}-{结果序号}`（如 `LOC1_1-2`）

#### 6. deep_dive — 证据裁判（EvidenceJudge）

- 合并 `web_evidence` + `local_evidence`
- 每条证据评分：本地知识库 0.92、官方域 0.88、主流媒体 0.72、普通来源 0.58
- 标记低置信度、冲突、缺失证据
- 输出 `evidence_pool`、`audit_flags`、`source_index`

#### 7. analyze — 分析师（Analyst）

- 从证据池形成结论 `findings`，每条绑定 `claim_id` 和 `source_ids`
- 评估证据完备性：`needs_more_research` + `missing_gaps`

#### 8. reflect — 补搜规划（ResearchPlanner）

- 仅在 `needs_more_research=true` 且 `iteration < max_iterations` 时触发
- 基于 `missing_gaps` 生成新的搜索词，回到检索节点重新执行
- 最多循环 `max_iterations` 轮（默认 3）

#### 9. write — 撰写报告（Writer）

- 生成 2000-3000+ 字 Markdown 深度研报
- 使用上标引用（如 `[WEB1_1-1]`），系统自动拼接参考资料章节
- 后处理：清理 JSON 代码块、校验引用 ID、移除非法引用

## ResearchState 状态字段

| 分类 | 字段 | 类型 | 说明 |
|------|------|------|------|
| 输入 | `query` | str | 用户问题 |
| | `user_id` | str | 用户 ID |
| | `tenant_id` | str | 租户 ID |
| | `memory_context` | str | 跨会话记忆上下文 |
| | `messages` | list | LangChain 消息（累加） |
| 意图 | `intent` | str | "direct" 或 "multiagent" |
| | `phase` | str | 当前阶段 |
| 规划 | `plan` | str | 核心目标摘要 |
| | `outline` | list | 大纲章节列表 |
| | `sub_questions` | list | 子问题列表 |
| | `search_plan` | list | 搜索计划 |
| | `budget` | dict | 资源预算 |
| 检索 | `web_evidence` | list | 网页证据（累加） |
| | `local_evidence` | list | 本地证据（累加） |
| | `web_search_trace` | list | 网页检索追踪日志 |
| | `local_rag_trace` | list | 本地检索追踪日志 |
| | `web_retrieval_stats` | dict | 网页检索统计 |
| | `local_retrieval_stats` | dict | 本地检索统计 |
| 裁判 | `evidence_pool` | list | 合并证据池（含可靠性评分） |
| | `audit_flags` | list | 审计标记 |
| | `source_index` | list | 来源索引 |
| 分析 | `findings` | list | 结论列表 |
| | `claim_map` | list | 结论-来源映射 |
| | `needs_more_research` | bool | 是否需要更多研究 |
| | `missing_gaps` | list | 缺失信息列表 |
| 迭代 | `iteration` | int | 当前迭代轮次 |
| | `max_iterations` | int | 最大迭代轮次 |
| | `supplementary_queries` | list | 补搜计划 |
| 输出 | `draft` | str | 草稿 |
| | `final` | str | 最终报告 |

## 记忆系统

```
┌─────────────────────────────────────────────┐
│              MemoryManager                   │
├──────────┬──────────┬───────────┬────────────┤
│ 短期记忆  │ 语义记忆  │ 情景记忆   │ 程序记忆    │
│(Redis/PG) │(PG+Milvus)│(PG+Milvus)│  (PG)     │
└──────────┴──────────┴───────────┴────────────┘
```

- **短期记忆**：当前会话消息，支持 Redis / PostgreSQL / 内存
- **语义记忆**：用户画像、事实、偏好，支持 Milvus 向量检索
- **情景记忆**：历史任务执行轨迹
- **记忆注入**：每次查询前组装用户画像 + 最近消息 + 会话摘要 + 相关记忆，注入 prompt
- **记忆持久化**：每次查询后保存对话，自动提取长期事实/偏好

## 配置

### 配置优先级

```
环境变量 (.env) > 配置文件 (config.json) > 代码默认值
```

### 关键配置项

| 变量 | config.json 字段 | 说明 | 默认值 |
|------|------------------|------|--------|
| `DASHSCOPE_API_KEY` | `api_key` | **必填**，通义千问 API Key | - |
| `BOCHA_API_KEY` | - | Bocha 搜索 API Key（环境变量） | - |
| `MODEL` | `model` | LLM 模型名 | `qwen-plus` |
| `MAX_ITERATIONS` | `max_iterations` | 最大研究轮数 | 3 |
| `ENABLE_MEMORY` | `enable_memory` | 启用记忆系统 | true |
| `REDIS_URL` | `redis_url` | Redis 连接地址 | `redis://127.0.0.1:6379` |
| `POSTGRES_DSN` | `postgres_dsn` | PostgreSQL 连接地址 | `postgresql://127.0.0.1:5432/postgres` |
| `MILVUS_HOST` | `milvus_host` | Milvus 地址 | `127.0.0.1` |
| `MILVUS_PORT` | `milvus_port` | Milvus 端口 | 19530 |
| `MILVUS_COLLECTION` | `milvus_collection` | Milvus 集合名 | `mult_agent_memory` |
| `SHORT_TERM_BACKEND` | `short_term_backend` | 短期记忆后端 | `postgres` |
| `LONG_TERM_BACKEND` | `long_term_backend` | 长期记忆后端 | `postgres` |
| `CHECKPOINTER_BACKEND` | `checkpointer_backend` | LangGraph 检查点后端 | `auto` |
| `MEMORY_TOP_K` | `memory_top_k` | 记忆检索返回数量 | 6 |

## 外部服务依赖

| 服务 | 用途 | 协议 |
|------|------|------|
| DashScope (Qwen) | LLM 推理 + 文本嵌入 | HTTP API |
| Bocha Web Search | 联网搜索 | REST API (`https://api.bocha.cn/v1/web-search`) |
| Milvus | 向量数据库（RAG + 记忆） | gRPC (默认 19530) |
| PostgreSQL | 持久化记忆 + LangGraph 检查点 | PostgreSQL 协议 |
| Redis | 短期记忆 + LangGraph 检查点 | Redis 协议 |
