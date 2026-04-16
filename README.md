# 🚀 Black Opps - Platform Engineer

**Platform Engineer | Microservices Architecture | Multi-Cloud Certified (OCI, AWS) | FastAPI | Docker**  
📍 Nairobi, Kenya | 🌍 Available for Remote Platform/Backend Roles

![Python](https://img.shields.io/badge/Python-3.12-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.128.0-green)
![Docker](https://img.shields.io/badge/Docker-Ready-blue)
![Microservices](https://img.shields.io/badge/Microservices-11_Service_Mesh-purple)
![OCI](https://img.shields.io/badge/OCI-4x_Certified-red)
![AWS](https://img.shields.io/badge/AWS-5x_Badges-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📋 About Me

I'm a **Platform Engineer** based in Nairobi, Kenya, specializing in **microservices architecture, API gateways, and fintech analytics platforms**. I hold **4 Oracle Cloud certifications**, **5 AWS badges**, and have built an **11-microservice SaaS analytics platform** from the ground up.

🔗 **Live Portfolio:** [https://black-opps.github.io](https://black-opps.github.io)  
📖 **Platform Documentation:** [https://black-opps.github.io/mpesa-docs/](https://black-opps.github.io/mpesa-docs/)

---

## 🏗️ Platform Architecture

### Current Platform: 11-Microservice Analytics SaaS

\`\`\`
┌─────────────────────────────────────────────────────────────┐
│ React Dashboard (3000) │
└─────────────────────────────┬───────────────────────────────┘
│
┌─────────────────────────────▼───────────────────────────────┐
│ API Gateway (9000) │
│ JWT Validation · Rate Limiting · Circuit Breakers │
└─────────────────────────────┬───────────────────────────────┘
│
┌─────────────────────┼─────────────────────┐
│ │ │
┌───────▼────────┐ ┌───────▼────────┐ ┌───────▼────────┐
│ Auth Service │ │Analytics Service│ │ Tenant Service │
│ (8001) │ │ (8000) │ │ (8002) │
└────────────────┘ └────────────────┘ └────────────────┘
│
┌───────────────┼───────────────┐
│ │ │
┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼─────┐
│ Parser │ │Categorizer│ │ Cashflow │
│ (8004) │ │ (8009) │ │ (8005) │
└───────────┘ └───────────┘ └───────────┘
\`\`\`

---

**11-Microservice SaaS Architecture** with gateway orchestration and tenant isolation.

---

## 🏆 Cloud Certifications & Badges

### Oracle Cloud Infrastructure (OCI) - 2025/2027

| Certification                         | Issued   | Expires  |
| ------------------------------------- | -------- | -------- |
| OCI Generative AI Professional        | Oct 2025 | Oct 2027 |
| OCI Multicloud Architect Professional | Oct 2025 | Oct 2027 |
| OCI Data Science Professional         | Oct 2025 | Oct 2027 |
| OCI AI Foundations Associate          | Sep 2025 | Sep 2027 |

### Amazon Web Services (AWS) - 2025/2026

| Certification/Badge                                        | Issued   | Expires  |
| ---------------------------------------------------------- | -------- | -------- |
| **AWS Solutions Architect** (Fundamentals of Architecting) | Mar 2026 | Mar 2036 |
| AWS Educate Introduction to Cloud 101                      | Dec 2025 | -        |
| AWS Educate Machine Learning Foundations                   | Nov 2025 | -        |
| AWS Educate Introduction to Generative AI                  | Nov 2025 | -        |

### Cisco - 2026/2036

| Certification       | Issued   | Expires  |
| ------------------- | -------- | -------- |
| Python Essentials 1 | Jan 2026 | Jan 2036 |

**Total:** 4 OCI Certifications · 5 AWS Badges · 1 Cisco Certification

---

## ✅ COMPLETED PROJECTS (LIVE ON GITHUB)

### 📊 [M-PESA Analytics Platform](https://github.com/Black-opps/mpesa-analytics-api)

**Production-scale 11-microservice SaaS analytics platform with API Gateway.**

`FastAPI` • `React` • `API Gateway` • `Docker` • `JWT` • `PostgreSQL`

**Features:**

- API Gateway with JWT edge validation, rate limiting, circuit breakers
- Multi-tenant analytics service with tenant isolation
- Statement ingestion and parsing pipeline
- ML-assisted transaction categorization
- Cashflow forecasting and intelligence

### 💰 [Cashflow Analyzer](https://github.com/Black-opps/cashflow-analyzer)

**Python CLI tool for analyzing cashflow patterns and generating financial reports.**

`Python` • `Pandas` • `CLI` • `CSV`

### 📄 [Python Document Intelligence](https://github.com/Black-opps/python-document-intelligence)

**Document processing pipeline with intelligent data extraction capabilities.**

`Python` • `PDF Parsing` • `Logging` • `Pipeline Architecture`

### 🏷️ [Transaction Categorizer](https://github.com/Black-opps/transaction-categorizer)

**Rule-based transaction categorization engine for financial data.**

`Python` • `Rule Engine` • `Pattern Matching`

---

## 📊 GitHub Statistics

![Black Opps's GitHub stats](https://github-readme-stats.vercel.app/api?username=Black-opps&show_icons=true&theme=dark&bg_color=0d1117&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Black-opps&layout=compact&theme=dark&bg_color=0d1117&hide_border=true)

---

## ⚡ API Gateway Features

| Feature                    | Description                                        |
| -------------------------- | -------------------------------------------------- |
| 🔐 JWT Edge Validation     | Zero-trust authentication at gateway boundary      |
| 🔄 Circuit Breaker Pattern | CLOSED → OPEN → HALF-OPEN state management         |
| 📊 Rate Limiting           | Per-tenant rate limiting with memory-safe eviction |
| 🔍 Distributed Tracing     | Correlation IDs across all 11 services             |
| 🏢 Tenant Telemetry        | Per-tenant traffic distribution metrics            |
| ⏱️ Timeout Propagation     | X-Timeout-Remaining header propagation             |
| 🧭 Service Discovery       | Abstraction layer for service location             |
| 📈 Prometheus Metrics      | P95 latency, circuit states, request rates         |

---

## 🛠️ Technical Skills

| Category            | Technologies                                                     |
| ------------------- | ---------------------------------------------------------------- |
| **Architecture**    | Microservices, API Gateway, Circuit Breakers, CQRS, Event-Driven |
| **Languages**       | Python 3.12, TypeScript, SQL, PowerShell                         |
| **Frameworks**      | FastAPI, React, SQLAlchemy, Alembic                              |
| **Container**       | Docker (build, run, volumes, compose, multi-stage)               |
| **Orchestration**   | Kubernetes (in progress), Docker Compose                         |
| **Databases**       | SQLite, PostgreSQL, Redis                                        |
| **Auth**            | JWT, Passlib, bcrypt, OAuth2                                     |
| **Testing**         | Pytest, Async testing, Unit tests                                |
| **Data**            | Pandas, CSV parsing, JSON                                        |
| **Version Control** | Git, GitHub, GitHub Actions                                      |
| **Cloud - OCI**     | Generative AI, Data Science, Multicloud Architecture             |
| **Cloud - AWS**     | Solutions Architect, Cloud 101, ML Foundations, Generative AI    |
| **Monitoring**      | Prometheus, Structured logging                                   |

---

## 🎯 Current Focus

**April 2026: Platform Engineering Deep Dive**

| Skill                   | Goal                                                      |
| ----------------------- | --------------------------------------------------------- |
| 🐧 Linux Administration | Command line mastery, shell scripting, process management |
| 🐍 Advanced Python      | Async/await, design patterns, performance optimization    |
| 🐳 Docker Deep Dive     | Multi-stage builds, orchestration, best practices         |
| ☸️ Kubernetes           | Pods, services, ingress, Helm charts                      |

**Coming Q2-Q3 2026:**

- ✅ Complete React dashboard for M-PESA Analytics Platform
- First OCI Generative AI project (applying my certification!)
- Multi-cloud comparison tool (OCI + AWS)
- Real-time WebSocket updates for dashboard

---

## 🌍 Remote Work Ready

| Factor                 | Details                                         |
| ---------------------- | ----------------------------------------------- |
| **Location**           | Nairobi, Kenya (EAT, UTC+3)                     |
| **Time Zone Overlap**  | 8 AM - 5 PM EAT = 6 AM - 3 PM Europe (Perfect!) |
| **Work Authorization** | Remote Contractor (No visa needed)              |
| **Payment**            | Wise, PayPal, Payoneer, Deel                    |
| **Availability**       | Immediate (2 weeks notice if currently engaged) |
| **Communication**      | Slack, Teams, Discord, Zoom                     |

---

## 📫 Connect With Me

- **Portfolio:** [https://black-opps.github.io](https://black-opps.github.io)
- **Platform Docs:** [https://black-opps.github.io/mpesa-docs/](https://black-opps.github.io/mpesa-docs/)
- **GitHub:** [https://github.com/Black-opps](https://github.com/Black-opps)
- **LinkedIn:** [https://www.linkedin.com/in/jonathan-wambugu-a7b92991/](https://www.linkedin.com/in/jonathan-wambugu-a7b92991/)
- **Email:** jonahmucheru@gmail.com

---

## 📝 License

This portfolio is open source under the MIT License.

---

_"4x Oracle Certified · 5x AWS Badges · Building production microservices from Kenya"_

![Profile Views](https://komarev.com/ghpvc/?username=Black-opps&color=00ff00&style=flat)
