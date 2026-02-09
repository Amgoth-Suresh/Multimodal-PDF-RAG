
# Multimodal RAG with PDF Processing

## Overview
This project implements a **Retrieval-Augmented Generation (RAG)** system that processes PDFs containing both text and images. It uses CLIP embeddings to create a unified vector store, enabling seamless retrieval of relevant text and images to answer user queries with GPT-4 Vision.

## Features
- **PDF Processing**: Extracts text and images from PDF documents
- **Unified Embeddings**: Uses OpenAI's CLIP model to embed both text and images in the same vector space
- **Multimodal Retrieval**: Searches through text and images simultaneously using semantic similarity
- **GPT-4 Vision Integration**: Combines retrieved text and images to provide comprehensive answers

## Prerequisites
```
pip install PyMuPDF langchain transformers pillow torch scikit-learn python-dotenv openai
```

## Setup
1. Create a `.env` file with your OpenAI API key:
    ```
    OPENAI_API_KEY=your_key_here
    ```
2. Place your PDF file in the project directory as `multimodal_sample.pdf`

## How It Works
1. **Extract**: Reads text and images from PDF pages
2. **Embed**: Creates CLIP embeddings for both content types
3. **Store**: Stores embeddings in FAISS vector database
4. **Retrieve**: Finds relevant documents using semantic search
5. **Generate**: Passes retrieved content to GPT-4V for answering questions

## Usage
```python
answer = multimodal_pdf_rag_pipeline("What does the chart show?")
```

## Architecture
- **CLIP Model**: Unified embedding generation
- **FAISS**: Vector similarity search
- **GPT-4 Vision**: Multimodal reasoning and response generation
