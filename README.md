<p align="center">
  <img src="./assets/hyderabad.svg" width="100%" alt="Prem Raj Vulli · AI, Cloud and Platform Engineering · Hyderabad, India">
</p>

<h1 align="center">Hi, I’m Prem Raj Vulli 👋</h1>
<p align="center">Associate Manager, Data Science at Sutherland · Hyderabad, India</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vullipremraj/"><img src="./assets/connect.svg" height="27" alt="Connect on LinkedIn"></a>
  <a href="https://github.com/premrajvulli?tab=repositories"><img src="./assets/projects.svg" height="27" alt="Browse my repositories"></a>
  <a href="https://github.com/stars/premrajvulli/lists/ai-platform-engineering"><img src="./assets/reading.svg" height="27" alt="My AI platform reading list"></a>
</p>

I design AI and cloud platforms and lead delivery across engineering, data science and security teams. My **8+ years** in IT span release automation, Kubernetes and GPU inference.

📬 [vullipremraj@gmail.com](mailto:vullipremraj@gmail.com)

## Engineering highlights

- 🧩 **Solution architecture** — At FlowX Academy, I worked on solution architecture for invoice processing and freight operations, connecting AI extraction, human approvals and API integrations.

- 🔎 **Search and generative AI** — I build retrieval-augmented generation (RAG) workflows with Python, FastAPI, LangChain and pgvector. I check which passages the search returned, whether they support the answer and how long the response took.
- 🧠 **MLOps and LLMOps** — I serve Qwen and Mistral, troubleshoot CUDA memory issues and build Airflow pipelines for validation and inference. I’ve used Evidently to investigate drift in a prototype.
- ☁️ **Cloud and Kubernetes** — I’ve moved microservices from bare-metal Linux to Kubernetes and migrated EC2 workloads to AWS Graviton. I manage GKE workloads and track capacity and cloud costs.
- 🛡️ **DevSecOps** — I’ve automated dependency checks with Jenkins and Black Duck, tested APIs with 42Crunch and OWASP ZAP, and worked with developers to resolve findings.

<details>
<summary><strong>My experience across five companies</strong></summary>

| Period | Role | Focus |
| --- | --- | --- |
| Jan 2025 – Present | **Associate Manager, Data Science** · Sutherland | Retrieval, model serving and AI platform operations |
| Aug 2023 – Jan 2025 | **Technical Lead** · Sutherland | DevSecOps, cloud security and reusable delivery pipelines |
| Apr 2022 – Feb 2024 | **Senior Technical Consultant** · Infosys (part-time) | API security and vulnerability management |
| Apr 2022 – Jul 2023 | **Senior Software Engineer** · Collabera Digital | Kubernetes migration and AWS Graviton |
| Oct 2019 – Apr 2022 | **Junior Software Engineer** · IKS | Terraform, Ansible and container delivery |
| Aug 2018 – Sep 2019 | **Software Associate** · Wipro | Jenkins, Linux and Java releases |

</details>

## Tools I work with

### AI, MLOps and data engineering

<p>
  <img src="./assets/data.svg" width="296" alt="Python, FastAPI, Apache Airflow">
  <img src="./assets/models.svg" width="296" alt="PostgreSQL, MLflow, Hugging Face">
</p>

<details>
<summary>Explore models, RAG, agents and data pipelines</summary>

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

### Cloud, Kubernetes and infrastructure

<p>
  <img src="./assets/cloud.svg" width="296" alt="Google Cloud, AWS, Kubernetes">
  <img src="./assets/infra.svg" width="296" alt="Docker, Terraform, Linux">
</p>

<details>
<summary>Explore GCP, AWS, Kubernetes and automation</summary>

| Area | Tools and techniques |
| --- | --- |
| Google Cloud | GKE, Compute Engine, GPU instances, Cloud SQL, Cloud Storage, Cloud Monitoring, Cloud Logging and Cloud Billing |
| AWS | EC2, EKS, ECR, S3, RDS, VPC, ELB, Auto Scaling, Lambda, SNS, SQS and Step Functions |
| Containers | Docker, Kubernetes, Helm, Ingress, RBAC, KEDA and cluster autoscaling |
| Infrastructure | Terraform, Ansible, AWX, Bash, Linux administration, RHEL, Ubuntu, CentOS and Unix |

</details>

### CI/CD, DevSecOps and observability

<p>
  <img src="./assets/delivery.svg" width="296" alt="Jenkins, GitLab CI, Argo CD">
  <img src="./assets/security.svg" width="296" alt="Vault, Prometheus, Grafana">
</p>

<details>
<summary>Explore delivery pipelines, security and monitoring</summary>

| Area | Tools and techniques |
| --- | --- |
| CI/CD and GitOps | Git, GitHub Actions, GitLab CI/CD, Bitbucket, Jenkins, Groovy and Argo CD |
| Cloud security | IAM, SSO, JWT, HashiCorp Vault, TLS, Linux hardening, AWS CloudTrail, GuardDuty and WAF |
| Application security | SAST, DAST, SCA, VAPT, SonarQube, OWASP ZAP, Black Duck, Fortify and 42Crunch |
| Container and artifact security | Trivy, Sysdig and JFrog Xray |
| Observability | Prometheus, Alertmanager, Grafana, Loki, CloudWatch, Google Cloud Monitoring and Logging, Site24x7 and Raygun |
| Operations | Root cause analysis, recovery checks, performance troubleshooting, capacity planning and cost analysis |

</details>

## Side projects

**🛠️ [HealOps](https://github.com/premrajvulli/healops) · When should an AI agent ask for help?**

In the HealOps prototype, I used LangGraph for orchestration and pgvector for incident memory. This [local simulation](https://github.com/premrajvulli/healops/blob/main/WALKTHROUGH.md) uses runbooks so you can approve or reject a retry and inspect the recovery checks without a GPU.

**📈 [MLOps on Linux](https://github.com/premrajvulli/mlops) · Is better recall worth more reviews?**

On 600 synthetic releases, the classifier caught **14 more risky deployments** than the baseline and flagged **44 more safe ones**. [Compare the results](https://github.com/premrajvulli/mlops/blob/main/RESULTS.md) or [run the MLflow lab](https://github.com/premrajvulli/mlops/blob/main/LINUX.md) and roll back a FastAPI release.

**🐍 [DevSecOps automation](https://github.com/premrajvulli/devsecops-python-automation-scripts) · Will the next rollout fit?**

Start with the [PostgreSQL connection check](https://github.com/premrajvulli/devsecops-python-automation-scripts/blob/main/checks/db_connections.py). One extra pod can take demand from 75 to 95 connections when only 90 are available.


---

<p align="center">
  <a href="https://github.com/premrajvulli/devsecops-python-automation-scripts"><strong>25 Python checks</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/premrajvulli/system-design"><strong>25 system designs</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/premrajvulli/low-level-design"><strong>15 design exercises</strong></a>
</p>

## Get in touch

I’m interested in **Solution Architect**, **Engineering Manager** and **Platform Engineering Lead** roles focused on enterprise AI and cloud platforms.

✉️ [vullipremraj@gmail.com](mailto:vullipremraj@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vullipremraj/)
