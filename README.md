# ShopEase – FAQ Assistant using Retrieval-Augmented Generation (RAG)

## 1. Project Overview

As part of my AI training, I developed a simple FAQ Assistant for an online shopping platform called **ShopEase** using Retrieval-Augmented Generation (RAG).

The main objective of this project was to understand how an AI assistant can retrieve relevant information from a custom knowledge base and use a Large Language Model (LLM) to generate accurate, context-based answers.

Instead of allowing the LLM to answer questions using only its pre-trained knowledge, I implemented a retrieval system that provides relevant FAQ information as context before generating a response.

## 2. Project Objectives

- Understand the fundamentals of Retrieval-Augmented Generation.
- Create a structured FAQ knowledge base.
- Convert text into numerical embeddings.
- Store and retrieve embeddings using a vector database.
- Integrate a locally running Large Language Model.
- Generate answers using retrieved context.
- Handle questions for which the knowledge base does not contain an answer.

## 3. Technologies Used

- **Python:** Core programming language.
- **Jupyter Notebook:** Development and experimentation.
- **Sentence Transformers:** Generated text embeddings using `all-MiniLM-L6-v2`.
- **ChromaDB:** Stored FAQ documents and embeddings and performed semantic retrieval.
- **Ollama:** Ran the LLM locally.
- **Llama 3.2 (3B):** Generated natural-language responses.
- **NumPy:** Performed similarity calculations during embedding experiments.

## 4. Project Structure

```text
RAG/
│
├── data/
│   └── faqs.json
│
├── notebooks/
│   ├── 01_faq_dataset.ipynb
│   ├── 02_embeddings.ipynb
│   ├── 03_chromadb.ipynb
│   ├── 04_ollama_setup.ipynb
│   └── 05_rag_chatbot.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore
```

## 5. Implementation – Step by Step

### Step 1: Creating the FAQ Dataset

I created a structured JSON dataset containing 12 frequently asked questions for ShopEase.

The dataset covers five categories:

- Delivery
- Returns
- Refunds
- Payments
- Cancellation

Each FAQ contains an ID, category, question, and answer. This dataset acts as the chatbot's knowledge base.

### Step 2: Generating Text Embeddings

I used the Sentence Transformers model `all-MiniLM-L6-v2` to convert FAQ text into numerical vector representations.

I combined the category, question, and answer before generating embeddings.

The model generated embeddings with 384 dimensions for each FAQ.

I also experimented with cosine similarity to understand how customer questions can be matched with FAQs based on semantic meaning rather than exact keyword matches.

### Step 3: Storing and Retrieving Data Using ChromaDB

I initialized a persistent ChromaDB vector database and created a collection named `shopease_faqs`.

I stored:

- FAQ documents
- Numerical embeddings
- FAQ IDs
- Metadata such as category and question

I then tested semantic retrieval by passing customer questions and retrieving the top three most relevant FAQs.

### Step 4: Integrating Ollama and Llama 3.2

I installed Ollama and downloaded the `llama3.2:3b` model to run an LLM locally.

I connected Ollama with Python using its Python library and tested its ability to generate natural-language responses.

This allowed me to use a local LLM without requiring an external LLM API key.

### Step 5: Building the Complete RAG Pipeline

Finally, I combined Sentence Transformers, ChromaDB, and Ollama to build the ShopEase FAQ Assistant.

The pipeline follows these steps:

1. The customer enters a question.
2. The embedding model converts the question into a vector.
3. ChromaDB retrieves the top three relevant FAQ documents.
4. The retrieved information is passed to the LLM as context.
5. The LLM generates a response using the provided context.
6. If the retrieved information does not meet the configured relevance threshold, the chatbot returns an unavailable-information message.

I also configured the LLM with a prompt instructing it not to invent information or use knowledge outside the retrieved context.

## 6. RAG Architecture

```text
Customer Question
       |
       v
Sentence Transformer
       |
       v
Question Embedding
       |
       v
ChromaDB Vector Search
       |
       v
Top 3 Relevant FAQs
       |
       v
Context + Customer Question
       |
       v
Ollama – Llama 3.2
       |
       v
Context-Based Response
```

## 7. Testing and Validation

I tested the chatbot with different customer questions to evaluate retrieval and response generation.

| Customer Question | Expected Behaviour |
|---|---|
| How long does delivery take? | Retrieve and explain the delivery policy |
| Can I get a refund if I cancel my order? | Explain the cancellation refund policy |
| My product arrived damaged. Can I return it? | Explain the damaged-product return policy |
| Do you accept Google Pay? | Avoid making unsupported claims |
| What are your customer support working hours? | Return an unavailable-information message |
| Can I track my order? | Explain the order tracking process |

The testing helped me understand how retrieval quality and context influence the final LLM response.

## 8. How to Run the Project

### Prerequisites

- Python 3.10 or later
- Jupyter Notebook or VS Code with Jupyter support
- Ollama installed
- Git

### Step 1: Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd "AI training/RAG"
```

### Step 2: Create and activate a virtual environment

```bash
python3 -m venv rag_env
source rag_env/bin/activate
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Download the Ollama model

```bash
ollama pull llama3.2:3b
```

### Step 5: Start Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks folder and execute the notebooks in numerical order, from `01_faq_dataset.ipynb` to `05_rag_chatbot.ipynb`.

The embedding model will be downloaded automatically when it is first loaded.

## 9. Key Learnings

Through this project, I gained practical experience with:

- Understanding Retrieval-Augmented Generation and its workflow.
- Creating and working with text embeddings.
- Understanding semantic similarity and cosine distance.
- Using ChromaDB as a vector database.
- Integrating locally hosted LLMs using Ollama.
- Designing prompts to generate context-grounded responses.
- Building a basic end-to-end RAG application.
- Understanding how retrieval quality affects LLM response accuracy.

## 10. Future Improvements

Some improvements I would like to explore:

- Implementing better retrieval evaluation and threshold calibration.
- Adding more FAQs and supporting larger knowledge bases.
- Experimenting with different embedding models.
- Implementing document chunking for longer documents.
- Adding a user-friendly interface using Streamlit.
- Exploring hybrid search and reranking techniques.

## Conclusion

This project helped me understand how Retrieval-Augmented Generation works in practice and how different components such as embedding models, vector databases, and LLMs work together.

It was a hands-on learning experience that allowed me to build a basic AI-powered customer support assistant using locally hosted models.