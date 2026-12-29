# Junseong Park

AI Governance · Agent Evaluation & Audit · Deterministic Verification

I build open-source audits and verification tools for AI systems: counterfactual fairness tests, approval-gated runtime guards, and hash-chained evidence receipts that anyone can verify offline.

- Junseong Park · Independent researcher · B.B.A., Korea University
- ORCID: [0009-0008-7572-9919](https://orcid.org/0009-0008-7572-9919)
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

### Standards & Open-Source Work (December 29, 2026)

- **W3C AI Agent Protocol Community Group** · [Participant](https://www.w3.org/groups/cg/agentprotocol/) under the Individual CLA (joined December 29, 2026); opened [issue #55](https://github.com/w3c-cg/ai-agent-protocol/issues/55): *Define per-operation approval binding and verifier checks for high-risk actions* (open)
- **W3C Persistent Human-AI Teams on the Web Community Group** · [Participant](https://www.w3.org/community/hai-teams/participants) (`Individual CLA commitment`, joined December 29, 2026); posted a [proposal to the group's public archive](https://lists.w3.org/Archives/Public/public-hai-teams/2026Dec/0007.html): *a publisher-side reliance record (`tcep.reliance-record/0.1`) linking a review receipt to the publication decision* (references TraceGuard commit `b43af95`)
- **UK AI Security Institute (control-arena)** · Opened [pull request #1065](https://github.com/UKGovernmentBEIS/control-arena/pull/1065): *fix(serde): give callables a stable identity so task names distinguish them* (open, unmerged)
- **OpenSSF AI/ML Security Working Group** · Submitted a [technical comment on issue #64](https://github.com/ossf/ai-ml-security/issues/64#issuecomment-8177367869) proposing five approval-lifecycle test cases for the shared action-gate set: first execution, replay, parameter substitution, expiry and withdrawal
- **OWASP GenAI Security Project** · Commented on [GDSI #175](https://github.com/GenAI-Security-Project/GenAI-Data-Security-Initiative/issues/175#issuecomment-8176600611) and [ACS #529](https://github.com/GenAI-Security-Project/agent-control-standard/issues/529#issuecomment-8176618479): offered an update to GDS02-T1-04 and requested a lead assignment for three concept pages. No pull request opened yet.

---

### Machine Learning Leaderboards (verified December 29, 2026)

- [**Challenge Data ENS × QRT #167**](https://challengedata.ens.fr/challenges/167): score 0.7554, rank #187 of 2,146 (top 8.7%)
- **Zindi Financial Stress**: score 0.7445, rank #24 of 279
- **MIT DrivenData #613**: score 0.4206, rank #33 of 946
- **ECMWF AI Weather Quest**: registered on the official leaderboard (tas +0.0490)

---

### Published Public Record

- [**Comment from Junseong Park on Policies on the Use of Generative Super Intelligence in Agency Adjudication**](https://www.acus.gov/document/comment-junseong-park-policies-use-generative-super-intelligence-agency-adjudication): Administrative Conference of the United States (ACUS), published December 28, 2026 ([project page](https://www.acus.gov/projects/policies-use-generative-super-intelligence-agency-adjudication))
- **UNFCCC Global Stocktake (GST2)**: submission listed on the official [submission portal](https://submissions.unfccc.int/?cfsid=1543) (cfsid 1543; three files: PDF, Word and CSV dataset; confirmed December 23, 2026)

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

**41 credentials (2026) · 17 organizations**: eight verified on December 29, 2026 are listed first; the 33 recorded through December 28 are on the [credentials page](https://junseongparkk.github.io/credentials.html).

- **Oxford Saïd × UNESCO** · AI and Digital Transformation in Government (CPD Certified; [certificate](https://certify.sbs.ox.ac.uk/f94c1eea-0fb7-4a38-95ca-124df5e40734), December 29, 2026)
- **UNU × Microsoft × LinkedIn** · Responsible AI in a Global Context (Professional Certificate; completed December 29, 2026)
- **CITI Program (MIT Affiliates)** · Data or Specimens Only Research (100%; Record ID 81603324; completed December 29, 2026; expires December 29, 2029; [verify](https://www.citiprogram.org/verify/?k5b4156bd-9a74-4a00-b24b-686deae25e09-81603324))
- **CITI Program (MIT Affiliates)** · Conflicts of Interest (100%; Record ID 81603325; completed December 29, 2026; expires December 29, 2030; [verify](https://www.citiprogram.org/verify/?k6918f9db-6b3d-4b18-bd8a-14cfaf2ac498-81603325))
- **ITU Academy** · Data governance basics (Digital badge, 25OS500263MUL-E-D; [credential](https://credentials.academy.itu.int/2e439a29-7ef7-445c-918b-79890221d9c0), December 29, 2026)
- **Microsoft Learn** · GitHub responsible AI (learning-path trophy; [achievement](https://learn.microsoft.com/api/achievements/share/en-us/parkjunseong-1646/WQZX6Q9N), December 29, 2026)
- **WTO e-Learning (2)** · Digital badges, December 29, 2026: What are the objectives of the WTO Trade Facilitation Agreement (TFA)? ([badge](https://www.learning.wto.org/badges/badge.php?hash=cd1c27b59061c134d72a9863534ac54ab21f09fc)); Customs Valuation: What is it all about? ([badge](https://www.learning.wto.org/badges/badge.php?hash=669f27c10e979182ce0102fda30b1ea5808a2301))

Recorded through December 28, 2026 (33 credentials · 13 organizations):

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
