# AI Chatbot Collection (OpenAI • Local LLM • RAG PDF QA)

This repository contains **three chatbot applications** built with **Streamlit** and **LangChain**, showcasing different ways to interact with Large Language Models:

| Project | Description | Model Type |
|--------|-------------|------------|
| **1. OpenAI Q&A Chatbot** | Uses OpenAI GPT models (cloud-based) | GPT-4 / GPT-4o / GPT-4-Turbo |
| **2. Local Ollama Chatbot** | Runs completely offline using local LLM | gemma:2b (or any Ollama model) |
| **3. RAG Research Paper QA Bot** | Answers questions from PDF research papers | Groq + FAISS + Local Embeddings |

---

## 📂 Project Structure

.
├── 1-OpenAI-Chatbot/
│ └── app.py
├── 2-Ollama-Chatbot/
│ └── app.py
├── 3-RAG-Document-QA/
│ ├── app.py
│ └── research_papers/
└── cenv/ ← your virtual environment (DO NOT push to GitHub)

yaml
Copy code

---

## ✅ Setup (for all projects)

1. **Create and activate a virtual environment** (optional but recommended):

```bash
python -m venv cenv
source cenv/bin/activate   # Mac/Linux
cenv\Scripts\activate      # Windows
Install dependencies:

bash
Copy code
pip install -r requirements.txt
🧠 Project 1 — OpenAI Q&A Chatbot
🔧 Setup
Create .env:

ini
Copy code
OPENAI_API_KEY=your_key_here
▶️ Run:
bash
Copy code
streamlit run 1-OpenAI-Chatbot/app.py
✨ Features
Select GPT model

Adjustable temperature & max tokens

Clean chat UI

💻 Project 2 — Local Ollama Chatbot
🔧 Requirements
Install Ollama → https://ollama.com/download

Pull a model (example):

bash
Copy code
ollama pull gemma:2b
▶️ Run:
bash
Copy code
streamlit run 2-Ollama-Chatbot/app.py
✅ Benefits
Runs completely offline

No API cost

Works on laptops (8GB+ recommended)

📚 Project 3 — RAG Research Paper QA Chatbot
🔧 Setup
Create .env:

ini
Copy code
GROQ_API_KEY=your_key_here
Add your PDFs to:

bash
Copy code
3-RAG-Document-QA/research_papers/
▶️ Run:
bash
Copy code
streamlit run 3-RAG-Document-QA/app.py
🧠 How It Works
Loads PDFs → Splits into chunks

Generates embeddings using local embedding model

Stores vectors in FAISS

Answers queries using LLaMA 3.1 via Groq

⚠️ RAM Usage Notice
If your system has 8GB RAM, use small PDFs (≤ 10–15 pages) to avoid embedding memory errors.

