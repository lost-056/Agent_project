# CLAUDE.md

## 项目概述

基于 LangChain/LangGraph 的扫地机器人客服 Agent 智能体，使用 ReAct 模式调用工具（RAG 检索、天气查询、用户数据、报告生成等）。

## 技术栈

- **LLM**: DeepSeek v4-pro（通过 langchain-openai 的 ChatOpenAI 兼容接口）
- **Embedding**: shibing624/text2vec-base-chinese（本地 HuggingFace 模型）
- **Agent 框架**: LangGraph + langchain.agents.create_agent
- **向量库**: Chroma + langchain-chroma
- **配置**: YAML + .env

## 模型配置（.env）

所有 API Key 和模型参数通过项目根目录 `.env` 文件管理：
- DEEPSEEK_API_KEY
- DEEPSEEK_MODEL_NAME=deepseek-v4-pro
- DEEPSEEK_BASE_URL=https://api.deepseek.com/v1
- EMBEDDING_MODEL_NAME=shibing624/text2vec-base-chinese

## 项目结构

```
agent/react_agent.py       -- Agent 主入口，create_agent + stream
agent/tools/agent_tools.py -- 工具定义（rag_summarize, get_weather, fetch_external_data 等）
agent/tools/middleware.py  -- 中间件（工具监控、模型日志、动态提示词切换）
model/factor.py            -- 工厂模式创建 chat_model 和 embed_model
rag/vector_store.py        -- Chroma 向量库加载和检索
rag/rag_service.py         -- RAG 总结服务（检索 + LLM 总结）
utils/config_handler.py    -- YAML 配置加载
utils/prompt_loader.py     -- 提示词文件加载
utils/logger_handler.py    -- 日志器
utils/file_handler.py      -- 文件处理（PDF/TXT 加载、MD5）
utils/path_tool.py         -- 项目根目录路径工具
config/*.yml               -- 配置文件
prompts/*.txt              -- 提示词模板
data/                      -- 知识库文件
```

## 已知注意事项

1. HuggingFace 国内无法直连，运行时需设环境变量 `HF_ENDPOINT=https://hf-mirror.com`
2. Chroma 向量库数据为空时需要先加载知识库文件（调用 `VectorStoreService.load_document()`）
3. Windows 控制台输出中文/emoji 需设 `PYTHONIOENCODING=utf-8`
4. DeepSeek API 不提供 Embeddings 服务，Embedding 用本地模型

## 本次会话修复的问题

- model=None bug（模型未传入 Agent）
- ChatTongyi/DashScopeEmbeddings → ChatOpenAI/HuggingFaceEmbeddings
- agent_tools.py: readline→readlines, time 索引错误, list→dict
- middleware.py: type(msg.__name__)→type(msg).__name__
- vector_store.py: readline→readlines
- file_handler.py: passwd→password
- logger_handler.py: None 值不创建 FileHandler
- 所有 config/*.yml YAML 格式修复
- 所有 prompts/*.txt 空文件填充
- 新增 .env、requirements.txt
- 安装缺失依赖 langchain, langgraph, sentence-transformers, langchain-huggingface
