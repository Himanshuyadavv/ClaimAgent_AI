# 🛡️ ClaimAgent AI

**Upload a policy document, describe your claim in plain English, get an instant decision with the exact clauses it's based on.**

A full-stack RAG system for insurance claim triage: a FastAPI backend that parses policy documents, retrieves the clauses relevant to a claim, and reasons over them with an LLM — paired with a React interface for PDF, Word, and email document analysis.

> React + TypeScript (Vite, shadcn/ui) on the frontend · FastAPI + FAISS + Groq (Llama 3.3 70B) on the backend.

---

## 🎥 See it in action

*(Add a screen recording at `docs/demo.gif` — upload a document, type a claim, watch the decision appear. This is the single highest-impact thing you can add to this README.)*

**The flow, screen by screen:**

1. **Home** — pick a document type: PDF, Word, or Email
2. **Upload** — drop the file in, type the claim in plain language (e.g. *"46-year-old male, knee surgery in Pune"*)
3. **Decision** — the backend returns matched clauses, a decision (Approved/Rejected), an estimated amount, and a justification — all in one response

```
┌───────────────────────────────────────────────┐
│  Insurance Claim Assistant                     │
├───────────────────────────────────────────────┤
│  📄 Upload PDF   📝 Upload Word   ✉️ Analyze Email │
├───────────────────────────────────────────────┤
│  User query                                    │
│  ┌─────────────────────────────────────────┐   │
│  │ 46-year-old male, knee surgery in Pune   │   │
│  └─────────────────────────────────────────┘   │
│                          [ Submit ]            │
│                                                 │
│  Matched clauses (top 5, via FAISS)            │
│  Decision:      Approved                       │
│  Amount:        ₹50,000                        │
│  Justification: Surgery covered under...       │
└───────────────────────────────────────────────┘
```

---

## 🧠 How it works

```mermaid
flowchart TD
    A[React upload page<br/>file + query submitted together] --> B[POST /upload-pdf<br/>FastAPI, runs in threadpool]
    B --> C[PyMuPDF<br/>extracts text, splits into clauses]
    B --> D[spaCy<br/>enhances query: entities, nouns, lemmas]
    C --> E[Sentence-Transformers + FAISS<br/>embeds clauses, retrieves top 5]
    D --> E
    E --> F[Groq · Llama-3.3-70B<br/>reasons over query + matched clauses]
    F --> G[JSON response<br/>decision · amount · justification]
    G --> A
```

1. **Upload** — user submits a file and a natural-language claim query together, in one form
2. **Parse** — `PyMuPDF` extracts raw text and splits it into candidate clauses (`.docx` files go through `python-docx` via a separate `/upload-docs` route)
3. **Enhance the query** — `spaCy` pulls out entities, key nouns, and dates/amounts from the query so retrieval matches on meaning, not just keywords
4. **Retrieve** — clauses are embedded with `all-MiniLM-L6-v2` and indexed with FAISS (`IndexFlatL2`); the top 5 clauses closest to the enhanced query are pulled
5. **Reason** — the original query and the top clauses go to **Llama-3.3-70B via Groq**, prompted to return strict JSON: `decision`, `amount`, `justification`
6. **Respond** — the API returns matched clauses and the LLM's decision in a single JSON payload, which the frontend renders

---

## 🚀 Features

**Backend**
- Single-call flow: file + query submitted together, processed in one threadpooled request (keeps FastAPI's event loop responsive during PDF parsing and embedding)
- Multi-format input: PDF (`/upload-pdf`) and Word (`/upload-docs`) routes, both feeding the same clause-extraction → retrieval → reasoning pipeline
- Query enhancement via spaCy NER + POS tagging before retrieval, not just raw string matching
- FAISS vector search over clause embeddings for fast, scalable retrieval as documents grow
- Structured LLM output (JSON-only prompting) so the frontend never has to parse free text

**Frontend**
- Three entry points from the home page: PDF, Word, Email — each routed to the matching backend endpoint
- React + TypeScript, Vite, shadcn/ui, Tailwind, Framer Motion for the upload flow and animated result cards
- Color-coded result panel: matched clauses, decision, amount, and justification each broken out separately

---

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), Framer Motion, TanStack Query, Axios |
| Backend | FastAPI, Uvicorn/Gunicorn, Python |
| NLP / retrieval | spaCy (`en_core_web_sm`), Sentence-Transformers (`all-MiniLM-L6-v2`), FAISS |
| LLM | Llama-3.3-70B via Groq |
| Document parsing | PyMuPDF (PDF), python-docx (Word) |

---

## 📦 Getting started

### Prerequisites
- Node.js (v16+) and npm
- Python 3.8+
- Git

### Backend
```bash
git clone https://github.com/Himanshuyadavv/ClaimAgent_AI.git
cd ClaimAgent_AI/Backend-ai
pip install -r requirements.txt

uvicorn api.main:app --reload
# → http://localhost:8000
```

Create a `.env` file inside `Backend-ai/`:
```env
GROQ_API_KEY=your_groq_api_key
```

### Frontend
```bash
cd Frontend
npm install
npm run dev
# → http://localhost:8080 (or the port Vite prints)
```

The frontend currently calls the backend at `http://127.0.0.1:8000` directly from `UploadPage.tsx` — update that base URL before deploying either side separately.

---

## 🔗 API reference

### `POST /upload-pdf`
Upload a PDF and analyze a claim query against it, in one call.

**Request:** multipart form data — `file` (PDF), `user_query` (string)

**Response:**
```json
{
  "message": "File uploaded and processed successfully.",
  "user_query": "46-year-old male, knee surgery in Pune",
  "matched_clauses": ["...", "...", "..."],
  "LLM_response": {
    "decision": "Approved",
    "amount": "₹50000",
    "justification": "Surgery is covered under the policy's surgical benefits clause."
  }
}
```

### `POST /upload-docs`
Same flow for `.docx` Word documents.

**Request:** multipart form data — `file` (DOCX), `user_query` (string)
**Response:** same shape as `/upload-pdf`

### `GET /`
Health check — confirms the API is running.

---

## 🧪 Try it with curl

```bash
curl -X POST "http://localhost:8000/upload-pdf" \
     -F "file=@policy_clause.pdf" \
     -F "user_query=46-year-old male, knee surgery in Pune"
```

---

## 📂 Project structure

```
ClaimAgent_AI/
├── Backend-ai/
│   ├── api/
│   │   └── main.py              # FastAPI app: routes, retrieval, LLM call
│   ├── local_model_main.py      # Local/offline model entry point
│   ├── local_model_main_logic.py
│   ├── pdf_utils.py
│   ├── utils/
│   └── requirements.txt
├── Frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Index.tsx        # Home: choose PDF / Word / Email
│   │   │   └── UploadPage.tsx   # Upload + query + result display
│   │   ├── components/
│   │   └── App.tsx
│   └── package.json
└── README.md
```

---

## ✅ Roadmap

- [ ] Dedicated email-parsing pipeline (currently routed through the PDF endpoint)
- [ ] LangGraph-based multi-agent flow for multi-clause / multi-document claims
- [ ] LLM evaluation harness (RAGAS / DeepEval) to track decision accuracy over time
- [ ] Dockerize backend and frontend for one-command local setup
- [ ] Configurable API base URL (env var instead of hardcoded `127.0.0.1:8000`)
- [ ] Auth + persistent claim history

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit: `git commit -m 'Add amazing feature'`
4. Push: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

MIT — see [LICENSE](LICENSE) for details.

---

**Built for faster, more transparent insurance claim decisions.**
