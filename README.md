# Vamshi Kasarla

**Backend Software Engineer | Java · Spring Boot | Applied AI — RAG & LLM Integration**

Boston, MA · Open to relocate anywhere in the US

Backend-focused Software Engineer with an M.S. in Computer Science and 4+ years of experience building secure REST APIs, event-driven microservices, and full-stack applications with Java, Spring Boot, Python/FastAPI, React, and PostgreSQL. Recently integrating AI/LLM features into enterprise applications, including RAG pipelines with pgvector and Amazon Bedrock. Experienced deploying services with Docker, Kubernetes, AWS, Terraform, and CI/CD.

## Technical Skills

- **Languages:** Java, Python, TypeScript, JavaScript, SQL
- **Backend:** Spring Boot, Spring Security, JPA/Hibernate, FastAPI, SQLAlchemy, REST/OpenAPI, JWT/RBAC, LangChain, Amazon Bedrock
- **Frontend:** React, Vite
- **Data & Messaging:** PostgreSQL, pgvector, Redis, Kafka
- **Cloud & DevOps:** AWS, Docker, Kubernetes, Terraform, GitHub Actions
- **Observability & Testing:** Prometheus, Grafana, OpenTelemetry, unit/integration testing
- **Concepts:** Data Structures & Algorithms, System Design, Microservices

## Experience

### Software Engineer (Contract) — VJ Creative Solutions LLC (Remote) · May 2026 – Present

Enterprise AI knowledge & workflow platform.

- Build backend microservices in Java (Spring Boot) and Python (FastAPI) integrating LLM-powered capabilities into enterprise applications via REST APIs.
- Implement Retrieval-Augmented Generation (RAG) pipelines over 10,000+ enterprise documents — chunking, embeddings, and semantic search with PostgreSQL/pgvector — with Amazon Bedrock for document summarization, contextual Q&A, and structured information extraction.
- Develop asynchronous document-processing workflows handling 500+ documents daily, with retries, error handling, and duplicate-processing prevention; in validation testing, extracted 200+ structured requirements across 15+ sample documents at under 45 seconds per document.
- Built automated LLM evaluation pipelines assessing response accuracy, contextual relevance, hallucinations, and retrieval quality.

### Back End Developer — JK Techno Hub, Noida, India · Jan 2020 – Jul 2023

- Built REST APIs in Java and Spring Boot with Spring Data JPA, Hibernate, and PostgreSQL; cut response times on key endpoints by over 75% (from ~800 ms to ~180 ms) by profiling slow queries and adding targeted composite PostgreSQL indexes.
- Secured services with JWT authentication and role-based access control using Spring Security; wrote unit and integration tests covering core API and security flows.
- Replaced a scheduled batch process with an event-driven pipeline using Apache Kafka and Redis caching, moving data updates to near real time; cut scheduled batch runtimes by ~70% (from ~40 min to ~12 min per run) by optimizing Kafka consumer batch sizing, connection pooling, and PostgreSQL bulk upserts.
- Containerized services with Docker, deployed to Kubernetes, and automated releases with GitHub Actions CI/CD.

## Featured Projects

### PR Review Agent — AI-Powered GitHub App for Automated Pull Request Reviews

[GitHub](https://github.com/vamshiearth/pr-review-agent) · [Live](https://vamshi-pr-review-agent.netlify.app)

*Java · Spring Boot · React · TypeScript · PostgreSQL/pgvector · Docker · GitHub Actions*

- Built an installable GitHub App that reviews live pull requests automatically: inline comments on exact diff lines, a PR summary with a 0–100 risk score, and suggested fixes, re-reviewing on each push with idempotent webhook processing.
- Designed the review engine with two modes behind an LLM adapter: AI reviews via Google Gemini, plus a deterministic rules mode driven by a per-repo .pr-agent.yaml custom rules file.
- Implemented GitHub App authentication (JWT and installation tokens), webhook signature verification, and a React/TypeScript dashboard with GitHub OAuth sign-in; 14 automated tests with GitHub Actions CI, deployed on Render and Netlify with PostgreSQL/pgvector on Neon.

### CloudPilot — Cloud-Native Multi-Tenant SaaS Platform

[GitHub](https://github.com/vamshiearth/CloudPilot) · [Live](https://cloudpilot-demo.netlify.app)

*Java · Spring Boot · React · PostgreSQL · Redis · Kafka · Kubernetes · AWS · Terraform*

- Developed a multi-tenant SaaS platform managing users, projects, tasks, subscriptions, and audit records, enforcing tenant isolation through JWT authentication and RBAC.
- Integrated Redis caching, rate limiting, and Kafka event processing; validated resilience across 6 failure scenarios spanning Redis, Kafka, audit services, PostgreSQL, backend APIs, and the frontend.
- Containerized and deployed with Docker/Kubernetes; provisioned AWS infrastructure with Terraform, with GitHub Actions CI/CD, Trivy scanning, and Prometheus/Grafana observability (Micrometer, OpenTelemetry).

## Education

**M.S. in Computer Science** — University of Massachusetts Boston, Boston, MA (Jan 2024 – Aug 2026)

## Contact

- **LinkedIn:** [linkedin.com/in/vamshi-kasarla](https://www.linkedin.com/in/vamshi-kasarla)
- **Portfolio:** [vamshikasarla.netlify.app](https://vamshikasarla.netlify.app)
- **GitHub:** [github.com/vamshiearth](https://github.com/vamshiearth)
