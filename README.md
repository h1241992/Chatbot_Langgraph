# LangGraph RAG Chatbot

A local AI chatbot built with LangGraph, LangChain, Ollama, FAISS, and Python. The project demonstrates a retrieval-augmented generation workflow where users can upload a PDF, ask questions about the document, and let a LangGraph agent decide when to call tools such as document retrieval, web search, or a calculator.

The application uses Streamlit only as the presentation layer. The core intelligence lives in the LangGraph backend, where the chatbot state, tool routing, memory checkpointing, and RAG pipeline are orchestrated.

## Features

* Local LLM inference with Ollama and `qwen2.5:7b-instruct-q4_K_M`

* Local embedding generation with `nomic-embed-text:latest`

* PDF ingestion using LangChain document loaders

* Recursive document chunking for better retrieval quality

* FAISS vector store creation per chat thread

* LangChain tool calling for RAG, web search, and arithmetic

* LangGraph state machine for agentic chat flow

* SQLite checkpointing for conversation memory

* Thread-based chat sessions

* Streaming assistant responses in the UI

## Architecture

The project is split into two main files:

* `langgraph_backend.py`: Defines the LLM, embedding model, PDF ingestion pipeline, FAISS retriever, LangChain tools, LangGraph state, graph nodes, routing logic, and SQLite checkpointer.

* `streamlit_frontend.py`: Provides the chat interface, PDF upload, thread selection, message streaming, and calls into the compiled LangGraph chatbot.

  <br />

## Workflow

1. The user starts the Streamlit app and a new chat thread is created.
2. The backend initializes a local Ollama chat model and embedding model.
3. When a PDF is uploaded, the file bytes are temporarily written to disk.
4. `PyPDFLoader` extracts the PDF pages as LangChain documents.
5. `RecursiveCharacterTextSplitter` splits the document into overlapping chunks.
6. `OllamaEmbeddings` converts chunks into vector embeddings.
7. FAISS stores the embedded chunks and exposes a retriever for the active thread.
8. The user sends a question through the chat UI.
9. The message is passed into the compiled LangGraph workflow with a `thread_id`.
10. The `chat_node` adds a system message that tells the LLM when to use tools.
11. The Ollama model decides whether to answer directly or call a tool.
12. If a tool is needed, LangGraph routes execution to `ToolNode`.
13. For document questions, `rag_tool` retrieves the most relevant PDF chunks from FAISS.
14. Tool results are passed back to the LLM for final answer generation.
15. SQLite checkpointing stores conversation state by thread.
16. The assistant response is streamed back to the Streamlit UI.

## Installation

### System Setup

Install Python 3.11:

```powershell
winget install Python.Python.3.11
```

Install Ollama:

```powershell
irm https://ollama.com/install.ps1 | iex
```

Download the local LLM and embedding models:

```powershell
ollama pull qwen2.5:7b-instruct-q4_K_M
ollama pull nomic-embed-text:latest
```

### Project Setup

Clone or open the project in VS Code, then create and activate a virtual environment:

```powershell
py -3.11 -m venv myenv
myenv\Scripts\activate
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

## Usage

Run the application:

```powershell
streamlit run streamlit_frontend.py
```

Then:

1. Open the Streamlit URL shown in the terminal.
2. Upload a PDF from the sidebar.
3. Ask questions about the uploaded document.
4. Continue the conversation in the same thread.
5. Start a new chat when you want a separate conversation and document context.

## Learning Outcomes

This project demonstrates how to:

* Build a LangGraph agent workflow from nodes, edges, and conditional tool routing

* Use LangChain tools with an LLM that supports tool calling

* Implement a RAG pipeline with document loading, chunking, embeddings, vector storage, and retrieval

* Use FAISS for local semantic search

* Run local LLM and embedding models with Ollama

* Maintain conversation state with LangGraph checkpointing

* Connect a backend AI workflow to a lightweight chat UI

* Structure an AI project around reusable backend logic instead of placing all logic in the frontend
