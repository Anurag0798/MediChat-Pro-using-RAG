# MediChat-Pro using RAG

This project demonstrates how to build a **medical chatbot** that ingests multiple medical documents (such as patient histories in PDF format), converts them into vector embeddings, and stores them in a vector database. Users can upload documents through a chat interface and ask questions about the content. The system uses **Retrieval Augmented Generation (RAG)** to retrieve relevant information from the vector database and generate informed responses.

## Project Overview

- The chatbot accepts multiple medical documents (PDFs) and processes them into vector embeddings.
- These embeddings are stored in a **vector database** (FAISS).
- Users interact via a **chat interface** where they can upload documents and ask questions.
- The system retrieves relevant document chunks using vector similarity search.
- The retrieved information is combined with the user query and passed to an LLM to generate polished, context-aware answers.

## Retrieval Augmented Generation (RAG) Workflow

1. User submits a query.
2. The query is transformed into an embedding.
3. The vector database retrieves relevant document embeddings based on similarity.
4. The query and retrieved documents are combined and sent to a Large Language Model (LLM).
5. The LLM generates a coherent and informative response.

## Ingestion Pipeline

- PDF documents are read and broken down into smaller text chunks.
- Chunking uses overlap to preserve context between chunks.
- Each chunk is converted into a vector embedding using the **Euri API** embedding model.
- Embeddings are indexed and stored in FAISS for efficient retrieval.

## Implementation Steps

### 1. Project Setup

- Create a project folder (e.g., `medical_chatbot`).

### 2. Dependencies

- Create a `requirements.txt` listing the necessary libraries:

  ```
  streamlit
  fpdf
  pypdf
  faiss-cpu
  langchain
  langchain-community
  euri-ai
  sentence-transformers
  ```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configuration

- Create a `config.py` file to store your **Euri API** key and other configurations.

### 5. UI Module (`ui.py`)

- Handle PDF uploads using Streamlit.
- Provide the chat interface for user interaction.

### 6. PDF Utility Module (`pdf_utils.py`)

- Extract text from PDF files using `pypdf`.
- Implement chunking with overlap to prepare text for embedding.

### 7. Vector Store Utility Module (`vector_store_utils.py`)

- Create and manage FAISS indexes.
- Perform similarity search to retrieve relevant chunks.

### 8. Chat Utility Module (`chat_utils.py`)

- Initialize chat model via the **Euri AI SDK**.
- Send queries and retrieved context to the chat model.
- Receive answers and handle conversation flow.

### 9. Main Application (`main.py`)

- Import all modules.
- Configure Streamlit page, sidebar for document upload.
- Process uploaded documents:
  - Extract text.
  - Chunk and embed.
  - Store embeddings in FAISS.
- Initialize chat model.
- Create chat interface allowing users to ask questions and get informed answers.

## Euri AI SDK

- The project uses **Euri AI SDK**, which provides pre-built functions for:

  - Accessing LLMs like GPT, Gemini, Llama.
  - Embedding generation.
  - Additional features like image generation and editing (if needed).

## Running the Application

Run the Streamlit app with:

```bash
streamlit run main.py
```

Open the URL printed by Streamlit in your browser to use the chatbot.

## Key Takeaways

- Step-by-step guide to building a functional medical chatbot using RAG.
- Demonstrates core concepts of vector databases, embeddings, and LLM-powered retrieval.
- Highlights the importance of modular code design for maintainability.
- Shows usage of pre-built SDKs (Euri API) to simplify embedding and chat model integration.
- Covers practical tips for troubleshooting and debugging.

## License

This project is open-source. Please see the `LICENSE` file for details.