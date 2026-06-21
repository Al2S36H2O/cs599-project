# 科目一智能学习助手

基于 Agentic RAG 的智能驾考知识库系统，为科目一学员提供精准的交通法规知识问答服务。

## 项目简介

针对传统驾考刷题 App 缺乏个性化知识答疑的痛点，本项目从零构建了一个 AI Agent 系统。系统支持上传驾考教材文档自动建立知识索引，学员以自然语言自由提问，Agent 通过混合检索（Dense + BM25）+ 纠错型 RAG（CRAG）+ 并行子 Agent 分解，返回带来源引用的准确答案。

## 方向

**方向一：Agentic AI 原生开发**（从零构建 AI Agent 系统）

涵盖的核心技术要素（全部 6 项）：

| 技术要素 | 本系统实现 |
|---|---|
| SDD 规格驱动开发 | Product Spec / Architecture Spec / API Spec 三层规格 |
| 工具使用 / Function Calling | search_knowledge_base + get_current_weather，Agent 自主调用 |
| 记忆机制 | 对话窗口（Short-term）+ 持久化笔记（Long-term）+ 向量数据库（Vector Memory） |
| 状态管理与多步骤推理 | LangGraph 状态图编排 + ReAct 模式 |
| 多智能体协作 | LangGraph Send API 并行子 Agent 分发 + Synthesis 合成 |
| 可观测性与评估 | 全链路 RAG Trace + 前端实时可视化 + Benchmark |

## 技术栈

- **AI IDE**: Trae CN
- **LLM**: DeepSeek API（deepseek-v4-flash）
- **Agent 框架**: LangGraph + LangChain
- **向量数据库**: Milvus 2.5+（Hybrid Search: Dense + 原生 BM25 + RRF）
- **嵌入模型**: BAAI/bge-m3（本地 HuggingFace，1024 维）
- **精排**: Jina Reranker
- **后端**: FastAPI + Uvicorn（异步 SSE 流式）
- **前端**: Vue 3 + TypeScript + Vite + Pinia
- **数据库**: MySQL 8.0 + Redis 7
- **容器**: Docker Compose
- **协议**: Function Calling / SSE / JWT

## 目录结构

```
cs599-project/
├── backend/                    # 后端 Python 包
│   ├── api/                    # HTTP 接口层
│   │   ├── routes/             # auth / chat / sessions / documents 路由
│   │   └── resources.py        # Milvus / 上传目录共享资源
│   ├── chat/                   # 对话域
│   │   ├── service.py          # 流式 / 非流式聊天入口
│   │   ├── runtime.py          # LangChain Agent 实例（System Prompt + Tools）
│   │   ├── storage.py          # MySQL + Redis 对话持久化
│   │   ├── streaming.py        # RAG 步骤 SSE 跨线程推送
│   │   └── rag_context.py      # 单轮 RAG Trace 暂存
│   ├── rag/                    # RAG 检索增强
│   │   ├── pipeline.py         # LangGraph RAG 工作流（主图 + 子图）
│   │   └── utils.py            # 混合检索 / Rerank / Auto-merging
│   ├── indexing/               # 文档入库
│   │   ├── document_loader.py  # PDF/Word/Excel 加载 + 三级分块
│   │   ├── embedding.py        # BGE-M3 稠密向量生成
│   │   ├── milvus_client.py    # Milvus 集合管理
│   │   ├── milvus_writer.py    # 向量批量写入
│   │   └── parent_chunk_store.py  # L1/L2 父级分块存储
│   ├── tools/                  # LangChain @tool 工具定义
│   │   ├── knowledge.py        # search_knowledge_base（RAG 检索工具）
│   │   └── weather.py          # get_current_weather（高德天气查询）
│   ├── infra/                  # 基础设施
│   │   ├── database.py         # SQLAlchemy + MySQL 引擎
│   │   ├── cache.py            # Redis 缓存封装
│   │   └── auth.py             # JWT 鉴权 + PBKDF2 密码
│   ├── db/models.py            # ORM 模型（User / ChatSession / ChatMessage / ParentChunk）
│   ├── schemas/                # Pydantic 请求/响应模型
│   ├── jobs/upload_jobs.py     # 异步上传/删除任务进度管理
│   └── app.py                  # FastAPI 应用入口
├── frontend/                   # 前端工程
│   └── src/
│       ├── components/         # Vue SFC 组件
│       │   ├── Chat/           # ChatArea / ChatInput / MessageItem / WelcomeScreen / ThinkingTrace / References
│       │   ├── Documents/      # DocumentSettings / UploadSection / DocumentItem
│       │   ├── Sidebar.vue     # 左侧导航栏
│       │   ├── AuthPanel.vue   # 登录/注册面板
│       │   └── HistorySidebar.vue  # 会话历史侧栏
│       ├── stores/             # Pinia 状态管理（auth / chat / sessions / documents）
│       ├── types/              # TypeScript 类型定义
│       └── utils/              # API 客户端（Axios + SSE ReadableStream）+ Markdown 解析
├── docs/                       # 项目文档
│   └── 科目一智能项目.docx      # CS599 大作业报告
├── my.sql                      # MySQL 建表语句
├── docker-compose.yml          # Docker 服务编排（MySQL + Redis + Milvus）
├── .env.example                # 环境变量模板
├── pyproject.toml              # Python 依赖配置
└── README.md                   # 本文件
```

## 环境搭建

### 1. 环境要求

- Python 3.12+
- Node.js 18+
- Docker & Docker Compose

### 2. 克隆项目

```bash
git clone https://github.com/Al2S36H2O/cs599-project.git
cd cs599-project
```

### 3. 配置环境变量

编辑 `.env`，填写必要的 API Key 和配置：

```env
# LLM（必填）
ARK_API_KEY=sk-your-deepseek-api-key
MODEL=deepseek-v4-flash
BASE_URL=https://api.deepseek.com

# 嵌入模型（可选，默认 BAAI/bge-m3）
EMBEDDING_MODEL=BAAI/bge-m3
EMBEDDING_DEVICE=cpu

# 数据库（Docker Compose 默认即可）
DATABASE_URL=mysql+pymysql://root:mysql@127.0.0.1:3306/langchain_app?charset=utf8mb4
REDIS_URL=redis://127.0.0.1:6379/0

# JWT（务必修改）
JWT_SECRET_KEY=your-random-secret-string
ADMIN_INVITE_CODE=your-admin-invite-code
```

### 4. 启动中间件

```bash
docker compose up -d
```

启动 MySQL（3306）、Redis（6379）、Milvus（19530）等服务。等待所有容器健康检查通过：

```bash
docker compose ps
```

### 5. 初始化数据库

```bash
# 方式 A：命令行
docker exec -i mysql mysql -uroot -pmysql < my.sql

# 方式 B：应用首次启动自动建表（需 .env 配置正确）
uv run python -c "from backend.env import load_env; load_env(); from backend.infra.database import init_db; init_db()"
```

### 6. 安装依赖

```bash
# Python 依赖
uv sync

# 前端依赖 + 编译
cd frontend
npm install
npm run build
cd ..
```

### 7. 启动应用

```bash
uv run uvicorn backend.app:app --host 0.0.0.0 --port 8000 --reload
```

浏览器访问：

- 前端页面：http://127.0.0.1:8000/
- API 文档（Swagger）：http://127.0.0.1:8000/docs

### 8. 前端开发（可选）

```bash
cd frontend
npm run dev          # 开发服务 http://localhost:3000（自动代理后端）
npm run build        # 生产编译 → dist/
```

## 项目状态

- [x] Proposal（第 13 周，设计文档 + 架构图 + Spec 初稿）
- [x] MVP（第 14 周，核心闭环 Demo，tag: v0.1）
- [x] Final（第 16 周，完整系统 + 大作业报告）

## 核心特性

- **混合检索**：Dense（BGE-M3）+ Sparse（Milvus 原生 BM25 中文分词）+ RRF 融合
- **纠错型 RAG（CRAG）**：检索后评分门控，不相关时自动触发 Step-back / HyDE / Complex 查询重写
- **自适应问题分解**：LLM 分类器判断复杂度，复杂问题拆解为 2-4 个子问题并行检索
- **三级分块 + Auto-merging**：L1（2000 字）/ L2（1000 字）/ L3（600 字），仅叶子入库，检索时自动合并父块
- **流式交互**：SSE 逐 Token 打字机效果 + RAG 检索步骤实时可视化
- **终止功能**：前后端协同的 AbortController + CancelledError 机制，即时停止回答生成
- **会话记忆**：自动标题 + 持久化笔记（Long-term Memory），跨轮次上下文保持
- **RBAC 权限**：管理员（文档管理）/ 普通用户（聊天 + 会话），JWT 鉴权
- **事务性文档管理**：上传自动入库，同名覆盖自动清理旧数据，删除同时清理 Milvus + MySQL + Redis

## API 速览

| 模块 | 方法 | 路径 | 说明 |
|---|---|---|---|
| 认证 | POST | `/auth/register` | 用户注册（管理员需邀请码） |
| | POST | `/auth/login` | 登录获取 JWT Token |
| | GET | `/auth/me` | 获取当前用户信息 |
| 聊天 | POST | `/chat` | 非流式对话 |
| | POST | `/chat/stream` | 流式对话（SSE） |
| 会话 | GET | `/sessions` | 获取当前用户会话列表 |
| | GET | `/sessions/{id}` | 获取指定会话消息 |
| | DELETE | `/sessions/{id}` | 删除指定会话 |
| 文档 | GET | `/documents` | 已入库文档列表（管理员） |
| | POST | `/documents/upload/async` | 异步上传文档（管理员） |
| | DELETE | `/documents/delete/async/{name}` | 异步删除文档（管理员） |

## 许可证

MIT License

---

**课程**：CS599 企业级应用软件设计与开发（2025-2026 春季）  
**指导教师**：戚欣
