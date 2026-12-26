<a href="https://vamshiclaude-portfolio.vamshiboston.workers.dev"><img src="images/banner.jpg" alt="Things break. Mine keep working. Java, Spring Boot, PostgreSQL, Kafka and AI search." width="100%"></a>

# Vamshi Kasarla

**Backend Software Engineer** in Boston. I build secure APIs and systems that keep working when parts of them stop, with Java, Spring Boot, PostgreSQL and Kafka. Lately also AI search over documents, with Python, FastAPI and pgvector. 4+ years of experience and an M.S. in Computer Science.

**I'm looking for a software engineering job, and I can move anywhere in the US.**

[Portfolio](https://vamshiclaude-portfolio.vamshiboston.workers.dev) · [LinkedIn](https://www.linkedin.com/in/vamshi-kasarla)

## What I built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://cloudpilot.vamshiboston.workers.dev"><img src="images/cloudpilot.jpg" alt="CloudPilot's home screen with tasks, costs, projects and activity"></a>

### CloudPilot

One workspace for a company's projects, people and cloud budget. Many companies share it, and each one only sees its own work.

- A [failure drill](https://github.com/vamshiearth/CloudPilot/blob/main/docs/failure-drill.md) breaks it in 8 ways on every pull request, such as stopping Redis, Kafka or PostgreSQL, and checks that nothing is lost.
- The server takes the company from the signed-in user, never from the request.
- Transactional outbox, dead-letter topic, rate limits per company, and plan limits that hold when requests arrive together.
- Ran on AWS EKS with Terraform. I shut it down after testing to stop the cost.

*Java 21 · Spring Boot · PostgreSQL · Kafka · Redis · React · Kubernetes · Terraform*

**[Try it, no sign-in](https://cloudpilot.vamshiboston.workers.dev) · [Code](https://github.com/vamshiearth/CloudPilot)**

![CI](https://github.com/vamshiearth/CloudPilot/actions/workflows/ci.yml/badge.svg) ![Failure drill](https://github.com/vamshiearth/CloudPilot/actions/workflows/failure-drill.yml/badge.svg)

</td>
<td width="50%" valign="top">
<a href="https://pr-review-agent.vamshiboston.workers.dev"><img src="images/pr-review-agent.jpg" alt="A pull request on paper, marked with a red pencil"></a>

### PR Review Agent

A GitHub App that reads a pull request, comments on the exact lines that need attention, and scores the risk from 0 to 100.

- An AI model reads up to ten files per request. If it can't answer, fixed rules read them, and every review says who read what.
- Signed webhooks. A delivery that comes twice counts once.
- A new push replaces a review that is still running. A review that a restart interrupts is finished and posted once.
- Teams set their own rules in a small file in their repository.

*Java 21 · Spring Boot · PostgreSQL · React · TypeScript · three.js · GitHub API*

**[Try it in your browser](https://pr-review-agent.vamshiboston.workers.dev) · [Code](https://github.com/vamshiearth/pr-review-agent) · [A real review](https://github.com/vamshiearth/CloudPilot/pull/4)**

![CI](https://github.com/vamshiearth/pr-review-agent/actions/workflows/ci.yml/badge.svg)

</td>
</tr>
</table>

Also: [DealFlow](https://github.com/vamshiearth/DealFlow), which routes sales discounts to the right approvers, and [Interview Coach](https://github.com/vamshiearth/interview-coach), which scores spoken answers to interview questions.

## Experience

### Software Engineer (Contract) · VJ Creative Solutions LLC (Remote) · May 2026 – Present

- Built Java/Spring Boot and Python/FastAPI services that bring LLM features to a knowledge and workflow platform used by contract reviewers.
- Implemented RAG retrieval with pgvector. Recall@8 rose from 18.5% to 39.3% on LegalBench-RAG mini (776 questions), through embedding-model and chunking experiments tuned on a dev split.
- Extracted 1,400+ contract clauses across 100 sample contracts in validation testing, with zero duplicates on repeat uploads and a median of about 15 seconds per contract.
- Built automated LLM evaluation. Extraction F1 measured 0.27 on a 40-contract CUAD test set, up from a 0.21 baseline.

### Back End Developer (Part-time) · JK Techno Hub, Noida, India (Remote) · Jan 2020 – Jul 2023

- Reduced key API response times by over 75% (~800 ms to ~180 ms) for customer order management, by profiling JPA queries and adding composite PostgreSQL indexes.
- Cut batch runtime by ~70% (~40 min to ~12 min) with Kafka event processing, Redis caching, bulk PostgreSQL upserts, and batch and connection pool tuning.
- Secured REST APIs with Spring Security, JWT and RBAC, with unit and integration tests for the core flows.
- Automated Docker and Kubernetes deployments with GitHub Actions, Helm and ArgoCD.

## Skills

- **Languages:** Java, Python, TypeScript, JavaScript, SQL
- **Backend:** Spring Boot, Spring Security, JPA/Hibernate, FastAPI, SQLAlchemy, REST/OpenAPI, JWT/RBAC
- **AI & LLM:** RAG, LangChain, semantic retrieval, LLM evaluation
- **Frontend:** React, Vite
- **Data & Messaging:** PostgreSQL, pgvector, Redis, Kafka
- **Cloud & DevOps:** AWS, Docker, Kubernetes, Terraform, GitHub Actions
- **Observability & Testing:** Prometheus, Grafana, OpenTelemetry, unit and integration testing

## Education

- **M.S. in Computer Science**, University of Massachusetts Boston · Jan 2024 – Aug 2026
- **B.Tech in Information Technology**, B.V. Raju Institute of Technology, India · Jun 2019 – Jul 2023
