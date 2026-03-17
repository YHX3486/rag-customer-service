# RAG回顾
RAG 即检索、增强和生成，其主要分为 2 条线：
- 离线处理：向私有知识库（向量存储）源源不断添加私有知识文档。
    - 向知识库添加来自未来的知识文档（基于模型训练完成时间）
    - 向模型添加私有知识文档
    - 给出模型参考资料，规避模型幻觉（一本正经的胡说八道）
- 在线处理：用户提问会先基于私有知识库做检索，获取参考资料，同步组装新提示词询问大模型获取结果。
---

# 🧠 RAG 智能客服系统（基于 LangChain + Chroma + 通义千问）
- 一个轻量级、可本地部署的企业知识问答系统，支持多轮对话、知识动态更新与上下文感知。

## ✨ 项目简介
- 本项目实现了一个端到端的 检索增强生成（Retrieval-Augmented Generation, RAG）智能客服系统，用户可通过自然语言提问，系统自动从企业私有知识库中检索相关信息，并结合大模型（Qwen）生成精准、可解释的回答。
支持上传 .txt 文档构建私有知识库
  - 自动文本分块、去重、向量化并存入 Chroma 向量数据库
  - 集成通义千问（Qwen）大模型与 DashScope Embedding
  - 支持多轮对话历史记忆，提升回答连贯性
  - 提供 Web 前端界面（Streamlit），开箱即用
  - 适用于：内部知识库问答、产品售后支持、FAQ 自动回复等场景。
## 🛠 技术栈
- 核心框架：LangChain
- 向量数据库：Chroma
- 嵌入模型：DashScope text-embedding-v4
- 大语言模型：通义千问 qwen3-max（通过 DashScope API）
- 前端界面：Streamlit
- 编程语言：Python 3.9+
- 依赖管理：requirements.txt
### 📁 项目结构
```bash
├── chat_history/          # 聊天历史记录存储目录
├── chroma_db/             # Chroma 向量数据库存储目录
├── data/                  # 本地知识库数据文件
│   ├── 尺码推荐.txt       # 衣服尺码相关知识
│   ├── 洗涤养护.txt       # 衣服洗涤与养护知识
│   └── 颜色选择.txt       # 衣服颜色选择相关知识
├── app_file_upload.py     # 文件上传与知识更新模块
├── app_qa.py              # 问答交互主程序
├── config_data.py         # 项目配置文件
├── file_history_store.py  # 文件操作历史记录模块
├── knowledge_base.py      # 知识库核心管理模块
├── rag.py                 # RAG 检索增强生成核心逻辑
└── vector_stores.py       # 向量存储与检索模块
```
### 🚀 快速开始
### 1. 安装依赖
```bash
pip install -r requirements.txt
```
### 2. 配置环境
在 config_data.py 中填写你的 DashScope API Key（获取地址：https://dashscope.console.aliyun.com）：
```bash
DASHSCOPE_API_KEY = "your_api_key_here"
```
### 3. 启动知识上传服务
```bash
streamlit run app_file_uploader.py
```
上传 .txt 文件，系统将自动处理并存入向量库。
### 4. 启动智能问答服务
```bash
streamlit run app_qa.py
```

### 🔒 数据安全
- 所有知识文档与向量数据均存储在本地（默认 ./data/ 目录）
- 对话历史以 JSON 格式本地持久化，不上传云端
- 适合对数据隐私要求高的企业内网部署


### 🌟 项目亮点
- ✅ 动态知识更新：上传新文档后立即生效，无需重启服务
- ✅ 内容去重机制：基于 MD5 哈希避免重复文本入库
- ✅ 上下文感知问答：自动携带历史对话，提升交互体验
- ✅ 流式响应：大模型回答逐字输出，提升用户感知速度
- ✅ 配置驱动：所有参数（chunk_size、top_k、模型版本等）集中管理，便于调优

### 📜 许可证
MIT License — 自由使用、修改与分发，请保留原作者信息。
```bash
💡 提示：本项目仅用于学习与内部工具开发，请遵守阿里云 DashScope 服务条款及大模型使用规范。
```