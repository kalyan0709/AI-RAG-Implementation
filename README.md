<div align="center">

# 🤖 AI-RAG-Implementation

**Building Production-Grade Retrieval-Augmented Generation Systems from the Ground Up**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-0.3+-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-0.2+-FF6B6B?style=for-the-badge&logo=langchain&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![Gemini](https://img.shields.io/badge/Gemini-API-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)

[![GitHub](https://img.shields.io/badge/GitHub-kalyan0709-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kalyan0709)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kalyan%20M-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kalyan-py/)

</div>

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Tech Stack](#-tech-stack)
- [Project Modules](#-project-modules)
- [Key Highlights](#-key-highlights)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Contact](#-contact)

---

## 🎯 About the Project

Welcome to my comprehensive **Retrieval-Augmented Generation (RAG)** implementation repository! This project is a deep-dive journey into building **enterprise-ready, agentic, and production-grade RAG pipelines** end-to-end.

Whether you're a recruiter, fellow developer, or AI enthusiast — this repo demonstrates my hands-on expertise with:

- 🧠 **Vector Embeddings & Semantic Search** — from theory to scalable indexing
- 🔧 **Advanced Document Processing** — intelligent chunking, preprocessing & hybrid retrieval
- 🚀 **Agentic RAG Architectures** — autonomous, corrective, adaptive, and multi-agent systems
- ⚡ **Production Optimizations** — caching, guardrails, LLM gateways, and persistent memory
- 📊 **RAG Evaluation** — systematic benchmarking and observability

> *Every module is implemented as an interactive Jupyter Notebook with complete explanations, visualizations, and working code — ready to run and extend.*

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Core Frameworks** | `LangChain` • `LangGraph` • `LangServe` |
| **LLM Providers** | `OpenAI GPT` • `Google Gemini` • `Anthropic Claude` |
| **Vector Stores** | `ChromaDB` • `FAISS` • `Pinecone` |
| **Embedding Models** | `OpenAI text-embedding-3` • `Hugging Face Sentence Transformers` |
| **Agent Frameworks** | `LangGraph Agents` • `ReAct` • `Plan-and-Execute` |
| **Data Processing** | `Unstructured` • `NLTK` • `PyPDF2` • `BeautifulSoup` |
| **Visualization** | `Matplotlib` • `Plotly` • `NetworkX` |
| **Dev Tools** | `Python 3.10+` • `Jupyter` • `uv` • `dotenv` |

---

## 📚 Project Modules

This repository is structured as **20 progressive modules**, each focusing on a specific RAG capability:

### 🔬 Foundation
| Module | Description |
|--------|-------------|
| [1️⃣ Vector Embeddings & Vector Databases](1-Vector-Embeddings-And-Vector-Databases/) | Understanding embeddings, cosine similarity, and vector store fundamentals |
| [2️⃣ Vector Store & Vector Databases](2-Vector-Store-And-Vector-Databases/) | Hands-on with ChromaDB, FAISS, and Pinecone integrations |

### 🧹 Document Processing
| Module | Description |
|--------|-------------|
| [3️⃣ Advanced Chunking & Preprocessing Techniques](3-Advanced-Chunking-And-Preprocessing-Techinques/) | Semantic chunking, recursive splitting, and content-aware preprocessing |

### 🔍 Search & Retrieval
| Module | Description |
|--------|-------------|
| [4️⃣ Hybrid Search Strategies](4-Hybrid-Search-Stategies/) | Combining dense + sparse retrieval (BM25 + embeddings) for better recall |
| [5️⃣ Query Enhancement](5-Query-Enhancement/) | Query expansion, rephrasing, and intent enrichment techniques |

### 🎨 Multimodal RAG
| Module | Description |
|--------|-------------|
| [6️⃣ Multimodal RAG](6-Multimodel-Rag/) | RAG over images, tables, and mixed-media documents |

### 🧩 LangGraph Foundations
| Module | Description |
|--------|-------------|
| [7️⃣ LangGraph Basics](7-Langgraph-Basics/) | State graphs, chatbots, dataclass schemas, chains in LangGraph |

### 🤖 Agent Architecture
| Module | Description |
|--------|-------------|
| [8️⃣ Agents Architecture](8-Agents-Architecture/) | ReAct agents, tool-calling patterns, and agent design patterns |
| [9️⃣ Agentic RAG](9-Agentic-Rag/) | Self-routing, self-correction, and tool-augmented RAG agents |
| [🔟 Autonomous RAG](10-Autonomous-Rag/) | Fully autonomous agents that plan, execute, and iterate |

### 🔄 Advanced RAG Patterns
| Module | Description |
|--------|-------------|
| [1️⃣2️⃣ Corrective RAG](12-Corrective-RAG/) | Self-checking and hallucination correction mechanisms |
| [1️⃣3️⃣ Adaptive RAG](13-Adaptive-RAG/) | Dynamic strategy switching based on query complexity |

### 🧠 Memory & Caching
| Module | Description |
|--------|-------------|
| [1️⃣4️⃣ RAG with Persistent Memory](14-RAG-With-Persistant-Memory/) | Cross-session memory and conversation-aware retrieval |
| [1️⃣5️⃣ CacheRAG with LangGraph](15-CacheRAG-With-langgraph/) | Semantic caching for cost & latency optimization |

### 🔗 Specialized RAG
| Module | Description |
|--------|-------------|
| [1️⃣6️⃣ Vectorless RAG with Page Index](16-VectorlessRAG-With-Page-Index/) | Page-index based retrieval without vector embeddings |
| [1️⃣7️⃣ Guardrails](17-Guardrails/) | Input/output validation, safety filters, and content moderation |
| [1️⃣8️⃣ LLM Gateways](18-LLM-Gateways/) | Multi-provider routing, rate limiting, and failover strategies |

### 📊 Evaluation & Multi-Agent
| Module | Description |
|--------|-------------|
| [1️⃣9️⃣ Chatbot & RAG Evaluation](19-Chatbot-And-RAG-Evaluation/) | RAGAS, LLM-as-a-Judge, and human-in-the-loop evaluation |
| [2️⃣0️⃣ Multi-Agent RAG](20-Multiagent-RAG/) | Collaborative agent swarms for complex retrieval tasks |

---

## ✨ Key Highlights

- 🏗️ **Production-Ready Patterns** — Every module mirrors real-world RAG deployment challenges
- 🔗 **LangGraph Orchestration** — Graph-based agent workflows for deterministic, debuggable pipelines
- 🧪 **Interactive Notebooks** — Fully executable with inline explanations and visualizations
- 🔄 **Multi-Provider LLM Support** — Seamlessly switch between OpenAI, Gemini, and Anthropic models
- ⚡ **Performance Optimized** — Caching, hybrid search, and intelligent routing for cost efficiency
- 🛡️ **Enterprise Guardrails** — Safety checks, input validation, and gated LLM access
- 🧠 **Persistent Memory** — Cross-turn context retention for conversational RAG experiences

### 🌐 Referenced Platforms & Services

<div align="center">

[![LangSmith](https://img.shields.io/badge/LangSmith-Observability-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://smith.langchain.com)
[![Google AI Studio](https://img.shields.io/badge/Google%20AI%20Studio-API%20Keys-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://aistudio.google.com/app/apikey)
[![PageIndex](https://img.shields.io/badge/PageIndex-Console-6366F1?style=for-the-badge&logo=internet-explorer&logoColor=white)](https://www.pageindex.ai)
[![You.com](https://img.shields.io/badge/You.com-Research%20API-5D3FD3?style=for-the-badge&logo=you.com&logoColor=white)](https://you.com)
[![Cerebras Cloud](https://img.shields.io/badge/Cerebras-Cloud-F97316?style=for-the-badge&logo=cloudflare&logoColor=white)](https://cloud.cerebras.ai)
[![DataStax Astra](https://img.shields.io/badge/DataStax-Astra-3E4C59?style=for-the-badge&logo=apache-cassandra&logoColor=white)](https://astra.datastax.com)
[![Pinecone](https://img.shields.io/badge/Pinecone-Console-000000?style=for-the-badge&logo=pinecone&logoColor=white)](https://app.pinecone.io)

</div>

---

### Prerequisites

- Python 3.10+
- `pip` or `uv` (recommended)
- API keys for your LLM providers

### Installation

```bash
# Clone the repository
git clone https://github.com/kalyan0709/AI-RAG-Implementation.git
cd AI-RAG-Implementation

# Install dependencies
pip install -r requirements.txt

# Or with uv
uv sync
```

### Environment Setup

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=your_openai_key_here
GOOGLE_API_KEY=your_gemini_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here
```

> 💡 **Tip**: Each notebook uses the `ANTHROPIC_API_KEY` + Radium cloud standard for API management.

### Run a Notebook

```bash
jupyter notebook
# Navigate to any module and start experimenting!
```

---

## 📂 Project Structure

```
AI-RAG-Implementation/
├── 📁 1-Vector-Embeddings-And-Vector-Databases/
├── 📁 2-Vector-Store-And-Vector-Databases/
├── 📁 3-Advanced-Chunking-And-Preprocessing-Techinques/
├── 📁 4-Hybrid-Search-Stategies/
├── 📁 5-Query-Enhancement/
├── 📁 6-Multimodel-Rag/
├── 📁 7-Langgraph-Basics/
├── 📁 8-Agents-Architecture/
├── 📁 9-Agentic-Rag/
├── 📁 10-Autonomous-Rag/
├── 📁 12-Corrective-RAG/
├── 📁 13-Adaptive-RAG/
├── 📁 14-RAG-With-Persistant-Memory/
├── 📁 15-CacheRAG-With-langgraph/
├── 📁 16-VectorlessRAG-With-Page-Index/
├── 📁 17-Guardrails/
├── 📁 18-LLM-Gateways/
├── 📁 19-Chatbot-And-RAG-Evaluation/
├── 📁 20-Multiagent-RAG/
├── 📄 README.md
├── 📄 requirements.txt
├── 📄 pyproject.toml
└── 📄 .env
```

---

## 🤝 Contributing

This is a personal learning and portfolio project. If you find it useful, feel free to ⭐ star the repo or fork it for your own RAG experiments!

---

## 📫 Contact

<div align="center">

**Kalyan M** — *AI/ML Engineer*

[![GitHub](https://img.shields.io/badge/GitHub-kalyan0709-181717?style=flat&logo=github)](https://github.com/kalyan0709)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kalyan%20M-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/kalyan-m-701606267)

Let's connect and build something amazing with AI! 🚀

</div>

---

<div align="center">

⭐ *If this project helped you learn or inspired your work, please consider giving it a star!* ⭐

</div>
