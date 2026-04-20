# 📚 RAG Based Legal Document Assistant

## 💡 The Solution

**LegalRAG** leverages Retrieval-Augmented Generation (RAG) to transform legal document analysis:

- ✅ **Instant Answers**: Query thousands of documents in seconds
- ✅ **Source Citations**: Every answer includes exact document references
- ✅ **Semantic Search**: Understands legal context, not just keywords
- ✅ **Cost Effective**: Reduces document review time by 70%+

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Groq API Key (free at [console.groq.com](https://console.groq.com))

### Installation

```bash
# Clone repository
git clone https://github.com/shay-iqbee-engineer/RAG-Based-Legal-Document-Assistant.git

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env and add your GROQ_API_KEY
```

### Run Application

```bash
python app.py
```
Visit `http://localhost:5000` to access the application.


## 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| **Frontend** | HTML5, CSS3, JavaScript |
| **Backend** | Flask 3.0 |
| **Vector DB** | FAISS |
| **Embeddings** | Sentence Transformers |
| **LLM** | Groq + Llama 3.3 70B |
| **Document Processing** | PyPDF2, python-docx |

