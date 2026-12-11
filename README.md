# 🍽️ Restaurant Menu Hybrid Search using RAG

A restaurant menu search system that combines **keyword-based search, semantic search, and CrossEncoder reranking** to retrieve relevant menu items based on customer queries.

## 📌 Project Overview

Finding the right menu item using a simple keyword search can be difficult when customers use different words, spelling variations, or natural-language queries.

This project implements a **Hybrid Search approach** that combines traditional keyword matching with semantic similarity to improve menu item retrieval.

The system searches a structured restaurant menu dataset and returns relevant results with their Menu ID, Item Name, Category, Price, and Description.

## 🚀 Features

- Loads restaurant menu data from a text file.
- Stores menu items in a structured key-value format.
- Uses BM25 for keyword-based retrieval.
- Uses Sentence Transformers for semantic search.
- Uses ChromaDB as the vector database.
- Combines keyword and semantic search results.
- Uses a CrossEncoder model to rerank retrieved results.
- Filters low-relevance results using a relevance threshold.
- Displays menu details in a structured format.

## 🛠️ Technologies Used

- Python
- LangChain
- Sentence Transformers
- ChromaDB
- BM25
- CrossEncoder
- Hugging Face

## 🔍 Project Workflow

1. **Load Dataset:** Read restaurant menu records from a text file using `TextLoader`.
2. **Text Processing:** Split the menu into individual menu-item documents.
3. **Embedding Generation:** Generate semantic embeddings using `all-MiniLM-L6-v2`.
4. **Vector Search:** Retrieve semantically similar menu items using ChromaDB.
5. **Keyword Search:** Retrieve matching items using BM25.
6. **Hybrid Retrieval:** Combine results from both search methods and remove duplicates.
7. **Reranking:** Use a CrossEncoder model to rank results based on query relevance.
8. **Result Filtering:** Apply a relevance threshold to remove unrelated results.
9. **Display Results:** Show the matching menu items with their details.

## 📂 Dataset Format

Each menu item is stored using key-value pairs.

Example:

```text
Menu_Item_ID: M031
Item_Name: Chicken Biryani
Category: Biryani and Rice
Price_INR: 220
Description: Aromatic basmati rice cooked with spiced chicken.
Keywords: biryani, briyani, biriyani, chicken rice
```

The dataset contains 50 sample restaurant menu items.

## 📦 Installation

Install the required libraries:

```bash
pip install langchain
pip install langchain-community
pip install langchain-text-splitters
pip install sentence-transformers
pip install chromadb
pip install rank-bm25
```

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/kamali171/Search_RAG.git
```

2. Open the project folder in VS Code or Jupyter Notebook.

3. Install the required dependencies.

4. Keep the restaurant menu text file in the project directory.

5. Open the project notebook and execute the cells.

6. Enter a customer query to retrieve relevant menu items.

## 💡 Example

**Customer Query:**

```text
Dosa
```

**Sample Search Results:**

| Menu ID | Item Name | Category | Price |
|---|---|---|---:|
| M003 | Plain Dosa | South Indian Breakfast | ₹60 |
| M004 | Masala Dosa | South Indian Breakfast | ₹90 |
| M005 | Ghee Roast Dosa | South Indian Breakfast | ₹100 |

The CrossEncoder reranks the retrieved candidates based on their relevance to the query.

## 🎯 Learning Outcomes

Through this project, I explored:

- Keyword-based information retrieval.
- Semantic search and text embeddings.
- Vector databases using ChromaDB.
- Hybrid search techniques.
- CrossEncoder-based reranking.
- Document loading and text processing using LangChain.

## 🔗 GitHub Repository

[Restaurant Menu Hybrid Search](https://github.com/kamali171/Search_RAG.git)

---

**Note:** This project focuses on retrieving and ranking relevant menu items. It is a retrieval-based RAG-style search pipeline and does not currently generate answers using a Large Language Model.
