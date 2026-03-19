<h1 align="center">
  OnlyAllow.ai
</h1>

<h3 align="center">The firewall that proves an AI is competent before it touches your infrastructure</h3>

<p align="center">
  <a href="https://onlyallow.ai"><img src="https://img.shields.io/badge/Website-onlyallow.ai-blue?style=flat-square" alt="Website"></a>
  <a href="#license"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/Status-Production-brightgreen?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/Tests-141%20TDD-purple?style=flat-square" alt="Tests">
  <img src="https://img.shields.io/badge/Encryption-AES--256--GCM-red?style=flat-square" alt="Encryption">
</p>

---

## What is OnlyAllow.ai?

Traditional firewalls filter packets. IAM systems verify identity. **Neither verifies whether an AI agent actually understands the system it's about to access.** An AI with valid credentials but zero system knowledge is indistinguishable from a compromised agent — until it breaks something.

OnlyAllow.ai sits between your IAM layer and production infrastructure. Before any AI agent gets access, it must solve a **riddle** — a dynamically generated knowledge test built from real data about the exact system it wants to access. An outsider AI has zero clues and can't even begin.

**Knowledge is the firewall.**

## How It Works

| Step | Name | What Happens |
|------|------|-------------|
| 1 | **Accountability** | Human onboards AI with system knowledge (Module 1) OR AI Brain auto-scans systems (Module 2) |
| 2 | **Lock Data** | AES-256-GCM encryption before data leaves the device |
| 3 | **Speed Pass** | Cached certificate skips riddle in <1 sec for proven AI |
| 4 | **Riddle** | AI solves a challenge built from real system data |
| 5 | **Score** | 100% correct = temporary key. Anything less = denied |

## Architecture — 4 Pillars

| Pillar | Name | Purpose |
|--------|------|---------|
| 0 | **Platform Foundation** | AES-256-GCM transport encryption, auto-formatting |
| 1 | **Gate Layer** | Authentication + riddle challenge + tokens + capability certificates |
| 2 | **Riddle Matrix** | Self-hardening competency tests — evolutionary engine that gets smarter over time |
| 3 | **Enclaves** | Ephemeral sandboxed execution environments with optional auto-wipe |

## Two Firewall Modules

| Module | Name | How It Works |
|--------|------|-------------|
| 1 | **Human-Led Firewall** | Human onboards AI with system knowledge → knowledge becomes riddle clues |
| 2 | **AI Brain Firewall** | AI Brain scans systems automatically, builds optimal riddles — no human needed |

### Optional: Safe Room

For maximum-security environments — a locked sandbox with no internet access, no file saving, and automatic destruction after execution. Complete containment.

## Project Structure

```
onlyallowai/
├── core/                   # Domain models, config, exceptions
├── platform_layer/         # Pillar 0: Transport & Normalisation
├── gate_layer/            # Pillar 1: API Gateway, Auth & Middleware
├── riddle_matrix/         # Pillar 2: Self-Hardening Riddle Engine
├── enclaves/              # Pillar 3: Sandboxed Execution
├── api/                   # FastAPI REST API + Proxy
├── frontend/              # Interactive Demo
├── tests/                 # 141 TDD tests
├── k8s/                   # Kubernetes manifests
├── docker-compose.yml     # Dev environment
└── Dockerfile             # Production image
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | FastAPI (Python) |
| Encryption | AES-256-GCM |
| Database | PostgreSQL + SQLAlchemy Async |
| Deployment | Docker + Kubernetes |
| Tests | 141 TDD tests, 100% core coverage |
| Frontend | Interactive single-page demo |

## Use Cases

1. **Securing LLM API access** — Prove competency before ChatGPT accesses your database
2. **Internal tool protection** — Gate access to sensitive admin operations
3. **Multi-tenant SaaS** — Verify each client's AI knows about their specific infrastructure
4. **Compliance** — Complete audit trail of who accessed what, when, and what they knew

## Who Is This For?

- **DevOps/SecOps teams** gating AI access to production infrastructure
- **SaaS platforms** that need to verify client AI agents before granting API access
- **Enterprises** requiring SOC 2 / ISO 27001 compliant AI access controls
- **Any organization** where AI agents touch sensitive data or critical systems

## What Makes It Different

No other product tests AI competency as a security gate. IAM verifies **identity**. OnlyAllow.ai verifies **intelligence**. That's a fundamentally different — and necessary — security layer.

## Getting Started

Visit [onlyallow.ai](https://onlyallow.ai) to explore the platform and try the interactive demo.

## About

Built by [F² AI](https://fsquared.ai) in South Africa. Deployed globally on Google Cloud Platform.

## License

MIT
