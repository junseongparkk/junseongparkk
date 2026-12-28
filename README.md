# Junseong Park

AI Governance · Agent Evaluation & Audit · Deterministic Verification

I build open-source audits and verification tools for AI systems: counterfactual fairness tests, approval-gated runtime guards, and hash-chained evidence receipts that anyone can verify offline.

- Junseong Park · Independent researcher · B.B.A., Korea University
- Research archive & portfolio: [junseongparkk.github.io](https://junseongparkk.github.io)

---

### Focus Areas

**1. Working Paper**
- [**Working Paper No. 01**](https://doi.org/10.5281/zenodo.25685331): *Operationalizing AI Accountability and Digital Inclusion in Public-Sector Adoption* (v2.0, 31 pages, 31 sources). Compares five international instruments and four national or supranational models, and sets out the **PAIR Framework** (Profile, Assess, Institutionalize, Review), a 12-item checklist for public-sector AI accountability and inclusion ([HTML](https://junseongparkk.github.io/papers/wp-01.html))

**2. Fairness Audit**
- [**TwinProof**](https://github.com/junseongparkk/twinproof): Counterfactual twin tests and an accessible Decision Receipt for telco credit and retention AI, with a fail-closed release gate (288 tests; 1,600 synthetic twin pairs across two use cases)

**3. Runtime Guards, Agent Evaluation & Claim Verification**
- [**TraceGuard**](https://github.com/junseongparkk/traceguard): Approval-gated runtime guard for a tool-calling operations agent, traced with Sentry Agent Tracing, with a SHA-256 hash-chained decision ledger (269 tests; 99.7% line coverage)
- [**CiteSeal**](https://github.com/junseongparkk/citeseal): Claim-level verification for research answers with deterministic rules, a configured faithfulness and grounding guard, and a hash-chained evidence receipt (131 tests; 106 claims scored on the Future AGI Cloud Turing guard, 0 fallbacks)
- [**Backcheck**](https://github.com/junseongparkk/backcheck): Matches a claim against the exact line of a source page and seals a SHA-256 hash-chained receipt that verifies in the browser. The live deployment runs pasted claims with the microphone disabled ([live](https://glad-grasshopper-814.convex.site); 205 tests)

**4. Approval-Gated & Audit-Ready Ledgers**
- [**Ho-Ho-Hold**](https://junseongparkk.github.io/ho-ho-hold/): Box inbox agent for Fly.io Sprites that holds every rename and move for one-time human approval, quarantines untrusted files, and writes each decision to a hash-chained Nice List receipt (453 tests; [source](https://github.com/junseongparkk/ho-ho-hold))
- [**Program Ledger**](https://junseongparkk.github.io/program-ledger/): Read-only changelog for a Hevy training routine with SHA-256 snapshots, deterministic diffs, and before and after evidence. The live site is a static preview with no account connection (234 tests and 103 headless UI checks; [source](https://github.com/junseongparkk/program-ledger))

---

### Published Public Comment

- [**Comment from Junseong Park on Policies on the Use of Generative Super Intelligence in Agency Adjudication**](https://www.acus.gov/document/comment-junseong-park-policies-use-generative-super-intelligence-agency-adjudication): Administrative Conference of the United States (ACUS), published December 28, 2026 ([project page](https://www.acus.gov/projects/policies-use-generative-super-intelligence-agency-adjudication))

---

### Earlier Repositories

- [**k-election-k-verification**](https://github.com/junseongparkk/k-election-k-verification): Recomputing, reconciling, and auditing 18th-19th presidential election ballot-sorter archives
- [**decisive-lite-prototype**](https://github.com/junseongparkk/decisive-lite-prototype): Matched-pair evaluation prototype with deterministic traces and verifier-computed labels
- [**shipwright**](https://github.com/junseongparkk/shipwright): Deterministic release readiness gate for Jira (Atlassian Forge + Rovo MCP)
- [**aletheia**](https://github.com/junseongparkk/aletheia): Evidence-ledgered empirical-finance research kernel *(offline synthetic dry-run prototype)*
- [**hwangup-geudaero**](https://github.com/junseongparkk/hwangup-geudaero): Live static web app comparing tax-refund fee gaps across free and commercial services ([live site](https://junseongparkk.github.io/hwangup-geudaero/))
- [**metaculus-minibench-bot**](https://github.com/junseongparkk/metaculus-minibench-bot): Zero-cost forecasting bot with ensemble aggregation and deterministic guardrails (Python standard library)
- [**signcounter**](https://github.com/junseongparkk/signcounter): Two-way ASL-English counter kiosk prototype for clinic communication

---

### Credentials

**English**: [EF SET English Certificate](https://cert.efset.org/STu3hE) · C2 Proficient

**33 core international credentials (2026) · 13 organizations**: [full record](https://junseongparkk.github.io/credentials.html)

- **Linux Foundation** · LFS120: Conversational AI: Ensuring Compliance and Mitigating Risks (Credly badge)
- **OpenAI Academy** · Build With AI: OpenAI API Pathway Completion (5/5: Evaluate · Agentic · RAG · Scope · Optimize)
- **Anthropic Claude Academy (2)** · AI Fluency: Framework and Foundations; Introduction to evals
- **LangChain Academy (4)** · Introduction to LangGraph in Python; Quickstart: LangSmith Essentials; Improving Agents With Evals; Introduction to Agent Observability & Evaluations
- **Google Skills (Google Cloud) (3)** · Govern AI for Safety, Compliance, and Cost; Responsible AI: Applying AI Principles; Responsible AI for Developers: Fairness & Bias
- **Hugging Face** · AI Agents Course Unit 1: Fundamentals of Agents
- **United Nations System Staff College (UNSSC) (3)** · Applying Integrated Policy Approaches to Accelerate the 2030 Agenda; The Nelson Mandela Online Learning Path for Social Change; Systems Change x Behavioural Science for Climate Action (with UNFCCC)
- **Asian Development Bank Institute (ADBI)** · Digital Public Infrastructure (DPI): Foundations, Applications, and Future Pathways
- **United Nations Office on Drugs and Crime (UNODC)** · Introduction into Trade-based Money Laundering
- **ITU Academy (10), World Bank Group (4), World Trade Organization (1), OECD Academy (1)** · digital badges and certificates of completion listed in the full record

---

### Principles
- **Fail closed**: when evidence is missing or a threshold is crossed, the gate withholds approval rather than guessing.
- **Reproducible by default**: every metric and verification check is scripted and re-runnable offline.
- **Honest scope labeling**: prototypes, static previews, and synthetic benchmarks are explicitly marked.
- **Zero fluff**: clean data pipelines over black-box claims.
