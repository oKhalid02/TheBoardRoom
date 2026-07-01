<div align="center">

```
╔══════════════════════════════════════════╗
║                                          ║
║         T H E   B O A R D R O O M       ║
║                                          ║
║      Every leader deserves a board.      ║
║                                          ║
╚══════════════════════════════════════════╝
```

**An AI-powered virtual advisory board for business leaders and SMEs.**  
Submit a decision. Your board debates it. The chairman decides.

<br/>

### ▶ [ Try the Live Demo ](https://ai-board-room-2wtb.onrender.com/)

<br/>

<br/>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat-square&logo=react&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-Multi--Agent-1C3C3C?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-412991?style=flat-square&logo=openai&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)

</div>

---

## ✦ What is The BoardRoom?

Most business leaders make decisions alone — or with people who agree with them.

**The BoardRoom** gives every leader a panel of expert AI advisors who analyze decisions independently, debate each other's positions, and synthesize a final recommendation with a confidence score. It's not a chatbot. It's a board meeting.

> *"Should we open a new branch in Jeddah?"*  
> Your CFO crunches the numbers. Your Legal advisor flags the licenses. Your Market strategist reads the competition. Your Chairman synthesizes it all into one clear call.

---

## ✦ How the debate works

```
                    YOU SUBMIT A DECISION
                            │
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
         💰 CFO          ⚖️ Legal       📊 Market
     Independent       Independent     Independent
      analysis          analysis        analysis
            │               │               │
            └───────────────┼───────────────┘
                            │
                    ┌───────▼───────┐
                    │   ROUND  2    │
                    │  Advisors read│
                    │ each other &  │
                    │   debate      │
                    └───────┬───────┘
                            │
                    ┌───────▼───────┐
                    │  CHAIRMAN     │
                    │  Synthesizes  │
                    │  all views    │
                    └───────┬───────┘
                            │
              ┌─────────────▼──────────────┐
              │  FINAL RECOMMENDATION      │
              │  + confidence score        │
              │  + next steps              │
              │  + tension map             │
              └────────────────────────────┘
```

| Round | Who | What happens |
|-------|-----|-------------|
| **Round 1** | All advisors | Each independently analyzes the decision through their own expert lens |
| **Round 2** | All advisors | Each reads the others' Round 1 positions and responds — the debate begins |
| **Round 3** | Chairman | Weighs all arguments, resolves tensions, delivers a final verdict with confidence score |

---

## ✦ The board

<table>
<tr>
<td width="33%" align="center">

### 💰 CFO
**Financial lens**

ROI · Cash flow · Risk-adjusted return · Payback period · 12-month projection

</td>
<td width="33%" align="center">

### ⚖️ Legal
**Saudi law lens**

Nitaqat · ZATCA · PDPL · MISA · Labor law · Compliance conditions

</td>
<td width="33%" align="center">

### 📊 Market
**Saudi market lens**

Competition · Vision 2030 · Consumer behavior · Timing · Seasonal peaks

</td>
</tr>
</table>

---

## ✦ Tech stack

```
┌─────────────────────────────────────────────────────┐
│                    FRONTEND                         │
│              React + Vite  (JS/CSS/HTML)            │
└──────────────────────┬──────────────────────────────┘
                       │  REST + SSE (streaming)
┌──────────────────────▼──────────────────────────────┐
│                   BACKEND  (FastAPI)                 │
│                                                     │
│   ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
│   │  board.py│  │  api.py  │  │    rag.py        │ │
│   │Orchestrat│  │REST + SSE│  │ FAISS + ChromaDB │ │
│   └────┬─────┘  └──────────┘  └──────────────────┘ │
│        │                                            │
│   ┌────▼──────────────────────────┐                 │
│   │         ADVISORS              │                 │
│   │  CFOAdvisor  LegalAdvisor     │                 │
│   │  MarketAdvisor  + your own    │                 │
│   └────┬──────────────────────────┘                 │
│        │                                            │
│   ┌────▼─────────────────────────┐                  │
│   │      LangChain + OpenAI      │                  │
│   │  Structured output · Pydantic│                  │
│   └──────────────────────────────┘                  │
└─────────────────────────────────────────────────────┘
```

| Layer | Technology |
|-------|-----------|
| LLM | OpenAI GPT-4 via LangChain |
| Agent framework | LangChain + Pydantic structured output |
| API | FastAPI + SSE streaming |
| Vector store | FAISS (local) / ChromaDB |
| Frontend | React + Vite |
| PDF ingestion | pypdf + LangChain document loaders |

---

## ✦ Project structure

```
The-Board-room/
│
├── src/boardroom/
│   ├── main.py          ← CLI entry point
│   ├── api.py           ← FastAPI app (REST + SSE + static serving)
│   ├── board.py         ← 3-round debate orchestrator
│   ├── schema.py        ← shared Pydantic contract (AdvisorResponse, BoardResult)
│   ├── base.py          ← BaseAdvisor — subclass to build your own
│   ├── registry.py      ← advisor auto-discovery
│   ├── rag.py           ← FAISS retriever + PDF ingestion
│   ├── llm.py           ← LLM factory
│   ├── config.py        ← env config
│   └── advisors/
│       ├── __init__.py  ← advisor roster (add your import here)
│       ├── cfo.py
│       ├── legal.py
│       └── market.py
│
├── frontend/            ← React + Vite dashboard
├── documents/           ← company docs for RAG context
├── assets/              ← images
└── requirements.txt
```

---

## ✦ Quick start

### Prerequisites
- Python 3.10+
- Node.js 18+
- An OpenAI API key

### 1 — Clone & enter

```bash
git clone https://github.com/oKhalid02/The-Board-room.git
cd The-Board-room
```

### 2 — Python environment

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3 — Environment variables

```bash
echo "OPENAI_API_KEY=sk-your-key-here" > .env
```

### 4a — Run via CLI

```bash
PYTHONPATH=src python -m boardroom.main "Should we open a new branch in Jeddah?"
```

**Sample output:**
```
Convening the board on: 'Should we open a new branch in Jeddah?'
════════════════════════════════════════════════════

[Round 1] 3 advisors giving perspectives in parallel...
  CFO:    Feasible if payback is under 18 months and 6-month runway is maintained.
  Legal:  Proceed — conditions: obtain CR, register lease on Ejar, check Nitaqat tier.
  Market: Jeddah timing is strong; Ramadan peak in Q1 is the ideal launch window.

── Chairman's Verdict ──
  Recommendation : Proceed with phased Jeddah expansion, Q1 pre-Ramadan launch.
  Confidence     : 82%
  Next steps     :
    - Secure CR for Jeddah branch (2-3 weeks)
    - Register commercial lease on Ejar
    - Validate 18-month payback model with Q1 revenue projections
```

### 4b — Run the full stack (API + UI)

```bash
# Terminal 1 — backend
PYTHONPATH=src uvicorn boardroom.api:app --reload --port 8000

# Terminal 2 — frontend
cd frontend && npm install && npm run dev
# → http://localhost:5173
```

---

## ✦ Adding your own advisor

3 changes. Nothing else.

**Step 1 — Copy the template**
```bash
cp src/boardroom/advisors/cfo.py src/boardroom/advisors/customer.py
```

**Step 2 — Change 3 fields**
```python
@register
class CustomerAdvisor(BaseAdvisor):
    name    = "Customer"
    persona = "You are the Customer Success lead. Your lens is retention, NPS, and churn..."
    focus   = "retention churn NPS satisfaction loyalty"
```

**Step 3 — Register it**
```python
# src/boardroom/advisors/__init__.py
from . import customer   # ← add this one line
```

> The advisor is now on the board. The orchestrator discovers it automatically.

> ⚠️ Never edit `base.py`, `registry.py`, `schema.py`, or `board.py`.

---

## ✦ Roadmap

| Status | Feature |
|--------|---------|
| ✅ | 3-round multi-agent debate engine |
| ✅ | CFO · Legal · Market advisors |
| ✅ | FastAPI backend + SSE streaming |
| ✅ | React frontend dashboard |
| ✅ | RAG / PDF document context |
| 🔜 | More advisors (HR, Tech, Customer) |
| 🔜 | Persistent session history |
| 🔜 | Export board report to PDF |
| 🔜 | Arabic language support |
| 🔜 | Multi-tenant company profiles |

---

## ✦ Built at SDA Himmah Hackathon 2026

> **🏆 1st place — Business Productivity Track**

<table>
<tr>
<td align="center" width="50%">
<img src="assets/celebration_team.jpg" width="100%" style="border-radius:10px"/>
<br/><sub>The team receiving 1st place</sub>
</td>
<td align="center" width="50%">
<img src="assets/celebration_khaled.jpg" width="100%" style="border-radius:10px"/>
<br/><sub>Khaled Alamro with the winner certificate</sub>
</td>
</tr>
</table>

<br/>

<table>
<tr>
<td align="center"><a href="https://github.com/AbdullahAAlanazi"><b>Abdullah Alanazi</b></a></td>
<td align="center"><a href="https://linkedin.com/in/khaled-alamro-36a306343"><b>Khaled Alamro</b></a></td>
<td align="center"><a href="https://linkedin.com/in/fahad-aldakheel-9b32412a3"><b>Fahad Aldakheel</b></a></td>
<td align="center"><a href="https://linkedin.com/in/abdulmalik-fira-598395200"><b>Abdulmalik Fira</b></a></td>
<td align="center"><a href="https://linkedin.com/in/abdulaziz-alhaidan-a902b4232"><b>Abdulaziz Alhaidan</b></a></td>
</tr>
</table>

---

<div align="center">

*Every leader deserves a board.*

</div>
