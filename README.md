# hireiq-ai-recruiter

> **Architecture & Specification Repository** — Detailed reference design for **HireIQ AI Recruiter**, covering bulk CV parsing, rubric-based candidate scoring, bias/PII guardrails, and automated interview scheduling. No application source code is stored in this repository.

![HireIQ AI Recruiter Overview](/hire.png)

Aligned with [DeveloperBee](https://developerbee.online/) (**TalentOS / HireIQ** and **MCP + Guardrail** patterns) and maintained by [Sharvil More (@IamTc4)](https://github.com/IamTc4).

---

## Table of Contents
1. [Credits & Attribution](#credits--attribution)
2. [Scope & Repository Policy](#scope--repository-policy)
3. [Target System Architecture](#target-system-architecture)
4. [Bulk CV Screening & Parsing Pipeline](#bulk-cv-screening--parsing-pipeline)
5. [Rubric-Based Scoring & Calibration](#rubric-based-scoring--calibration)
6. [Bias Mitigation, Privacy & Compliance](#bias-mitigation-privacy--compliance)
7. [Automated Interview Scheduling & Handoffs](#automated-interview-scheduling--handoffs)
8. [Interface & Policy Contracts](#interface--policy-contracts)
9. [Failure Modes, Observability & SLAs](#failure-modes-observability--slas)
10. [Planned Documentation Artifacts](#planned-documentation-artifacts)

---

## Credits & Attribution
- **Reference Architecture & Studio:** [DeveloperBee](https://developerbee.online/) — AI Agents, MCP & Web Engineering Studio.
  - **TalentOS (HireIQ):** AI candidate screening and resume parsing patterns (referenced for high-volume CV triage and interview booking workflows).
  - **MCP Prompt-Injection Shield & Guardrails:** Scoped RBAC, DLP filtering, PII masking, and **DPDP Act 2023** compliance controls.
  - **Engineering Governance:** 5-gate delivery discipline (Discovery, UI/UX, Sprints, VAPT & QA, Launch) with zero-trust DevSecOps principles.
- **Maintainer:** [Sharvil More (@IamTc4)](https://github.com/IamTc4)

---

## Scope & Repository Policy
- **Purpose:** Defines system boundaries, scoring rubric contracts, PII/bias guardrails, scheduling interfaces, and audit requirements for AI-assisted recruitment.
- **Code Policy:** Application source code, model weights, credentials, and runtime binaries are intentionally omitted from this repository; production deployments live in separate private or client-owned repositories.
- **Asset Note:** Uses `/hire.png` for the overview visual. Confirm `hire.png` exists at the repository root so GitHub renders it reliably across views.

---

## Target System Architecture
1. **Ingestion & Normalization Plane**
   - Multi-format batch intake (PDF, DOCX, plain text) with MIME/size validation, checksum deduplication, and idempotency keys.
   - Layout-aware extraction separating headings, experience spans, projects, certifications, and links.
2. **Guardrail, Privacy & Fairness Layer**
   - Pre-LLM prompt-injection sanitization to neutralize adversarial text hidden in resumes or metadata.
   - Gateway PII/PHI redaction and DLP controls prior to context assembly and downstream export.
   - Least-privilege **MCP RBAC** scopes and **DPDP Act 2023** retention/audit hooks.
3. **Rubric Scoring & Evaluation Plane**
   - Role-specific weighted rubrics with mandatory evidence citations, confidence scores, and structured tie-breakers.
   - **Human-in-the-Loop (HITL)** review gates for borderline candidates, overrides, and final rejections.
4. **Scheduling & Ops Sync Plane**
   - Panel availability resolution, timezone normalization, atomic slot holds, and ATS/CRM state reconciliation.

---

## Bulk CV Screening & Parsing Pipeline
- **Batch Admission:** Groups incoming CVs by requisition ID, enforces per-tenant concurrency limits, and quarantines corrupted or encrypted files.
- **Canonical Resume Representation:** Normalizes roles, tenure overlaps, tech stacks, and verifiable artifacts into schema-validated records without fabricating missing facts.
- **Provenance Tracking:** Links every extracted claim back to a document section/page span so recruiters can audit claims in seconds.

---

## Rubric-Based Scoring & Calibration
- **Criterion Taxonomy:** Separates non-negotiable knockouts, core technical competencies, system-design/delivery depth, and domain signals.
- **Evidence-First Grading:** Requires explicit quote/span grounding before assigning a band score; penalizes uncorroborated keyword stuffing.
- **Drift & Calibration Controls:** Tracks score distributions across hiring managers, flags high-variance rater disagreements, and supports blind re-evaluation.

---

## Bias Mitigation, Privacy & Compliance
- **Blind Screening Mode:** Strips names, photos, age/graduation-year proxies where configured, and non-essential demographic markers before rubric grading.
- **Prompt-Injection Defense:** Isolates untrusted CV text inside non-executable data boundaries and blocks instruction overrides targeting scoring or exports.
- **DPDP Act 2023 Readiness:** Enforces purpose limitation, configurable TTL retention, consent metadata, and immutable access logs for reviewer views and overrides.

---

## Automated Interview Scheduling & Handoffs
- **Constraint Solver:** Matches candidate windows against interviewer panels, buffer rules, room/link provisioning, and round dependencies.
- **Rescheduling & No-Show Recovery:** Handles atomic slot releases, candidate self-serve confirmation states, and recruiter alerts on repeated cancellations.
- **Feedback Loop:** Captures post-interview scorecard deltas to refine future rubric weights and HITL thresholds.

---

## Interface & Policy Contracts
- `ingest://cvs/batch` (`write:intake`) — Queues, validates, and deduplicates a batch of candidate CVs.
- `rubric://score/evaluate` (`read:candidates`, `write:score`) — Produces structured rubric scores, confidence flags, and evidence spans.
- `guardrail://pii/redact` (`write:dlp`) — Applies pre-LLM masking, DLP checks, and injection isolation.
- `schedule://interviews/book` (`write:calendar`) — Reserves interview slots with conflict checks and HITL gates.
- `audit://events/append` (`write:compliance`) — Records immutable scoring, access, override, and export events.

---

## Failure Modes, Observability & SLAs
- **Malicious / Adversarial Resumes:** Flagged to a security review queue instead of silently altering scores.
- **Calendar Race Conditions:** Prevented via optimistic locking/idempotency keys and explicit reconciliation states.
- **Telemetry Signals:** Batch throughput, p95 evaluation latency, HITL override rate, redaction coverage, and DLQ quarantine counts.

---

## Planned Documentation Artifacts
- `docs/rubric-schema.md` — Weighting rules, tie-breakers, and calibration standards.
- `docs/bias-and-pii.md` — Redaction policies, prompt-injection tests, and DPDP Act 2023 controls.
- `docs/scheduling-flows.md` — Calendar conflict resolution, rescheduling, and HITL handoffs.
- `docs/eval-benchmarks.md` — Extraction accuracy, rubric consistency, and latency targets.
