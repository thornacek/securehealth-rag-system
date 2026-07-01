# SecureHealth RAG System (Final Project)

_Part of Thomas Hornacek's AI & Analytics portfolio. Skill definitions are grounded in certificate coursework and worked examples._

**One line:** Capstone privacy-preserving healthcare RAG assistant with PII protection, role-based access, attack defense, MCP integration, and HIPAA-compliant audit logging.

## Objective
Build a comprehensive, security-first RAG system for a healthcare setting that protects patient privacy (HIPAA), serves different clinical roles, defends against LLM attacks, and provides a full audit trail — delivered as an interactive app.

## Data
- Healthcare knowledge base documents (course-provided); PII/PHI handled via detection + anonymization. `[verify]` exact corpus files not enumerated in the notebook narrative.

## Approach
Ten integrated phases building an end-to-end secure RAG stack (LLM: `gpt-4o-mini`):
- Privacy-first design: PII detection, anonymization, and encryption at each layer.
- Role-Based Access Control (RBAC) with granular permissions for three roles: nurse, doctor, admin.
- Scope-based, two-stage query processing (knowledge base → general knowledge).
- Security validation: multi-layer defense against prompt injection, jailbreaks, and data leakage.
- Model Context Protocol (MCP) integration for controlled resource access with permission boundaries.
- Interactive Gradio UI with real-time security visualization.
- HIPAA-compliant audit logging and compliance reporting; API keys via environment variables (never hardcoded).

## Results
- A working, production-shaped secure RAG assistant demonstrating privacy, RBAC, attack prevention, MCP control, and audit logging. `[verify]` No quantitative eval metrics reported in the learner notebook (project is build/design-graded across 10 phases).

## Business read
Directly targets the HIPAA risk that makes healthcare AI hard to deploy (violations cited at $50K–$1.5M per incident): a system that can actually be trusted with PHI because privacy, access control, and auditability are built in rather than bolted on.

---

## Skills demonstrated (grounded)

- **Retrieval-Augmented Generation (RAG)** — Grounding an LLM's answers in retrieved documents — chunk and embed a corpus into a vector store, retrieve the most relevant chunks for a query, and generate an answer conditioned on them.
- **Responsible AI** — Designing AI systems for accountability, fairness, transparency, safety, privacy, and security — including bias mitigation, PII protection, moderation, and audit logging.
- **Model Context Protocol (MCP)** — A protocol for giving an LLM controlled, permission-bounded access to external resources/tools — a standardized, auditable way to connect models to data and actions.
- **Prompt Injection & LLM Security** — The attack/defense surface of LLM apps — prompt injection, jailbreaks, data leakage, toxic input/output — and mitigations (input/output sanitization, system-message hardening, moderation).

---

## Repository contents
- `notebook/` — the original project notebook and data: `SecureHealth_RAG_System_(Final_Project)_Learner_Notebook_2026_Feb.ipynb`
- `outputs/` — **add your real run outputs here** (figures, metrics, sample results, exported HTML).

## How to run
1. Open the notebook in Google Colab or Jupyter.
2. Provide required API keys via environment variables / secrets (never hardcode).
3. Run cells top to bottom; save outputs into `outputs/`.

> Note: API keys and any PII have been removed from the source. Replace placeholders before running.
