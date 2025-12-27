# OCR-RAG Project

A Retrieval-Augmented Generation (RAG) application that extracts text and tables from images using PaddleOCR and allows users to query the extracted content using OpenAI's LLMs.

## Features

- **Document Extraction**: Uses **PaddleOCR (PPStructureV3)** to extract text, tables, and layout from images.
- **RAG Pipeline**:
    - Splits extracted content into chunks.
    - Generates embeddings using **OpenAI Text Embedding 3 Small**.
    - Stores vectors in **Pinecone**.
- **Q&A Interface**: Provides an API to ask questions about the uploaded documents, powered by **GPT-4o mini**.
- **FastAPI**: High-performance backend API.

## Prerequisites

- Python 3.8+
- [Pinecone](https://www.pinecone.io/) Account and API Key
- [OpenAI](https://openai.com/) API Key

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/SaiLokeshManchineella/OCR-RAG.git
    cd OCR-RAG
    ```

2.  **Install dependencies:**
    It is recommended to use a virtual environment.
    ```bash
    pip install -r requirements.txt
    ```
    *Note: You might need to install `paddlepaddle` separately depending on your OS and CUDA version. See [PaddlePaddle Installation](https://www.paddlepaddle.org.cn/en/install/quick).*

3.  **Environment Setup:**
    Create a `.env` file in the root directory and add your API keys:
    ```env
    PINECONE_API_KEY=your_pinecone_api_key
    OPENAI_API_KEY=your_openai_api_key
    ```

## Usage

1.  **Start the server:**
    ```bash
    uvicorn rag:app --reload
    ```

2.  **API Endpoints:**

    -   **Upload Image:** `POST /upload-image/`
        -   Upload an image file (e.g., PNG, JPG) to extract content and index it.
    
    -   **Get Answer:** `GET /get-answer/`
        -   Query parameter: `query` (string)
        -   Ask a question based on the uploaded documents.

## Project Structure

-   `rag.py`: Main application file containing FastAPI app, OCR logic, and RAG pipeline.
-   `requirements.txt`: Python package dependencies.
-   `.env`: Environment variables (not committed).

