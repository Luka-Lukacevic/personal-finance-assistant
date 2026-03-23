# Personal Finance Assistant

An agentic personal-finance education assistant built with LangGraph, RAG, and tool calling.

It answers questions about budgeting, saving, investing basics, debt, retirement, and scam awareness using a local knowledge base built from CFPB and SEC PDFs, plus live currency conversion via the Frankfurter API.

## What is in this repo

- `agent.py`: Core agent logic (tools, RAG retriever, LangGraph workflow, memory)
- `app.py`: Chainlit chat app entrypoint
- `api.py`: FastAPI backend (`/api/chat`) for web frontend integration
- `frontend/`: Next.js chat UI
- `data/`: Source PDFs used for retrieval
- `qdrant_data/`: Local persistent Qdrant storage
- `finance_assistant.ipynb`: Notebook version used for challenge walkthrough/prototyping
- `user_profiles.json`: File-based user profile memory used by tools

## Features

- RAG over two authoritative PDFs:
  - CFPB: *Your Money, Your Goals*
  - SEC: *Saving and Investing*
- Tool-enabled agent with:
  - Knowledge search (`search_finance_knowledge`)
  - Currency conversion (`convert_currency`)
  - Compound interest calculator
  - Retirement planner
  - Debt payoff calculator
  - Save/get user profile tools
- Two interaction modes:
  - Chainlit chat UI
  - FastAPI backend + Next.js frontend
- Local conversation checkpointing via LangGraph `MemorySaver`
- Local vector store persistence in Qdrant (`qdrant_data`)

## Tech stack

- Python 3.11
- LangChain + LangGraph
- OpenAI (`gpt-4o-mini`, `text-embedding-3-small`)
- Qdrant (local embedded storage)
- FastAPI + Uvicorn
- Chainlit
- Next.js 14 + React 18 + Tailwind CSS

## Prerequisites

- Python `>=3.11,<3.12`
- Node.js (for frontend)
- API keys:
  - `OPENAI_API_KEY` (required)
  - `LANGCHAIN_API_KEY` (optional, for tracing)
  - `COHERE_API_KEY` (for finance_assistant.ipynb only)

## Environment setup

1. Create and activate a Python virtual environment.
2. Install dependencies using your preferred tool (`uv` recommended, `pip` also works).
3. Copy `env.example` to `.env` and set required values.

Example (Windows `cmd`):

```bat
cd C:\Users\llukacevic2\Projects\personal-finance-assistant
python -m venv .venv
.venv\Scripts\activate
pip install -e .
copy env.example .env
```

Then edit `.env` and set at least:

```env
OPENAI_API_KEY=your_key_here
```

Optional:

```env
QDRANT_PATH=./qdrant_data
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=AIE9-Finance-Assistant
LANGCHAIN_API_KEY=your_langsmith_key
```

## Run options

### Option A: Chainlit app

```bat
cd C:\Users\llukacevic2\Projects\personal-finance-assistant
chainlit run app.py -w
```

### Option B: FastAPI backend

```bat
cd C:\Users\llukacevic2\Projects\personal-finance-assistant
uvicorn api:app --reload --host 0.0.0.0 --port 8000
```

Health check:

- `GET http://localhost:8000/` -> `{"status":"ok"}`

Chat endpoint:

- `POST http://localhost:8000/api/chat`

Request body:

```json
{
  "message": "How do I start building an emergency fund?",
  "thread_id": "default"
}
```

### Option C: Next.js frontend (with FastAPI)

Start backend first (Option B), then:

```bat
cd C:\Users\llukacevic2\Projects\personal-finance-assistant\frontend
npm install
npm run dev
```

Frontend defaults to `http://localhost:8000` via `NEXT_PUBLIC_API_URL` fallback in `frontend/lib/api.ts`.

If needed:

```bat
set NEXT_PUBLIC_API_URL=http://localhost:8000
npm run dev
```

## How startup ingestion works

On import, `agent.py`:

1. Loads both PDFs from `data/`
2. Splits content into chunks
3. Opens local Qdrant store at `QDRANT_PATH` (default `./qdrant_data`)
4. Creates and ingests the `finance_knowledge` collection only if it does not already exist
5. Reuses existing collection on subsequent runs

This means first startup can take longer due to ingestion.

## Known limitations and risks

- User profiles are stored in plain JSON (`user_profiles.json`) with no auth or encryption.
- The system prompt enforces educational use and a disclaimer, but model compliance is not a hard security boundary.
- This project is configured for local development; no production deployment setup is included.

## Development notes

- Main backend dependencies are defined in `pyproject.toml`.
- Frontend dependencies/scripts are in `frontend/package.json`.
- `uv.lock` and `frontend/package-lock.json` are included for reproducibility.
- `qdrant_data/` contains local vector DB artifacts and can be regenerated.

## Quick project structure

```text
personal-finance-assistant/
  agent.py
  app.py
  api.py
  finance_assistant.ipynb
  user_profiles.json
  data/
    cfpb_your-money-your-goals_financial-empowerment_toolkit.pdf
    sec-guide-to-savings-and-investing.pdf
  qdrant_data/
  frontend/
    app/
    lib/
    package.json
```

## License

No license file is currently present in this repository.
