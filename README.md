# AI Chatbot on Sericulture

## 📌 Overview

This project presents an **AI-based Sericulture Chatbot** that provides real-time advisory support to farmers. It leverages a **lightweight Large Language Model (LLM)** along with domain-specific knowledge to deliver accurate and context-aware responses to user queries.

By centralizing verified sericulture information into a single intelligent platform, the chatbot reduces reliance on scattered resources and helps farmers make informed decisions efficiently.

---

## 🚀 Key Features

- 💬 Natural language query understanding  
- 🔎 Retrieval-Augmented Generation (RAG) architecture  
- 🧠 Sentence Transformer–based semantic embeddings  
- 📚 Curated sericulture knowledge base  
- 🌐 User-friendly web interface  
- 📡 Optimized for low-connectivity environments  
- 📊 Semantic similarity–based performance evaluation  

---

## 🏗️ System Architecture

The chatbot follows a **Retrieval-Augmented Generation (RAG)** pipeline:

### 1️⃣ Knowledge Base Creation
Domain-specific sericulture documents are collected, curated, and preprocessed.

### 2️⃣ Embedding Generation
Sentence Transformer models convert textual data into **semantic vector embeddings**.

### 3️⃣ Vector Storage
Embeddings are stored in a **FAISS vector database** for efficient similarity search.

### 4️⃣ Query Processing
User queries are transformed into embeddings and matched against stored vectors to retrieve the most relevant information.

### 5️⃣ Response Generation
A lightweight **LLM generates context-aware responses** using retrieved knowledge.

---

## ▶️ How to Run

### 1. Clone the repository
```bash
git clone <repo-link>
cd AI_chatbot_on_Sericulture
