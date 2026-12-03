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
# 🎓 DIEMbot - Assistente Virtuale Advanced RAG

**DIEMbot** è un assistente virtuale basato su Intelligenza Artificiale progettato per il DIEM (Dipartimento di Ingegneria dell'Informazione, Elettrica e Matematica applicata) dell'Università di Salerno. 

Il sistema sfrutta un'architettura **Advanced RAG** (Retrieval-Augmented Generation) orchestrata tramite un **Agentic Workflow** (LangGraph), permettendo agli studenti di interrogare in linguaggio naturale orari, esami, bandi, regolamenti e informazioni sui docenti, estraendo dati da database vettoriali locali e dai portali ufficiali dell'Ateneo.

---

## 🚀 Caratteristiche Principali

- **Agentic Workflow (LangGraph):** Macchina a stati deterministica che instrada la domanda attraverso nodi di riscrittura (Condense), guardrail di sicurezza (Domain Guard), generazione e ricerca web di fallback.
- **Hybrid Retrieval Avanzato:** Combina ricerca semantica densa (`FAISS` con strategia *Parent-Child Document Retriever*) e ricerca statistica sparsa (`BM25`), unendo i risultati con deduplicazione lineare.
- **Cross-Encoder Reranking:** Applica il modello `BAAI/bge-reranker-v2-m3` per riordinare e massimizzare la pertinenza dei documenti recuperati.
- **Model Fallback Chain:** Gestione robusta degli errori (es. *Rate Limits*). Se il modello Cloud principale fallisce, scala progressivamente su altre versioni o passa in locale su modelli `Ollama` (Mistral-Nemo, Llama 3.1).
- **Web Search on-the-fly:** Se il database locale non contiene la risposta, l'agente esegue autonomamente *Dorking* mirato sui domini `unisa.it` tramite DuckDuckGo, effettuando scraping e pulizia DOM in tempo reale.
- **Smart Web Crawling:** Crawler asincrono (`Crawl4AI`) dotato di difese contro *spider traps*, deduplicazione binaria dei PDF e parser personalizzati per decostruire calendari JS e tabelle HTML di esami in formato Markdown.

---

## 📂 Struttura della Repository

```text
.
├── chatbot.py                 # Entry point dell'interfaccia utente (Streamlit)
├── crawling.py                # Script di crawling asincrono e parsing PDF/HTML
├── db_ingest.py               # Script di indicizzazione (Vectorstores e BM25)
├── utils/                     # Moduli core del backend
│   ├── chatbot_utils.py       # Configurazione LLM, fallbacks e formattazione context
│   ├── config.py              # Definizione dei Prompt e variabili di Stato
│   ├── crawling_utils.py      # Logiche complesse di parsing (tabelle, calendari)
│   ├── ingest_utils.py        # Pulizia universale Markdown e modelli di Embedding
│   ├── nodes.py               # Nodi del grafo esecutivo (LangGraph)
│   ├── retriever.py           # Motore di Hybrid Retrieval e Reranking
│   └── style.py               # CSS e HTML personalizzato per l'interfaccia Streamlit
├── resources/                 # Materiale necessario per l'avvio
│   ├── knowledge.zip          # Archivio contenente i database estratti e vettorializzati
│   └── requirements.txt       # Dipendenze Python
└── .streamlit/                # Configurazione ambiente Streamlit
    ├── config.toml            # Settaggi tema e server
    └── secrets.toml           # Chiavi API (da configurare)
```

## ⚙️ Installazione e Configurazione

### 1. Clonare la repository e preparare l'ambiente

Assicurati di avere **Python 3.10+** installato. È caldamente consigliato l'uso di un ambiente virtuale (`venv` o `conda`).

```bash
# Clonazione e navigazione
git clone https://github.com/thatsrux/LLM-Project.git
cd LLM-Project

# Creazione e attivazione ambiente virtuale 
conda create -n diembot python=3.11 -y
conda activate diembot

# Installazione delle dipendenze
pip install -r resources/requirements.txt

# Installazione dei browser headless necessari per il Web Crawling
playwright install
```
> ⚠️ **Nota sull'Accelerazione Hardware (GPU)**
> Il file `requirements.txt` è preconfigurato per l'installazione di PyTorch con supporto a **NVIDIA CUDA 12.4**. 
> Se si utilizza un sistema basato esclusivamente su CPU, macOS (Apple Silicon/Intel), o una scheda grafica differente, è necessario **rimuovere la prima riga** del file `resources/requirements.txt` (`--extra-index-url https://download.pytorch.org/whl/cu124`) prima di procedere e modificare le installazione dei pacchetti torch, torchaudio e torchvision, al fine di evitare il download di pacchetti incompatibili e inutilmente pesanti.

### 2. Scompattare la Knowledge Base

Affinché il chatbot funzioni immediatamente senza dover eseguire il crawling da zero:

1. Vai nella cartella `resources/`.
2. Estrai il file `knowledge.zip`.
3. Sposta la cartella estratta `knowledge` nella root principale del progetto (allo stesso livello di `chatbot.py`).  
   La cartella dovrà contenere i file `.pkl`, lo stato JSON (`crawler_state.json`), e le sottocartelle `data` (con `pages` e `PDFs`) e `vectorstores`.

### 3. Ottenere e Configurare la Google API Key (Gemini)

Il chatbot utilizza **Google Gemini** (1.5 Flash / Flash-Lite) come LLM primario. Per utilizzarlo:

1. Visita [Google AI Studio](https://aistudio.google.com/).
2. Accedi con il tuo account Google.
3. Clicca su **"Get API key"** e genera una nuova chiave in un nuovo progetto.
4. Copia la chiave.
5. Nella root del tuo progetto, apri il file `.streamlit/secrets.toml` e incolla la chiave:

```toml
GOOGLE_API_KEY = "INCOLLA_QUI_LA_TUA_CHIAVE"
```

> ⚠️ **Attenzione:** Non condividere mai il file `secrets.toml` su repository pubbliche.

### 4. Modelli Locali (Opzionale)

Se desideri sfruttare i modelli di fallback locale (Llama 3.1 o Mistral-Nemo), installa [Ollama](https://ollama.com/) e scarica i modelli via terminale:

```bash
ollama run mistral-nemo
ollama run llama3.1
```

---

## 🚀 Avvio dell'Applicazione

Una volta configurato l'ambiente, avvia l'assistente virtuale con:

```bash
streamlit run chatbot.py --server.fileWatcherType none
```

L'interfaccia sarà disponibile all'indirizzo `http://localhost:8501`.

---

## 🔄 Aggiornamento della Knowledge Base

Il sistema fornito contiene dati pre-elaborati. Per aggiornare la knowledge con nuovi dati ufficiali:

**1. Eseguire il Crawling Incrementale**  
Scarica le nuove pagine web e PDF dai siti istituzionali. Grazie all'hashing MD5, lo script ignorerà i file non modificati.

```bash
python crawling.py
```

**2. Eseguire l'Indicizzazione (Ingestion)**  
Suddivide i file Markdown in strutture Parent-Child e rigenera gli indici vettoriali FAISS.

```bash
python db_ingest.py
```

---

> Sviluppato per supportare gli studenti del **DIEM - Università degli Studi di Salerno**. 🎓
