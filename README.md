# NASA Systems Engineering Handbook — QA System

> **Hireathon 2026 · i2e Consulting AI Labs · Problem Statement 2**

A RAG-based (Retrieval-Augmented Generation) question answering system built over the NASA Systems Engineering Handbook (SP-2016-6105 Rev2, 297 pages). Ask any technical question and get precise answers with section and page citations.

---

## Demo

Ask questions like:
- *"What is a Preliminary Design Review (PDR) and when does it occur?"*
- *"How does the verification process relate to system design?"*
- *"What are Technology Readiness Levels (TRL)?"*
- *"How does risk management integrate with technical reviews?"*

The system returns answers with citations: `[Section 6.3, Page 142]`

---

## Architecture

```
PDF (297 pages)
      │
      ▼
┌─────────────────────┐
│  Structure-Aware    │  PyMuPDF — font-size heading detection
│  PDF Parser         │  4-level section hierarchy (e.g. 6.3.2.1)
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Chunking Layer     │  Section-boundary-aware splitting
│                     │  Sliding window with overlap
│                     │  Breadcrumb context per chunk
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Table Extraction   │  pdfplumber — multi-page tables
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Embeddings         │  all-MiniLM-L6-v2 (384-dim, L2-normalized)
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  FAISS Vector Store │  IndexFlatIP (exact cosine similarity)
└────────┬────────────┘
         │
      Query
         │
         ▼
┌─────────────────────┐
│  Retrieval Engine   │  Acronym expansion + cross-reference resolver
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  LLM Generation     │  Groq — Llama 3.3 70B
│                     │  Mandatory citation format
│                     │  Multi-turn conversation memory
└─────────────────────┘
```

---

## Tech Stack

| Component | Tool |
|-----------|------|
| PDF Parsing | PyMuPDF (fitz) |
| Table Extraction | pdfplumber |
| Embeddings | sentence-transformers `all-MiniLM-L6-v2` |
| Vector Store | FAISS (CPU) |
| LLM | Groq — Llama 3.3 70B |
| UI | Gradio |
| Notebook | Kaggle |

---

## Setup

### 1. Clone the repo
```bash
git clone https://github.com/Ritviksingh-cyber/NASA-Systems-Engineering-Handbook-QA-System.git
cd NASA-Systems-Engineering-Handbook-QA-System
```

### 2. Get a free Groq API key
- Sign up at [console.groq.com](https://console.groq.com)
- Go to **API Keys → Create key**
- Copy the `gsk_...` key

### 3. Run on Kaggle
- Open `NASA_QA.ipynb` on Kaggle
- Go to **Add-ons → Secrets → Add secret**
- Name: `GROQ_API_KEY`, Value: your key
- Click **Run All**

---

## Features

- **Structure-aware parsing** — respects section hierarchy, not fixed token windows
- **Acronym resolution** — auto-discovers and expands NASA acronyms (TRL, KDP, PDR, CDR...)
- **Cross-reference resolver** — follows "See Section X.Y" mentions automatically
- **Table extraction** — tables embedded alongside text in the same vector index
- **Precise citations** — every answer includes `[Section X.Y, Page Z]`
- **Multi-turn conversation** — maintains context across follow-up questions
- **Gradio UI** — interactive chat interface with example questions

---

## Known Limitations

- Diagrams and flowcharts (like the Vee Model) are visual — text extraction misses them
- Multi-page tables may lose headers on continuation pages
- Deep cross-reference chains (A → B → C) only resolved 1 hop by default
- Appendix numbering (A-1, B-3) needs separate handling

---

## Dataset

NASA Systems Engineering Handbook, SP-2016-6105 Rev2  
publicly available at [nasa.gov](https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf)

---

## Status

> 🚧 Work in progress — errors being resolved iteratively

- [x] PDF parsing & chunking
- [x] FAISS vector index
- [x] Table extraction
- [x] Acronym dictionary
- [x] Cross-reference resolver
- [ ] Groq API integration (in progress)
- [ ] Gradio UI
- [ ] Evaluation suite
