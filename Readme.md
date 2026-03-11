# Intelligent RAG Pipeline 🚀

A robust **Retrieval-Augmented Generation (RAG)** pipeline built to transform unstructured PDF data into a searchable, interactive knowledge base. This project leverages state-of-the-art LLMs via **Groq** and efficient vector storage with **ChromaDB** to provide precise, context-aware answers.

## 🛠️ Tech Stack

* **LLM:** `Llama-3.3-70b-versatile` via Groq Cloud
* **Orchestration:** LangChain
* **Vector Database:** ChromaDB (Persistent)
* **Embeddings:** Sentence-Transformers (`all-MiniLM-L6-v2`)
* **Language:** Python 3.11+

## 📋 Features

- **Automated Ingestion:** Recursively finds and loads all PDFs in a specified directory.
- **Smart Chunking:** Uses `RecursiveCharacterTextSplitter` to maintain semantic meaning across segments.
- **Persistent Storage:** Local vector store that saves embeddings, avoiding redundant re-indexing.
- **Advanced Retrieval:** Similarity search with configurable `top_k` results and score thresholds.
- **High Performance:** Utilizes Groq’s LPU technology for near-instant inference.
- **Source Transparency:** Answers include metadata indicating the source file and page number.

## 🔄 Workflow



1.  **Loading:** PDFs are parsed using `PyPDFLoader`.
2.  **Splitting:** Documents are split into chunks of 1000 characters with a 200-character overlap.
3.  **Embedding:** Text chunks are converted into 384-dimensional vectors.
4.  **Indexing:** Vectors are stored in a ChromaDB collection.
5.  **Retrieval:** For any query, the system identifies the most similar chunks using cosine similarity.
6.  **Generation:** The LLM receives the query and the retrieved context to produce a concise answer.

## 📁 Project Structure

The project is organized into modular components for scalability:

* `pdf_loader.ipynb`: Full end-to-end implementation and demonstration.
* `src/`: (Modular Implementation)
    * `loader.py`: Handles PDF discovery and loading.
    * `embedder.py`: Manages embedding generation via `SentenceTransformer`.
    * `vector_store.py`: Wraps ChromaDB logic for persistence and addition of documents.
    * `retriever.py`: Logic for semantic search and RAG-based generation.
* `data/`: Directory for input PDFs and the persistent vector database.

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone <your-repo-link>
   cd rag-pipeline
2. **Install dependencies:**
pip install langchain langchain-groq chromadb sentence-transformers pypdf python-dotenv

3. **Set up environment variables:**
Create a .env file and add your Groq API Key:
GROQ_API_KEY=your_api_key_here

4. **Clone the repository:**
Run the pipeline:
pdf_loader.ipynb