# RAG Chatbot

A production-ready Retrieval-Augmented Generation (RAG) chatbot that combines the power of large language models with a vector database to deliver accurate, context-aware responses grounded in your own data.

## Architecture Diagram

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  User Query │────▶│  LangChain   │────▶│  Vector Store   │
└─────────────┘     │  RAG Chain   │     │  (ChromaDB /    │
                    │              │◀────│   Pinecone)     │
                    └──────┬───────┘     └─────────────────┘
                           │  Retrieved Context
                    ┌──────▼───────┐
                    │   LLM        │
                    │  (GPT-4 /    │
                    │   Claude)    │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  Response    │
                    └──────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| LLM Orchestration | LangChain |
| Language Models | OpenAI GPT-4, Anthropic Claude |
| Vector Database | ChromaDB, Pinecone |
| Embeddings | OpenAI text-embedding-ada-002 |
| Document Parsing | LangChain Document Loaders |
| Backend API | FastAPI |
| Frontend | Streamlit |
| Deployment | Docker, AWS Lambda |

## Setup Instructions

### Prerequisites
- Python 3.10+
- OpenAI or Anthropic API key
- (Optional) Pinecone account for cloud vector storage

### Installation

```bash
git clone https://github.com/nitinumaretiya123/rag-chatbot.git
cd rag-chatbot

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scriptsctivate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env with your API keys
```

### Running the App

```bash
# Ingest documents into the vector store
python ingest.py --source ./docs

# Start the chatbot API
uvicorn app.main:app --reload

# Or launch the Streamlit UI
streamlit run ui/app.py
```

## Demo Link

> [Live Demo Placeholder](https://your-demo-url.com) — Coming soon! A hosted version of this chatbot will be available here.
