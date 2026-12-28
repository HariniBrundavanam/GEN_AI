# Course Material RAG Lab

## About
This project implements a simple Retrieval-Augmented Generation (RAG) system using course materials. It demonstrates document processing, text retrieval, vector databases, and question answering.

## Experiments
1. Compare Sentence Transformers, TF-IDF, and BM25 retrieval methods.
2. Clean, split, and store documents in MongoDB.
3. Create a vector index using ChromaDB and evaluate search performance.
4. Compare chunk sizes and retrieval results using Hit Rate@K and MRR.
5. Build a RAG API using FastAPI.

## Technologies Used
- Python
- Sentence Transformers
- Scikit-learn
- BM25
- MongoDB
- ChromaDB
- FastAPI

## Project Structure
```text
course_rag_lab/
├── data/
│   ├── transformers.txt
│   ├── rag_basics.txt
│   └── information_retrieval.txt
├── main.py
├── requirements.txt
└── README.md
```

## Installation

Install the required packages:

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
python main.py
```

## Run the API

```bash
uvicorn main:app --reload
```

Open Swagger documentation:

http://127.0.0.1:8000/docs

## Author
Harini Brundavanam
