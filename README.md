# Product Manual RAG Chatbot 📚🤖

A Retrieval-Augmented Generation (RAG) chatbot built with **IBM watsonx.ai**, **LangChain**, and **Chroma**.
It answers questions from four appliance manuals (PDFs), keeps conversational memory across turns, and cites the document and page each answer came from.

---

## 🚀 Features
- Loads and processes multiple PDF product manuals
- Chunks text with metadata:
  - Document name
  - Page number
  - Section heading (approximated from the first characters of the page)
- Stores embeddings (`ibm/slate-125m-english-rtrvr`) in a **Chroma** vector database
- Conversational retrieval chain with memory (multi-turn Q&A)
- Source citation (document + page number)
- Summarization helper over the manuals

---

## 🛠️ Tech Stack
- [IBM watsonx.ai](https://www.ibm.com/watsonx) – LLM & embeddings
- [LangChain](https://www.langchain.com/) – orchestration
- [ChromaDB](https://www.trychroma.com/) – vector store
- [pypdf](https://pypi.org/project/pypdf/) – PDF ingestion

---

## 📂 Project Structure
```
📦 product-manual-chatbot
┣ 📜 AI_ML - Ali_Badran - Task_6.ipynb   # Main notebook
┣ 📜 requirements.txt                    # Dependencies
┣ 📜 README.md
┣ 📜 LICENSE
┣ 📄 coffee_machine.pdf                  # Product manuals used as the knowledge base
┣ 📄 electric_builtin_microwaveoven.pdf
┣ 📄 refrigerator.pdf
┗ 📄 washing_machine.pdf
```

---

## ⚡ Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/AliBadran716/product-manual-chatbot.git
cd product-manual-chatbot
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Add credentials
Create a `cred.py` file next to the notebook (it's git-ignored) with your watsonx credentials:

```python
credentials = {
    "url": "YOUR_WATSONX_URL",
    "apikey": "YOUR_API_KEY"
}
model_id = "ibm/granite-3-8b-instruct"
credential_params = {
    "project_id": "YOUR_PROJECT_ID",
    "url": "YOUR_WATSONX_URL",
    "api_key": "YOUR_API_KEY",
    "username": "YOUR_USERNAME"
}
```

### 4. Run the notebook
```bash
jupyter notebook "AI_ML - Ali_Badran - Task_6.ipynb"
```

---

## 🎯 Example questions
The notebook runs five kinds of query:
1. A direct factual question: *How to change the freezer temperature?*
2. A question on another manual: *How to clean the coffee machine after usage?*
3. A multi-manual comparison: *Compare the warranty policies...*
4. An out-of-scope question: *What is the capital of France?* (the bot should decline)
5. A summarization request: *Summarize the installation instructions.*

Each answer is printed with its sources as `(document, page)` pairs.

---

## 📌 Future Improvements
- Add metadata-based filtering (restrict by manual or section)
- Use real section headings instead of the first characters of the page
- Extend summarization for multi-document comparisons
- Ship a small Gradio app next to the notebook

---

## 📄 License
The code is under the [MIT License](LICENSE). The product manuals are the property of their manufacturers and are included only as sample data.
