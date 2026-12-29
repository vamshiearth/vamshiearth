<a href="https://vamshiclaude-portfolio.vamshiboston.workers.dev"><img src="images/banner.jpg" alt="Things break. Mine keep working. Java, Spring Boot, PostgreSQL, Kafka and AI search." width="100%"></a>

# Vamshi Kasarla

**Backend Software Engineer** in Boston. I build secure APIs and systems that keep working when parts of them stop, with Java, Spring Boot, PostgreSQL and Kafka. Lately also AI search over documents, with Python, FastAPI and pgvector.

4+ years of part-time and contract experience building Java/Spring Boot APIs, Kafka pipelines, and AI search services, plus an M.S. in Computer Science. Cut made-up LLM answers from 44% to 10% and 4.4M-record import time by 87%.

**Open to software engineering roles anywhere in the US.** I'm happy to move.

[Portfolio](https://vamshiclaude-portfolio.vamshiboston.workers.dev) · [LinkedIn](https://www.linkedin.com/in/vamshi-kasarla)

## What I built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://cloudpilot.vamshiboston.workers.dev"><img src="images/cloudpilot.jpg" alt="CloudPilot's home screen with tasks, costs, projects and activity"></a>

### CloudPilot

One workspace for a company's projects, people and cloud budget. Many companies share it, and each one only sees its own work.

- Isolated each company's data with server-side tenant checks and role-based access across a Spring Boot, Kafka, Redis, and PostgreSQL system.
- Wrote a [drill that breaks the system 8 ways](https://github.com/vamshiearth/CloudPilot/blob/main/docs/failure-drill.md) on every pull request, including Kafka, Redis, and PostgreSQL outages, and checks that no saved change is lost.
- Validated it on AWS EKS with Terraform, with Prometheus, Grafana, and OpenTelemetry monitoring. I shut it down after testing to stop the cost.

*Java 21 · Spring Boot · PostgreSQL · Kafka · Redis · React · Kubernetes · Terraform*

**[Try it, no sign-in](https://cloudpilot.vamshiboston.workers.dev) · [Code](https://github.com/vamshiearth/CloudPilot)**

![CI](https://github.com/vamshiearth/CloudPilot/actions/workflows/ci.yml/badge.svg) ![Failure drill](https://github.com/vamshiearth/CloudPilot/actions/workflows/failure-drill.yml/badge.svg)

</td>
<td width="50%" valign="top">
<a href="https://pr-review-agent.vamshiboston.workers.dev"><img src="images/pr-review-agent.jpg" alt="A pull request on paper, marked with a red pencil"></a>

### PR Review Agent

A GitHub App that reads a pull request, comments on the exact lines that need attention, and scores the risk from 0 to 100.

- Comments on risky lines and scores each change; ran 24 reviews on 12 pull requests in CloudPilot.
- Keeps working when the AI is down by falling back to a second model, then fixed rules, and resumes interrupted reviews without posting twice; 160 backend tests run in CI.

*Java 21 · Spring Boot · PostgreSQL · React · TypeScript · three.js · GitHub API*

**[Try it in your browser](https://pr-review-agent.vamshiboston.workers.dev) · [Code](https://github.com/vamshiearth/pr-review-agent) · [A real review](https://github.com/vamshiearth/CloudPilot/pull/4)**

![CI](https://github.com/vamshiearth/pr-review-agent/actions/workflows/ci.yml/badge.svg)

</td>
</tr>
</table>

Also: [DealFlow](https://github.com/vamshiearth/DealFlow), which routes sales discounts to the right approvers, and [Interview Coach](https://github.com/vamshiearth/interview-coach), which scores spoken answers to interview questions.

## Experience

### Software Engineer (Contract) · VJ Creative Solutions LLC (Remote) · May 2026 – Present

- Built a contract review platform in Java/Spring Boot and Python/FastAPI that identifies the contract type with 96% accuracy on 661 held-out contracts and quotes up to 41 types of clauses word for word.
- Raised clauses found from 23% to 86%, and correct extractions from 20% to 73%, on 40 expert-annotated contracts by replacing embedding similarity with trained TF-IDF and logistic regression models.
- Processed 1,378 contracts in 42 minutes (1,970 per hour) across 4 parallel workers, with zero duplicates and automatic recovery when a worker was killed mid-run, using an asynchronous PostgreSQL job queue.
- Cut LLM answers containing made-up statements from 44% to 10% on the same 60 benchmark questions, and to 9% across 388 held-out questions, using a reranker, a larger open-source model, and stricter prompts, measured by a second model that checked every sentence.
- Raised relevant contract text found by search from 41% to 54% on 388 held-out questions, with the same amount of retrieved text, by reranking the top 100 matches with a small language model.

### Back End Developer (Part-time) · JK Techno Hub, Noida, India (Remote) · Jan 2020 – Jul 2023

- Reduced key API response times for customer order management, by profiling JPA queries and adding composite PostgreSQL indexes.
- Cut batch runtime with Kafka event processing, Redis caching, bulk PostgreSQL upserts, and batch and connection pool tuning.
- Secured REST APIs with Spring Security, JWT and RBAC, with unit and integration tests for the core flows.
- Automated Docker and Kubernetes deployments with GitHub Actions, Helm and ArgoCD.

## Skills

- **Languages & Tools:** Java, Python, SQL, TypeScript, JavaScript, Git, Maven
- **Backend:** Spring Boot, Spring Security, JWT, JPA/Hibernate, FastAPI, REST/OpenAPI, Kafka, Redis, PostgreSQL
- **Cloud & DevOps:** AWS, Docker, Kubernetes, Helm, ArgoCD, Terraform, GitHub Actions, CI/CD, Prometheus, Grafana
- **AI, Frontend & Testing:** RAG, pgvector, LangChain, LLM evaluation, React, JUnit, Testcontainers, Mockito, pytest

## Education

- **M.S. in Computer Science**, University of Massachusetts Boston · Jan 2024 – Aug 2026
- **B.Tech in Information Technology**, B.V. Raju Institute of Technology, India · Jun 2019 – Jul 2023
