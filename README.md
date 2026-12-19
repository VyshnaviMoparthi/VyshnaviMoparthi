## Hi, I'm Vyshnavi

GenAI engineer in Dallas with 5+ years in machine learning and generative AI. I build LLM systems that are safe to
put in front of real users: agents that call tools, RAG over company documents, and the guardrails, evals and
monitoring around them. At work I'm building multi-agent services for supply chain.

**I'm open to GenAI and ML engineering roles.** Reach me at
[moparthivyshnavi.work@gmail.com](mailto:moparthivyshnavi.work@gmail.com) or on
[LinkedIn](https://www.linkedin.com/in/vyshnavi-moparthi-738b8a2bb).

### Featured: [ClaimPilot](https://github.com/VyshnaviMoparthi/claimpilot)

A multi-agent system that processes auto insurance claims with a human adjuster in the loop. LangGraph agents read
the claim, check the policy and look for fraud; a rules engine in code decides the payout; risky claims pause until an
adjuster approves them, and the pause survives restarts.

Most of the work went into evals. On 37 claims written the messy way customers write, Gemini got the decision right
on 36, against 4 for a keyword baseline. The one it got wrong was paid with no human looking, which led to a second
check that runs only before automatic approvals. The README lists what's still missing.

LangGraph · Gemini · FastAPI · Postgres + pgvector · Docker · GitHub Actions

<a href="https://github.com/VyshnaviMoparthi/claimpilot"><img src="https://github.com/VyshnaviMoparthi/claimpilot/raw/main/docs/demo.gif" alt="ClaimPilot adjuster dashboard: processing a claim, reviewing each agent's findings, approving, and the customer letter" width="720"></a>

### Other projects

- [**mini-code-agent**](https://github.com/VyshnaviMoparthi/mini-code-agent): a small Claude Code-style assistant.
  Planner, researcher, coder and reviewer agents working through MCP tool servers, with RAG over internal docs and
  an eval harness with hidden tests.
- [**rag-document-qa**](https://github.com/VyshnaviMoparthi/rag-document-qa): RAG service with hybrid retrieval,
  cited answers, refusals when unsure, and an answer-quality check in CI.
- [**agent-router**](https://github.com/VyshnaviMoparthi/agent-router): a routing agent that sends supply chain
  questions to specialist agents, with validated tool calls and LLM fallbacks.
- [**grocery-store-agent**](https://github.com/VyshnaviMoparthi/grocery-store-agent): an assistant for store
  managers on Gemini, with row and column level access control and a check that numbers in answers match the data.
- [**hr-it-assistant**](https://github.com/VyshnaviMoparthi/hr-it-assistant): ticket triage (rules first, the LLM
  only when unsure) and an HR/IT assistant that cites policies.

### Background

Before GenAI I worked on data engineering and ML: pipelines on AWS and Azure Databricks, clinical data under HIPAA,
credit risk models, NLP document processing and MLflow. MS in Computer Science (AI and Data Science), Eastern Kentucky
University.

### Tools

**LLMs:** LangGraph, LangChain, Gemini, OpenAI, RAG, tool calling, embeddings, pgvector, ChromaDB, LangSmith, Langfuse<br>
**Backend:** Python, FastAPI, Pydantic, Postgres, SQL, DuckDB<br>
**ML and data:** MLflow, scikit-learn, Databricks, AWS (S3, Glue, Lambda, Redshift)<br>
**Platform:** Docker, GitHub Actions, AWS, Azure
