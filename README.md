# RAG Chatbot

## Overview

This project is a Retrieval-Augmented Generation (RAG) Chatbot that combines semantic search with Large Language Models (LLMs) to provide accurate and context-aware responses.

The chatbot dynamically expands its knowledge base by periodically collecting information from specified sources, converting it into vector embeddings, and storing it in ChromaDB. This allows the chatbot to automatically incorporate new information over time.

---

## Features

* Dynamic Knowledge Base Expansion
* Automatic URL Content Ingestion
* PDF and TXT Document Support
* ChromaDB Vector Database
* Semantic Search using Embeddings
* Context-Aware Response Generation
* Scheduled Knowledge Base Updates Every 6 Hours
* Flask-Based Web Interface

---

## Tech Stack

* Python
* Flask
* ChromaDB
* Sentence Transformers
* Groq LLM
* APScheduler
* BeautifulSoup
* PyPDF

---

## Project Structure

rag_chatbot/

├── app.py

├── updater.py

├── knowledge_sources.json

├── requirements.txt

├── README.md

├── docs/

├── templates/

├── static/

└── .gitignore

---

## How It Works

1. Fetches information from URLs and local documents.
2. Splits content into smaller chunks.
3. Generates embeddings using Sentence Transformers.
4. Stores embeddings in ChromaDB.
5. Retrieves relevant information based on user queries.
6. Sends retrieved context to the LLM.
7. Generates accurate and context-aware responses.

---

## Installation

1. Clone the repository

git clone <repository-url>

2. Install dependencies

pip install -r requirements.txt

3. Create a .env file

GROQ_API_KEY=your_api_key

4. Run the application

python app.py

---

## Future Enhancements

* Support for Multiple Data Sources
* Web Scraping Automation
* Conversation Memory
* User Authentication
* Real-Time Knowledge Updates

---

## Learning Outcomes

Through this project, I learned:

* Retrieval-Augmented Generation (RAG)
* Vector Databases
* Semantic Search
* Embedding Models
* Knowledge Base Management
* Flask Application Development
* LLM Integration

---

## Author

krishna Khangarot

B.Tech Computer Science Engineering
