# AI Risk Register: AI-Powered Automated Code Reviewer

**System Description:** An LLM-driven internal plugin integrated into the GitLab/GitHub CI/CD pipeline that scans pull requests (PRs) for security vulnerabilities, logic flaws, and code style compliance before merging to the `main` branch.
**Framework Alignment:** NIST AI RMF 1.0 & MITRE ATLAS Matrix

## 1. Risk Matrix Reference

* **Likelihood / Impact Scale:** 1 (Low) to 5 (Critical)
* **Risk Score:** $\text{Likelihood} \times \text{Impact}$ (High: 12–25 | Med: 6–11 | Low: 1–5)

---

## 2. AI Risk Ledger

| Risk ID | NIST AI RMF Category | MITRE ATLAS Technique / Threat | Risk Description | Likelihood (1-5) | Impact (1-5) | Risk Score | Mitigation & Controls (NIST Governance/Manage) | Residual Risk |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |


<br>**MEASURE:** Safety & Security | **AML.T0051:**<br>

<br>Indirect Prompt Injection | A developer introduces a malicious payload hidden in a third-party dependency file or source code comment. When the AI scans the code, the payload hijacks the LLM's system instructions, forcing it to approve a backdoor merge without flagging it. | 4 | 5 | **20** | * Implement execution guardrails (e.g., LlamaGuard) on the LLM's inference layer.<br>

<br>* Isolate the LLM environment; ensure the scanner has read-only repository permissions and zero write-access to pipeline secrets or deployment keys. | **Med** (10) |
| **CR-02** | **MEASURE:** Valid & Reliable<br>

<br>**MANAGE:** Over-reliance | **AML.T0043:**<br>

<br>User Review of AI Output (Lack thereof) | The AI reviewer suffers a "hallucination," falsely asserting that a piece of newly introduced crypto-code is secure when it contains an authentication bypass. Devs blindly trust the tool and skip manual peer review. | 5 | 4 | **20** | * **Human-in-the-Loop (HITL):** Mandate manual peer signs-offs for high-impact repository directories, treating the AI as an advisor rather than a gatekeeper.<br>

<br>* Track False Negative rates over time via baseline benchmark sets. | **Med** (8) |
| **CR-03** | **MAP:** System Vulnerabilities | **AML.T0020:**<br>

<br>Data Poisoning (In-Pipeline RAG) | A malicious internal actor alters the local codebase context files or embedding databases (RAG) used by the AI to understand corporate coding standards, training it to flag secure code as broken or ignore malicious patterns. | 2 | 4 | **8** | * Enforce strict branch protection rules and multi-party approval on configurations modifying the pipeline's context or reference databases.<br>

<br>* Implement automated cryptographic hash verification for database training artifacts. | **Low** (2) |
| **CR-04** | **MAP:** Privacy<br>

<br>**MANAGE:** Third-Party | **AML.T0040:**<br>

<br>Data Leakage via Shared API | Proprietary software source code scanned by the pipeline is sent to a public LLM API endpoint. The external provider retains the data payload, causing intellectual property (IP) leakage or violation of client compliance structures. | 3 | 4 | **12** | * Pivot to a locally hosted foundation model running inside the corporate VPC, or establish a legally binding Zero Data Retention (ZDR) contract with the enterprise API vendor.<br>

<br>* Deploy local DLP tokenizers to scrub proprietary API keys and hardcoded secrets before sending snippets. | **Low** (3) |

---

## 3. Governance & Pipeline Controls (NIST AI RMF: *Govern* & *Manage*)

* **Pipeline Fail-Safe:** If the AI code review container encounters an unhandled inference error, a potential prompt injection timeout, or an infrastructure disconnect, the CI/CD pipeline will automatically default to a **Fail-Secure state**. The PR is blocked from auto-merging and flagged for a traditional, manual security review.
* **Continuous Drift Monitoring:** System metrics must track the ratio of AI approvals vs. manual code overrides. A sudden drop in AI vulnerability detection serves as a trigger for immediate model re-evaluation and drift analysis against a standard benchmark repository (e.g., OWASP Benchmark).
