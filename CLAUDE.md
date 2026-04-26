# SuperBizAgent

企业级智能对话和运维助手，支持 RAG 知识库问答和 AIOps 智能诊断。

## 技术栈

- **框架**: FastAPI + LangChain + LangGraph
- **LLM**: 阿里云 DashScope (通义千问)
- **向量库**: Milvus (Docker)
- **工具协议**: MCP (Model Context Protocol)
- **包管理**: uv (推荐) 或 pip
- **Python**: 3.11+

## 项目结构

```
app/
├── api/          # 路由层 (chat, aiops, file, health)
├── services/     # 业务层 (RAG, AIOps, vector store)
├── agent/        # Agent 模块 (MCP client, AIOps planner/executor/replanner)
├── models/       # Pydantic 数据模型
├── tools/        # LangChain 工具 (knowledge, time)
├── core/         # 核心组件 (LLM factory, Milvus client)
├── utils/        # 工具类 (Loguru logger)
├── config.py     # 配置管理 (pydantic-settings, .env)
└── main.py       # FastAPI 入口
mcp_servers/      # MCP 服务 (cls_server :8003, monitor_server :8004)
aiops-docs/       # 运维知识库 Markdown 文档
static/           # Web 前端 (index.html, app.js, styles.css)
```

## 常用命令

```bash
# 安装依赖
uv venv && source .venv/bin/activate && uv pip install -e .

# 一键初始化（Docker + 服务 + 上传文档）
make init

# 启动 / 停止所有服务
make start
make stop

# 开发模式（热重载）
make dev

# 代码质量
make format   # ruff format
make lint     # ruff check
make test     # pytest
```

## 配置

`.env` 文件（必填）：

```bash
DASHSCOPE_API_KEY=your-api-key
DASHSCOPE_API_BASE=https://dashscope.aliyuncs.com/compatible-mode/v1
DASHSCOPE_MODEL=qwen-max
MILVUS_HOST=localhost
MILVUS_PORT=19530
```

## 服务端口

| 服务 | 端口 |
|------|------|
| FastAPI 主服务 | 9900 |
| CLS MCP 服务 | 8003 |
| Monitor MCP 服务 | 8004 |
| Milvus | 19530 |

## 注意事项

- `.env` 已在 `.gitignore` 中，不会提交到 git
- Milvus 数据目录 `volumes/` 已忽略
- 日志目录 `logs/` 已忽略
- AIOps 采用 Plan-Execute-Replan 模式，依赖 MCP 工具调用
