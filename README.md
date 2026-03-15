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

## Differentiation

This project is differentiated by how it grounds responses in your own source text instead of relying only on model memory.

| Aspect | Plain LLM (No RAG) | This Project (Lang_RAG) |
| --- | --- | --- |
| Knowledge source | Model pretraining only | Your file + vector retrieval |
| Accuracy on local domain | Can be inconsistent | More reliable on ingested content |
| Hallucination risk | Higher | Lower due to retrieved context |
| Explainability | Hard to trace answer source | Retrieval path is clear (top-k chunks) |
| Update cycle | Requires model retraining/fine-tuning | Re-ingest updated documents |

What makes this implementation practical:
- Simple ingestion and retrieval scripts for easy learning and debugging
- Direct comparison in one run: raw answer vs grounded RAG answer
- Minimal setup while still using production-style components (OpenAI embeddings + Pinecone)

## Raw Invocation vs Without LCEL vs With LCEL

This project demonstrates three ways to answer the same query in [retrieval.py](retrieval.py).

| Approach | How it works | Strengths | Limitations | Best use case |
| --- | --- | --- | --- | --- |
| Raw invocation (no RAG) | Send question directly to chat model | Fastest path, least code | Not grounded in your local data, higher hallucination risk | Quick baseline check |
| RAG without LCEL | Manual steps: retrieve docs -> build prompt -> invoke model | Easy to understand internals, good for learning/debugging | More boilerplate, less composable, no built-in stream/async composition | Learning RAG flow step-by-step |
| RAG with LCEL | Declarative chain composition with `RunnablePassthrough`, pipes, and parser | Cleaner composition, easier reuse, better production pattern, stream/async friendly | Slightly steeper learning curve initially | Scalable and maintainable RAG pipelines |

Quick takeaway:
- Use raw invocation to establish a baseline.
- Use non-LCEL RAG to understand each retrieval/generation step.
- Use LCEL RAG when building robust applications.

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