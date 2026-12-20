# AI Career Agent — Semantic Job Search & Personalised Matching

A FastAPI portfolio project demonstrating semantic job retrieval, explainable candidate-aware ranking, persistent context, an optional tool-using LLM agent, and retrieval evaluation.

## Live Demo

- **Interactive web demo:** https://ai-career-agent-production-32e6d30c.up.railway.app/
- **Interactive API documentation (Swagger):** https://ai-career-agent-production-32e6d30c.up.railway.app/docs
- **Health check:** https://ai-career-agent-production-32e6d30c.up.railway.app/health

The web demo lets visitors save a sample candidate profile, search the indexed demo jobs, and chat with the AI career assistant. The health endpoint has reported `status: ok` and `llm_enabled: true`.

## Elip-aligned capabilities
- LLM agent with tool calling: `search_jobs`, `get_candidate_profile`, and `save_preference`.
- Persistent candidate profile, preferences, and conversation history in SQLite.
- Semantic job retrieval using sentence-transformer embeddings.
- Personalised ranking with transparent semantic-similarity and skill-coverage signals.
- Dynamic index: add/update jobs through the API and delete stale records.
- RAG-style grounding: retrieved job descriptions and candidate context are supplied to the agent.
- Retrieval evaluation with Recall@K and Mean Reciprocal Rank (MRR).
- FastAPI backend, browser-based demo, tests, and Dockerfile.

## Run locally
Python 3.10+:
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```
Open http://127.0.0.1:8000 for the web demo or http://127.0.0.1:8000/docs for API docs.

The first search downloads/loads `sentence-transformers/all-MiniLM-L6-v2`.
The core search works without an LLM key. To enable agent chat locally, set `OPENAI_API_KEY` in `.env`; the deployed service has its LLM integration enabled.

## API
| Method | Endpoint | Purpose |
|---|---|---|
| GET | / | Interactive web demo |
| GET | /health | Health check |
| POST | /profiles | Save candidate profile |
| GET | /profiles/{candidate_id} | Read profile and preferences |
| POST | /jobs | Add/update and embed a job |
| GET | /jobs | List indexed jobs |
| POST | /jobs/search | Semantic retrieval and personalised ranking |
| DELETE | /jobs/{job_id} | Remove stale job |
| POST | /agent/chat | Optional tool-using LLM agent |
| POST | /eval/run | Run retrieval evaluation |

## Ranking
When a candidate profile is supplied:
`final_score = 0.70 * semantic_similarity + 0.30 * skill_coverage`.
The API returns both component scores and matched skills. This is a prototype heuristic, not a hiring probability.

## Evaluation
Run `python -m evals.run_evaluation`. The included labelled examples are synthetic and small; their metrics must not be presented as production-quality evidence.

## Docker
```bash
docker build -t ai-career-agent .
docker run --rm -p 8000:8000 -v career-agent-data:/app/data ai-career-agent
```

## Limitations
Demo jobs are synthetic, not live vacancies. The agent cannot apply to jobs. This is a portfolio prototype, not a production hiring platform. Deployment persistence and reliability depend on the Railway service's storage configuration. A real production deployment would need larger human-labelled evaluation data, authentication, rate limiting, privacy controls, persistent storage, logging, and monitoring.
