# 🎓 DIEMbot - Advanced RAG Virtual Assistant

**DIEMbot** is an AI-powered virtual assistant designed for DIEM (Department of Information and Electrical Engineering and Applied Mathematics) at the University of Salerno.

The system is built on an **Advanced RAG** (Retrieval-Augmented Generation) architecture orchestrated through an **Agentic Workflow** (LangGraph). Students can ask natural-language questions about timetables, exams, calls for applications, regulations and faculty members; answers are drawn from local vector databases and from the university's official websites.

---

## 🚀 Key Features

- **Agentic Workflow (LangGraph):** a deterministic state machine that routes each question through query rewriting (Condense), a safety guardrail (Domain Guard), answer generation and a fallback web search.
- **Advanced Hybrid Retrieval:** combines dense semantic search (`FAISS` with a *Parent-Child Document Retriever* strategy) and sparse statistical search (`BM25`), merging the results with linear deduplication.
- **Cross-Encoder Reranking:** uses the `BAAI/bge-reranker-v2-m3` model to reorder the retrieved documents and maximize their relevance.
- **Model Fallback Chain:** robust error handling (e.g. *rate limits*). If the main cloud model fails, the system progressively falls back to other versions or switches to local `Ollama` models (Mistral-Nemo, Llama 3.1).
- **On-the-fly Web Search:** if the local database does not contain the answer, the agent autonomously runs targeted *dorking* queries on `unisa.it` domains via DuckDuckGo, scraping and cleaning the DOM in real time.
- **Smart Web Crawling:** an asynchronous crawler (`Crawl4AI`) with protection against *spider traps*, binary deduplication of PDFs and custom parsers that turn JavaScript calendars and HTML exam tables into Markdown.

---

## 📂 Repository Structure

```text
.
├── chatbot.py                 # User interface entry point (Streamlit)
├── crawling.py                # Asynchronous crawling and PDF/HTML parsing
├── db_ingest.py               # Indexing script (vector stores and BM25)
├── utils/                     # Core backend modules
│   ├── chatbot_utils.py       # LLM configuration, fallbacks and context formatting
│   ├── config.py              # Prompts and state variables
│   ├── crawling_utils.py      # Complex parsing logic (tables, calendars)
│   ├── ingest_utils.py        # Universal Markdown cleaning and embedding models
│   ├── nodes.py               # Execution graph nodes (LangGraph)
│   ├── retriever.py           # Hybrid retrieval and reranking engine
│   └── style.py               # Custom CSS and HTML for the Streamlit interface
├── resources/                 # Files needed to start the app
│   ├── knowledge.zip          # Archive with the extracted and vectorized databases
│   └── requirements.txt       # Python dependencies
└── .streamlit/                # Streamlit configuration
    ├── config.toml            # Theme and server settings
    └── secrets.toml           # API keys (to be configured)
```

## ⚙️ Installation and Setup

### 1. Clone the repository and prepare the environment

Make sure **Python 3.10+** is installed. A virtual environment (`venv` or `conda`) is strongly recommended.

```bash
# Clone and enter the project
git clone https://github.com/Maurizio1202/Agentic-RAG-Chatbot.git
cd Agentic-RAG-Chatbot

# Create and activate a virtual environment
conda create -n diembot python=3.11 -y
conda activate diembot

# Install the dependencies
pip install -r resources/requirements.txt

# Install the headless browsers required for web crawling
playwright install
```
> ⚠️ **Note on hardware acceleration (GPU)**
> `requirements.txt` is preconfigured to install PyTorch with **NVIDIA CUDA 12.4** support.
> On CPU-only systems, macOS (Apple Silicon/Intel) or a different GPU, **remove the first line** of `resources/requirements.txt` (`--extra-index-url https://download.pytorch.org/whl/cu124`) and adjust the torch, torchaudio and torchvision entries before installing, to avoid downloading incompatible and unnecessarily large packages.

### 2. Unpack the knowledge base

To use the chatbot right away without crawling from scratch:

1. Go to the `resources/` folder.
2. Extract `knowledge.zip`.
3. Move the extracted `knowledge` folder to the project root (next to `chatbot.py`).
   The folder must contain the `.pkl` files, the JSON state (`crawler_state.json`) and the `data` (with `pages` and `PDFs`) and `vectorstores` subfolders.

### 3. Get and configure a Google API key (Gemini)

The chatbot uses **Google Gemini** (1.5 Flash / Flash-Lite) as its primary LLM. To use it:

1. Go to [Google AI Studio](https://aistudio.google.com/).
2. Sign in with your Google account.
3. Click **"Get API key"** and create a new key in a new project.
4. Copy the key.
5. In the project root, open `.streamlit/secrets.toml` and paste the key:

```toml
GOOGLE_API_KEY = "PASTE_YOUR_KEY_HERE"
```

> ⚠️ **Warning:** never commit `secrets.toml` to a public repository.

### 4. Local models (optional)

To use the local fallback models (Llama 3.1 or Mistral-Nemo), install [Ollama](https://ollama.com/) and pull the models from the terminal:

```bash
ollama run mistral-nemo
ollama run llama3.1
```

---

## 🚀 Running the Application

Once the environment is set up, start the virtual assistant with:

```bash
streamlit run chatbot.py --server.fileWatcherType none
```

The interface will be available at `http://localhost:8501`.

---

## 🔄 Updating the Knowledge Base

The repository ships with preprocessed data. To refresh the knowledge base with new official data:

**1. Run incremental crawling**
Downloads new web pages and PDFs from the university websites. Thanks to MD5 hashing, unchanged files are skipped.

```bash
python crawling.py
```

**2. Run indexing (ingestion)**
Splits the Markdown files into Parent-Child structures and rebuilds the FAISS vector indexes.

```bash
python db_ingest.py
```

---

> Built to support the students of **DIEM - University of Salerno**. 🎓
