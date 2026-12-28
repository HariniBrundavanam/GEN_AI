# Course Material RAG Lab

In this project, I built a simple Retrieval-Augmented Generation (RAG) system using course materials. I experimented with different retrieval techniques, stored document chunks in MongoDB, created vector indexes using ChromaDB, and developed a question-answering API using FastAPI.

**What I learned:**
- How Sentence Transformers, TF-IDF, and BM25 retrieve relevant documents
- How to clean and split documents into smaller chunks
- How to store document chunks in MongoDB
- How to create vector indexes and perform similarity search using ChromaDB
- How to evaluate retrieval using Hit Rate@K and MRR
- How to build a RAG API using FastAPI

**How I did it:**

I used Python and Sentence Transformers to process course documents and generate embeddings. I stored the document chunks in MongoDB and created a vector database using ChromaDB. I compared different retrieval methods, tested different chunk sizes, and evaluated search performance. Finally, I created a FastAPI endpoint to answer questions using the retrieved document context.

**Technologies used:**
- Python
- Sentence Transformers
- Scikit-learn
- BM25
- MongoDB
- ChromaDB
- FastAPI

**Commands:**
- `pip install -r requirements.txt`
- `python main.py`
- `uvicorn main:app --reload`

**API Documentation:**
- http://127.0.0.1:8000/docs
