# Virtual Teaching Assistant

## Interface

Main chat interface of the Virtual TA.  
Students can upload course materials and ask questions directly in the app.

<p align="center">
  <img width="1470" alt="Virtual TA Interface" src="https://github.com/user-attachments/assets/fd699afc-acd0-4297-b3ce-2e011cf4bc2d" />
</p>

## About

It’s a simple RAG-based virtual TA that answers student questions using uploaded course materials instead of general knowledge.

Students can upload their own notes, slides, or documentation, and the assistant responds based only on that content. The goal was mainly to experiment with Retrieval-Augmented Generation and see how it could be applied in an academic setting.

This is a project was built with help from the google developper team.

---

## Installation

### 1. Clone the repo

```bash
git clone <repo-url>
cd livecode
```

### 2. Create virtual environment

```bash
python3 -m venv env
source env/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

or manually:

```bash
pip install streamlit langchain-google-genai langchain-chroma langchain-community langchain-classic python-dotenv beautifulsoup4 google-generativeai
```

---

## Setup

Create a `.env` file at the root:

```
GOOGLE_API_KEY=your-api-key
```

You can get an API key from Google AI Studio.

---

## Run

```bash
python3 ingest.py
streamlit run app.py
```

---

## Stack

- Google Gemini (LLM)
- LangChain
- Chroma (vector store)
- Streamlit
