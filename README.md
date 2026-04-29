# 📄 RAG-Based PDF Question Answering System

This project implements a **Retrieval-Augmented Generation (RAG)** system that allows users to ask questions from PDF documents and receive accurate, context-aware answers.

It combines document retrieval with large language models to improve response quality by grounding answers in the provided PDF content.

---

## 🚀 Features

- 📂 Upload and process PDF documents
- 🔍 Extract and chunk text from PDFs
- 🧠 Semantic search using embeddings
- 🤖 Question answering using LLMs
- ⚡ Fast and context-aware responses
- 📊 Supports multiple queries on same document

---

## 🧠 How It Works

1. **PDF Loading** → Extract text from uploaded PDF  
2. **Text Chunking** → Break text into smaller pieces  
3. **Embeddings** → Convert chunks into vector representations  
4. **Vector Store** → Store embeddings for fast retrieval  
5. **Query Input** → User asks a question  
6. **Retriever** → Finds relevant chunks  
7. **LLM Response** → Generates answer based on retrieved context  

---

## 🛠️ Tech Stack

- **Python**
- **LangChain**
- **OpenAI / LLM APIs**
- **FAISS / ChromaDB (Vector Database)**
- **PyPDF / PDF Loader Libraries**

---

## 📁 Project Structure

RAG_PDF_QA/
│
├── data/ # PDF files
├── embeddings/ # Stored vector data
├── app.py # Main application
├── utils.py # Helper functions
├── requirements.txt
└── README.md

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
