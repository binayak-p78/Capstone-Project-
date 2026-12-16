# Project Engineering, Operations, and Technical Governance Framework

**Document ID:** `GOV-PROJ-001`  
**Source File:** `PROJECT_GOVERNANCE.json`  
**Version:** `2.0.0`  
**Status:** `Active`  
**Effective Date:** `2026-12-16`  
**Review Cycle:** Bi-weekly and prior to every major academic milestone  
**Classification:** Internal - Restricted to Project Team and Academic Supervision  

> **Binding Scope:** Applies to all source code, datasets, ML artifacts, infrastructure, documentation, presentations, and communications produced under this project.

---

## 1. Governance Metadata & Amendment Policy

| Field | Details |
| :--- | :--- |
| **Proposal Authority** | Any team member may propose an amendment via Pull Request with rationale. |
| **Approval Authority** | Binayak Pradhan |
| **Versioning Rule** | Semantic versioning applies (`MAJOR` for authority/structural changes, `MINOR` for new policies, `PATCH` for clarifications). |
| **Effective Trigger** | Amendments take effect immediately upon merge into the `main` branch. |

---

## 2. Organizational Hierarchy

* **Academic Oversight:** Academic Project Supervisor
* **Project Lead & Final Authority:** Binayak Pradhan
* **Technical Leadership:** AI/ML and Intelligence
* **Project Coordination:** Anusri
* **Decision-Making Authority:** Project Lead
* **Reporting Structure:** All team members report project progress, blockers, and significant technical decisions to the Project Lead. The Project Lead reports consolidated project status and escalations to the Academic Project Supervisor.

### Chain of Command
1. **Level 0:** Academic Project Supervisor (External Academic Oversight)
2. **Level 1:** Project Lead & AI/ML Intelligence Lead — Binayak Pradhan (Final Internal Authority)
3. **Level 2:** Domain Leads — Diksha Pawar (Full-Stack Engineering), Giridharan (Data Sourcing & Data Engineering)
4. **Level 3:** Nodal & Documentation Officer — Anusri (Cross-Team Coordination, Documentation, Presentations)

### Delegation Policy
* **Temporary Absence Protocol:** If the Project Lead is unavailable for more than 48 hours, operational coordination defaults to the Nodal Officer (Anusri), while architectural approvals remain paused unless explicitly delegated in writing.
* **Domain Autonomy:** Domain Leads operate autonomously on day-to-day implementation within approved architectural boundaries.

---

## 3. Team Members & Role Specifications

### MEMBER_01: Binayak Pradhan (`PL-AIML`)
* **Designation:** Project Lead and AI/ML Intelligence Lead
* **Department:** Artificial Intelligence and Machine Learning
* **Authority Level:** Highest
* **Reports To:** Academic Project Supervisor
* **GitHub Role:** `Admin`

**Responsibilities:**
* Provide overall technical, architectural, and strategic leadership.
* Define project objectives, scope boundaries, and engineering direction.
* Lead AI/ML research, system architecture, and model development.
* Determine appropriate machine learning algorithms, model families, and evaluation metrics.
* Oversee model training, hyperparameter experimentation, and rigorous evaluation.
* Supervise AI/ML inference integration with the Full-Stack application.
* Establish engineering standards, coding guidelines, and development priorities.
* Review and approve technical decisions across all engineering domains.
* Monitor individual contributions, velocity, and academic milestone adherence.
* Resolve cross-domain technical conflicts and development dependencies.
* Ensure strict alignment between approved project objectives and technical implementation.
* Approve all major architectural, scope, and release changes.
* Exercise final decision-making and veto authority over all internal project matters.

**Deliverables:**
* AI/ML System Architecture Specification
* End-to-End Model Development Pipeline
* AI/ML Research Logs and Experimentation Tracking
* Versioned Trained Model Artifacts
* Model Evaluation, Benchmarking, and Error Analysis Reports
* Production-Ready Inference Pipeline and API Contracts
* Architecture Decision Records (ADRs)
* Project Progress, Risk, and Engineering Oversight Reviews

**Quality Assurance (Mandatory):**
* **Ownership:** Self-validation of assigned engineering deliverables and final technical sign-off across domains.
* **Scope:** AI/ML implementation correctness; model validation and cross-validation integrity; performance, latency, and accuracy evaluation; inference pipeline stress and edge-case testing; AI/ML-to-application integration validation; reproducibility of training and evaluation runs.

**KPIs:**
* All models meet documented baseline accuracy and latency thresholds.
* Zero unapproved architectural drifts.
* 100% traceability of model artifacts and training experiments.

---

### MEMBER_02: Diksha Pawar (`DL-FSE`)
* **Designation:** Full-Stack Engineering Lead
* **Department:** Application and Software Engineering
* **Authority Level:** Domain Ownership
* **Reports To:** Binayak Pradhan
* **GitHub Role:** `Write`

**Responsibilities:**
* Design, architect, and develop responsive frontend application components.
* Develop robust backend services, middleware, and core application logic.
* Implement documented REST APIs and inter-service integrations.
* Manage database schema design, migrations, connectivity, and application-level data flow.
* Implement authentication, authorization, input validation, and security controls where required.
* Integrate AI/ML inference services reliably into the application layer with proper error handling.
* Maintain clean, modular frontend and backend architecture.
* Ensure application scalability, responsiveness, and long-term maintainability.
* Perform systematic debugging, profiling, and application performance optimization.
* Coordinate API contracts and data schemas with the Data Engineering and AI/ML domains.

**Deliverables:**
* Frontend Application Source Code and UI Components
* Backend Services and Business Logic Layer
* REST API Endpoints and OpenAPI/Swagger Specifications
* Application Architecture and Database Schema Diagrams
* Database Integration and Migration Scripts
* AI/ML Inference Application Integration Layer
* Deployment, Containerization, and Environment Configuration

**Quality Assurance (Mandatory):**
* **Ownership:** Self-validation of assigned engineering deliverables.
* **Scope:** Frontend unit and UI responsiveness testing; backend unit and service-layer testing; API contract and error-handling validation; database integration and query integrity testing; application security checks (OWASP basics, auth, injection prevention); application load and performance testing; end-to-end user workflow functionality.

**KPIs:**
* Zero critical (`P0`/`P1`) defects in merged releases.
* All API endpoints documented and verified against schema contracts.
* Stable end-to-end demo readiness prior to every milestone.

---

### MEMBER_03: Anusri (`NO-DOC`)
* **Designation:** Documentation, Presentation and Nodal Officer
* **Department:** Project Documentation and Coordination
* **Authority Level:** Coordination and Documentation
* **Reports To:** Binayak Pradhan
* **GitHub Role:** `Write`

**Responsibilities:**
* Serve as the official Nodal Officer and central communication coordinator for the project team.
* Facilitate structured communication and information flow between all four team members.
* Maintain comprehensive project documentation, specifications, and academic technical reports.
* Prepare high-quality project presentations, slide decks, and demonstration scripts.
* Coordinate timely collection of technical inputs, metrics, and diagrams from engineering members.
* Maintain project progress logs, action-item trackers, and milestone records.
* Document system architecture, engineering workflows, and development methodology accurately.
* Record meeting minutes, attendance, action items, and key governance decisions.
* Track and coordinate all academic submission deadlines and formatting requirements.
* Ensure strict consistency between actual technical implementation and presented/documented claims.
* Communicate administrative requirements, schedule updates, and deadline reminders.
* Escalate coordination bottlenecks, missed updates, and unresolved dependencies to the Project Lead.

**Deliverables:**
* Project Proposal and Scope Document
* Milestone and Final Project Presentation Decks
* Comprehensive Technical Documentation
* System Architecture and Methodology Documentation
* Periodic Progress Reports and Milestone Trackers
* Formal Meeting Minutes and Decision Logs
* Final Academic Project Report
* Project Demonstration Scripts and Handover Materials

**Quality Assurance:**
* **Technical Code QA:** Not applicable as an assigned engineering responsibility.
* **Documentation & Presentation Validation:** Mandatory.
* **Responsibility:** Ensure factual accuracy, technical consistency, completeness, citation integrity, and institutional formatting compliance across all documentation and presentation materials.
* **Verification Rule:** All technical claims, metrics, and architecture diagrams must be cross-verified with the respective Domain Lead and approved by the Project Lead prior to submission.

**Nodal Officer Authority:**
* **Authorized:** Communication coordination, progress tracking, documentation collection, meeting coordination, submission coordination.
* **Not Authorized:** Final technical decision authority, code merge override authority.
* **Decision Escalation:** Binayak Pradhan.

**KPIs:**
* Meeting minutes published within 24 hours of every scheduled meeting.
* 100% on-time readiness of academic documentation and presentation drafts.
* Zero discrepancy between reported metrics and verified engineering outputs.

---

### MEMBER_04: Giridharan (`DL-DATA`)
* **Designation:** Data Sourcing and Data Engineering Lead
* **Department:** Data Engineering and Acquisition
* **Authority Level:** Domain Ownership
* **Reports To:** Binayak Pradhan
* **GitHub Role:** `Write`

**Responsibilities:**
* Identify, evaluate, and benchmark relevant internal and external data sources.
* Acquire, catalog, and organize raw project datasets responsibly.
* Design and develop automated data extraction and ingestion pipelines.
* Implement deterministic data cleaning, normalization, and preprocessing workflows.
* Detect and resolve missing values, duplicates, outliers, and schema inconsistencies.
* Maintain strict dataset structure, lineage tracking, and dataset versioning.
* Execute automated data validation, schema enforcement, and integrity checks.
* Prepare clean, structured, split-safe datasets for AI/ML model development.
* Document dataset origins, provenance, licenses, and usage/redistribution restrictions.
* Coordinate feature schemas and dataset requirements closely with the AI/ML Lead.
* Ensure full reproducibility of all data acquisition and preprocessing pipelines.

**Deliverables:**
* Data Source Inventory and Evaluation Matrix
* Cataloged Raw Dataset Collection (Metadata/Storage References)
* Automated Data Ingestion Pipeline
* Reproducible Data Preprocessing and Transformation Pipeline
* Cleaned, Validated, and Versioned Datasets
* Comprehensive Data Dictionary and Schema Specification
* Data Quality, Distribution, and Anomaly Report
* Dataset Provenance, Licensing, and Compliance Documentation

**Quality Assurance (Mandatory):**
* **Ownership:** Self-validation of assigned engineering deliverables.
* **Scope:** Data source credibility and license verification; dataset structural and referential integrity; data preprocessing determinism and validation; missing value and imputation impact analysis; duplicate and near-duplicate detection; comprehensive data quality scoring; train/validation/test split hygiene and data leakage prevention.

**KPIs:**
* Zero undetected data leakage across model training splits.
* 100% of datasets accompanied by a data dictionary and license record.
* Reproducible preprocessing execution with deterministic outputs.

---

## 4. RACI Matrix

**Legend:** **R** = Responsible (Executes the work) | **A** = Accountable (Final approver; exactly one per workstream) | **C** = Consulted (Provides mandatory domain input) | **I** = Informed (Kept updated on outcomes)

| Workstream / Activity | Binayak Pradhan | Diksha Pawar | Anusri | Giridharan |
| :--- | :---: | :---: | :---: | :---: |
| Project Strategy, Scope & Governance | **A/R** | C | C | C |
| AI/ML Architecture, Training & Inference | **A/R** | C | I | C |
| Full-Stack Application & API Integration | **A** | **R** | I | C |
| Data Sourcing, Cleaning & Versioning | **A** | I | I | **R** |
| Cross-Domain System Integration Testing | **A/R** | **R** | I | **R** |
| Documentation, Presentations & Academic Submissions | **A** | C | **R** | C |
| Repository Administration & Final Releases | **A/R** | C | I | C |

---

## 5. Authority and Decision-Making

* **Project Lead & Final Authority:** Binayak Pradhan

### Decision Tiers

| Tier | Examples | Approver | Documentation Required |
| :--- | :--- | :--- | :--- |
| **Tier 1: Strategic & Architectural** | Project scope modifications; AI/ML, Full-Stack, or Data pipeline architecture changes; technology stack or core dependency changes; final release approvals and governance amendments | Binayak Pradhan | Architecture Decision Record (ADR) or logged PR decision |
| **Tier 2: Domain Implementation** | Internal module refactoring within approved interfaces; unit test structure and local tooling; dataset cleaning techniques preserving agreed schema | Respective Domain Lead (subject to PR review & Project Lead oversight) | Pull Request description and commit history |
| **Tier 3: Coordination & Administrative** | Meeting scheduling and agenda distribution; documentation formatting and presentation layout; progress status reminders | Anusri (Nodal Officer) | Meeting minutes or project tracker update |

### Decision-Making Rules
* The Project Lead holds final authority over all internal project-related decisions.
* Major technical, architectural, and scope decisions require explicit Project Lead approval before implementation.
* Engineering members hold operational ownership within their respective technical domains.
* Domain ownership never supersedes the authority of the Project Lead or approved governance policies.
* The Nodal Officer coordinates communication and documentation but does not independently override technical decisions.
* Unresolved technical or operational disagreements must be escalated to the Project Lead within 24 hours.
* All project-wide changes must demonstrably align with approved academic objectives and timelines.

### Approval Requirements
* **Project Lead Approval Required For:** Major architectural changes, AI/ML architecture, application architecture, data pipeline architecture, third-party dependency additions, final project documentation, final release.
* **Project Scope Changes:** Project Lead (and Academic Project Supervisor if academic deliverables are affected).

---

## 6. Change Management Policy

### Scope Change Protocol
1. Submit a written Change Request detailing rationale, affected domains, effort estimate, and milestone impact.
2. Consult affected Domain Leads for technical feasibility assessment.
3. Obtain formal approval or rejection from the Project Lead.
4. Update project documentation and task trackers immediately upon approval.

### Code Freeze Policy
* **Pre-Milestone Freeze Window:** 24 hours prior to milestone.
* **Allowed During Freeze:** Critical bug fixes (`P0`/`P1`) approved by Project Lead; documentation and presentation updates.
* **Prohibited During Freeze:** New feature additions; unverified dependency upgrades; non-critical refactoring.

---

## 7. Quality Assurance Policy

**Principle:** Individual Engineering Ownership, Mandatory Self-Validation, and Peer Verification *(Mandatory)*

### Core Policy
* Every engineering member is strictly accountable for validating their own implementation before opening a Pull Request.
* No engineering deliverable may be submitted or merged without documented testing evidence.
* Each engineer must verify functional correctness, edge-case handling, reliability, and performance within their assigned domain.
* The AI/ML Lead must validate model accuracy, generalization, latency, and inference stability.
* The Full-Stack Lead must validate frontend behavior, backend logic, API contracts, security, and end-to-end integration.
* The Data Engineering Lead must validate data provenance, schema integrity, preprocessing determinism, and leakage prevention.
* The Documentation and Presentation Lead is responsible for documentation and presentation quality assurance rather than technical code QA.
* Engineering members must attach test logs, screenshots, or evaluation metrics to Pull Requests.
* The Project Lead retains final technical oversight and may reject deliverables failing quality thresholds.
* **Cross-Domain Validation:** Mandatory whenever components are integrated across Data, AI/ML, and Full-Stack boundaries, or when shared schemas/API contracts change.

### Definition of Done
* Code adheres to repository style guidelines and contains no debug prints or dead code.
* All domain-specific unit and integration tests pass.
* No secrets, credentials, or raw restricted datasets are committed.
* Peer review completed and all review comments resolved.
* Relevant `README.md`, API docs, or data dictionaries updated.

### Defect Severity SLA

| Severity | Definition | Response SLA | Resolution Target |
| :--- | :--- | :--- | :--- |
| **P0 (Critical)** | System crash, data corruption, security leak, or broken demo blocker. | Immediate (within 2 hours) | Within 12 hours |
| **P1 (High)** | Major feature malfunction or severe model/API degradation without workaround. | Within 6 hours | Within 24 hours |
| **P2 (Medium)** | Non-blocking functional defect or UI/documentation inconsistency with workaround. | Within 24 hours | Within 72 hours |
| **P3 (Low)** | Minor cosmetic issue, typo, or enhancement. | Within 48 hours | Next scheduled sprint/milestone |

---

## 8. AI/ML and Data Governance

### Reproducibility Standards
* Fix random seeds across data splitting, model initialization, and training scripts.
* Pin all Python/Node package versions in `requirements.txt`, `pyproject.toml`, or lockfiles.
* Log hyperparameters, dataset version hashes, and evaluation metrics for every significant training run.

### Data Governance
* Maintain a strict separation between raw, interim, and processed datasets.
* Never commit large binary datasets or raw PII directly into Git; store references and checksums instead.
* Verify and document data licensing before ingestion.
* Enforce strict train/validation/test isolation prior to feature scaling or imputation to prevent data leakage.

### Model Governance
* Version all promoted model artifacts alongside their evaluation reports.
* Document known model limitations, failure modes, and bias considerations in a Model Card.
* Require baseline benchmarking before adopting higher-complexity architectures.

---

## 9. GitHub Repository Management

* **Repository Visibility:** Private
* **Access Control:** Binayak Pradhan (`Admin`), Diksha Pawar (`Write`), Anusri (`Write`), Giridharan (`Write`)

### Branch Protection Rules
* **Protected Branches:** `main`, `develop`
* **Enforcements:** Require Pull Request reviews; dismiss stale reviews on new commits; require linear history; block force pushes; block branch deletion.

### Repository Rules
* All project source code, scripts, configurations, and technical documentation must reside in the official repository.
* All members must operate exclusively via their individual GitHub accounts with two-factor authentication (2FA) enabled.
* Repository credentials, SSH keys, and personal access tokens must never be shared.
* Direct pushes and force pushes to protected branches are strictly prohibited.
* All significant engineering and documentation contributions must be traceable via issues, branches, and PRs.
* Administrative and repository settings permissions remain strictly restricted to the Project Lead.

---

## 10. Branching Strategy (Modified GitFlow)

| Branch Type | Naming Convention | Base Branch | Purpose / Rules |
| :--- | :--- | :--- | :--- |
| **Main** | `main` | — | Production-ready, stable, Project Lead-approved codebase. No direct push; PR & Project Lead approval required. |
| **Develop** | `develop` | — | Primary integration branch for ongoing cross-domain development. No direct push; PR & approval required. |
| **Feature** | `feature/<domain>-<short-description>` | `develop` | New feature development. |
| **Bugfix** | `bugfix/<issue-id>-<short-description>` | `develop` | Standard defect fixes. |
| **Hotfix** | `hotfix/<critical-issue-description>` | `main` | Emergency fixes; must merge back into both `main` and `develop`. |
| **Experiment** | `experiment/<ml-hypothesis-or-model>` | `develop` | AI/ML model hypotheses and experimentation. |
| **Documentation** | `docs/<documentation-topic>` | `develop` | Documentation and governance updates. |

**Branching Rules:**
* Every member must create and work on a purpose-specific branch.
* Branch names must be lowercase, hyphen-separated, and descriptive.
* All changes targeting protected branches require Pull Requests.
* Long-running branches must be synchronized regularly with `develop` to minimize merge conflicts.
* Merged and obsolete branches must be deleted promptly after merge.

---

## 11. Commit Conventions & Pull Request Policy

### Commit Conventions (`Conventional Commits v1.0.0`)
* **Format:** `<type>(<optional-scope>): <imperative-description>`
* **Allowed Types:** `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `build`, `ci`, `data`, `model`
* **Recommended Scopes:** `ai-ml`, `backend`, `frontend`, `api`, `data`, `docs`, `governance`, `infra`
* **Rules:** Commit messages must be concise, imperative, and represent a single atomic unit of work. Generic messages (e.g., `update`, `fix stuff`, `final`) are prohibited. Remove all temporary debugging statements and scratch files before committing. Never commit sensitive credentials, tokens, or private keys.

### Pull Request Policy
* **Mandatory:** Yes | **Minimum Approvals:** 1 | **Self-Approval:** Prohibited | **Review SLA:** 24 hours | **Merge Strategy:** Squash and Merge
* **Main Branch Rule:** Project Lead approval is mandatory for merges into `main`.
* **Requirements:**
  * All changes targeting `main` or `develop` must go through Pull Requests with a clear, conventional title.
  * PR descriptions must include: summary of changes, linked issue/task, validation/test evidence, and cross-domain impact notes.
  * All automated and manual domain tests must pass before merging.
  * Every review comment and merge conflict must be resolved before merging.

---

## 12. Release and Deployment Management

* **Versioning Standard:** Semantic Versioning (`MAJOR.MINOR.PATCH`)
* **Release Gates:**
  1. All planned milestone issues closed and verified.
  2. Cross-domain integration testing passed without `P0`/`P1` defects.
  3. `CHANGELOG.md` and `README.md` updated.
  4. Formal release tag created on `main` by Project Lead.
* **Rollback Policy:** If a release introduces a `P0` failure during integration or demo preparation, the Project Lead may immediately revert `main` to the last known stable tag.

---

## 13. Security and Confidentiality

* API keys, passwords, database URIs, and access tokens must never be hardcoded or committed to version control.
* Environment variables must be used for all sensitive and environment-specific configurations.
* A sanitized `.env.example` file listing required keys without values must be kept up to date.
* A comprehensive `.gitignore` file covering secrets, virtual environments, build artifacts, and large raw data is mandatory.
* Principle of least privilege applies to all repository, cloud, and database permissions.
* All third-party libraries and pre-trained models must be vetted for security vulnerabilities and license compatibility.
* Unauthorized external redistribution of project datasets, proprietary code, or trained weights is strictly prohibited.
* Sensitive project information must not be disclosed outside the team and academic supervision without authorization.
* Any accidental secret commit must be reported immediately to the Project Lead, followed by immediate credential rotation and Git history scrubbing.

**Mandatory Repository Files:** `.gitignore`, `.env.example`, `README.md`, `CHANGELOG.md`, `PROJECT_GOVERNANCE.json`

---

## 14. Development Workflow

1. Define and scope the development task as a tracked issue with clear acceptance criteria.
2. Assign single-point ownership to the appropriate team member.
3. Synchronize local `develop` branch and create a dedicated branch following naming conventions.
4. Implement the assigned functionality within approved architectural boundaries.
5. Perform mandatory individual quality assurance and collect validation evidence.
6. Commit atomic changes using the prescribed Conventional Commits format.
7. Push the branch to the official private GitHub repository.
8. Open a Pull Request with a complete summary and test evidence.
9. Request peer review (and Project Lead review for architectural or `main`-branch changes).
10. Address and resolve all review comments and merge conflicts.
11. Merge approved changes via **Squash and Merge** and delete the obsolete branch.
12. Execute cross-domain integration testing whenever shared interfaces are affected.
13. Notify the Nodal Officer and update relevant technical documentation.

---

## 15. Communication, Meetings & Shared Responsibilities

* **Nodal Officer:** Anusri | **Final Escalation Authority:** Binayak Pradhan

### Meeting Cadence
* **Weekly Progress Sync:** Weekly | Facilitator: Anusri | Chair: Binayak Pradhan | Mandatory: All four team members | Outputs: Updated progress log, blocker list, and next-week action items.
* **Milestone Readiness Review:** 72 hours prior to every academic submission or demo | Chair: Binayak Pradhan | Outputs: Go/No-Go decision and final punch list.

### Response SLAs
* **Standard Queries:** Within 24 hours
* **Blocking Issues:** Within 6 hours
* **Meeting Minutes Circulation:** Within 24 hours of meeting conclusion (owned by Anusri)

### Shared Responsibilities
* Participate actively in project planning and milestone reviews.
* Maintain honest, timely transparency regarding development progress and delays.
* Respect individual domain ownership while collaborating constructively.
* Identify and communicate cross-functional dependencies early and escalate blockers promptly.
* Support end-to-end integration testing prior to milestones and contribute actively to the final demonstration and viva.

---

## 16. Risk and Incident Management

* **Risk Categories:** Data availability, quality, or licensing risk; model underperformance or compute resource constraints; cross-domain API or schema integration mismatch; schedule slippage against academic deadlines; security or credential exposure.
* **Risk Tracking:** High-impact risks must be logged by the Nodal Officer with an assigned owner and mitigation plan approved by the Project Lead.
* **Incident Response Steps:**
  1. Detect and report the incident immediately to the Project Lead and Nodal Officer.
  2. Contain the impact (e.g., revoke exposed keys, halt broken pipeline, revert bad merge).
  3. Assign root-cause remediation to the responsible Domain Lead.
  4. Verify fix through testing before restoring normal operation.
  5. Document lessons learned to prevent recurrence.

---

## 17. Intellectual Property and Academic Integrity

* **Authorship:** All four team members receive fair attribution aligned with their documented contributions in Git history and project records.
* **Academic Honesty:**
  * Zero tolerance for plagiarism in code, documentation, or research claims.
  * All external papers, open-source libraries, pre-trained models, and datasets must be explicitly cited.
  * Reported experimental results must reflect genuine, reproducible runs without fabrication or cherry-picking.
* **License Compliance:** All third-party components must comply with their respective open-source or academic usage licenses.

---

## 18. Compliance and Accountability

* **Mandatory Compliance:** Yes
* **Audit Trail:** Compliance is audited through GitHub commit logs, Pull Request histories, test artifacts, and meeting minutes.
* **Final Authority:** Binayak Pradhan | **Academic Supervision:** Academic Project Supervisor

### Violation Tiers
* **Minor:** Formatting deviations, incomplete PR descriptions, or missed routine status updates.
* **Moderate:** Bypassing QA self-validation, ignoring review feedback, or repeated missed deadlines without notice.
* **Critical:** Committing secrets/credentials, unauthorized dataset redistribution, academic dishonesty, or deliberate sabotage.

### Violation Handling
1. Identify, verify, and document the governance violation with objective evidence.
2. Notify the responsible team member formally.
3. Define specific corrective actions and a clear remediation deadline.
4. Verify completion of all corrective actions.
5. Escalate unresolved, repeated, or critical violations to the Project Lead and, if required, the Academic Project Supervisor.

---

## 19. Sign-Off and Acknowledgment

> *By contributing to this repository, all listed members acknowledge and agree to abide by the governance policies defined in this document.*

| Member ID | Name | Role | Status |
| :--- | :--- | :--- | :--- |
| `MEMBER_01` | Binayak Pradhan | Project Lead and AI/ML Intelligence Lead | **Approved** |
| `MEMBER_02` | Diksha Pawar | Full-Stack Engineering Lead | Pending Acknowledgment |
| `MEMBER_03` | Anusri | Documentation, Presentation and Nodal Officer | Pending Acknowledgment |
| `MEMBER_04` | Giridharan | Data Sourcing and Data Engineering Lead | Pending Acknowledgment |