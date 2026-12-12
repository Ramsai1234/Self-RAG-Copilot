# Self-RAG-Copilot
CloudOps Sentinel Enterprise Incident Response Self-RAG Copilot

```

requirements.txt — Add all required libraries such as LangGraph, LangChain OpenAI, Pinecone, Tavily, FastAPI, SQLite LangGraph checkpointer, document loaders, etc.

.env — Configure OpenAI API key, OpenAI LLM model, text-embedding-3-large, Pinecone API key/index/namespace, Tavily API key, and other environment settings.

src/config.py — Load and centralize all .env configurations including OpenAI models, Pinecone settings, embedding dimension, Tavily settings, and SQLite persistence database path.

documents/ — Add the sample CloudOps knowledge-base documents such as Checkout API 502 Runbook, Payments High CPU Runbook, and Production Deployment Rollback SOP.

src/ingestion.py — Build the reusable document loading and chunking pipeline for PDF, TXT, Markdown, and DOCX files. Use the same ingestion pipeline for initial knowledge-base creation and new document uploads from the UI.

src/vectorstore.py — Configure OpenAI text-embedding-3-large, connect with Pinecone, validate/create the Pinecone index, store document vectors, and create the retriever.

data_ingestion.py — Create the single data-ingestion script that loads the documents, chunks them, generates OpenAI embeddings, and uploads them into the existing Pinecone index and namespace.

Run python data_ingestion.py — Prepare the initial Pinecone knowledge base and verify that the vectors are available inside the configured Pinecone namespace.

src/models.py — Define the API request and response models for chat, persistent thread/session information, workflow traces, sources, and document uploads.

src/db.py — Configure SQLite for application audit/history storage.

src/self_rag.py — Build the main Self-RAG LangGraph workflow: Memory → Contextualize Question → Retrieve → Grade Documents → Rewrite Query → Internet Search → Generate → IsSUP → Revise → IsUSE → Final Answer.

LangGraph SQLite Persistence — Configure the SQLite LangGraph checkpointer inside the workflow, compile the graph with persistence, and use a stable thread_id so conversation and workflow state can persist across requests.

Tavily Internet Search Fallback — Add Tavily as the internet-search fallback when Pinecone does not contain sufficient relevant evidence: Retrieve → Grade Fails → Rewrite Query → Internet Search → Grade Evidence → Generate Answer.

app.py — Create the FastAPI application and endpoints for Self-RAG chat, persistent sessions, new sessions, document uploads, adding uploaded documents to the existing Pinecone knowledge base, and health/status checks.

templates/index.html — Build the CloudOps Sentinel Incident Command Center UI containing the chat interface, example incident prompts, Self-RAG workflow visualization, SQLite memory status, source information, and knowledge-base document upload section.

static/styles.css — Add the new CloudOps/SRE dashboard styling with a dark operations-console design, professional cards, workflow indicators, responsive layout, and completely different branding.

static/app.js — Connect the frontend with FastAPI and handle chat requests, persistent thread_id, new sessions, workflow traces, sources, Self-RAG status, memory information, and live document uploads.

Run python app.py — Start the complete CloudOps Sentinel Self-RAG application.


```
