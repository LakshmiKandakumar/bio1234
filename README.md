# BioSeek AI

AI-powered biomedical literature search and chat system using PubMed, Llama, and PubMedBERT.

## 🚀 Features
- Semantic PubMed search with PubMedBERT embeddings
- LLM-assisted query expansion (Meta-Llama)
- Biomedical chatbot
- File upload + summarization
- React frontend with particle background

---

## ⚙️ Setup

### 1. Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate   # or venv\Scripts\activate on Windows
pip install -r requirements.txt
cp key.env.example key.env
