<p align="center">
  <img src="./assets/hyderabad.svg" width="100%" alt="A developer at work above Hyderabad, with Charminar lit up at dusk">
</p>

<h1 align="center">Hi, I’m Prem Raj Vulli 👋</h1>
<h3 align="center">AI Platform Engineering · MLOps &amp; LLMOps · DevSecOps</h3>
<p align="center">Associate Manager, Data Science at Sutherland · Hyderabad, India</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vullipremraj/"><img src="./assets/connect.svg" height="27" alt="Connect on LinkedIn"></a>
  <a href="https://github.com/premrajvulli?tab=repositories"><img src="./assets/projects.svg" height="27" alt="Browse my repositories"></a>
  <a href="https://github.com/stars/premrajvulli/lists/ai-platform-engineering"><img src="./assets/reading.svg" height="27" alt="My AI platform reading list"></a>
</p>

**I help teams take AI models from a notebook to a service they can deploy, monitor and recover.** I’ve spent 8+ years in IT, starting with Linux and CI/CD and moving into cloud infrastructure and AI engineering. Today I work with data scientists, software engineers and security teams on GCP and AWS.

One question I like to ask during a design review is *“What if the API is healthy but the answers are getting worse?”* For a retrieval-augmented generation (RAG) service, I’d check the last Airflow data load, inspect what pgvector retrieved and compare the answer with its sources before changing the prompt.

## What I work on

- **AI and search** — I deploy NLP and embedding models, serve Qwen and Mistral on NVIDIA GPUs and build semantic search with Python, FastAPI and PostgreSQL.
- **MLOps and LLMOps** — I automate inference pipelines and monitor model performance. In prototypes, I use Evidently to investigate drift and LangGraph to explore which incident response steps need human approval.
- **Cloud and DevSecOps** — I manage Kubernetes workloads, automate infrastructure with Terraform and add security checks to CI/CD. I also troubleshoot production incidents, plan capacity and review cloud costs.

## Projects you can run

**🛠️ [HealOps](https://github.com/premrajvulli/healops) · When should an AI agent ask for help?**

In my agentic AI prototype, I used LangGraph for orchestration and pgvector for incident memory. This [local simulation](https://github.com/premrajvulli/healops/blob/main/WALKTHROUGH.md) uses runbooks so you can approve or reject a retry and inspect the recovery checks without a GPU.

**📈 [MLOps on Linux](https://github.com/premrajvulli/mlops) · Is better recall worth more reviews?**

On 600 synthetic releases, the classifier caught **14 more risky deployments** than the baseline and flagged **44 more safe ones**. [Compare the results](https://github.com/premrajvulli/mlops/blob/main/RESULTS.md) or [run the MLflow lab](https://github.com/premrajvulli/mlops/blob/main/LINUX.md) and roll back a FastAPI release.

**🐍 [DevSecOps automation](https://github.com/premrajvulli/devsecops-python-automation-scripts) · Will the next rollout fit?**

Start with the [PostgreSQL connection check](https://github.com/premrajvulli/devsecops-python-automation-scripts/blob/main/checks/db_connections.py). One extra pod can take demand from 75 to 95 connections when only 90 are available.

## Tools I work with

<h4 align="center">Cloud, containers and infrastructure</h4>
<p align="center">
  <img src="./assets/cloud.svg" width="296" alt="Google Cloud, AWS, Kubernetes">
  <img src="./assets/infra.svg" width="296" alt="Docker, Terraform, Linux">
</p>

<h4 align="center">Python, data and machine learning</h4>
<p align="center">
  <img src="./assets/data.svg" width="296" alt="Python, FastAPI, Apache Airflow">
  <img src="./assets/models.svg" width="296" alt="PostgreSQL, MLflow, Hugging Face">
</p>

<h4 align="center">Delivery, security and observability</h4>
<p align="center">
  <img src="./assets/delivery.svg" width="296" alt="Jenkins, GitLab CI, Argo CD">
  <img src="./assets/security.svg" width="296" alt="Vault, Prometheus, Grafana">
</p>

<details>
<summary><strong>AI, model evaluation and data engineering</strong></summary>

| Area | Tools and techniques |
| --- | --- |
| Machine learning | Sentiment analysis, text classification, scikit-learn, Hugging Face |
| Generative AI | Qwen, Mistral, Llama, vLLM, prompt engineering, embeddings, contextual retrieval, pgvector indexing and similarity search |
| Agentic AI | LangChain, LangGraph, multi-agent workflows, tool integration, incident memory, policy checks and human approvals |
| Model operations | MLflow, model versioning, serving, GPU inference, NVIDIA CUDA, memory management and latency monitoring |
| Evaluation | Evidently, data quality checks, prediction monitoring, drift detection, retrieval relevance, answer groundedness and human review |
| Data pipelines | Apache Airflow, Databricks, ETL/ELT, workflow scheduling, validation and failure handling |
| APIs and databases | Python, FastAPI, REST, Postman, SQL, PL/SQL, PostgreSQL, Greenplum, Redis |

</details>

<details>
<summary><strong>Cloud, Kubernetes and delivery automation</strong></summary>

| Area | Tools and techniques |
| --- | --- |
| Google Cloud | GKE, Compute Engine, GPU instances, Cloud SQL, Cloud Storage, Cloud Monitoring, Cloud Logging and Cloud Billing |
| AWS | EC2, EKS, ECR, S3, RDS, VPC, ELB, Auto Scaling, Lambda, SNS, SQS and Step Functions |
| Containers | Docker, Kubernetes, Helm, Ingress, RBAC, KEDA and cluster autoscaling |
| CI/CD and GitOps | Git, GitHub Actions, GitLab CI/CD, Bitbucket, Jenkins, Groovy and Argo CD |
| Infrastructure | Terraform, Ansible, AWX, Bash, Linux administration, RHEL, Ubuntu, CentOS and Unix |

</details>

<details>
<summary><strong>Security, observability and incident response</strong></summary>

| Area | Tools and techniques |
| --- | --- |
| Cloud security | IAM, SSO, JWT, HashiCorp Vault, TLS, Linux hardening, AWS CloudTrail, GuardDuty and WAF |
| Application security | SAST, DAST, SCA, VAPT, SonarQube, OWASP ZAP, Black Duck, Fortify and 42Crunch |
| Container and artifact security | Trivy, Sysdig and JFrog Xray |
| Observability | Prometheus, Alertmanager, Grafana, Loki, CloudWatch, Google Cloud Monitoring and Logging, Site24x7 and Raygun |
| Operations | Root cause analysis, recovery checks, performance troubleshooting, capacity planning and cost analysis |

</details>

---

<p align="center">
  <a href="https://github.com/premrajvulli/devsecops-python-automation-scripts"><strong>25 Python checks</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/premrajvulli/system-design"><strong>25 system designs</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/premrajvulli/low-level-design"><strong>15 design exercises</strong></a>
</p>

<p align="center">Building an AI platform or improving how your team ships models? <a href="https://www.linkedin.com/in/vullipremraj/"><strong>Let’s talk on LinkedIn.</strong></a></p>
