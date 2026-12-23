<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0b0e14,50:1a1408,100:e2a24a&text=Haider%20Ali&fontColor=e4e7ee&fontSize=52&fontAlignY=32&desc=Senior%20Backend%20%26%20AI%20Engineer&descColor=e2a24a&descAlignY=52&animation=fadeIn)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&pause=1200&color=E2A24A&center=true&vCenter=true&width=720&lines=Python+backend+systems+for+places+where+failure+is+expensive;Saudi+government+platforms+%C2%B7+regulated+enterprise;Multi-tenant+LLM+agents+with+audited+tool+calls;Distributed+services+%C2%B7+event-driven+architecture)](https://haiderali136a.github.io/)

[![Location](https://img.shields.io/badge/Riyadh,_Saudi_Arabia-0b0e14?style=for-the-badge&logo=googlemaps&logoColor=e2a24a)](https://haiderali136a.github.io/)
[![Experience](https://img.shields.io/badge/6+_years_in_production-0b0e14?style=for-the-badge&logo=python&logoColor=e2a24a)](https://haiderali136a.github.io/)
[![Open to](https://img.shields.io/badge/Open_to_Senior_Backend_·_Platform_·_GenAI_roles-e2a24a?style=for-the-badge&labelColor=0b0e14&logoColor=0b0e14)](mailto:haiderali136a@gmail.com)

[Portfolio](https://haiderali136a.github.io/) · [LinkedIn](https://linkedin.com/in/haider-ali-232215172) · [Email](mailto:haiderali136a@gmail.com) · [CV](https://haiderali136a.github.io/assets/Haider-Ali-CV.pdf)

</div>

## About me

I build Python backend systems for places where failure is expensive: a correspondence platform used by Saudi government entities, regulated enterprise workflows, and LLM agents that act on real business data.

Coming from government systems, I treat AI output the way I treat any other system action. Logged, permission-checked, and reviewable when something goes wrong.

Currently at **SITE (Saudi Information Technology Company)**, where I lead the backend architecture for a secure correspondence platform serving 5+ Saudi government entities, working directly with clients on changes: role-based access control across 4+ authorization tiers, SOC 2-aligned audit logging in the ELK stack, and asynchronous workflows with Celery and Redis.

## What I work with

```text
runtime    python · django · fastapi · flask
scale      celery · rabbitmq · redis · event-driven architecture · websockets
data       postgresql · mariadb · pandas · etl/elt pipelines · airflow
genai      rag · langgraph · langsmith · pgvector · faiss · embeddings & vector search
           tool & function calling · agent state · multi-tenancy · llm evaluation
infra      aws (lambda, ecs, sqs, s3, rds, sagemaker) · azure · docker · kubernetes
           argo cd · ci/cd
quality    pytest · sonarqube · soc 2-aligned controls · oauth2/jwt · code review
```

## Experience

| Period | Role | Company | Highlights |
|---|---|---|---|
| 2024 – now | Senior Software Engineer | **SITE** · Riyadh 🇸🇦 | Backend architecture for a secure correspondence platform serving 5+ government entities, RBAC across 4+ tiers, SOC 2-aligned audit logging, governed DMS, dashboard queries cut from about 25s to 3-4s |
| 2023 – 2024 | Senior Software Engineer | Arbisoft · Lahore | Extended the serverless quote orchestration for Insurify on AWS Lambda and SQS, with carriers queried concurrently and each quote streamed as it arrived, SOAP integrations under TDD |
| 2021 – 2023 | Software Engineer | Kavtech · Lahore | Multi-league sports data platform, ETL/ELT pipelines, EC2 to Lambda/ECS migration cutting infrastructure costs by about 70%, Kubernetes onboarding |
| 2020 – 2021 | Python Developer | Magnetar Solutions | Land and property platforms, Flask APIs, RabbitMQ on Azure |
| 2018 – 2020 | Junior Software Engineer | Ebiz Ltd. | Django e-commerce backends, Shopify, Stripe and PayPal integrations |

## Selected work

Most of my production work lives in private and government repositories, so the full story is on my portfolio, including an architecture deep-dive with the reasoning behind key decisions.

- **Multi-Tenant LLM Agent, E-commerce Operations.** RAG over product catalogs, FAQs and operational docs, with a LangGraph agent that rewrites and classifies each query, then routes it to knowledge retrieval or a business action. Tools for order tracking, discount code generation and product recommendations are constrained by structured inputs, application-level authorization and tenant permissions. Retrieval migrated from FAISS to pgvector for persistent, tenant-aware search. Every model call, tool call and retrieval result is traced in LangSmith so interactions can be audited and replayed. In a separate [open-source experiment](https://github.com/haiderali136a/store-assistant-lab) on the same answer flow, repeated runs showed structured checks passing answers that still added details the source never stated; the fix renders replies from verified fields.
- **AI CCTV Violation Detection, DP World.** Web services and AI inference deployed as separate Kubernetes workloads so GPU processing could not affect API availability, with RabbitMQ decoupling camera flows. YOLO-based PPE and zone-intrusion detection across 120+ cameras at 95%+ accuracy on evaluated footage.
- **HomeKnock Real Estate Platform.** Backend for Agent, Seller and Customer portals with role-based permissions and full listing, offer and transaction lifecycle management.

📐 **[See the architecture deep-dive →](https://haiderali136a.github.io/#case-study)**

<div align="center">

*Open to senior backend, platform, and GenAI engineering opportunities.*

![Footer](https://capsule-render.vercel.app/api?type=waving&height=100&color=0:0b0e14,50:1a1408,100:e2a24a&section=footer)

</div>

<!-- profile readme -->
