<div align="center">
  <h1>Manbir Singh Sidhu</h1>
  <p><strong>DevOps, Infrastructure & Applied AI Engineer</strong><br /><em>Designing resilient cloud infrastructure, deterministic AI pipelines, and full-stack operational systems.</em></p>
  <table>
    <tr>
      <td align="center"><a href="https://www.linkedin.com/in/manbir-singh-sidhu/"><img src="https://img.shields.io/badge/LinkedIn-Manbir%20Singh%20Sidhu-0A66C2?style=flat-square" alt="LinkedIn" /></a></td>
      <td align="center"><img src="https://img.shields.io/badge/Location-Surrey%20%2F%20Vancouver%2C%20BC-1f2937?style=flat-square" alt="Location" /></td>
      <td align="center"><img src="https://img.shields.io/badge/UFV-B.CIS%20%28Networking%29%20%2726-006341?style=flat-square" alt="UFV BCIS" /></td>
    </tr>
  </table>
</div>

## About Me

I’m a **Computer Information Systems** graduate (Networking Concentration, **University of the Fraser Valley**, Dec 2026) based in British Columbia, focused on building reliable, scalable systems that combine **cloud infrastructure, enterprise networking, and intelligent automation**.

My work sits at the intersection of **DevOps, backend engineering, and applied machine learning**—from self-hosting observable Kubernetes platforms to engineering computer vision pipelines and human-in-the-loop AI workflows. I’m especially interested in moving AI beyond isolated notebooks into **auditable, production-grade systems** backed by deterministic guardrails.

## Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **DevOps & Cloud** | <img src="./assets/devops-cloud.png" alt="Kubernetes, Docker, GitLab CI/CD, GitHub Actions, NGINX, Prometheus, Grafana, EFK Stack, Azure" height="42" /> |
| **Systems & Networking** | <img src="./assets/systems-networking.png" alt="Linux, Cisco CCNP (ENCOR), SSL/TLS & PKI, Self-Hosting & RBAC" height="46" /> |
| **Applied AI & ML** | <img src="./assets/applied-ai-ml.png" alt="PyTorch, YOLOv8, OpenCV, OpenVINO, Gemini API, Retell + Twilio SIP" height="42" /> |
| **Backend & Full-Stack** | <img src="./assets/backend-fullstack.png" alt="Python, TypeScript, Java, Spring Boot, FastAPI, Next.js, React, Node.js, PostgreSQL, Prisma" height="36" /> |

## Featured Projects

### 1. [Self-Hosted GitLab CI/CD & Observability Platform](https://github.com/SidhuManbirSingh/Gitlab-CI-CD-Infrastructure) — `Kubernetes` `Docker` `NGINX Ingress` `Cert-Manager` `Prometheus & Grafana` `EFK`
- Architected a self-hosted **GitLab CE**, internal `ClusterIP` **PostgreSQL 16**, and **GitLab Runner** stack progressing from hardened Docker Compose (`/run/secrets/`, log rotation) to a multi-PVC Kubernetes deployment.
- Migrated cluster exposure from NodePort to **NGINX Ingress + Cert-Manager** for automated HTTPS, with startup/liveness/readiness probes, **Prometheus + Grafana** metrics scraping, and centralized **EFK** logging.

### 2. [Cotton Vision — Real-Time UAV Weed Detection Pipeline](https://github.com/SidhuManbirSingh/Cotton-Weed-Prediction-Model) — `YOLOv8n` `PyTorch` `OpenVINO` `OpenCV` `Flask` `React` `Docker` · [**Watch Demo ↗**](https://www.youtube.com/watch?v=la-q3xFH8cA)
- Built an end-to-end precision-agriculture computer vision platform analyzing low-altitude drone imagery and video to localize invasive weeds and reduce blanket herbicide spraying.
- Achieved **84.9% overall mAP@50** (**93.8%** on primary cotton rows) at **147 FPS** (**0.8 ms** inference latency on Tesla T4), served via a containerized web interface outputting YOLO-ready annotations.

### 3. [Hybrid DMN + Gemini Decisions Fraud Detection Engine](https://github.com/SidhuManbirSingh/Fraud-Detection-Decision-Model) — `Python` `Gemini Decisions API` `DMN` `Pydantic v2`
- Engineered a 4-stage fraud classification pipeline across **~300K e-commerce transactions** with strict causal feature baselines and data-leakage quarantine.
- Combined a declarative First-Hit **DMN decision table** (resolving **59%** of routine/card-testing traffic locally at zero API cost) with `gemini-decision-1` for calibrated `P(fraud)` probabilities, rubric severity scores, and structured risk drivers with zero output-token overhead.

### 4. [Human-in-the-Loop Voice AI Shift Dispatch Console](https://github.com/SidhuManbirSingh/Automated-Dispatch) — `TypeScript` `Fastify` `Retell AI` `Twilio SIP` `Prisma` `MySQL` `MS Graph`
- Built an autonomous outbound scheduling console operating across a 5-line Toll-Free PSTN pool with carrier leaky-bucket pacing (1 CPS) and answering-machine detection.
- Enforced a strict zero-commit AI boundary: shift confirmations route to **Microsoft Teams Adaptive Cards** for one-click human dispatcher approval before issuing Outlook `.ics` calendar invites via Microsoft Graph.

### 5. [EverGrace — Accessible Multi-User Training & Admin Platform](https://github.com/SidhuManbirSingh/evergrace-app) — `Next.js` `TypeScript` `Tailwind` `Radix UI` `Prisma` `PostgreSQL` `Playwright`
- Developed a server-first Next.js platform pairing an accessible senior-friendly member portal (root text scaling, high-contrast overrides, read-aloud headings, reduced motion) with an 18-route operational admin console.
- Implemented SHA-256 hashed magic-link sessions, Dockerized Postgres deployment, and **49 unit tests + 29 Playwright E2E specs**.

### 6. [Deterministic AI Resume Tailoring System](https://github.com/SidhuManbirSingh/AI-Resume-Builder) — `Python` `FastAPI` `Multi-LLM` `Pydantic` `Docker`
- Built a local-first tailoring application around an *Invariable Baseline, Targeted Modification* pipeline—validating structured LLM JSON against strict factual guardrails (immutable employers, titles, dates, and credentials) before compiling deterministic, ATS-ready PDFs in pure Python.

## Additional Engineering & Data Tools

| Repository | Stack | Summary |
| :--- | :--- | :--- |
| [**canadian-ai-exposure**](https://github.com/SidhuManbirSingh/canadian-ai-exposure) | `JavaScript` `Python` `Gemini API` | Interactive NOC 2021 & Statistics Canada workforce treemap dashboard + ETL pipeline scoring AI automation exposure across 500+ Canadian occupations. |
| [**linkedin-auto-poster**](https://github.com/SidhuManbirSingh/linkedin-auto-poster) | `Python` `GitHub Actions` `REST API` | Zero-dependency scheduled publishing workflow driving the official LinkedIn Posts API via GitHub Actions cron and stateful CSV indexing. |
| [**Stock_Market**](https://github.com/SidhuManbirSingh/Stock_Market) | `Python` `Pandas` `NumPy` `yfinance` | Multi-source historical equity, dividend, and balance-sheet standardization pipeline alongside hybrid LSTM-GRU time-series forecasting experiments. |

## Currently Focused On

- Advancing enterprise routing, switching, and network automation toward **Cisco CCNP Enterprise (ENCOR 350-401)**
- Hardening production Kubernetes deployments with automated TLS, metrics scraping, and centralized log pipelines
- Designing **deterministic-first AI systems** that pair foundation models with rule engines, schema validators, and human-in-the-loop controls
- Backend systems engineering across **Java (Spring Boot)**, **Python (FastAPI)**, and **TypeScript (Next.js / Node.js)**

---

<p align="center">
  <a href="https://www.linkedin.com/in/manbir-singh-sidhu/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp; Surrey / Greater Vancouver, BC, Canada &nbsp;·&nbsp; B.CIS (Networking), University of the Fraser Valley (Dec 2026)
</p>
