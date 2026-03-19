# RAG-Powered Knowledge Base Chat & Vector Visualization

```
This project is a Retrieval-Augmented Generation (RAG) system that transforms a collection of markdown documents into an intelligent, conversational knowledge base. It uses LangChain to load, split, and manage documents, while embeddings generated via OpenAI or Hugging Face are stored in a Chroma vector database for efficient semantic search. The system enables context-aware question answering by combining vector retrieval with a conversational LLM (GPT-4o-mini), delivering accurate, memory-aware responses. Key technologies include Python, LangChain, OpenAI API, Hugging Face Embeddings, and ChromaDB.

In addition to its chat capabilities, the project provides powerful visualization of high-dimensional embeddings using t-SNE and Plotly for both 2D and 3D exploration. A user-friendly Gradio interface allows real-time interaction with the chatbot, making it easy to query the knowledge base and observe results instantly. Supporting tools such as NumPy, scikit-learn, and dotenv enhance data processing, dimensionality reduction, and environment management, creating a complete end-to-end AI-powered knowledge retrieval and visualization platform.

```

# Git

```
echo "# 23-ai-rag-knowledgebase-chat-vector-visualization" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/sf-co/23-ai-rag-knowledgebase-chat-vector-visualization.git
git push -u origin main

```
