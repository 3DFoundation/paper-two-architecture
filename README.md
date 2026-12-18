# 3D Governance Estate — Autonomous Systems Governance & Runtime Verification
> **Author:** Colin Phillips — Lead Architect, 3D Governance Estate / 3D.Foundation
> **Canonical Archive:** **[3D.Foundation](https://3d.foundation)**
> **Specification-Only & Rule 26A Notice:** This repository publishes architectural specifications, invariants, falsification criteria, and evaluation briefs—not runnable source code. Internal thresholds, numeric constants, tuning parameters, raw telemetry, and replication blueprints are withheld under **Rule 26A**. GitHub operates strictly as a structured discovery surface; **3D.Foundation** is the canonical archive.

## Abstract

Autonomous software and AI agents now execute and delegate actions across organizational and system boundaries faster than static onboarding permissions, periodic policy checklists, or after-the-fact log reviews can govern them. The **3D Governance Estate** specifies a **non-destructive runtime governance overlay** across a three-paper research series anchored at **3D.Foundation**:

* **Paper One — Foundation (Published Nov 15, 2026):** Diagnoses why visibility and control break down under autonomous scale.
* **Paper Two — Architecture (Published Dec 5, 2026):** Specifies live authority verification, causal attribution, and pre-commitment boundary gating without replacing existing infrastructure.
* **Paper Three — Outcomes (Scheduled Jan 8, 2027):** Examines institutional accountability, settlement, liability, and governance outcomes once runtime verification exists.

## Start Here by Role (Evaluator Routing)

| Evaluator Role | Primary Question | Entry PDFs |
| :--- | :--- | :--- |
| **Architects & Systems Leads** | How do I localize actions across boundaries and close visibility/authenticity gaps? | `ARCHITECTURE/Runtime Localization (Governability Cartography).pdf`; `ARCHITECTURE/Non-Destructive Governance Overlay.pdf` |
| **Runtime Security & Platform Leads** | How do I prevent stale authority, delegated drift, confused-deputy proxies, and unverified state mutations? | `ARCHITECTURE/Runtime Authority Validity and Live Revocation.pdf`; `ARCHITECTURE/Pre-Commitment Verification and Boundary Gating.pdf` |
| **Legal, Audit, Compliance & Assurance** | How do I prove who held valid authority at execution rather than relying on post-hoc logs? | `GOVERNANCE/Structural Attribution and Attestation.pdf`; `GOVERNANCE/Failure Modes and Resolution Mapping.pdf`; `GOVERNANCE/Evaluator Due Diligence and Reviewer Defense.pdf` |
| **Regulators, Risk & Safety Oversight** | What happens when systems drift outside permitted trajectories across retries or reframing? | `GOVERNANCE/Stateful Boundary Gating and Unauthorized Trajectories.pdf`; `GOVERNANCE/Governance Summary (Paper Two).pdf` |
| **Concept Translation & Full Series** | How do external terms map to Estate primitives and the full Paper Two specification? | `Estate Concept Reference.pdf`; `Paper Two Technical Architecture Summary.pdf`; `Paper Two Architecture - 3D Governance Estate.pdf` |

## Searcher Vocabulary Bridge

External discovery terms (`ai-governance`, `runtime-governance`, `agent-governance`, `agent-security`, `delegated-authority`, `agent-provenance`, `non-repudiation`, `least-privilege`, `pre-commitment verification`, `runtime authorization`, `mid-flight revocation`, `TOCTOU`, `auditability`, `EU AI Act`, `ISO 42001`, `NIST AI RMF`, `agent action records`) route onto unchanged Estate primitives: **Non-Bypassable Chokepoint**, **Clearinghouse Membrane**, **Governability Cartography**, **Structural Attribution**, **Structural Attestation**, and deterministic gate dispositions (`VERIFIED_COMPLIANT`, `VERIFIED_EXCEPTION`, `UNATTESTED_HALT`).

## Threat & Standards Coverage (Q4 2026)

### OWASP Top 10 for Agentic Applications 2026

| ID | Category | Coverage Status | Primary Mapped Asset(s) |
| :--- | :--- | :--- | :--- |
| `ASI02` | Tool Misuse and Exploitation | **Full** (boundary & authority scope) | `ARCHITECTURE/Pre-Commitment Verification and Boundary Gating.pdf` |
| `ASI03` | Identity and Privilege Abuse | **Full** (delegation & revocation scope) | `ARCHITECTURE/Runtime Authority Validity and Live Revocation.pdf`; `GOVERNANCE/Structural Attribution and Attestation.pdf` |
| `ASI04` | Agentic Supply Chain Vulnerabilities | **Partial** (runtime boundary overlay only) | `ARCHITECTURE/Non-Destructive Governance Overlay.pdf`; `GOVERNANCE/Failure Modes and Resolution Mapping.pdf` |
| `ASI07` | Insecure Inter-Agent Communication | **Partial** (cross-boundary authority & attribution) | `ARCHITECTURE/Runtime Localization (Governability Cartography).pdf`; `GOVERNANCE/Structural Attribution and Attestation.pdf` |
| `ASI09` | Human-Agent Trust Exploitation | **Partial** (evidentiary & reviewer defense scope) | `GOVERNANCE/Evaluator Due Diligence and Reviewer Defense.pdf` |
| `ASI10` | Rogue Agents | **Out of Boundary** (external human-intent prevention; trajectory drift framed under Rule 49A) | `GOVERNANCE/Stateful Boundary Gating and Unauthorized Trajectories.pdf` |

### MCP Authorization Spec (2026-07-28) & Agent Action Records

Discovery alignment covers `MCP`, `confused deputy`, Protected Resource Metadata discovery (`RFC 9728`), token audience binding via the `resource` indicator parameter (`RFC 8707`), `scope accumulation`, authorization-server mix-up protection including client-side `iss` validation (`RFC 9207 Section 2.4`), `Dynamic Client Registration` deprecation, and `agent action records`.

## Why Naive Controls Fail

Common open-source wrappers address single-client checks rather than substrate-level authority:

* **Point-in-time local pre-tool-use hooks (`allow` / `ask` / `deny`):** Answer only what a single local client intercepted at call time. They do not separate where an action executed from whether valid, unrevoked authority existed at commitment.
* **Local post-hoc hash-chained agent journals / flight recorders:** Detect edits after execution only if an external head is anchored outside the log, and do not halt unattested state mutations before commitment or track multi-step drift across retries and reframing (**Rule 49A** — *Out-of-Scope / Unauthorized Trajectory*).

Substrate-level pre-commitment verification, live revocation, and structural attestation evaluate authority validity at commitment without asserting unmeasured global-scale production claims.

## Scope & Disclosure Notice (Rule 26A & Rule 49A)

All materials in this repository present publication-safe architectural specifications, invariants, and governance evaluation criteria—not runnable source code. Proprietary internal thresholds, numeric constants, tuning parameters, raw telemetry, test procedures, and replication blueprints are withheld under **Rule 26A**. Retry loops, reframing evasions, guardrail bypasses, and escalation-suppression signals are grouped under **Rule 49A** (*Out-of-Scope / Unauthorized Trajectory*). Explicit falsification criteria are documented inside each brief.

* **Canonical Hub:** [3D.Foundation](https://3d.foundation)
* **Institutional & Governance Intake:** `legal@3d.foundation`
