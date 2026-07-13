#  Personal Document Q&A Assistant using RAG


This project implements a Retrieval-Augmented Generation (RAG) pipeline that allows users to upload documents and ask questions about their contents.

The chatbot retrieves the most relevant sections using semantic search and generates answers using a Large Language Model hosted by Groq.


## Features

- Upload PDF documents
- Extract text automatically
- Intelligent chunking
- Sentence embeddings
- FAISS vector search
- Groq LLM integration
- Context-aware question answering



## Tech Stack

- Python
- Google Colab
- Groq API
- Sentence Transformers
- FAISS
- PyPDF



## Project Workflow

```text
Upload PDF
      ↓
Extract Text
      ↓
Chunk Text
      ↓
Generate Embeddings
      ↓
Store in FAISS
      ↓
User asks question
      ↓
Retrieve relevant chunks
      ↓
Send context to Groq LLM
      ↓
Generate Answer
```



## Installation

```bash
pip install groq sentence-transformers faiss-cpu pypdf
```

---

## Running the Notebook

Open the notebook in Google Colab.

Install the required libraries.

Enter your Groq API Key when prompted.

Upload a PDF document.

Ask questions about the document.



## Sample Questions

- What is TF-IDF?
- Explain Naive Bayes.
- What is Sentiment Analysis?
- Summarize the document.



## Future Improvements

- Streamlit Web App
- Multi-document support
- Chat history
- Source highlighting
- Hybrid search



## Author

Soumili Chatterjee