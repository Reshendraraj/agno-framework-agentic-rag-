# 🤖 Generative AI Knowledge Agent with Chroma + Ollama + DuckDuckGo

This project is an **AI-powered knowledge agent** built using [Agno](https://github.com/agno-ai/agno).  
It integrates:

- **LLMs (Ollama)** → Local models like `gemma3:latest` and `qwen3:0.6b`
- **Embeddings (Qwen3-Embedding)** → Converts text into dense vectors
- **Vector Database (ChromaDB)** → Stores and retrieves documents efficiently
- **Arxiv Knowledge Base** → Pulls research papers and indexes them
- **DuckDuckGo Search Tool** → Enables live web search for up-to-date results

---
### 1. Clone repository
```bash
git clone https://github.com/your-username/genai-agent.git
cd genai-agent

2.. Create environment
conda create -n genai python=3.11 -y
conda activate your vitraul environment

3. Install dependencies
pip install -r requirements.txt

Contents of requirements.txt:

agno
chroma-hnswlib
duckduckgo-search
ollama

1.ollama serve
ollama pull qwen3:0.6b
ollama pull dengcao/Qwen3-Embedding-8B:Q4_K_M
