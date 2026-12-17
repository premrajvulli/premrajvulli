# Prem Raj Vulli

**AI Platform Engineering · MLOps & LLMOps · DevOps & DevSecOps**

I’m an Associate Manager in Data Science at Sutherland, based in Hyderabad, India. My 8+ years in engineering have taken me from Linux build servers and Jenkins pipelines to Kubernetes migrations and GPU infrastructure for language models.

[LinkedIn](https://www.linkedin.com/in/vullipremraj/) · [My AI platform reading list](https://github.com/stars/premrajvulli/lists/ai-platform-engineering)

## What I work on

| Area | Hands-on experience |
| --- | --- |
| **LLM deployment** | Deployed FastAPI and model services on Linux with Docker and Docker Compose. Supported Qwen and Mistral inference on NVIDIA GPUs, troubleshooting CUDA compatibility, device allocation and memory pressure. |
| **Data engineering and search** | Managed ETL and ELT workflows in Apache Airflow, reconciled pipeline output with SQL and stored embeddings in PostgreSQL with pgvector for semantic search. |
| **MLOps** | Tracked experiments and artifacts with MLflow, compared models against baselines, tested rollback and investigated data drift with Evidently. |
| **Cloud and Kubernetes** | Provisioned AWS infrastructure with Terraform and Ansible. Migrated microservices to Kubernetes using Helm, Ingress and role-based access controls. Worked with Compute Engine and Cloud SQL on GCP. |
| **DevOps and cloud security** | Built Jenkins pipelines, maintained GitLab CI/CD releases, integrated Fortify and Black Duck checks, and managed application secrets with Vault. |
| **Reliability** | Investigated incidents with Prometheus, Grafana and Loki. Managed Nginx routing, TLS and pre-release backups. |

## When should an AI agent ask for approval?

If an Airflow task times out after a partial write, a retry can duplicate rows. I’d check the run ID, target partition and whether the destination can safely accept the same records twice.

I have working knowledge of **agentic AI** and **retrieval-augmented generation (RAG)**. In a HealOps prototype, I used Qwen via vLLM, pgvector for incident retrieval and LangGraph to coordinate human review. The [public simulation](https://github.com/premrajvulli/healops/blob/main/WALKTHROUGH.md) uses local runbooks so the approval and recovery steps are easy to reproduce.

## Selected projects

- **[HealOps](https://github.com/premrajvulli/healops)** — [Inspect the approval workflow](https://github.com/premrajvulli/healops/blob/main/agents.py) and see how a failed recovery check leads to escalation.
- **[MLOps on Linux](https://github.com/premrajvulli/mlops)** — On 600 synthetic test releases, the classifier caught 14 more risky deployments than the baseline and flagged 44 more safe ones. [Compare the trade-off](https://github.com/premrajvulli/mlops/blob/main/RESULTS.md) or [run the MLflow lab](https://github.com/premrajvulli/mlops/blob/main/LINUX.md).
- **[DevSecOps automation](https://github.com/premrajvulli/devsecops-python-automation-scripts)** — 25 Python checks for cloud, Kubernetes, CI/CD and reliability. [See how one extra pod can exhaust PostgreSQL connections](https://github.com/premrajvulli/devsecops-python-automation-scripts/blob/main/checks/db_connections.py).
- **[System design](https://github.com/premrajvulli/system-design)** — Explore [tenant isolation on a shared Kubernetes platform](https://github.com/premrajvulli/system-design/blob/main/designs/kubernetes-platform.md) and [batching inference requests under a token limit](https://github.com/premrajvulli/low-level-design/blob/main/cases/batcher.md).
