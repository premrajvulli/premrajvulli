# Prem Raj Vulli

**Platform engineering · AI infrastructure · MLOps**

I’m an Associate Manager in Data Science at Sutherland, based in Hyderabad, India. Over the past 8+ years, I’ve worked on how software gets from a build server into production. Today, I focus on the infrastructure behind AI applications.

## What I work on

- **AI platforms and MLOps** — I deploy Python APIs and model services on Linux with Docker. I’ve supported Qwen and Mistral inference on NVIDIA GPUs, maintained Airflow pipelines and used PostgreSQL with pgvector for semantic search.
- **Platform engineering and DevOps** — I’ve moved microservices from Linux servers to Kubernetes, provisioned AWS infrastructure with Terraform and managed releases through GitLab CI/CD. On GCP, I’ve worked with Compute Engine and Cloud SQL.
- **DevSecOps** — I’ve integrated static analysis and dependency checks into Jenkins pipelines, worked with developers to review findings and used Vault to control access to application secrets.

## Projects to explore

These public examples use synthetic data and small, reproducible scenarios.

| Project | Engineering decision |
| --- | --- |
| [HealOps](https://github.com/premrajvulli/healops) | **When is a retry safe?** [Trace a failed data load](https://github.com/premrajvulli/healops/blob/main/WALKTHROUGH.md) through a LangGraph workflow that pauses for human approval and checks the outcome of a simulated retry. |
| [MLOps on Linux](https://github.com/premrajvulli/mlops) | **Is better recall worth more reviews?** On 600 synthetic releases, the model caught 14 more risky deployments than a simple rule and flagged 44 more safe ones. [Compare the results](https://github.com/premrajvulli/mlops/blob/main/RESULTS.md) and reproduce the experiment with MLflow. |
| [DevSecOps automation](https://github.com/premrajvulli/devsecops-python-automation-scripts) | **Can PostgreSQL handle one extra pod?** [Check the connection budget](https://github.com/premrajvulli/devsecops-python-automation-scripts/blob/main/checks/db_connections.py) during a rollout. The repo includes 25 Python checks with passing and failing examples. |
| [System design](https://github.com/premrajvulli/system-design) | **How do teams share a cluster safely?** [Explore a Kubernetes platform design](https://github.com/premrajvulli/system-design/blob/main/designs/kubernetes-platform.md) with workload identities, resource quotas and tenant boundaries. |

For a smaller coding example, see how I [batch inference requests under a token limit](https://github.com/premrajvulli/low-level-design/blob/main/cases/batcher.md) while preserving their order.

[Connect with me on LinkedIn](https://www.linkedin.com/in/vullipremraj/)
