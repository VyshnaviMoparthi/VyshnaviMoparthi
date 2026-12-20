## Hi, I'm Vyshnavi

I'm a GenAI engineer in Dallas, with 5+ years in machine learning and generative AI. Most of what I build is LLM
systems that real people use: agents that call tools, RAG over company documents, and the guardrails and evals that
keep them from doing the wrong thing. Right now, at work, that's multi-agent services for supply chain.

**I'm looking for AI/ML engineering roles.** Email me at
[moparthivyshnavi.work@gmail.com](mailto:moparthivyshnavi.work@gmail.com), find me on
[LinkedIn](https://www.linkedin.com/in/vyshnavi-moparthi), or ask the AI on
[my website](https://vyshnavi-moparthi.vercel.app) about my work.

### Featured: [ClaimPilot](https://github.com/VyshnaviMoparthi/claimpilot)

LLM agents that process auto insurance claims, with a human adjuster in the loop. The agents read the claim, check the
policy and look for fraud, but a rules engine in code decides the payout. Risky claims wait for an adjuster, and that
wait survives a restart.

Most of my time went into evals. I tested it on 37 claims written the messy way customers write, and Gemini got 36
right. A keyword baseline got 4. The one Gemini missed got paid with nobody looking, so I added a second check that
runs only before automatic approvals. The README is upfront about what's still missing.

LangGraph, Gemini, FastAPI, Postgres + pgvector, Docker, GitHub Actions

<a href="https://github.com/VyshnaviMoparthi/claimpilot"><img src="https://github.com/VyshnaviMoparthi/claimpilot/raw/main/docs/demo.gif" alt="ClaimPilot adjuster dashboard: processing a claim, reviewing each agent's findings, approving, and the customer letter" width="720"></a>

### Other projects

[**mini-code-agent**](https://github.com/VyshnaviMoparthi/mini-code-agent) is my small take on Claude Code. A planner,
a researcher, a coder and a reviewer work through MCP tool servers, and an eval harness grades them on hidden tests.

[**rag-document-qa**](https://github.com/VyshnaviMoparthi/rag-document-qa) answers questions over documents with
citations, and says "I don't know" when it isn't sure. CI fails if answer quality drops.

I also built [**agent-router**](https://github.com/VyshnaviMoparthi/agent-router) (routes supply chain questions to
specialist agents), [**grocery-store-agent**](https://github.com/VyshnaviMoparthi/grocery-store-agent) (a store
manager's assistant that checks every number it quotes against the data) and
[**hr-it-assistant**](https://github.com/VyshnaviMoparthi/hr-it-assistant) (ticket triage that only calls the LLM
when the rules aren't sure).

### Background

Before GenAI, I did data engineering and ML. I built pipelines on AWS and Azure Databricks, worked with clinical data
under HIPAA, and built credit risk models and NLP document processing with MLflow. I have an MS in Computer Science
(AI and Data Science) from Eastern Kentucky University.

### Tools

**LLMs:** LangGraph, LangChain, Gemini, OpenAI, RAG, tool calling, embeddings, pgvector, ChromaDB, LangSmith, Langfuse<br>
**Backend:** Python, FastAPI, Pydantic, Postgres, SQL, DuckDB<br>
**ML and data:** MLflow, scikit-learn, Databricks, AWS (S3, Glue, Lambda, Redshift)<br>
**Platform:** Docker, GitHub Actions, AWS, Azure
