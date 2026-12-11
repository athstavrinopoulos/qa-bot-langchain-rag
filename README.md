
# PDF Question Answering Bot

## Project Overview

An AI-powered Question Answering application that uses Retrieval-Augmented Generation (RAG) to answer questions based on uploaded PDF documents.

## Technologies Used

- Python
- LangChain
- IBM watsonx.ai
- Mistral Small 3.1
- Granite Embeddings
- ChromaDB
- Gradio

## Features

- Upload PDF documents.
- Extract text using PyPDFLoader.
- Split documents into manageable chunks.
- Generate text embeddings.
- Store embeddings in ChromaDB.
- Retrieve relevant document sections.
- Generate answers using an LLM.
- Interact through a Gradio web interface.

## Architecture

PDF Upload → Document Loader → Text Splitter → Embeddings → ChromaDB → Retriever → LLM → Answer

## Installation

Install the required dependencies using the course-provided requirements.

## Run the application

```bash
python3.11 qabot.py
```

The application uses port 7860.

## Project Purpose

Educational project demonstrating Retrieval-Augmented Generation (RAG) using LangChain and IBM watsonx.ai.
