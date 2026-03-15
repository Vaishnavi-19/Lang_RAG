# Lang_RAG

A simple Retrieval-Augmented Generation (RAG) project built with LangChain, OpenAI, and Pinecone.

## What Is RAG?

RAG (Retrieval-Augmented Generation) improves LLM answers by retrieving relevant context from your own data before generation.

Standard LLM flow:
- Input question -> LLM answer

RAG flow:
- Input question -> Retrieve relevant chunks from knowledge base -> LLM answers using retrieved context

Benefits:
- Better factual grounding
- Reduced hallucinations
- Answers based on your custom documents

## Project Overview

This repository demonstrates a two-step RAG pipeline:

1. Ingestion ([ingestion.py](ingestion.py))
- Loads source text from [Six_Incarnation.txt](Six_Incarnation.txt)
- Splits text into chunks
- Creates embeddings with OpenAI
- Stores vectors in a Pinecone index

2. Retrieval + Generation ([retrieval.py](retrieval.py))
- Accepts a user query
- Retrieves top-k relevant chunks from Pinecone
- Builds a prompt with retrieved context
- Invokes OpenAI chat model to generate a grounded response

The script also compares:
- Raw LLM answer (no RAG)
- RAG answer (manual chain without LCEL)

## Tech Stack

- Python
- LangChain
- OpenAI (embeddings + chat model)
- Pinecone (vector database)
- python-dotenv

## Prerequisites

- Python 3.14+
- Pinecone account and index
- OpenAI API key

## Environment Variables

Create a `.env` file in the project root with:

```env
OPENAI_API_KEY=your_openai_api_key
PINECONE_API_KEY=your_pinecone_api_key
INDEX_NAME=your_pinecone_index_name
```

## Installation

Using `uv`:

```bash
uv sync
```

Or with `pip`:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -e .
```

## How To Run

1. Ingest documents into Pinecone:

```bash
python ingestion.py
```

2. Run retrieval and compare outputs:

```bash
python retrieval.py
```

## How The Retrieval Script Works

In [retrieval.py](retrieval.py):
- `PineconeVectorStore` connects to your index using `INDEX_NAME`
- Retriever uses `k=3` to fetch top 3 chunks
- A prompt template enforces: "Answer based only on context"
- `retrieval_chain_without_lcel()` performs retrieval, prompt formatting, and LLM call step-by-step

## Customization Ideas

- Change chunking strategy in [ingestion.py](ingestion.py)
- Tune `k` in retriever search kwargs
- Replace prompt template for concise or structured answers
- Add citations by returning retrieved chunks with answer

## Notes

- Run ingestion whenever source documents change.
- Ensure your Pinecone index dimensions match your embedding model.
- If answers are weak, try smaller chunk sizes and non-zero overlap.