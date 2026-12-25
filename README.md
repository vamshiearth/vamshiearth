# Vamshi Kasarla

**Backend Software Engineer | Java · Spring Boot · Kafka · Applied AI (RAG / LLM)**

Boston, MA · Open to relocate anywhere in the US

Backend Software Engineer with 4+ years of experience and an M.S. in Computer Science, building secure APIs and distributed systems (Java, Spring Boot, PostgreSQL, Kafka) and RAG/LLM workflows (Python/FastAPI, pgvector, Amazon Bedrock).

[LinkedIn](https://www.linkedin.com/in/vamshi-kasarla) · [Portfolio](https://vamshikasarla.netlify.app)

## Projects

### PR Review Agent

An installable GitHub App that reviews pull requests with a risk score and line-level fixes.

[Code](https://github.com/vamshiearth/pr-review-agent) · [Live](https://vamshi-pr-review-agent.netlify.app) · ![CI](https://github.com/vamshiearth/pr-review-agent/actions/workflows/ci.yml/badge.svg)

*Java · Spring Boot · React · TypeScript · PostgreSQL · Docker · GitHub Actions*

- Verified webhooks, idempotent jobs and re-reviews on every push. Reviews interrupted by a restart are finished and posted once.
- Files are analyzed in parallel. The median pipeline time for an 18-file pull request fell from 2.01 s to 0.36 s, in [local benchmarks](https://github.com/vamshiearth/pr-review-agent/blob/main/docs/REVIEW-RELIABILITY.md) against a simulated model.
- Rate limiting, retries, and LLM, MIXED and RULES modes that report how much of each review the model really covered.
- GitHub App JWT and installation tokens, and a dashboard with GitHub sign-in.

### CloudPilot

A multi-tenant SaaS platform for projects, teams, subscriptions and audit history.

[Code](https://github.com/vamshiearth/CloudPilot) · [Demo](https://cloudpilot-demo.netlify.app) · ![CI](https://github.com/vamshiearth/CloudPilot/actions/workflows/ci.yml/badge.svg) ![Failure drill](https://github.com/vamshiearth/CloudPilot/actions/workflows/failure-drill.yml/badge.svg)

*Java · Spring Boot · React · PostgreSQL · Redis · Kafka · Kubernetes · AWS · Terraform*

- Tenant isolation comes from the signed-in user on the server, never from the request, with JWT and role-based access control.
- A [failure drill](https://github.com/vamshiearth/CloudPilot/blob/main/docs/failure-drill.md) stops Redis, Kafka, the Audit Service, PostgreSQL, the Core API and the frontend in turn, and checks that nothing is lost.
- Transactional outbox, dead-letter topic, per-tenant rate limits in Redis, and plan limits that hold under simultaneous requests.
- Deployed temporarily to AWS EKS with Terraform. Trivy scanning, Prometheus, Grafana and OpenTelemetry.

### DealFlow

A deal desk that routes sales quotes through discount exceptions and multi-level approvals.

[Code](https://github.com/vamshiearth/DealFlow) · ![Backend CI](https://github.com/vamshiearth/DealFlow/actions/workflows/backend-ci.yml/badge.svg)

*Java · Spring Boot · React · TypeScript · PostgreSQL · Flyway · Docker*

- A rule engine picks the approvers from the deal's discount, margin and value, and nobody can skip a step.
- Optimistic locking means two simultaneous decisions cannot both succeed. Nobody can approve a deal they created.
- Every decision is in an audit trail. CPQ quotes come from a mock behind an adapter, not a live Oracle system.

### Interview Coach

Practice interviews with timed rounds, scoring and questions drawn from your resume.

[Code](https://github.com/vamshiearth/interview-coach) · ![CI](https://github.com/vamshiearth/interview-coach/actions/workflows/ci.yml/badge.svg)

*Python · FastAPI · React · TypeScript · PostgreSQL*

- Answers are scored by a language model when one is configured, and by a repeatable rubric when it is not or when it fails.

## Experience

### Software Engineer (Contract) · VJ Creative Solutions LLC (Remote) · May 2026 – Present

- Built Java/Spring Boot and Python/FastAPI services that bring LLM features to a knowledge and workflow platform used by contract reviewers.
- Implemented RAG retrieval with pgvector and Amazon Bedrock. Recall@8 rose from 18.5% to 39.3% on LegalBench-RAG mini (776 questions), through embedding-model and chunking experiments tuned on a dev split.
- Extracted 1,500+ structured requirements across 100 sample documents in validation testing, with zero duplicates on repeat uploads and about 11 seconds per contract.
- Built automated LLM evaluation. Extraction F1 measured 0.313 on a 40-contract CUAD test set, up from a 0.237 baseline.

### Back End Developer · JK Techno Hub, Noida, India · Jan 2020 – Jul 2023

- Reduced key API response times by over 75% (~800 ms to ~180 ms) for customer order management, by profiling JPA queries and adding composite PostgreSQL indexes.
- Cut batch runtime by ~70% (~40 min to ~12 min) with Kafka event processing, Redis caching, bulk PostgreSQL upserts, and batch and connection pool tuning.
- Secured REST APIs with Spring Security, JWT and RBAC, with unit and integration tests for the core flows.
- Automated Docker and Kubernetes deployments with GitHub Actions, Helm and ArgoCD.

## Skills

- **Languages:** Java, Python, TypeScript, JavaScript, SQL
- **Backend:** Spring Boot, Spring Security, JPA/Hibernate, FastAPI, SQLAlchemy, REST/OpenAPI, JWT/RBAC
- **AI & LLM:** RAG, LangChain, Amazon Bedrock, semantic retrieval, LLM evaluation
- **Frontend:** React, Vite
- **Data & Messaging:** PostgreSQL, pgvector, Redis, Kafka
- **Cloud & DevOps:** AWS, Docker, Kubernetes, Terraform, GitHub Actions
- **Observability & Testing:** Prometheus, Grafana, OpenTelemetry, unit and integration testing

## Education

- **M.S. in Computer Science**, University of Massachusetts Boston · Jan 2024 – Aug 2026
- **B.Tech in Information Technology**, B.V. Raju Institute of Technology, Hyderabad, India · Jun 2019 – Jul 2023
