# Personal Document Q&A Assistant using RAG

A Retrieval-Augmented Generation (RAG) based application that allows users to upload PDF documents and ask questions about their content. The system retrieves relevant information using semantic search and generates context-aware responses using a Large Language Model (LLM) powered by Groq.

## Overview

Finding specific information in lengthy documents can be time-consuming. This project explores how Retrieval-Augmented Generation can make document-based question answering more efficient.

Instead of relying only on the language model's general knowledge, the system retrieves relevant text from uploaded documents and uses that context to generate answers.

## Key Features

- **PDF Upload:** Upload PDF documents through Google Colab.
- **Text Extraction:** Extract textual content from PDF files using PyPDF.
- **Text Chunking:** Divide extracted text into smaller, manageable chunks with overlapping sections.
- **Semantic Embeddings:** Convert text chunks into numerical vector representations using Sentence Transformers.
- **Vector Search:** Use FAISS to retrieve relevant document chunks based on query similarity.
- **LLM Integration:** Generate responses using Groq's hosted language model.
- **Context-Aware Q&A:** Answer questions using the retrieved document context.
- **Source Identification:** Display the filenames associated with retrieved document chunks.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development and execution environment |
| Groq API | Large Language Model integration |
| Sentence Transformers | Text embedding generation |
| FAISS | Vector similarity search |
| PyPDF | PDF text extraction |
| NumPy | Numerical operations |

## System Architecture

```text
       PDF Document Upload
                |
                v
         Text Extraction
                |
                v
          Text Chunking
                |
                v
      Generate Embeddings
       (Sentence Transformers)
                |
                v
        FAISS Vector Index
                |
                |
        User Question
                |
                v
      Generate Query Embedding
                |
                v
       Similarity Search
                |
                v
      Retrieve Relevant Chunks
                |
                v
       Groq Language Model
                |
                v
        Context-Aware Answer
```

## How It Works

1. **Document Upload:** The user uploads one or more PDF documents.
2. **Text Extraction:** PyPDF extracts text from the uploaded documents.
3. **Chunking:** The extracted text is divided into smaller chunks with overlapping content.
4. **Embedding Generation:** Sentence Transformers converts each chunk into an embedding.
5. **Vector Indexing:** FAISS stores the embeddings in a searchable vector index.
6. **Query Processing:** The user's question is converted into an embedding.
7. **Information Retrieval:** FAISS searches for the most relevant document chunks.
8. **Answer Generation:** The retrieved context is passed to the Groq LLM, which generates a response based on the supplied information.

## Getting Started

### Prerequisites

- A Google account
- A Groq API key
- Access to Google Colab

### Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Alternatively:

```bash
pip install groq sentence-transformers faiss-cpu pypdf numpy
```

### Running the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/mili-c25/RAG-Personal-Document-QA.git
   ```

2. Open `Personal_Document_QA_RAG.ipynb` in Google Colab.

3. Run the notebook cells in sequence.

4. Provide your Groq API key when prompted.

5. Upload your PDF document(s).

6. Enter questions related to the uploaded documents and receive generated answers.

**Note:** The current implementation is designed to run in Google Colab. A standalone web interface is not included yet.

## Example Questions

- What is TF-IDF?
- Explain the Naive Bayes algorithm.
- What is sentiment analysis?
- Summarize the main concepts discussed in the document.

## Future Improvements

- Develop an interactive Streamlit or Next.js web interface.
- Add conversational memory and multi-turn question answering.
- Include page-level source references and answer citations.
- Improve retrieval relevance with hybrid search.
- Add error handling and input validation.
- Add automated testing and evaluation of retrieval quality.

## Repository Structure

```text
RAG-Personal-Document-QA/
│
├── Personal_Document_QA_RAG.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Learning Outcomes

This project explores practical implementation of:

- Retrieval-Augmented Generation (RAG)
- Natural Language Processing (NLP)
- Text embeddings and semantic search
- Vector databases and similarity search
- Large Language Model integration
- Document processing pipelines

## Author

**[Soum
