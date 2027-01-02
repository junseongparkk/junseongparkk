# Junseong Park

AI governance, agent evaluation and audit

I build open-source verification tools for AI systems: approval-gated runtime guards, claim checks against source text, and evidence receipts that verify offline.

- Junseong Park · Independent researcher · B.B.A., Korea University
- ORCID: [0009-0008-7572-9919](https://orcid.org/0009-0008-7572-9919)
- Research archive: [junseongparkk.github.io](https://junseongparkk.github.io)

---

### Selected Work

- [**TraceGuard**](https://github.com/junseongparkk/traceguard) (v0.2.1, [release](https://github.com/junseongparkk/traceguard/releases/tag/v0.2.1)): approval-gated runtime guard for a tool-calling agent. Holds consequential actions for one-time human approval and writes each decision to a SHA-256 hash-chained ledger with an offline replay viewer. Released on PyPI as `traceguard-agent`.
- [**ProofGate**](https://github.com/junseongparkk/proofgate) ([live](https://proofgate-836a.onrender.com)): AI agents that spend money must show their work. Gemini Decision 2 scores the evidence, a deterministic gate decides, and a hash-chained receipt with an offline verifier proves why the outcome was ALLOW, HOLD or DENY.
- [**CiteSeal**](https://github.com/junseongparkk/citeseal): claim-level verification for research answers. Deterministic rules flag unsupported claims, and each answer is sealed into a hash-chained evidence receipt.
- [**Backcheck**](https://github.com/junseongparkk/backcheck): matches a claim to the exact line of a source page and seals the result into a receipt that verifies in the browser ([live](https://glad-grasshopper-814.convex.site)).
- [**TwinProof**](https://github.com/junseongparkk/twinproof): counterfactual twin tests and a Decision Receipt for telco credit and retention models, with a fail-closed release gate.
- [**Working Paper No. 01**](https://doi.org/10.5281/zenodo.25685331): *Operationalizing AI Accountability and Digital Inclusion in Public-Sector Adoption* (v2.0, 31 pages). Compares five international instruments and four national models and sets out the PAIR Framework, a 12-item checklist for public-sector AI accountability and inclusion ([HTML](https://junseongparkk.github.io/papers/wp-01.html)).

### Standards Work

- **W3C Community Groups** (Individual CLA commitment): AI Agent Protocol; Persistent Human-AI Teams on the Web; Agent Conformance and Benchmarking. Posted a [publisher-side reliance record](https://lists.w3.org/Archives/Public/public-hai-teams/2026Dec/0007.html) (`tcep.reliance-record/0.1`) and [approval-binding conformance fixtures](https://lists.w3.org/Archives/Public/public-agent-conformance/2026Dec/0137.html) for section 5.4 controls to the public archives. The pinned UIBC conformance checker (pin pack v0.7.0) is published as the **Junseong–Chris edition** ([public-agent-conformance](https://lists.w3.org/Archives/Public/public-agent-conformance/2027Jan/0040.html), [public-credentials](https://lists.w3.org/Archives/Public/public-credentials/2027Jan/0031.html)), passing 381 of 381 declared cases.
- **OWASP AI Security and Privacy Guide** ([PR #363](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/pull/363), merged `d4690224`, 2 January 2027): added frequency limits on authorised business actions to the least-model-privilege guidance for runtime policy validation.
- **OpenSSF AI/ML Security Working Group 2027 roadmap** ([ossf/ai-ml-security#64](https://github.com/ossf/ai-ml-security/issues/64)): proposed Section 4.5 (approval lifecycle). Two rows I proposed (4.5.2b and 4.5.6) and review edits from the thread are in the current draft ([record](https://github.com/ossf/ai-ml-security/issues/64#issuecomment-8273295538)).
- **Independent verification for attestable inference provenance** ([ossf/ai-ml-security#66](https://github.com/ossf/ai-ml-security/issues/66)): independently reproduced the receipt canonical vectors and boundary cases of `idemcore-verifier` v5.0.2 (6 rows) and v5.0.3 (8 rows) with a separate script. The maintainer acknowledged the checks by name and queued the v5.0.3 boundary cases for the next revision (`-07`).
- **FG-TIDA WG2 contribution records** ([veritaschain/vap-spec PR #330](https://github.com/veritaschain/vap-spec/pull/330), [PR #332](https://github.com/veritaschain/vap-spec/pull/332), merged 2 January 2027): independent CSV re-runs for issues 34 and 37, recorded with name credit in the merged contributions and enquiry records.

### Published Record

- [**Comment on Policies on the Use of Generative Super Intelligence in Agency Adjudication**](https://www.acus.gov/document/comment-junseong-park-policies-use-generative-super-intelligence-agency-adjudication): Administrative Conference of the United States, 2026.
- **UNFCCC Global Stocktake (GST2)**: submission listed on the official [submission portal](https://submissions.unfccc.int/?cfsid=1543) (cfsid 1543).

### Other Repositories

- [**Ho-Ho-Hold**](https://github.com/junseongparkk/ho-ho-hold): Box inbox agent for Fly.io Sprites that holds every rename and move for one-time human approval and quarantines untrusted files.
- [**Program Ledger**](https://github.com/junseongparkk/program-ledger): read-only changelog for a Hevy training routine with routine snapshots, deterministic diff, and before/after evidence.
- [**decisive-lite-prototype**](https://github.com/junseongparkk/decisive-lite-prototype): matched-pair evaluation prototype with deterministic traces and verifier-computed labels.
- [**shipwright**](https://github.com/junseongparkk/shipwright): deterministic release readiness gate for Jira (Atlassian Forge + Rovo MCP).
- [**k-election-k-verification**](https://github.com/junseongparkk/k-election-k-verification): recomputing and auditing the 18th and 19th presidential election ballot-sorter archives.
- [**aletheia**](https://github.com/junseongparkk/aletheia): evidence-ledgered empirical-finance research kernel (offline synthetic dry-run prototype).

### Credentials

[EF SET English Certificate](https://cert.efset.org/STu3hE), C2 Proficient. Credentials (Oxford Saïd × UNESCO, UNU × Microsoft, CITI Program, ITU Academy and others) are listed on the [credentials page](https://junseongparkk.github.io/credentials.html).
