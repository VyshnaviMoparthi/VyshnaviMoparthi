### Hi, I'm Vyshnavi 👋

GenAI Engineer with 5+ years in machine learning and generative AI. I build LLM systems
that are safe to put in front of real users: agents that call tools, RAG over company
documents, and the guardrails, evaluation and monitoring around them.

- 🔭 Currently building multi-agent services for supply chain at Blue Yonder
- 🧠 Before that: credit risk models, NLP document processing, MLflow and AWS deployment
- 🎓 MS in Computer Science (AI and Data Science), Eastern Kentucky University
- 📍 Dallas, Texas

### Featured projects

| Project | What it shows |
| --- | --- |
| [**mini-code-agent**](https://github.com/VyshnaviMoparthi/mini-code-agent) | A mini Claude Code: planner, researcher, coder and reviewer agents working through MCP tool servers, RAG over internal docs, a test gate, and an eval harness with hidden tests and W&B logging |
| [**rag-document-qa**](https://github.com/VyshnaviMoparthi/rag-document-qa) | RAG service with hybrid retrieval (vectors + BM25, RRF, MMR), cited answers, refusals when unsure, prompt-injection screening, and an answer-quality gate in CI |
| [**agent-router**](https://github.com/VyshnaviMoparthi/agent-router) | Multi-agent service: a routing agent sends supply chain questions to specialist agents with validated tool calls, LLM fallbacks, auth, rate limits and metrics |
| [**grocery-store-agent**](https://github.com/VyshnaviMoparthi/grocery-store-agent) | Store manager assistant on Gemini: row and column level access control, a number-level hallucination check, versioned policy RAG, Langfuse tracing |
| [**hr-it-assistant**](https://github.com/VyshnaviMoparthi/hr-it-assistant) | Ticket triage (rules first, LLM only when unsure) and an HR/IT assistant that cites policies and opens requests |

### How I work

- **Ground everything.** Answers come from tools and documents, with citations, and say
  "I don't know" instead of guessing.
- **Measure quality.** Evaluation sets run in CI, so a change that makes answers worse fails the build.
- **Design for the real world.** Access control, prompt-injection defence, tracing, retries,
  and small interfaces that make it easy to swap models.

### Tech

**LLMs and AI:** OpenAI, Gemini, RAG, agents and tool calling, embeddings, ChromaDB, Langfuse, evaluation<br>
**ML:** MLflow, NLP, credit risk modeling<br>
**Backend:** Python, FastAPI, Pydantic, DuckDB, SQL, Streamlit<br>
**Platform:** Docker, GitHub Actions, AWS, Azure
