# Agentic PropTech Lab — 0-to-1 Product Prototypes

**Live Interactive Demo:** [Launch the Agentic PropTech Lab](https://devagnanamj.github.io/agentic-proptech-lab/)

> **Product Thesis:** Real estate and property financing run on fragmented data and manual coordination. Bolting a chatbot onto legacy search filters does not solve the problem. True agentic-first products treat **autonomous agents as the core unit of execution**—sourcing, auditing, pricing, and drafting contracts—while keeping **humans in control** at high-stakes financial and legal commitment gates.

---

## Interactive Workflow Simulators

### 1. Autonomous Deal Closer (`index.html`)
An end-to-end multi-agent closing pipeline designed for GCC real estate transactions (**Dubai** & **Riyadh**):
* **Outcomes Over Interfaces:** A buyer sets a verified mandate once; specialized agents execute inventory filtering, DLD/REGA title checks, and 90-day comparable pricing autonomously.
* **Human-in-the-Loop by Design:** Execution automatically pauses at a binding financial commitment gate, surfacing the pricing gap and letting the human principal approve or counter-offer before drafting the MOU/SPA.
* **Compounding Data Moat:** Every human pricing override writes back into the negotiation policy graph so future offers improve with every transaction.

### 2. Zero-Trust Property & KYC Verifier (`kyc-verifier.html`)
An intelligent document-processing and regulatory guardrail simulator built for high-trust property and fintech workflows:
* **Grounded Entity Extraction:** Extracts structured fields from title deeds (DLD / REGA), identity documents, and bank Source-of-Funds letters with provenance confidence scores.
* **Deterministic Compliance Guardrails:** Evaluates hard regulatory rules (`TITLE_CLEAR`, `KYC_FRESHNESS`, `AML_SOF_MATCH`) and blocks autonomous escrow execution when active mortgage liens or expired IDs are detected.
* **Immutable Audit Ledger:** Generates a cryptographic hash and step-by-step decision trace for regulatory and compliance readiness.

---

## Architecture & Design Principles

```text
[Buyer Mandate / Document Packet]
               │
               ▼
   ┌───────────────────────┐
   │  Orchestrator Agent   │ ──► Enforces Policy & Authority Boundaries
   └───────────┬───────────┘
               │
     ┌─────────┼─────────┐
     ▼         ▼         ▼
[Listings] [Registry] [Escrow]   (Model Context Protocol / MCP Tool Layer)
  Graph     & KYC     Composer
     │         │         │
     └─────────┼─────────┘
               ▼
   ┌───────────────────────┐
   │  Human-in-the-Loop    │ ──► High-Stakes Capital & Legal Sign-Off
   │    Decision Gate      │
   └───────────┬───────────┘
               │
               ▼
   ┌───────────────────────┐
   │  Policy Learning Loop │ ──► Captures Human Overrides into Golden Evals
   └───────────────────────┘
```

1. **Zero-Friction Browser Execution:** Built as self-contained HTML5/Tailwind/JavaScript state machines so stakeholders can test end-to-end agent transitions and MCP tool traces instantly without API keys or environment setup.
2. **Safety Before Autonomy:** Financial commitments and encumbered legal transfers never auto-execute without explicit human or compliance sign-off.

---

## Repository Structure

* `index.html` — Simulation 1: **Autonomous Deal Closer** (Dubai Marina & Riyadh Al Malqa mandates)
* `kyc-verifier.html` — Simulation 2: **Zero-Trust Property & KYC Verifier** (Clean vs. High-Risk document packets)
* `README.md` — Product thesis, architecture overview, and prototype guide

---
## Copyright & Clean-Room Notice
© 2026 Devagnanam Jayaseelan. All rights reserved. This prototype, product workflow design, and simulation code are original conceptual works created independently for product demonstration and evaluation purposes only.


