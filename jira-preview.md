# BPSPSM Jira Ticket Preview -- Voice of the Customer (VoC)

**Parent Outcome:** BPSPSM-52 "Voice of the Customer (VoC)"
**Date Generated:** 2026-05-12
**Source Data:** raw-data.json (144 rows across 7 sheets)

> **Deduplication Note:** Several VOC items appear across multiple sheets
> (e.g., ai_requests_tracker_pc and ai_requests). Duplicates are consolidated
> into a single Story and marked with all source sheets. Items with a "Closed"
> status in the source data are flagged accordingly.

> **Existing Ticket Overlap:** Potential overlaps with existing epics are noted
> inline. See BPSPSM-3 (VoC Initial Launch), BPSPSM-2 (VoC Program Foundation),
> BPSPSM-8 (OpenStack Migration Advisory).

---

## Hierarchy Tree

```
BPSPSM-52  Voice of the Customer (VoC)  [Outcome -- exists]
|
+-- INIT-01  AI Platform & Model Access  [Initiative]
|   +-- EPIC-01A  Open-Weight Model Hosting & models.corp Evolution
|   |   +-- STORY-01A-1  Scale models.corp for open-weight models (Engineering)
|   |   +-- STORY-01A-2  Unified Model Initiative (models.corp & models.cloud)
|   |   +-- STORY-01A-3  Models.corp 3.0 & IT AI Platform Enhancements
|   |   +-- STORY-01A-4  Better API Key Management and Models.corp Migration
|   |   +-- STORY-01A-5  Resolve SSO Authentication Failures (models.corp)  [CLOSED]
|   |   +-- STORY-01A-6  models.corp Internet-Facing (SBIL431)
|   |   +-- STORY-01A-7  Poor Discoverability of models.corp
|   |   +-- STORY-01A-8  Migrate models.corp to RHOAI (SBIL426)
|   +-- EPIC-01B  Claude & Anthropic Access
|   |   +-- STORY-01B-1  Claude Code Enterprise Access & Service Accounts  [CLOSED]
|   |   +-- STORY-01B-2  Claude User Onboarding Documentation
|   |   +-- STORY-01B-3  Transition Claude to API-only & move chat to Cursor
|   |   +-- STORY-01B-4  Enable detailed individual token usage logging for Claude
|   |   +-- STORY-01B-5  Identify who in Legal/Privacy pushed back on logging  [CLOSED]
|   |   +-- STORY-01B-6  Halt Anthropic/OpenAI Usage (Legal review)
|   |   +-- STORY-01B-7  Sonnet 5 for Claude
|   |   +-- STORY-01B-8  Opus 4.6 for Claude  [WIN]
|   |   +-- STORY-01B-9  Service Accounts for Public Cloud AI/Model Use
|   +-- EPIC-01C  Gemini & Google AI Access
|   |   +-- STORY-01C-1  Simplified Gemini API Access via Vertex Tokens
|   |   +-- STORY-01C-2  Process to use Gemini API through Google AI Studio  [CLOSED]
|   |   +-- STORY-01C-3  Production Access Blockers (Gemini sandbox-only)
|   +-- EPIC-01D  GPU Capacity & Hardware Lifecycle
|   |   +-- STORY-01D-1  GPU Capacity Planning & Upgrade (A100 to H100/H200)
|   |   +-- STORY-01D-2  Hardware Lifecycle Strategy (SBIL432 / SBIL467)
|   |   +-- STORY-01D-3  RHOAI v3 Upgrade & LLMD (SBIL430 / SBIL457)
|   |   +-- STORY-01D-4  Upgrade OpenShift AI to Version 3.3
|   +-- EPIC-01E  Model Evaluation & New Model Requests
|   |   +-- STORY-01E-1  Evaluate and host openwork/opencode models  [CLOSED]
|   |   +-- STORY-01E-2  Testing GPTOSS 120B model
|   |   +-- STORY-01E-3  GPT-5 Enterprise Assessment
|   |   +-- STORY-01E-4  Future External Model Needs (Hugging Face etc.)
|   |   +-- STORY-01E-5  Context and Control Issues (model output quality)
|   |   +-- STORY-01E-6  Need for Guidance and Customization (model selection)
|   |   +-- STORY-01E-7  AI model guidance & cost transparency
|   |   +-- STORY-01E-8  AI Platform feature recommendation engine  [WIN]
|
+-- INIT-02  AI Governance & Compliance  [Initiative]
|   +-- EPIC-02A  Sandbox, Production Path & Unified Governance
|   |   +-- STORY-02A-1  Standardize individual access across AI platforms (48h limit)
|   |   +-- STORY-02A-2  Path to production / Unified AI Governance Policy
|   |   +-- STORY-02A-3  The 48-hour sandbox is creating shadow IT
|   |   +-- STORY-02A-4  Production Access Blockers (GCP workarounds)
|   |   +-- STORY-02A-5  Competing priorities on sandbox requirements
|   +-- EPIC-02B  Cost Reporting & Usage Tracking
|   |   +-- STORY-02B-1  Active Modeling Cost Management & Reporting
|   |   +-- STORY-02B-2  Usage Cost Reporting / Token Tracking (SBIL428)
|   |   +-- STORY-02B-3  Blind to Costs (no model cost visibility)
|   +-- EPIC-02C  Security, Compliance & Sovereign AI
|   |   +-- STORY-02C-1  Sovereign AI Cloud for NAPS (GovCloud)
|   |   +-- STORY-02C-2  MCP Server Security (SBIL416)
|   |   +-- STORY-02C-3  Shared responsibility model for AI Services (RACI)
|   |   +-- STORY-02C-4  Cursor Cloud Agents / Browser Feature Review
|   |   +-- STORY-02C-5  Centralized hosting for AI apps (security concern)
|   |   +-- STORY-02C-6  Automated Auditing (log extraction & compliance)
|   +-- EPIC-02D  AI Roadmap & Strategy
|   |   +-- STORY-02D-1  Consolidate and update 2026 AI roadmap
|   |   +-- STORY-02D-2  Platform Right-Sizing (SBIL427)  [COMPLETE]
|   |   +-- STORY-02D-3  Platform Resiliency (SBIL433 / SBIL468)  [COMPLETE]
|
+-- INIT-03  Developer Enablement & Agent Platform  [Initiative]
|   +-- EPIC-03A  Agent Development Environment & Tooling
|   |   +-- STORY-03A-1  Evolve AI Platform into Agentic AI Platform
|   |   +-- STORY-03A-2  Agent Development Environment (Q2 requirement)
|   |   +-- STORY-03A-3  Hosted sandboxed namespaces for coding agents
|   |   +-- STORY-03A-4  Local hardware crashing / need OpenShift templates
|   |   +-- STORY-03A-5  Analyze Agent Tool Migration to OpenShift
|   |   +-- STORY-03A-6  Agentic Workflow Enablement (CI/CD agents)
|   |   +-- STORY-03A-7  Non-Standard Tooling Preferences (Rust, Dino)
|   +-- EPIC-03B  MCP, Integrations & Workflow Routing
|   |   +-- STORY-03B-1  MCP (Model Context Protocol) Platform
|   |   +-- STORY-03B-2  MCP servers for internal knowledge bases
|   |   +-- STORY-03B-3  Cursor & MCP source of truth for endpoints
|   |   +-- STORY-03B-4  Duct-tape integrations for core IT systems
|   |   +-- STORY-03B-5  Workflow Routing and Integrations (N8N)
|   |   +-- STORY-03B-6  Data access requires Red Hat SSO (not just OAUTH)
|   +-- EPIC-03C  DevHub & Developer Portal
|   |   +-- STORY-03C-1  DevHub migration gaps (tracking, dashboards)
|   |   +-- STORY-03C-2  DevHub onboarding errors (400 errors, YAML)
|   |   +-- STORY-03C-3  DevHub Scope Limitations (enterprise-wide catalog)
|   |   +-- STORY-03C-4  Configuration Hurdles (endpoint URIs, token casing)
|   +-- EPIC-03D  Platform Performance & Developer Experience
|   |   +-- STORY-03D-1  Improve Platform Speed and Performance (Docling)
|   |   +-- STORY-03D-2  Docling Access for Core Interop & Data/AI teams
|   |   +-- STORY-03D-3  CI/CD and Log Analysis (agentic QE workflows)
|   |   +-- STORY-03D-4  Sandbox Success & Rapid Iteration (positive signal)
|   |   +-- STORY-03D-5  Jupyter Notebook environment availability
|   |   +-- STORY-03D-6  UI Replacements & Shareability (Excel to web apps)
|   |   +-- STORY-03D-7  Targeted Agent Use Cases (ServiceNow, chatbots)
|   |   +-- STORY-03D-8  Automation Success Stories (Salesforce renewal SKUs)
|
+-- INIT-04  Data Center Infrastructure  [Initiative]
|   +-- EPIC-04A  Beaker Modernization & Retirement Path
|   |   +-- STORY-04A-1  Beaker 530+ Jobs Stuck / DB Overload
|   |   +-- STORY-04A-2  Beaker ownership confusion (reorgs & ticket routing)
|   |   +-- STORY-04A-3  Beaker dashboard utilization visibility
|   |   +-- STORY-04A-4  Development Use Case for Beaker
|   |   +-- STORY-04A-5  vSphere9 VMs Failing to Power On
|   |   +-- STORY-04A-6  Conserver replacement
|   +-- EPIC-04B  MetalX & Bare Metal Labs
|   |   +-- STORY-04B-1  EMEA Presales Telco dedicated hardware lab
|   |   +-- STORY-04B-2  MetalX onboarding docs gaps (kickstart, iDRAC)
|   |   +-- STORY-04B-3  MetalX vs Beaker vs Testing Farm clarity
|   |   +-- STORY-04B-4  MetalX x86 Awareness (GPU vs general)
|   |   +-- STORY-04B-5  RDU4 Dell Readiness (hardware delays)
|   |   +-- STORY-04B-6  RISC-V hardware support  [WIN]
|   +-- EPIC-04C  Cluster Platform & OpenShift Infrastructure
|   |   +-- STORY-04C-1  Cluster Platform lost features (SSH, shared clusters)
|   |   +-- STORY-04C-2  Cluster Platform parity gaps (OCP versions, SDN/OVN)
|   |   +-- STORY-04C-3  Self-service dev cluster provisioning friction
|   |   +-- STORY-04C-4  Cluster access documentation gaps
|   +-- EPIC-04D  Data Center Strategy & Migrations
|   |   +-- STORY-04D-1  OSP Migration Path (OpenStack decommission)
|   |   +-- STORY-04D-2  Slow Turnaround on New Hardware Installation  [WIN]
|   |   +-- STORY-04D-3  RDU2 Mainframes Exit
|   |   +-- STORY-04D-4  Vera Rubin in Traditional Hyperscalers
|   |   +-- STORY-04D-5  Vera Rubin Day-0 Public Cloud availability
|   |   +-- STORY-04D-6  Scale Labs Move
|
+-- INIT-05  Database & Data Services  [Initiative]
|   +-- EPIC-05A  Graph & Vector Database Standardization
|   |   +-- STORY-05A-1  Graph Database Standardization (Oxygraph for RAG)
|   |   +-- STORY-05A-2  AI database drivers and graph/vector DB support
|   |   +-- STORY-05A-3  Database Customer Survey  [WIN]
|   +-- EPIC-05B  Data Curation & Business Intelligence
|   |   +-- STORY-05B-1  Business Sprawl & Data Curation (50 sources)
|   |   +-- STORY-05B-2  Business Intelligence Extraction (AI for Jira)
|   |   +-- STORY-05B-3  Sales Data Chatbots (natural language queries)
|
+-- INIT-06  Customer Engagement & Influence  [Initiative]
|   +-- EPIC-06A  Wins/Losses Tracking & Influence Outcomes
|   |   +-- STORY-06A-1  Cluster Platform Pre Go-Live Communication  [LOSS]
|   |   +-- STORY-06A-2  IBM Systems Engagement Strategy
|   |   +-- STORY-06A-3  AAP.corp Resources Cleanup Communication  [WIN]
|   |   +-- STORY-06A-4  Konflux Dependency Mapping
|   |   +-- STORY-06A-5  Steven Whitehouse Hardware Tracking Use Cases  [LOSS]
|   |   +-- STORY-06A-6  GPUaaS Engagement  [LOSS]
|   +-- EPIC-06B  Organizational Adoption & Enablement
|   |   +-- STORY-06B-1  Organizational Buy-in & AI Adoption
|   |   +-- STORY-06B-2  Service Provider vs Consumer Framework
|   |   +-- STORY-06B-3  Standardising Service Documentation in GitLab
|   |   +-- STORY-06B-4  Data Utilisation Metrics for Services
|   |   +-- STORY-06B-5  Legacy LDAP Sunset Communication  [WIN]
|   |   +-- STORY-06B-6  Terraform (Engineering inquiry)  [LOSS]
|   +-- EPIC-06C  Observability Platform Migration
|   |   +-- STORY-06C-1  Sumo Logic vs Datadog vs SignalFx Confusion
|   |   +-- STORY-06C-2  Sumo Logic Training Material Missing
|   |   +-- STORY-06C-3  Splunk vs Sumo Logic Routing (split endpoints)
|   |   +-- STORY-06C-4  Splunk-to-Sumo migration instructions broken
|   |   +-- STORY-06C-5  Sumo Logic + OpenShift documentation gap
|   |   +-- STORY-06C-6  AI Adoption Reporting (Dataverse access broken)
|   +-- EPIC-06D  Konflux & Engineering Support
|   |   +-- STORY-06D-1  Konflux Bandwidth and Support Issues  [WIN]
```

**Ticket Counts:** 6 Initiatives, 23 Epics, 121 Stories

---

## INIT-01: AI Platform & Model Access

**Issue Type:** Initiative
**Parent:** BPSPSM-52
**Fix Version:** CY26 Q2
**Priority:** Critical

### Description

#### Overview

Red Hat associates across Engineering, Sales, and Business units require reliable, scalable, and governed access to a broad portfolio of AI models -- including open-weight models via models.corp, Claude via GCP/Anthropic, and Gemini via Vertex AI. Today, fragmented provisioning processes, limited API key management, SSO failures, and unclear model availability are blocking adoption of the enterprise AI-first mandate.

This Initiative consolidates all VOC items related to obtaining, using, and managing access to AI models and the underlying GPU infrastructure that powers them.

#### Goals

- Establish models.corp as the single-pane-of-glass for open-weight and proprietary model access
- Streamline Claude and Gemini provisioning with self-service service accounts and clear documentation
- Ensure GPU capacity (H100/H200) supports current and projected model hosting demand
- Create a governed model evaluation pipeline for new model requests (GPT-5, GPTOSS, Hugging Face)

#### Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| R1 | Scale models.corp to host larger open-weight models with easy API key provisioning | Critical | Engineering (Josh Boyer, Sudha Ponnaganti) |
| R2 | Unified models.corp / models.cloud interface for all cloud models | Critical | AI Platform team |
| R3 | Self-service Claude Code service account provisioning for headless SDLC use | Critical | Multiple Engineering teams |
| R4 | Simplified Gemini API access via Vertex tokens (no full GCP account needed) | Major | PC Team |
| R5 | GPU capacity plan: complete A100-to-H100/H200 migration | Critical | AI & PC Teams |
| R6 | Model evaluation framework for new model onboarding requests | Major | Multiple requestors |
| R7 | Improve models.corp discoverability UI (search, explore models by use case) | Normal | AI Platform Developers |

#### Acceptance Criteria

- [ ] models.corp supports at least 5 open-weight models with API key self-service
- [ ] Claude Code service account provisioning documented and available via ServiceNow
- [ ] Gemini API accessible without full GCP account creation
- [ ] GPU capacity plan reviewed and H100/H200 procurement initiated
- [ ] Model evaluation PRD published with intake process for new model requests
- [ ] models.corp UI redesign includes model search and use-case filtering

#### Customer Considerations

- Engineering leadership (Josh Boyer, Sudha Ponnaganti) has explicitly requested models.corp scaling as a top priority
- Claude service account provisioning is a blocker for the agentic SDLC mandate
- GPU hardware has vendor dependencies (AWS availability zone constraints for H200)
- Legal review pending on Anthropic/OpenAI usage (potential halt scenario)

---

### EPIC-01A: Open-Weight Model Hosting & models.corp Evolution

**Issue Type:** Epic
**Parent:** INIT-01
**Fix Version:** CY26 Q2
**Priority:** Critical

#### Description

Engineering teams need models.corp to evolve from a limited internal tool into a robust, scalable platform for open-weight model hosting. Current pain points include difficult API key management, lack of a unified interface across models.corp and models.cloud, SSO authentication failures blocking onboarding, and poor model discoverability. This epic aggregates all VOC items related to the models.corp platform, its 3.0 evolution, and migration to RHOAI.

**Problem Statements:**
- No unified access point for open-weight and proprietary models across models.corp and models.cloud
- API key management is granular and lacks cost identification
- SSO authentication failures block enterprise service account onboarding (DEAI-1250)
- models.corp UI lacks search and model exploration capabilities
- Migration to RHOAI encountering 3-4% performance regression and K-server routing issues
- models.corp not accessible outside VPN, blocking external collaboration

---

#### STORY-01A-1: Scale models.corp for open-weight models (Engineering)

**Issue Type:** Story
**Parent:** EPIC-01A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** Engineering -- Josh Boyer, Sudha Ponnaganti
**Description:** Scale out models.corp for open-weight models and make it stellar at scale for a wide number of users. Make it easy to get an API key for more than just sandbox, host larger weight models, and allow Engineering to point agents at those models for both development use (e.g., via opencode or pi or even Claude Code), as well as production use (agents at scale).
**Business Impact:** Engineering leadership has identified this as a top priority. Without scalable open-weight model access, teams cannot fulfill the agentic SDLC mandate and will build shadow solutions.
**Status:** Open
**Date Reported:** Q1 2026
**Sources:** ai_requests (row 1), ai_voc_highlights (row 1)

> **Deduplication:** This item appears in both ai_requests and ai_voc_highlights sheets with identical text. Consolidated here.

---

#### STORY-01A-2: Unified Model Initiative (models.corp & models.cloud)

**Issue Type:** Story
**Parent:** EPIC-01A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** AI Platform Team
**Description:** Standardize access to Gemini and Claude via models.corp/models.cloud to create a single access point. Enable enterprise access to Vertex AI and integrate front end. Define vision for "models.cloud" interface for all cloud models. Integrate MX Tokens interface to manage access via LDAP instead of service accounts. Verify capabilities of OCP and MOSAIC.
**Business Impact:** Without a unified model interface, users navigate multiple disconnected platforms to access different AI models, increasing friction and reducing adoption.
**Status:** Open
**Date Reported:** 1/16 - 2/16/2026
**Sources:** ai_requests (row 21)

---

#### STORY-01A-3: Models.corp 3.0 & IT AI Platform Enhancements

**Issue Type:** Story
**Parent:** EPIC-01A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** AI Platform Team -- Priyanka Sharma (PRD author)
**Description:** Build a centralized AI engine with standard paths for safe model serving to accelerate roadmaps. Priyanka to draft a comprehensive PRD, address GPU access and cost management, and maintain a centralized spreadsheet for all AI platform user requirements (independent of the 3.0 proposal). PRD is being revised to align with the latest Agentic SDLC mandate.
**Business Impact:** The PRD establishes the strategic direction for AI platform evolution. Without it, teams lack a coordinated vision and build fragmented solutions.
**Status:** In Progress (PRD revision underway)
**Date Reported:** 3/2 - 3/11/2026
**Sources:** ai_requests (row 10)

---

#### STORY-01A-4: Better API Key Management and Models.corp Migration

**Issue Type:** Story
**Parent:** EPIC-01A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Known blocker requiring granular API key management and individual cost identification. Address existing tasks regarding key management, implement cost tracking via Models 2.0, and create new flow for requesting environments via DevHub with ServiceNow approval.
**Business Impact:** Without granular API key management, the platform cannot track costs per user or team, making chargeback impossible and cost optimization blind.
**Status:** Open
**Date Reported:** 1/16 - 1/28/2026
**Sources:** ai_requests (row 22)

---

#### STORY-01A-5: Resolve SSO Authentication Failures (models.corp)

**Issue Type:** Story
**Parent:** EPIC-01A
**Fix Version:** CY26 Q1
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Critical blocker where service accounts see password fields instead of SSO during models.corp signup. DEAI-1250 has been resolved, but the solution will need to be repatched if 3scale gets upgraded. Service account names (length) should be limited and can be embedded in the service account form.
**Business Impact:** SSO failures prevented enterprise service accounts from onboarding, directly blocking programmatic model access.
**Status:** Closed
**Date Reported:** 3/25/2026
**Sources:** ai_requests (row 7)

---

#### STORY-01A-6: models.corp Internet-Facing (SBIL431)

**Issue Type:** Story
**Parent:** EPIC-01A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** CEO mandate (Matt Hicks)
**Description:** Originally mandated by CEO Matt Hicks to make models accessible from the internet outside the VPN. Was deprioritized and paused indefinitely in Dec 2025, but is now planned to start dev on 4/22, prod on 5/20, due 6/3.
**Business Impact:** External-facing models.corp enables collaboration with partners and remote contributors who lack VPN access.
**Status:** In Progress (dev starting 4/22)
**Date Reported:** Sep 2025 (ongoing)
**Sources:** ai_roadmap (row 1)

---

#### STORY-01A-7: Poor Discoverability of models.corp

**Issue Type:** Story
**Parent:** EPIC-01A
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** AI Platform Developers
**Description:** AI Platform Developers expressed a need for a simpler UI for models.corp that allows them to easily search and explore which models are available for their specific use cases.
**Business Impact:** Users cannot find the right model for their task, leading to suboptimal model selection and wasted time.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 10)

---

#### STORY-01A-8: Migrate models.corp to RHOAI (SBIL426)

**Issue Type:** Story
**Parent:** EPIC-01A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Migration is >50% complete but encountering severe product issues: models are running 3-4% slower, and K-server routing issues are taking GPUs offline. Backend is done; front end has not started.
**Business Impact:** Performance regression and GPU offline events directly degrade the developer experience and may drive users to external alternatives.
**Status:** Stalled / Encountering Issues
**Date Reported:** Nov 2025 (ongoing)
**Sources:** ai_roadmap (row 8)

---

### EPIC-01B: Claude & Anthropic Access

**Issue Type:** Epic
**Parent:** INIT-01
**Fix Version:** CY26 Q2
**Priority:** Critical

#### Description

Claude is a primary AI tool for Red Hat's agentic SDLC initiative. Multiple VOC items highlight friction in provisioning service accounts for headless CI/CD use, gaps in onboarding documentation, cost tracking limitations on Vertex AI, and an open legal review regarding potential Anthropic usage restrictions. This epic consolidates all Claude-specific access and enablement items.

**Problem Statements:**
- No automated provisioning process for Claude Code service accounts in CI/CD pipelines
- Onboarding documentation is incomplete, blocking groups from acquiring necessary accounts
- Vertex AI dashboard lacks user-level token tracking; BigQuery detailed logs disabled for privacy
- Open legal question on potential halt of Anthropic usage due to US Government mandates
- Model version enablement (Sonnet 5, Opus 4.6) requires manual intervention across org projects

---

#### STORY-01B-1: Claude Code Enterprise Access & Service Accounts

**Issue Type:** Story
**Parent:** EPIC-01B
**Fix Version:** CY26 Q1
**Priority:** Critical

**Source/Customer:** Multiple Engineering teams; Consulting Operations
**Description:** Requesting GCP projects and service accounts for running Claude Code headless in SDLC pipelines. There is currently no blanket policy or automated provisioning process. Autonomous use cases must first go through the AI Assessment (AIA) process, after which IT can manually provide a service account. The manual approval process previously handled by Gwen Hamilton is being taken over by the AI Platforms team to scale access and verify cost center billing. Mason's team manages this (POC: Peter Patnaik) and PC executes.
**Business Impact:** Without headless service accounts, the agentic SDLC mandate cannot be realized. Teams are blocked from automating code generation and review pipelines.
**Status:** Closed (process transferred to AI Platforms team)
**Date Reported:** 3/18 - 3/23/2026
**Sources:** ai_requests_tracker_pc (row 2), ai_requests (row 8)

> **Deduplication:** Appears in both ai_requests_tracker_pc and ai_requests with slightly different detail. Consolidated.

---

#### STORY-01B-2: Claude User Onboarding Documentation

**Issue Type:** Story
**Parent:** EPIC-01B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Documentation and written processes for obtaining approved Claude service accounts for agentic work are required immediately. Groups are currently blocked due to confusion over the process for acquiring these necessary accounts. Expected to take the next 2 sprints to rework the documentation.
**Business Impact:** Lack of documentation creates a support burden and blocks teams from self-serving their Claude access needs.
**Status:** In Progress (2 sprints to complete)
**Date Reported:** 3/25/2026
**Sources:** ai_requests_tracker_pc (row 4)

---

#### STORY-01B-3: Transition Claude to API-only & move chat to Cursor

**Issue Type:** Story
**Parent:** EPIC-01B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI & PC Teams
**Description:** To rein in the explosion of public cloud costs, explore transitioning Claude to an API-only model, similar to the current setup for Gemini. This strategy would involve moving all conversational and interactive Claude usage into Cursor, which already accounts for the bulk of AI spending.
**Business Impact:** Cost containment for public cloud AI spending. Cursor already captures most interactive usage, making Claude chat redundant and expensive.
**Status:** Under review (feedback requested from Engineering)
**Date Reported:** 3/31/2026
**Sources:** ai_requests_tracker_pc (row 5)

---

#### STORY-01B-4: Enable detailed individual token usage logging for Claude

**Issue Type:** Story
**Parent:** EPIC-01B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Chris W, Tony (leadership)
**Description:** Vertex AI Claude Usage Tracking and Audit Limitations -- the standard Vertex AI dashboard lacks a user column. Options like Cloud Logging or an AI Gateway (e.g., LiteLLM) must be evaluated to get better visibility into individual usage. Long-term solutioning is ongoing.
**Business Impact:** Without individual token tracking, leadership cannot identify heavy users, optimize costs, or enforce usage policies.
**Status:** In Progress (long-term solutioning)
**Date Reported:** 3/25/2026
**Sources:** ai_requests_tracker_pc (row 7)

---

#### STORY-01B-5: Identify who in Legal/Privacy pushed back on detailed logging

**Issue Type:** Story
**Parent:** EPIC-01B
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** Chris W, Tony
**Description:** Advanced BigQuery logs that return exact token consumption are disabled for privacy reasons. Chris W and Tony want to challenge this to get individual data.
**Business Impact:** Privacy restrictions on logging prevent cost attribution and usage auditing.
**Status:** Closed
**Date Reported:** 3/26/2026
**Sources:** ai_requests_tracker_pc (row 8)

---

#### STORY-01B-6: Halt Anthropic/OpenAI Usage (Legal review)

**Issue Type:** Story
**Parent:** EPIC-01B
**Fix Version:** CY26 Q2
**Priority:** Blocker

**Source/Customer:** Legal / US Government mandate review
**Description:** Potential for an immediate halt of all work with Anthropic and OpenAI due to US Government/Department of War mandates regarding surveillance/targeting concerns. Actionable item: Remove ACLs from cloud projects and explore alternatives like Gemini Enterprise. Currently paused pending Legal's decision. PC Team needs to estimate how much work it would be to turn Claude off if needed.
**Business Impact:** If enacted, this would remove two primary AI model providers from Red Hat's portfolio, requiring rapid migration of all workflows to Gemini or internal models.
**Status:** Paused (awaiting Legal decision)
**Date Reported:** 3/2/2026
**Sources:** ai_requests_tracker_pc (row 9), ai_requests (row 11)

> **Deduplication:** Appears in both sheets. Consolidated.

---

#### STORY-01B-7: Sonnet 5 for Claude

**Issue Type:** Story
**Parent:** EPIC-01B
**Fix Version:** CY26 Q1
**Priority:** Major

**Source/Customer:** Josh Boyer, Jacob Ben-David
**Description:** Need to enable Sonnet 5 for all ITPC-managed organization Claude Projects.
**Business Impact:** Engineers need access to the latest Claude models to maintain productivity and leverage improved capabilities.
**Status:** TBD
**Date Reported:** 2/2/2026
**Sources:** influencing (row 12)

---

#### STORY-01B-8: Opus 4.6 for Claude

**Issue Type:** Story
**Parent:** EPIC-01B
**Fix Version:** CY26 Q1
**Priority:** Major

**Source/Customer:** Josh Boyer, Jacob Ben-David
**Description:** Need to enable Opus 4.6 for all ITPC-managed organization Claude Projects.
**Business Impact:** Engineers need access to the latest Claude models for complex reasoning and code generation tasks.
**Status:** Win (enabled)
**Date Reported:** 2/2/2026
**Sources:** influencing (row 13)

---

#### STORY-01B-9: Service Accounts for Public Cloud AI/Model Use

**Issue Type:** Story
**Parent:** EPIC-01B
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** Josh Boyer (Global Engineering)
**Description:** Global Engineering is looking for an easier entry method for using service accounts with Gemini and Claude. There is currently a website for Gemini as it is set up well for API usage. The question is how to do this for Claude projects.
**Business Impact:** Without streamlined service account provisioning, Engineering teams cannot programmatically access Claude, blocking agentic development workflows.
**Status:** TBD
**Date Reported:** 12/1/2026 (likely 1/12/2026 date format)
**Sources:** influencing (row 14)

---

### EPIC-01C: Gemini & Google AI Access

**Issue Type:** Epic
**Parent:** INIT-01
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

Gemini (via Vertex AI) is a key enterprise AI tool, but users face friction accessing it outside sandbox environments. Requests include simplified token-based access (eliminating the need for full GCP accounts) and clarity on production-grade Gemini API availability. One request for Google AI Studio access was resolved with the user.

**Problem Statements:**
- Gemini API access requires full GCP account creation, which is heavyweight for simple API usage
- Gemini is only offered in sandbox or staging environments; developers create their own GCP accounts for production
- AI Studio limitations not well understood by requestors

---

#### STORY-01C-1: Simplified Gemini API Access via Vertex Tokens

**Issue Type:** Story
**Parent:** EPIC-01C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** PC Team
**Description:** Develop interface for Vertex tokens instead of full GCP accounts. Integrate with ServiceNow for cost center approval and AIA code enforcement. This aligns with the unified model vision.
**Business Impact:** Reducing the barrier to Gemini API access will accelerate adoption and reduce shadow IT where teams create unauthorized GCP accounts.
**Status:** Open (referred to IT PC plans for AI services)
**Date Reported:** 1/26/2026
**Sources:** ai_requests_tracker_pc (row 11), ai_requests (row 19)

> **Deduplication:** Appears in both sheets. Consolidated.

---

#### STORY-01C-2: Process to use Gemini API through Google AI Studio

**Issue Type:** Story
**Parent:** EPIC-01C
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** Christi (on behalf of Emily Fox)
**Description:** Received request for a user who could benefit from using Gemini API through Google AI Studio. While possible, it is not something we advertise. Leadership said we could move forward with granting access for Emily Fox. AI Studio limitations were explained to Christi.
**Business Impact:** One-off request; limited broad impact.
**Status:** Closed
**Date Reported:** 4/8/2026
**Sources:** ai_requests_tracker_pc (row 3)

---

#### STORY-01C-3: Production Access Blockers (Gemini sandbox-only)

**Issue Type:** Story
**Parent:** EPIC-01C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Developers (VOC interviews)
**Description:** Developers reported that the Gemini API was only offered in sandbox or staging environments, forcing them to create their own GCP accounts just to gain production access.
**Business Impact:** Users creating unauthorized GCP accounts introduces untracked costs and security risks. Providing a governed production path eliminates shadow IT.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 8)

---

### EPIC-01D: GPU Capacity & Hardware Lifecycle

**Issue Type:** Epic
**Parent:** INIT-01
**Fix Version:** CY26 Q2
**Priority:** Critical

#### Description

The AI platform's ability to host models at scale depends on GPU infrastructure. The planned A100-to-H200 upgrade was severely delayed due to Amazon failing to deliver hardware to the correct cluster location. The team is testing multi-AZ configurations and evaluating H100 as a fallback. Concurrently, RHOAI v3 upgrades are blocked by the lack of an upgrade path from older versions.

**Problem Statements:**
- H200 GPU hardware unavailable in the required AWS availability zone
- A100 reservation renewals needed as a stopgap, pushing H100/H200 transition to June/July
- RHOAI v3 upgrade lacks a migration path from older versions; v3.0-3.3.1 all released as unsupported early access
- OpenShift AI v3.3 upgrade needs dev environment validation first

---

#### STORY-01D-1: GPU Capacity Planning & Upgrade (A100 to H100/H200)

**Issue Type:** Story
**Parent:** EPIC-01D
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** AI & PC Teams; Sherrod (GPU planning)
**Description:** Deep dive to understand GPU requirements for OpenShift AI and InstructLab R&D. Researching upgrading A100s to H100/H200. Amazon failed to deliver H200 hardware to the correct cluster location. To maintain cost savings, existing A100 reservations will be renewed, pushing hardware transition to June/July. Team is testing multi-AZ configuration to secure H100/H200 wherever Amazon places it. Tom is working on collecting user feedback for capacity planning.
**Business Impact:** Insufficient GPU capacity constrains model hosting, inference performance, and the ability to onboard new large-weight models.
**Status:** In Progress (WIP)
**Date Reported:** 1/12 - 1/22/2026
**Sources:** ai_requests_tracker_pc (row 12), ai_requests (row 23)

> **Deduplication:** Appears in both sheets. Consolidated.

---

#### STORY-01D-2: Hardware Lifecycle Strategy (SBIL432 / SBIL467)

**Issue Type:** Story
**Parent:** EPIC-01D
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Testing a single H100 node to understand capabilities for large and quantized models. Will remain on roadmap for the next few quarters. A100 hardware is missing components to support LLMD. H200 unavailable in our AWS AZ.
**Business Impact:** Hardware lifecycle decisions directly affect the platform's ability to host next-generation models and keep pace with Engineering demand.
**Status:** Completed (testing phase); vendor dependency for procurement
**Date Reported:** Nov 2025 (ongoing)
**Sources:** ai_roadmap (row 3)

---

#### STORY-01D-3: RHOAI v3 Upgrade & LLMD (SBIL430 / SBIL457)

**Issue Type:** Story
**Parent:** EPIC-01D
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** AI Platform Team
**Description:** Release postponed because there is no available upgrade path from older versions. Testing is complete in dev, but significant risk prevents rushing to prod. LLMD production release delayed to Q2 due to OpenShift version shift. Versions 3.0 through 3.3.1 all released as early access / unsupported. Prod target: 5/20.
**Business Impact:** RHOAI v3 unblocks new AI features, model serving improvements, and InstructLab integration. Continued delay keeps the platform on an aging version.
**Status:** Blocked (pushed to Q2 2026)
**Date Reported:** Sep 2025 (ongoing)
**Sources:** ai_roadmap (row 2)

---

#### STORY-01D-4: Upgrade OpenShift AI to Version 3.3

**Issue Type:** Story
**Parent:** EPIC-01D
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Update to latest stable version. Install in dev environments first to allow user validation; 2.25 usage will break as there is no migration path.
**Business Impact:** Staying on unsupported versions creates security risk and prevents access to new platform capabilities.
**Status:** Open
**Date Reported:** 1/12/2026
**Sources:** ai_requests (row 24)

---

### EPIC-01E: Model Evaluation & New Model Requests

**Issue Type:** Epic
**Parent:** INIT-01
**Fix Version:** CY26 Q3
**Priority:** Major

#### Description

Multiple teams have requested access to new or external AI models, including open-source models for sovereign AI demos, GPTOSS 120B for WatsonX Orchestrate replacement, GPT-5 enterprise evaluation, and Hugging Face models for customer environment emulation. Users also need better guidance on model selection and cost transparency to make informed choices.

**Problem Statements:**
- No standardized intake process for evaluating and onboarding new models
- Users cannot see cost differences between models (Granite vs Gemini) to make informed decisions
- Some models exhibit poor output control (Granite 338B "going berserk")
- Users want a recommendation engine that suggests the right model for their use case
- No framework for hosting custom ML models on the platform

---

#### STORY-01E-1: Evaluate and host openwork/opencode models

**Issue Type:** Story
**Parent:** EPIC-01E
**Fix Version:** CY26 Q1
**Priority:** Major

**Source/Customer:** Erwan, Arvin (sovereign AI demos)
**Description:** Requesting external open-source models (Kimi K2.5, Nemotron 3) for sovereign AI demos. Priyanka interviewed Arvin regarding hardware costs. Internal discussion concluded with 2 potential options. Meeting held with Erwan to walk through options.
**Business Impact:** Sovereign AI demos require locally hosted open-source models to demonstrate Red Hat's AI capabilities without dependency on US cloud providers.
**Status:** Closed (options presented to customer)
**Date Reported:** 2/16 - 3/26/2026
**Sources:** ai_requests_tracker_pc (row 6), ai_requests (row 13)

> **Deduplication:** Appears in both sheets. Consolidated.

---

#### STORY-01E-2: Testing GPTOSS 120B model

**Issue Type:** Story
**Parent:** EPIC-01E
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Mog (WatsonX Orchestrate team)
**Description:** Following WatsonX Orchestrate's deprecation of Llama models, test GPTOSS 120B. Follow up with Mog on requirements, stand up quantized (FP8) and non-quantized versions, and evaluate performance across multiple A100 GPUs.
**Business Impact:** WatsonX Orchestrate users need a replacement model after Llama deprecation. GPTOSS 120B is the candidate.
**Status:** Open
**Date Reported:** 2/9/2026
**Sources:** ai_requests (row 16)

---

#### STORY-01E-3: GPT-5 Enterprise Assessment

**Issue Type:** Story
**Parent:** EPIC-01E
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** AI Platform Team
**Description:** Evaluate need and cost model for GPT-5. Determine broad demand, conduct cost-benefit analysis, and identify fastest compliant path (Azure/Bedrock) rather than direct contract.
**Business Impact:** Understanding GPT-5 demand prevents either over-investment or falling behind competitors who adopt it.
**Status:** Open
**Date Reported:** 2026 (no specific date)
**Sources:** ai_requests (row 27)

---

#### STORY-01E-4: Future External Model Needs (Hugging Face etc.)

**Issue Type:** Story
**Parent:** EPIC-01E
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** AI Platform Developers (VOC interviews)
**Description:** While not required immediately, users indicated they will eventually need access to external models, such as those from Hugging Face, to emulate customer environments or to use models specifically tailored for tasks like SQL generation.
**Business Impact:** Proactive planning for external model access prevents last-minute scrambles when customer-facing teams need specific models.
**Status:** Open (future need)
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 22)

---

#### STORY-01E-5: Context and Control Issues (model output quality)

**Issue Type:** Story
**Parent:** EPIC-01E
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** AI Project Lead (VOC interviews)
**Description:** Users noted that some models offered poor performance for longer prompts and chat histories. An AI Project Lead reported that the Granite 338B model was "very, very hard to control in terms of it going berserk with output" compared to Gemini.
**Business Impact:** Uncontrollable model output erodes user trust and drives them to external alternatives.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 11)

---

#### STORY-01E-6: Need for Guidance and Customization (model selection)

**Issue Type:** Story
**Parent:** EPIC-01E
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** AI Platform Developers (VOC interviews)
**Description:** Users are asking for direct connections with technical members of the AI platform team to receive model guidance. They also specifically requested that the platform support the deployment of their own custom ML models.
**Business Impact:** Without expert guidance, users select suboptimal models, wasting compute and producing poor results. Lack of custom model hosting forces teams off-platform.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 13)

---

#### STORY-01E-7: AI model guidance & cost transparency

**Issue Type:** Story
**Parent:** EPIC-01E
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Chris Fields (Office of the CTO)
**Description:** Customer requested relative cost comparisons between Gemini and Granite to incentivize cost-efficient model selection. Priyanka will reach out to the AI Platform team to provide showback reporting and share the need for a feature that provides users with visibility into costs.
**Business Impact:** Cost transparency enables teams to optimize their AI spending by choosing the most cost-effective model for each task.
**Status:** TBD
**Date Reported:** 2/17/2026
**Sources:** influencing (row 18)

---

#### STORY-01E-8: AI Platform feature recommendation engine

**Issue Type:** Story
**Parent:** EPIC-01E
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Chris Fields (Office of the CTO)
**Description:** Validated the need for a model recommendation engine. Customer confirmed that automated guidance on which model to use when would solve significant friction.
**Business Impact:** A recommendation engine reduces decision paralysis and directs users to the best model for their use case, improving outcomes and reducing costs.
**Status:** Win (need validated)
**Date Reported:** 2/17/2026
**Sources:** influencing (row 17)

---

## INIT-02: AI Governance & Compliance

**Issue Type:** Initiative
**Parent:** BPSPSM-52
**Fix Version:** CY26 Q2
**Priority:** Critical

### Description

#### Overview

As AI adoption accelerates across Red Hat, governance gaps are creating significant risk. The 48-hour sandbox limit on Mosaic is driving shadow IT. There is no standardized path from sandbox to production. Cost reporting and token tracking are either unavailable or blocked by privacy restrictions. Security reviews for new AI capabilities (Cursor Cloud Agents, MCP servers) are incomplete. This Initiative consolidates all VOC items related to AI governance, compliance frameworks, cost visibility, and security review.

#### Goals

- Eliminate the 48-hour sandbox limit and establish tiered environments (Sandbox/Dev/Prod)
- Deploy real-time cost reporting and showback/chargeback for AI model usage
- Complete security reviews for Cursor Cloud Agents, MCP servers, and sovereign AI requirements
- Establish a shared responsibility model (RACI) between AI and PC teams

#### Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| R1 | Replace 48-hour sandbox limit with 60-day ephemeral sandbox | Critical | Multiple users |
| R2 | Define three-tiered system: Sandbox / Dev / Prod with clear graduation criteria | Critical | AI Governance working group |
| R3 | Implement real-time cost reporting with showback/chargeback | Major | AI & PC Teams |
| R4 | Complete Cursor Cloud Agents security review | Major | PC Team |
| R5 | Assess sovereign AI (GovCloud) model availability | Major | NAPS team |
| R6 | Establish RACI for AI and PC team responsibilities | Major | AI & PC Teams |

#### Acceptance Criteria

- [ ] Sandbox limit extended to minimum 60 days with documented renewal process
- [ ] Three-tiered environment model published with graduation criteria
- [ ] Cost dashboard showing per-user, per-model, per-team AI spending
- [ ] Cursor Cloud Agents security review completed with go/no-go recommendation
- [ ] Sovereign AI assessment document published for NAPS
- [ ] RACI document signed off by AI and PC team leadership

#### Customer Considerations

- Shadow IT is actively occurring due to sandbox restrictions (users building on Google AppScripts)
- Privacy/Legal has blocked detailed usage logging -- this tension must be resolved
- Sovereign AI requirements are driven by government/public sector compliance needs
- The potential halt of Anthropic/OpenAI creates urgency for governance contingency planning

---

### EPIC-02A: Sandbox, Production Path & Unified Governance

**Issue Type:** Epic
**Parent:** INIT-02
**Fix Version:** CY26 Q2
**Priority:** Critical

#### Description

The most frequently cited governance pain point across VOC data is the 48-hour Mosaic sandbox limit and the absence of a clear, standardized path from sandbox to production. Users report that the sandbox limit takes longer than two days just to work a project from idea to deployment, driving them to create unapproved apps on Google AppScripts. A unified governance framework across Mosaic, Gemini, WatsonX, and N8N is needed.

**Problem Statements:**
- 48-hour sandbox limit is too short for any meaningful AI development work
- No standardized governance framework across AI platforms (Mosaic, Gemini, WatsonX, N8N)
- Users forced to create unauthorized GCP accounts for production access
- 6-month production security review is too long; users need a viable interim path
- Competing priorities on sandbox requirements (Carl and Burr's teams)

---

#### STORY-02A-1: Standardize individual access across AI platforms (48h limit)

**Issue Type:** Story
**Parent:** EPIC-02A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** AI Platform Team
**Description:** The request aims to solve the problem where Mosaic Platform has more restrictive personal access policies (48-hour expirations) compared to 5 other internal AI platforms. Actionable items: (1) Reverse the 48-hour limit for Mosaic sandbox access, (2) Update Mosaic sandbox forms to remove the Sandbox AUP checkbox, (3) Develop a model clarifying standard needs for personal vs enterprise usage, (4) Work with Legal/Privacy to standardize processes around usage model.
**Business Impact:** Inconsistent access policies across platforms create confusion and drive users to less restrictive (and potentially less secure) alternatives.
**Status:** Awaiting POC feedback
**Date Reported:** 3/12/2026
**Sources:** ai_requests (row 9)

---

#### STORY-02A-2: Path to production / Unified AI Governance Policy

**Issue Type:** Story
**Parent:** EPIC-02A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** AI Governance working group; Vaughn (AI Steering Committee)
**Description:** Establish a standardized governance framework across Mosaic, Gemini, WatsonX, and N8N. Priyanka argued that AI application security policies should follow established non-AI rules. Define a three-tiered system (Sandbox/Dev/Prod), eliminate the 48-hour sandbox limit on Mosaic, and Vaughn to take mixed messaging/compliance loophole issues to the AI Steering Committee. Tom is prototyping an agent to assist with compliance documentation/process.
**Business Impact:** Without a unified governance path, each platform operates under different rules, creating compliance gaps and confusion for developers.
**Status:** In Progress (POC feedback pending; compliance agent in testing)
**Date Reported:** 2/16 - 3/24/2026
**Sources:** ai_requests (row 14)

---

#### STORY-02A-3: The 48-hour sandbox is creating shadow IT

**Issue Type:** Story
**Parent:** EPIC-02A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** Multiple developers (VOC interviews)
**Description:** The strict 48-hour limit on Mosaic environments is actively harming development. Users stated it takes longer than two days just to work a project from idea to deployment. Because official environments die so quickly, business users are taking the "path of least resistance" by building unapproved apps on Google AppScripts and dumping data into spreadsheets, causing massive shadow IT and security risks. Users are requesting a 60-day ephemeral sandbox to test agent viability before going through a 6-month production security review.
**Business Impact:** Shadow IT creates untracked security risk, data leakage, and compliance violations. Each unapproved app is an audit finding waiting to happen.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 3)

---

#### STORY-02A-4: Production Access Blockers (GCP workarounds)

**Issue Type:** Story
**Parent:** EPIC-02A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Developers (VOC interviews)
**Description:** Developers reported that the Gemini API was only offered in sandbox or staging environments, forcing them to create their own GCP accounts just to gain production access.
**Business Impact:** Unauthorized GCP accounts introduce untracked costs, security risks, and compliance violations.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 8)

> **Note:** Related to STORY-01C-3 (same VOC highlight, different thematic angle -- governance vs access).

---

#### STORY-02A-5: Competing priorities on sandbox requirements

**Issue Type:** Story
**Parent:** EPIC-02A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Carl and Burr's teams
**Description:** TBD -- refer to document. Discovery work is ongoing. Tom is drafting a v1.0 PRD for POC.
**Business Impact:** Competing sandbox requirements from different teams must be reconciled to avoid building conflicting solutions.
**Status:** In Progress (discovery)
**Date Reported:** Q1 2026
**Sources:** ai_requests (row 5)

---

### EPIC-02B: Cost Reporting & Usage Tracking

**Issue Type:** Epic
**Parent:** INIT-02
**Fix Version:** CY26 Q3
**Priority:** Major

#### Description

Leadership and platform teams lack visibility into AI model costs at both the individual and organizational levels. Cost reporting has been pushed back indefinitely on the roadmap, yet VOC data shows users are blind to cost differences between models and cannot make informed decisions. This epic aggregates cost management, token tracking, and showback/chargeback requirements.

**Problem Statements:**
- No real-time cost reporting for AI model usage
- Users cannot see cost differences between models (Granite vs Gemini)
- Token tracking (SBIL428) pushed back indefinitely from the roadmap
- Individual Claude usage tracking blocked by privacy restrictions on BigQuery logs

---

#### STORY-02B-1: Active Modeling Cost Management & Reporting

**Issue Type:** Story
**Parent:** EPIC-02B
**Fix Version:** CY26 Q3
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Transition from passive cataloging to an active strategy for managing AI/ML costs. Develop framework for real-time cost reporting and showback/chargeback. Investigate Claude Logging and BigQuery for individual Claude usage tracking. Update PR FAQ to include cost visuals.
**Business Impact:** Without active cost management, AI spending grows unchecked and leadership cannot justify the investment or allocate budgets accurately.
**Status:** Open
**Date Reported:** 1/19 - 3/30/2026
**Sources:** ai_requests (row 20)

---

#### STORY-02B-2: Usage Cost Reporting / Token Tracking (SBIL428)

**Issue Type:** Story
**Parent:** EPIC-02B
**Fix Version:** CY26 Q3
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Originally planned to start in Q3 to enhance cost reporting and track AI application costs. Was in progress through Q4 2025, then pushed back indefinitely. Prioritization focus shifted to models.corp and Mosaic usage/cost reporting.
**Business Impact:** Indefinite delay of token tracking leaves the organization blind to AI spending patterns and unable to implement chargeback.
**Status:** Pushed back indefinitely
**Date Reported:** Sep 2025 (ongoing)
**Sources:** ai_roadmap (row 4)

---

#### STORY-02B-3: Blind to Costs (no model cost visibility)

**Issue Type:** Story
**Parent:** EPIC-02B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Developers (VOC interviews)
**Description:** Users want to find performant, cost-effective models, but they currently cannot see the cost differences between models like Granite and Google Gemini to make informed decisions.
**Business Impact:** Without cost visibility, users default to the most powerful (and expensive) model rather than selecting the most cost-effective option for their task.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 12)

---

### EPIC-02C: Security, Compliance & Sovereign AI

**Issue Type:** Epic
**Parent:** INIT-02
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

Multiple VOC items highlight security and compliance gaps in the AI platform ecosystem. Sovereign AI requirements for NAPS (GovCloud), MCP server authentication concerns, Cursor Cloud Agents needing security review, and the need for centralized AI app hosting for InfoSec governance are all captured here. A RACI between AI and PC teams is needed to clarify ownership.

**Problem Statements:**
- NAPS requires AI capabilities in GovCloud with US-person-only access controls
- MCP server lacks authentication identity passing to backend (ESS non-compliant)
- Cursor Cloud Agents disabled pending security review
- AI tools sprawling across uncontrolled environments creates InfoSec risk
- No RACI for AI and PC team responsibilities

---

#### STORY-02C-1: Sovereign AI Cloud for NAPS (GovCloud)

**Issue Type:** Story
**Parent:** EPIC-02C
**Fix Version:** CY26 Q3
**Priority:** Major

**Source/Customer:** NAPS team
**Description:** Address requirements for North America Public Sector (NAPS) to use AI in GovCloud. Assess model availability in GovCloud; plan for serving self-hosted models where proprietary ones are unavailable; implement US-person-only access controls.
**Business Impact:** NAPS cannot pursue AI-enabled solutions for public sector customers without GovCloud-compliant AI infrastructure.
**Status:** Open (Priyanka gathering details)
**Date Reported:** 2026 (no specific date)
**Sources:** ai_requests_tracker_pc (row 13), ai_requests (row 26)

> **Deduplication:** Appears in both sheets. Consolidated.

---

#### STORY-02C-2: MCP Server Security (SBIL416)

**Issue Type:** Story
**Parent:** EPIC-02C
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** Tom (Security); Peter Patnaik (follow-up)
**Description:** Tom raised security concerns that the MCP server lacks authentication identity passing to the backend, failing to meet Enterprise Security Standards (ESS).
**Business Impact:** Non-ESS-compliant MCP servers cannot be used in production, blocking the entire MCP-based agent ecosystem.
**Status:** Security Concerns Flagged
**Date Reported:** Nov 2025
**Sources:** ai_roadmap (row 7)

---

#### STORY-02C-3: Shared responsibility model for AI Services (RACI)

**Issue Type:** Story
**Parent:** EPIC-02C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI & PC Teams
**Description:** RACI for AI and PC teams for AI services related work. Priyanka to draft the model and follow up with both teams.
**Business Impact:** Without a clear RACI, work falls through the cracks or is duplicated, and teams disagree on ownership of critical processes like service account provisioning.
**Status:** On Hold
**Date Reported:** 4/9/2026
**Sources:** ai_requests_tracker_pc (row 1), ai_requests (row 6)

> **Deduplication:** Appears in both sheets. Consolidated.

---

#### STORY-02C-4: Cursor Cloud Agents / Browser Feature Review

**Issue Type:** Story
**Parent:** EPIC-02C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** PC Team; Bill Ryan (follow-up)
**Description:** Users are requesting access to Cursor's browser feature and Cloud Agents (formerly Background Agents). Currently, Cloud Agents are purposely disabled because they do not fit the existing AIA parameters and must undergo a security review before they can be enabled for the enterprise.
**Business Impact:** Cloud Agents represent a significant productivity improvement for developers. Delayed security review blocks access to a key capability.
**Status:** Under review (reaching out to Bill Ryan)
**Date Reported:** 3/3/2026
**Sources:** ai_requests_tracker_pc (row 6a)

---

#### STORY-02C-5: Centralized hosting for AI apps (security concern)

**Issue Type:** Story
**Parent:** EPIC-02C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Product Security team
**Description:** AI tools are sprawling across uncontrolled, local, or fragmented environments because there is no standardized, production-ready hosting platform for vibe-coded internal apps. A centralized hosting environment allows InfoSec to govern access while making the tools discoverable for the broader business.
**Business Impact:** Decentralized AI apps in uncontrolled environments create data privacy and security risks that are impossible to track or govern.
**Status:** Open
**Date Reported:** Q4 2025
**Sources:** dep_voc_highlights (row 13)

---

#### STORY-02C-6: Automated Auditing (log extraction & compliance)

**Issue Type:** Story
**Parent:** EPIC-02C
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Security Analyst / Compliance teams
**Description:** Need for automated auditing and log extraction. Internal teams are dumping logs to S3 to gather evidence for compliance and querying via Splunk, seeking retention policy clarity. Transition manual audit tasks to automated scripts/models within secure pipelines.
**Business Impact:** Manual auditing is slow and error-prone. Automation improves compliance posture and reduces audit preparation time.
**Status:** Continue (ongoing)
**Date Reported:** Jan-Mar 2026
**Sources:** dep_voc_detailed (row 10)

---

### EPIC-02D: AI Roadmap & Strategy

**Issue Type:** Epic
**Parent:** INIT-02
**Fix Version:** CY26 Q2
**Priority:** Normal

#### Description

The AI roadmap needs consolidation and updating. Some roadmap items (Platform Right-Sizing, Platform Resiliency) are complete and should be closed. The roadmap should be validated and Jira should be the source of truth.

**Problem Statements:**
- Existing roadmap is outdated and does not reflect current priorities
- Completed items need formal closure
- Jira not yet established as the source of truth for AI roadmap

---

#### STORY-02D-1: Consolidate and update 2026 AI roadmap

**Issue Type:** Story
**Parent:** EPIC-02D
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Existing roadmap is outdated. Revisit and revise the roadmap, validating features, and utilizing Jira as the ultimate source of truth.
**Business Impact:** An outdated roadmap misleads stakeholders and prevents effective prioritization.
**Status:** In Progress
**Date Reported:** 2/16/2026
**Sources:** ai_requests (row 15)

---

#### STORY-02D-2: Platform Right-Sizing (SBIL427)

**Issue Type:** Story
**Parent:** EPIC-02D
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** AI Platform Team
**Description:** Moving Shadowbot to VLM hosting. Releasing nodes, decommissioning models, and investigating MIG time-slicing to improve GPU utilization. Marked as done in Dec 2025.
**Business Impact:** Right-sizing frees GPU resources for higher-priority workloads.
**Status:** Complete
**Date Reported:** Sep-Dec 2025
**Sources:** ai_roadmap (row 5)

---

#### STORY-02D-3: Platform Resiliency (SBIL433 / SBIL468)

**Issue Type:** Story
**Parent:** EPIC-02D
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** AI Platform Team
**Description:** Established a plan to restore the platform within 24 hours (C2 criticality). Done in Mar 2026.
**Business Impact:** C2 resiliency ensures the AI platform can recover from outages within an acceptable timeframe.
**Status:** Complete
**Date Reported:** Sep 2025 - Mar 2026
**Sources:** ai_roadmap (row 6)

---

## INIT-03: Developer Enablement & Agent Platform

**Issue Type:** Initiative
**Parent:** BPSPSM-52
**Fix Version:** CY26 Q2
**Priority:** Critical

### Description

#### Overview

The enterprise mandate for an agentic SDLC requires a fundamentally different developer platform than what exists today. Current platforms (OpenShift clusters, Mosaic, models.corp) were built for human-in-the-loop interactions and do not support the ephemeral, sandboxed, and scalable environments that autonomous agents require. Developers are crashing laptops running multi-agent systems locally, struggling to connect agents to enterprise data sources, and building duct-tape integrations because no seamless integration layer exists.

This Initiative consolidates all VOC items related to agent development environments, MCP platform and integrations, DevHub developer portal, and platform performance for developer workflows.

#### Goals

- Stand up a safe, ephemeral agent development environment by June Innovation Day
- Establish an MCP platform for standardized, secure agent-to-enterprise-system endpoints
- Improve DevHub as the primary self-service developer portal with full lifecycle management
- Deliver platform performance improvements (Docling speed, Jupyter access, deployment templates)

#### Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| R1 | Ephemeral agent development environment with quick-deploy templates (Python/Next.js) | Critical | Engineering leadership (Seth) |
| R2 | MCP platform with multi-tenancy, rate limiting, metrics, and ESS compliance | Critical | AI Platform Team |
| R3 | MCP servers for internal knowledge bases (The Source, IT Toolbox) | Major | Agentic Developers |
| R4 | DevHub custom dynamic plugins for request tracking and lifecycle management | Major | Workflow Developers |
| R5 | Hosted sandboxed namespaces for coding agents (behind VPN) | Critical | Engineering (Josh Boyer) |
| R6 | Self-service OpenShift pipeline for Python/LangGraph agent deployment | Major | Multiple developers |

#### Acceptance Criteria

- [ ] Agent development environment available with quick-deploy template by June Innovation Day
- [ ] MCP platform deployed with at least 2 internal knowledge base connectors
- [ ] DevHub supports end-to-end operational lifecycle tracking for service requests
- [ ] Hosted sandboxed namespaces available for at least 3 coding agent frameworks
- [ ] Docling latency reduced to acceptable thresholds (target TBD)
- [ ] At least 1 self-service OpenShift deployment template for Python agents

#### Customer Considerations

- Engineering leadership (Seth) has mandated the agentic platform as a Q2 deliverable
- Developers are successfully using Mosaic for rapid iteration but hitting walls at production scale
- Non-standard tooling preferences (Rust, Dino) must be accommodated alongside golden path
- Successful automation stories (43 days saved on Salesforce renewals) demonstrate clear ROI

---

### EPIC-03A: Agent Development Environment & Tooling

**Issue Type:** Epic
**Parent:** INIT-03
**Fix Version:** CY26 Q2
**Priority:** Critical

#### Description

The current IT platforms do not fit what developers need to build agents fast. Seth has requested a standardized enterprise-grade agentic platform. The plan has pivoted from building that platform immediately to executing a rapid, targeted POC -- Keith and Rich are standing up a net-new cluster dedicated specifically to agent development. Users are building agents locally, crashing laptops, and requesting OpenShift quick-deploy templates.

**Problem Statements:**
- No dedicated agent development cluster or environment
- Users crashing laptops running multi-agent systems due to RAM limits
- No quick-deploy button or self-service pipeline for Python/Next.js agents on OpenShift
- Agent tool (Analyze Agent) needs to migrate from individual laptops to IT OpenShift
- Developers bypassing standard golden path tools (preferring Rust, Dino)

---

#### STORY-03A-1: Evolve AI Platform into Agentic AI Platform

**Issue Type:** Story
**Parent:** EPIC-03A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** Seth (Engineering leadership)
**Description:** Seth requested a plan to standardize the numerous AI agents being developed across the board into an enterprise-grade agentic platform. Kieran to develop and present a plan. Integrate the agentic strategy into the existing AI Platform PR FAQ. Coordinate with other groups (e.g., Carl's group). Plan has pivoted from building enterprise-grade platform to executing a rapid, targeted POC. Keith and Rich are standing up a net-new cluster dedicated specifically to agent development.
**Business Impact:** Without a coordinated agentic platform, teams build fragmented, incompatible agent solutions that cannot scale or be governed.
**Status:** In Progress (POC cluster being stood up)
**Date Reported:** 1/28/2026
**Sources:** ai_requests (row 17)

---

#### STORY-03A-2: Agent Development Environment (Q2 requirement)

**Issue Type:** Story
**Parent:** EPIC-03A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** AI Platform Team
**Description:** Acknowledged that current platforms (OpenShift clusters, Mosaic, models.corp) do not fit what developers need to build agents fast. Must stand up a safe, ephemeral agent environment by June Innovation Day. Tom to draft a PRD for a v1.0. Open question: Will the Q2 Agent Environment include a streamlined quick-deploy template for Python/LangGraph agents on OpenShift?
**Business Impact:** June Innovation Day is a hard deadline. Without an agent environment, the event cannot showcase enterprise agentic capabilities.
**Status:** New Q2 Requirement (PRD being drafted)
**Date Reported:** Mar 2026
**Sources:** ai_roadmap (row 9)

---

#### STORY-03A-3: Hosted sandboxed namespaces for coding agents

**Issue Type:** Story
**Parent:** EPIC-03A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** Engineering -- Josh Boyer, Sudha Ponnaganti
**Description:** Hosted, sandboxed namespaces so people could run whatever coding agent they wanted in a place that is not on their laptops. For Codex and Claude Code, first-party access gives some of those options. For people that need to work behind the VPN or want to use opencode or similar, they do not have that right now (or local teams are standing it up on their own).
**Business Impact:** Developers working behind VPN have no hosted coding agent environment, forcing local execution or ad-hoc team-level infrastructure.
**Status:** Open
**Date Reported:** Q1 2026
**Sources:** ai_requests (row 2), ai_voc_highlights (row 2)

> **Deduplication:** Appears in both sheets. Consolidated.

---

#### STORY-03A-4: Local hardware crashing / need OpenShift templates

**Issue Type:** Story
**Parent:** EPIC-03A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Multiple developers (VOC interviews)
**Description:** Users are forced to run complex, multi-agent systems locally, which repeatedly crashes their laptops due to RAM limits. They overwhelmingly prefer to deploy on OpenShift for its flexibility, but lack an easy way onto the platform. They requested a quick-deploy button or self-service OpenShift pipeline specifically for Python/Next.js agents.
**Business Impact:** Laptop crashes disrupt developer productivity and create data loss risk. Quick-deploy templates would unblock agent development immediately.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 4)

---

#### STORY-03A-5: Analyze Agent Tool Migration to OpenShift

**Issue Type:** Story
**Parent:** EPIC-03A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI & PC Teams; Tom Benninger (working with Pathfinders group)
**Description:** Move the "Analyze Agent" tool from individual laptops to IT OpenShift. AI team to support the working group to host new models and hardware capacity. ESS compliance required immediately.
**Business Impact:** Running analysis agents on individual laptops is not scalable, secure, or compliant. Centralized hosting enables governance and shared access.
**Status:** In Progress (Tom working with Pathfinders)
**Date Reported:** 3/2/2026
**Sources:** ai_requests_tracker_pc (row 10), ai_requests (row 12)

> **Deduplication:** Appears in both sheets. Consolidated.

---

#### STORY-03A-6: Agentic Workflow Enablement (CI/CD agents)

**Issue Type:** Story
**Parent:** EPIC-03A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Michael Pruitt (Core Interop)
**Description:** Engineering lead requested support for specialized agents in CI/CD. Priyanka is taking this to the AI Platform roadmap to determine if TPM will provide standard agentic frameworks.
**Business Impact:** CI/CD agent standardization prevents each team from building their own agent framework, reducing duplication and improving quality.
**Status:** TBD
**Date Reported:** 2/11/2026
**Sources:** influencing (row 16)

---

#### STORY-03A-7: Non-Standard Tooling Preferences (Rust, Dino)

**Issue Type:** Story
**Parent:** EPIC-03A
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** AI Platform Developers (VOC interviews)
**Description:** Developers frequently bypass standard golden path software, preferring tools like Rust (its detailed error messaging helps AI correct itself during coding) and the Dino JavaScript runtime over Node for better web API integration. Complex agents, like a Chief of Staff agent, are being successfully built using Python, Next.js, and Cursor.
**Business Impact:** Understanding non-standard tooling preferences helps inform which deployment templates and runtime environments the agent platform must support.
**Status:** Open (informational)
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 18)

---

### EPIC-03B: MCP, Integrations & Workflow Routing

**Issue Type:** Epic
**Parent:** INIT-03
**Fix Version:** CY26 Q2
**Priority:** Critical

#### Description

The Model Context Protocol (MCP) is emerging as the standard for agent-to-system communication, but Red Hat lacks an enterprise MCP platform. Developers cannot connect agents to internal knowledge bases (The Source, IT Toolbox), lack a source of truth for MCP server configurations, and are building duct-tape integrations to core systems like ServiceNow and Salesforce. This epic also captures workflow routing needs (N8N) and SSO authentication gaps for data access.

**Problem Statements:**
- No enterprise MCP platform with multi-tenancy, rate limiting, and metrics
- No MCP servers for internal knowledge bases (The Source, IT Toolbox)
- No centralized source of truth for MCP server endpoints and configurations
- Duct-tape integrations to ServiceNow and Salesforce (CSV exports, scheduled scripts)
- OpenShift OAUTH proxy does not provide Red Hat SSO key for row-level security
- Need for centralized workflow routing (N8N) and Slack API access

> **Overlap Note:** MCP Server Security (STORY-02C-2) addresses the ESS compliance aspect of MCP.

---

#### STORY-03B-1: MCP (Model Context Protocol) Platform

**Issue Type:** Story
**Parent:** EPIC-03B
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** AI Platform Team
**Description:** Establish an MCP platform for standardized, secure endpoints. Compare IBM MCP gateway with internal security requirements. Document compliant patterns. Build platform for multi-tenancy, rate limiting, and metrics.
**Business Impact:** Without a governed MCP platform, every team builds its own agent-to-system connectors, creating security risk and duplication.
**Status:** Open
**Date Reported:** 2026 (no specific date)
**Sources:** ai_requests (row 25)

---

#### STORY-03B-2: MCP servers for internal knowledge bases

**Issue Type:** Story
**Parent:** EPIC-03B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Agentic Developers
**Description:** Developers are actively building autonomous agents but lack the necessary infrastructure (MCP servers) to easily connect those agents to internal knowledge bases like The Source or IT Toolbox. Without standardized IT-provided MCP servers, developers will waste time building redundant, insecure scrapers, or abandon the effort entirely. User quote: "Has anyone found an MCP server that can read source.redhat.com? ... being able to read content via an MCP tool here would be nice."
**Business Impact:** Agentic workflows cannot access enterprise context without MCP servers, severely limiting their utility.
**Status:** Open
**Date Reported:** 4/9/2026
**Sources:** dep_voc_highlights (row 2)

---

#### STORY-03B-3: Cursor & MCP source of truth for endpoints

**Issue Type:** Story
**Parent:** EPIC-03B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Agent / Workflow Developers
**Description:** Developers are actively trying to adopt cutting-edge AI tools (Cursor and MCP servers) but there is no centralized, up-to-date source of truth for internal connection endpoints or server configurations. User quote: "I am working in Cursor and I think I have an outdated MCP server. I am unable to establish a connection. Is there a source of truth for the correct one?"
**Business Impact:** Without reliable endpoint documentation, the AI-first SDLC initiative is blocked and the investment in premium developer tools is wasted.
**Status:** Open
**Date Reported:** Q4 2025
**Sources:** dep_voc_highlights (row 15)

---

#### STORY-03B-4: Duct-tape integrations for core IT systems

**Issue Type:** Story
**Parent:** EPIC-03B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Multiple developers (VOC interviews)
**Description:** Because there is no seamless integration layer for agents to interact with production systems like ServiceNow or Salesforce, users are resorting to painful workarounds, such as generating automated CSV reports and running scheduled scripts to pull them from Google Drive.
**Business Impact:** Manual workarounds are fragile, slow, and create security risks through uncontrolled data exports.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 6)

---

#### STORY-03B-5: Workflow Routing and Integrations (N8N)

**Issue Type:** Story
**Parent:** EPIC-03B
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Engineers (VOC interviews)
**Description:** Engineers expressed the need for centralized tool routing servers (like N8N) to handle workflows, better solutions for organizing notes/document storage, and read/search access to the enterprise Slack API.
**Business Impact:** Without centralized workflow routing, each team builds bespoke orchestration, creating maintenance burden and inconsistency.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 16)

---

#### STORY-03B-6: Data access requires Red Hat SSO (not just OAUTH)

**Issue Type:** Story
**Parent:** EPIC-03B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Agent builders (VOC interviews)
**Description:** Agent builders are struggling to connect their agents to enterprise data sources (like Snowflake). The current OpenShift OAUTH proxy does not provide the Red Hat SSO key required to enforce row-level security on external databases.
**Business Impact:** Without proper SSO integration, agents cannot access enterprise data securely, or bypass row-level security creating compliance violations.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 5)

---

### EPIC-03C: DevHub & Developer Portal

**Issue Type:** Epic
**Parent:** INIT-03
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

DevHub is positioned as the primary self-service developer portal, but VOC data reveals significant gaps. Teams migrating workflows from ServiceNow find DevHub lacks request tracking, team-level dashboards, and lifecycle management. The onboarding process fails silently with generic errors. Users want DevHub to catalog all enterprise services, not just Tech Platforms services. Setup configuration is inconsistent (endpoint URIs, token casing).

**Problem Statements:**
- DevHub lacks request tracking, dashboards, and lifecycle management needed for operational workflows
- Onboarding/import fails with generic 400 errors and no diagnostic information
- DevHub scope limited to TP services; users want enterprise-wide catalog
- Configuration inconsistencies (endpoint URIs, token bearer header casing)

---

#### STORY-03C-1: DevHub migration gaps (tracking, dashboards)

**Issue Type:** Story
**Parent:** EPIC-03C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Workflow Developers
**Description:** Teams attempting to migrate complex onboarding workflows (like provisioning models.corp API access) from ServiceNow to DevHub find that DevHub's default software template + orchestrator approach lacks essential operational features -- specifically good request tracking, team-level dashboards, and full lifecycle management. A SPIKE evaluation concluded that a Custom Dynamic Plugin can mitigate gaps more efficiently than the Software Template + Orchestrator approach.
**Business Impact:** If DevHub cannot replace ServiceNow for operational workflows, it fails as the primary self-service portal.
**Status:** Open (SPIKE completed, plugin approach recommended)
**Date Reported:** 4/9/2026
**Sources:** dep_voc_highlights (row 4)

---

#### STORY-03C-2: DevHub onboarding errors (400 errors, YAML)

**Issue Type:** Story
**Parent:** EPIC-03C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Platform Adopters
**Description:** The DevHub onboarding/import process fails silently or with generic 400 errors, leaving developers blind as to how to fix their catalog-info.yaml files. User quote: "It would be great to at least show which resource definition caused the import to fail."
**Business Impact:** Silent failures during onboarding deter teams from listing services, defeating the purpose of an enterprise catalog.
**Status:** Open
**Date Reported:** Q4 2025
**Sources:** dep_voc_highlights (row 14)

---

#### STORY-03C-3: DevHub Scope Limitations (enterprise-wide catalog)

**Issue Type:** Story
**Parent:** EPIC-03C
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** Platform Adopter / Architect
**Description:** Users and SREs want DevHub to map all enterprise service dependencies, rather than strictly limiting it to Tech Platforms services.
**Business Impact:** A limited catalog scope reduces DevHub's utility and keeps dependency mapping fragmented across multiple tools.
**Status:** Pending Decision
**Date Reported:** Q1 2026
**Sources:** dep_voc_detailed (row 7)

---

#### STORY-03C-4: Configuration Hurdles (endpoint URIs, token casing)

**Issue Type:** Story
**Parent:** EPIC-03C
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Core Interop Engineers
**Description:** Core Interop Engineers experienced trouble during initial setup, specifically with getting endpoint URIs correct and dealing with inconsistent casing requirements for the token bearer header.
**Business Impact:** Configuration inconsistencies slow onboarding and create unnecessary support burden.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 9)

---

### EPIC-03D: Platform Performance & Developer Experience

**Issue Type:** Epic
**Parent:** INIT-03
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

This epic captures a broad set of developer experience items including platform performance (Docling speed), tooling access (Jupyter Notebooks), deployment capabilities (agent use cases, quick-deploy), positive signals (sandbox success stories, automation ROI), and UI/sharing needs. These items inform the developer experience strategy for the agentic platform.

**Problem Statements:**
- Docling is slow on the platform; documentation confusion and login errors persist
- Users lack self-hosted Jupyter Notebook environments for model experimentation
- No easy way to share developed tools/agents with others beyond Git repos
- Business architects need web UIs to replace complex Excel calculators
- Successful agent use cases (ServiceNow automation, Salesforce renewals) demonstrate ROI but lack scaling path

---

#### STORY-03D-1: Improve Platform Speed and Performance (Docling)

**Issue Type:** Story
**Parent:** EPIC-03D
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Platform Team
**Description:** Users report Docling is slow on the platform. Docling has gone GA but has documentation confusion and login errors. Architect mitigations for latency, evaluate GCP (TPUs), update DevHub links and fix Web UI login, standardize API-first approach.
**Business Impact:** Slow document processing blocks AI workflows that depend on parsed enterprise documents.
**Status:** Open
**Date Reported:** 1/27 - 1/28/2026
**Sources:** ai_requests (row 18)

---

#### STORY-03D-2: Docling Access for Core Interop & Data/AI teams

**Issue Type:** Story
**Parent:** EPIC-03D
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Michael Pruitt (Core Interop), Karthikeyan Ramadas (Data/AI)
**Description:** Identified a high-demand use case for document parsing. Priyanka will help get the customers access to Docling.
**Business Impact:** Core Interop and Data/AI teams need document parsing capabilities to build AI workflows on enterprise documents.
**Status:** TBD
**Date Reported:** 2/11/2026
**Sources:** influencing (row 17a)

---

#### STORY-03D-3: CI/CD and Log Analysis (agentic QE workflows)

**Issue Type:** Story
**Parent:** EPIC-03D
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Core Interop Engineers (VOC interviews)
**Description:** Core Interop Engineers are trying to set up agentic workflows to automate quality checks, triage failed OpenShift CI tests, and classify failure causes using log ingestion, though they noted that parsing complex OpenShift CI YAML configurations remains a heavy burden.
**Business Impact:** Automating CI/CD triage reduces the time engineers spend on repetitive failure analysis, accelerating release cycles.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 14)

---

#### STORY-03D-4: Sandbox Success & Rapid Iteration (positive signal)

**Issue Type:** Story
**Parent:** EPIC-03D
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** AI Platform Developers (VOC interviews)
**Description:** Users praised Mosaic for enabling quick iteration and faster deployments than the Developer Sandbox, proving OpenShift is a viable platform for deploying graph databases at scale. Developers also reported going from a raw idea to a deployed, fully working solution in about an hour, aided by Claude's strong knowledge of Kubernetes.
**Business Impact:** Positive validation that the platform approach is sound when sandbox limits are not a constraint. Reinforces the case for extending sandbox duration.
**Status:** Open (informational -- positive signal)
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 17)

---

#### STORY-03D-5: Jupyter Notebook environment availability

**Issue Type:** Story
**Parent:** EPIC-03D
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Data Scientist / AI Experimenter
**Description:** Users want to build and experiment with models using standard industry tools (Jupyter Notebooks) but do not know if IT provides a sanctioned environment or where to find reference/educational material. User quote: "I want to check if we already have any self-hosted Jupyter Notebook setup or instance available for use."
**Business Impact:** Lack of discoverable toolchain documentation leads to duplicative efforts and increases security risks.
**Status:** Open
**Date Reported:** Q4 2025
**Sources:** dep_voc_highlights (row 16)

---

#### STORY-03D-6: UI Replacements & Shareability (Excel to web apps)

**Issue Type:** Story
**Parent:** EPIC-03D
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** Business Architects (VOC interviews)
**Description:** Business Architects are requesting new user interfaces to replace massive, complex Excel calculators that contain up to 48 sheets and are too difficult to use. Additionally, users highly desire the ability to easily share their developed tools and agents with others across the organization via a simple link, facilitating collaboration beyond just sharing code repositories in GitLab.
**Business Impact:** Excel-based tools are fragile, hard to maintain, and inaccessible to non-technical users. Web-based alternatives with sharing improve productivity and collaboration.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 23)

---

#### STORY-03D-7: Targeted Agent Use Cases (ServiceNow, chatbots)

**Issue Type:** Story
**Parent:** EPIC-03D
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Multiple teams (VOC interviews)
**Description:** Users are building targeted workflows such as IT automation agents designed to resolve ServiceNow ticket backlogs by extracting and processing document information. Other use cases include enterprise service chatbots that allow users to query microservices for information like customer invoices and inventory using natural language.
**Business Impact:** These use cases represent near-term ROI opportunities that validate the agent platform investment.
**Status:** Open (informational)
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 21)

---

#### STORY-03D-8: Automation Success Stories (Salesforce renewal SKUs)

**Issue Type:** Story
**Parent:** EPIC-03D
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Business Architecture team (VOC interviews)
**Description:** Within the business architecture team, members are excited to show off their work, creating a competitive camaraderie to build better tools. Demonstrating the value, one automated process for updating renewal SKUs in Salesforce saved an estimated 43 days of manual work.
**Business Impact:** 43 days of manual work saved is a concrete ROI proof point. This success story should be amplified to drive broader adoption.
**Status:** Open (informational -- success story)
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 20)

---

## INIT-04: Data Center Infrastructure

**Issue Type:** Initiative
**Parent:** BPSPSM-52
**Fix Version:** CY26 Q2
**Priority:** Major

### Description

#### Overview

Red Hat's data center infrastructure is undergoing significant transitions: Beaker is aging with stability issues and unclear ownership, MetalX is emerging as the bare metal platform but adoption is hampered by documentation gaps, Cluster Platform has lost features during the transition from Resource Hub, and strategic decisions are needed on OpenStack decommissioning, mainframe exits, and new platform readiness (Vera Rubin).

This Initiative consolidates all VOC items related to physical infrastructure, bare metal labs, cluster platforms, and data center strategy.

#### Goals

- Stabilize Beaker while defining a clear retirement path with development use case coverage
- Accelerate MetalX adoption through documentation, education, and hardware clarity
- Close Cluster Platform feature parity gaps with Resource Hub
- Define clear migration paths for OpenStack decommissioning and mainframe exits

#### Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| R1 | Resolve Beaker DB performance issues (530+ stuck jobs) | Critical | Sustaining Engineering |
| R2 | Comprehensive MetalX onboarding docs (kickstart templates, iDRAC credentials) | Major | Hardware Engineers |
| R3 | Clear documentation on MetalX vs Beaker vs Testing Farm boundaries | Major | XE Engineering groups |
| R4 | Cluster Platform bastion host for ESS-compliant SSH access | Major | Quick-query Support Engineers |
| R5 | OpenStack migration path with cost impact analysis | Major | Engineering Portfolio Leaders |
| R6 | EMEA Presales Telco lab setup via formal BPS intake | Major | Sales/Presales EMEA |

#### Acceptance Criteria

- [ ] Beaker job queue consistently below 100 stuck jobs
- [ ] MetalX DevHub docs include kickstart templates, iDRAC credential instructions, and GPU vs x86 scope
- [ ] Provisioning matrix published for MetalX vs Beaker vs Testing Farm
- [ ] Bastion host deployed for Cluster Platform SSH access
- [ ] OpenStack migration path document published with cost projections
- [ ] EMEA lab requirements reviewed and technical path confirmed

#### Customer Considerations

- Sustaining Engineering teams depend on Beaker for RHEL testing; instability directly impacts release cycles
- Beaker ownership confusion from repeated reorgs makes ticket routing nearly impossible
- EMEA Presales team proactively reached out to IT rather than building shadow infrastructure -- this engagement should be rewarded with responsive service
- OpenStack decommissioning pushes costs to Engineering budgets via Cluster Platform chargeback

> **Overlap Note:** BPSPSM-8 "OpenStack Migration Advisory" may overlap with STORY-04D-1. Verify scope before creating.

---

### EPIC-04A: Beaker Modernization & Retirement Path

**Issue Type:** Epic
**Parent:** INIT-04
**Fix Version:** CY26 Q2
**Priority:** Critical

#### Description

Beaker is experiencing chronic instability (530+ stuck jobs from DB overload), ownership confusion from repeated reorgs, and lacks granular utilization dashboards. Users struggle to file tickets correctly because they cannot identify which team owns which service. Meanwhile, the development use case for Beaker has no clear successor -- Testing Farm and MetalX address testing, but development workflows are unaccounted for. vSphere9 VMs are also failing, and the conserver tool needs replacement.

**Problem Statements:**
- 530+ jobs stuck due to DB query overload and logging demands
- Repeated IT reorgs make infrastructure ownership opaque to users
- Dashboard lacks granular hardware pool utilization data
- Development use case for Beaker has no defined successor platform
- vSphere9 VMs failing to power on after environment upgrade
- Conserver is minimally maintained with compliance issues

---

#### STORY-04A-1: Beaker 530+ Jobs Stuck / DB Overload

**Issue Type:** Story
**Parent:** EPIC-04A
**Fix Version:** CY26 Q2
**Priority:** Critical

**Source/Customer:** Infra & Test Engineers
**Description:** Beaker scheduler experiencing massive queues caused by excessive database queries and logging demands from specific user jobs, slowing the DB significantly. SRE to trace deadlock transactions and streamline recipes.
**Business Impact:** Stuck jobs directly block RHEL sustaining engineering testing, impacting release quality and timelines.
**Status:** In Progress
**Date Reported:** Feb-Mar 2026
**Sources:** dep_voc_detailed (row 4)

---

#### STORY-04A-2: Beaker ownership confusion (reorgs & ticket routing)

**Issue Type:** Story
**Parent:** EPIC-04A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Sustaining Engineering
**Description:** Constant IT reorganizations and the lack of central, complete knowledge bases make the underlying infrastructure a black box. When services break, users do not know who owns what, so they just throw tickets over the wall. User quote: "The 'beaker team' or 'it org handling infra' has reorged so many times... it is impossible for me to understand which service is owned by which team at a specific point of time to file the ticket correctly."
**Business Impact:** High TTR (Time-to-Resolution). Engineers cannot route tickets accurately, blocking critical sustaining workflows.
**Status:** Open
**Date Reported:** Q4 2025
**Sources:** dep_voc_highlights (row 11)

---

#### STORY-04A-3: Beaker dashboard utilization visibility

**Issue Type:** Story
**Parent:** EPIC-04A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Sustaining Engineering
**Description:** Test engineers lack granular visibility into hardware pool utilization, preventing them from identifying specific lab bottlenecks and shifting workloads effectively. User quote: "My request here would be to extend the [Beaker] dashboard to also show utilization, load and queue time for specific machine pools."
**Business Impact:** Inefficient hardware allocation impacts RHEL release cycles. Granular telemetry needed to justify targeted hardware investments.
**Status:** Open
**Date Reported:** Q4 2025
**Sources:** dep_voc_highlights (row 14a)

---

#### STORY-04A-4: Development Use Case for Beaker

**Issue Type:** Story
**Parent:** EPIC-04A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Steven Whitehouse; Priyanka Sharma investigating
**Description:** Various efforts exist to manage the Testing use case for Beaker (Testing Farm for cloud, MetalX for on-prem), but it is not clear what effort there is to manage the Development use case. If Beaker is to be retired, this needs to be addressed. Priyanka is taking Steven's feature list to the MetalX team to see if she can get engagement.
**Business Impact:** Retiring Beaker without addressing the development use case will leave a significant gap in developer workflows.
**Status:** Open (under investigation)
**Date Reported:** 1/27/2026
**Sources:** influencing (row 9)

---

#### STORY-04A-5: vSphere9 VMs Failing to Power On

**Issue Type:** Story
**Parent:** EPIC-04A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Infra & Test Engineers
**Description:** VMware machines on vSphere9 fail to power on following a recent environment upgrade (DCO-1306).
**Business Impact:** Failed VMs block testing workflows that depend on VMware environments.
**Status:** Pending (triage DCO-1306)
**Date Reported:** 3/25/2026
**Sources:** dep_voc_detailed (row 5)

---

#### STORY-04A-6: Conserver replacement

**Issue Type:** Story
**Parent:** EPIC-04A
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** Tommy Williams, Andrew Heath, Andrew Stephenson
**Description:** Conserver is minimally maintained and has many issues, including customer-based and compliance-based. Tommy's team is looking for customer engagement to understand how they use the tool and what the important features are, in order to look for a replacement.
**Business Impact:** A compliance-failing tool creates audit risk. Understanding current usage is prerequisite to finding a viable replacement.
**Status:** Loss (minimal BPS influence so far; Tommy pursuing independently)
**Date Reported:** 2/24/2026
**Sources:** influencing (row 20)

---

### EPIC-04B: MetalX & Bare Metal Labs

**Issue Type:** Epic
**Parent:** INIT-04
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

MetalX is the emerging bare metal as a service platform, but adoption is hampered by documentation gaps (no kickstart templates, missing iDRAC credentials), unclear scope boundaries (GPU vs x86), and hardware delivery delays (RDU4 Dell). The EMEA Presales Telco team has proactively requested a dedicated lab through proper channels. RISC-V hardware support is also needed for new architecture work.

**Problem Statements:**
- No kickstart templates or iDRAC credential documentation in DevHub docs
- Unclear boundary between MetalX, Beaker, and Testing Farm
- MetalX scope (GPU-focused BMaaS) not clearly communicated
- RDU4 Dell hardware delayed, impacting lab readiness
- EMEA Presales needs dedicated lab in European data center
- RISC-V hardware needed for new ISA support

---

#### STORY-04B-1: EMEA Presales Telco dedicated hardware lab

**Issue Type:** Story
**Parent:** EPIC-04B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Sales / Presales Telco Area (EMEA)
**Description:** The EMEA Presales Telco team needs to stand up their own dedicated hardware lab in a Red Hat data center to support Telco sales initiatives. They have available funds and actively want to partner with Tech Platforms (avoiding shadow IT). The initial request was for Beaker hardware, but the team believes MetalX with new hardware hosted in a European data center is the better fit. Being pushed through formal BPS intake process: requirement review, domain consultation, cross-functional validation, internal alignment. User quote: "They do not want to go off and build something without us (Hurray!)."
**Business Impact:** Telco sales initiatives require dedicated lab infrastructure. Proactive engagement from the sales team should be supported to prevent shadow IT.
**Status:** In Progress (formal intake)
**Date Reported:** 5/4/2026
**Sources:** dep_voc_highlights (row 1)

---

#### STORY-04B-2: MetalX onboarding docs gaps (kickstart, iDRAC)

**Issue Type:** Story
**Parent:** EPIC-04B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Hardware / Accelerator Engineer
**Description:** New platform adopters lack fundamental how-to examples (like kickstart templates) and basic operational knowledge (iDRAC credentials) in the official DevHub docs. User quote: "I reviewed if there is any ISO file, and I could not find it. Is any common space to upload ISO...? Do you have any example of any kickstart file?"
**Business Impact:** Without onboarding examples, users cannot deploy systems on MetalX, creating intense frustration and heavy 1:1 Slack support burden.
**Status:** Open
**Date Reported:** Q1 2026
**Sources:** dep_voc_highlights (row 8)

---

#### STORY-04B-3: MetalX vs Beaker vs Testing Farm clarity

**Issue Type:** Story
**Parent:** EPIC-04B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Engineering groups (XE)
**Description:** Engineering groups requested information on limits, policies, and exact boundaries to plan utilization across MetalX, Beaker, and Testing Farm. Share DevHub docs and host education session for XE leaders.
**Business Impact:** Without clear boundaries, teams waste time requesting resources from the wrong platform or building workarounds.
**Status:** In Progress
**Date Reported:** 3/2/2026
**Sources:** dep_voc_detailed (row 6)

---

#### STORY-04B-4: MetalX x86 Awareness (GPU vs general)

**Issue Type:** Story
**Parent:** EPIC-04B
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Infra & Test Engineers
**Description:** Need to clearly communicate that MetalX is currently focused on BMaaS for GPUs (Project Voyager/AI), not general x86 capacity. Update PR/FAQ and hosting documentation to clarify MetalX hardware scope.
**Business Impact:** Misunderstanding MetalX scope leads to misrouted requests and unmet expectations.
**Status:** Pending Update
**Date Reported:** 2/27/2026
**Sources:** dep_voc_detailed (row 8)

---

#### STORY-04B-5: RDU4 Dell Readiness (hardware delays)

**Issue Type:** Story
**Parent:** EPIC-04B
**Fix Version:** CY26 Q1
**Priority:** Major

**Source/Customer:** Engineering Portfolio Leader
**Description:** RDU4 AI rack arrivals are delayed. The lab is "technically available" in Nov but the Dell systems that make up 98% of the lab are delayed until December (late 2025/early 2026 timeline).
**Business Impact:** Hardware delays push back MetalX onboarding schedules and block teams waiting for GPU infrastructure.
**Status:** Blocked / Delayed
**Date Reported:** Late 2025/Early 2026
**Sources:** dep_voc_detailed (row 11)

---

#### STORY-04B-6: RISC-V hardware support

**Issue Type:** Story
**Parent:** EPIC-04B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Engineering: Base OS team
**Description:** RISC-V is being set up as a new supported ISA for RHEL. Brian A and Gavin engaged to find workable solutions for PoC. See TECHPLAT-278.
**Business Impact:** Day-1 RISC-V hardware readiness is required for RHEL architecture support roadmap.
**Status:** Win (solutions being explored)
**Date Reported:** 3/13/2026
**Sources:** influencing (row 21)

---

### EPIC-04C: Cluster Platform & OpenShift Infrastructure

**Issue Type:** Epic
**Parent:** INIT-04
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

The transition from Resource Hub to Cluster Platform has introduced friction. Shared clusters and direct SSH access were removed for ESS compliance, but users lack a bastion host workaround. Feature parity gaps exist (missing OCP versions, SDN/OVN options). Developers building platform-level operators lack self-service provisioning for long-running development clusters. ServiceNow is the bottleneck for cluster access.

**Problem Statements:**
- Lost shared clusters and SSH access due to ESS compliance with no workaround provided
- Feature parity gaps: missing OCP versions, SDN/OVN options vs Resource Hub
- No self-service provisioning for persistent dev clusters (manual SNOW requests)
- Access documentation gaps -- users redirected to new clusters without onboarding docs

---

#### STORY-04C-1: Cluster Platform lost features (SSH, shared clusters)

**Issue Type:** Story
**Parent:** EPIC-04C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Quick-Query Support Engineers
**Description:** Decommissioning of Resource Hub removed "shared clusters" and direct SSH access. Users complaining about ESS compliance blocking rapid troubleshooting. Deploy a hardened bastion host as workaround and communicate ESS policy limitations.
**Business Impact:** Lost SSH access slows troubleshooting, directly impacting support response times for critical issues.
**Status:** In Progress (bastion host being deployed)
**Date Reported:** Feb-Mar 2026
**Sources:** dep_voc_detailed (row 7a)

---

#### STORY-04C-2: Cluster Platform parity gaps (OCP versions, SDN/OVN)

**Issue Type:** Story
**Parent:** EPIC-04C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Infra & Test Engineers
**Description:** Users are questioning why Resource Hub is being decommissioned before Cluster Platform reaches feature parity (specifically missing OCP versions, SDN/OVN options, and SSH access). Review Jira ITRPS-326 feature requests and prioritize critical missing capabilities.
**Business Impact:** Decommissioning without parity forces users to work without capabilities they depend on, creating friction and workarounds.
**Status:** In Progress
**Date Reported:** Jan-Mar 2026
**Sources:** dep_voc_detailed (row 9)

---

#### STORY-04C-3: Self-service dev cluster provisioning friction

**Issue Type:** Story
**Parent:** EPIC-04C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Platform Engineers
**Description:** Developers building platform-level operators lack self-service provisioning for long-running development clusters, relying on manual ServiceNow requests and informal Slack chats. User needs "namespace crud" and "clusterissuer resource for webhook certs" for Dataverse CRDs but was left waiting multiple days across sprints for SNOW ticket prioritization.
**Business Impact:** Manual IT gatekeeping directly impacts developer velocity. Self-service paths reduce idle waiting and accelerate platform feature delivery.
**Status:** Open
**Date Reported:** Q1 2026
**Sources:** dep_voc_highlights (row 5)

---

#### STORY-04C-4: Cluster access documentation gaps

**Issue Type:** Story
**Parent:** EPIC-04C
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Platform Engineer / Operator Developer
**Description:** Developers are frequently redirected to new cluster environments by IT support but are not provided with clear, self-service documentation on how to request access or onboard. User quote: "is there any process documented, that I can follow?"
**Business Impact:** Relying on tribal knowledge slows development cycles and increases IT support overhead.
**Status:** Open
**Date Reported:** Q1 2026
**Sources:** dep_voc_highlights (row 10)

---

### EPIC-04D: Data Center Strategy & Migrations

**Issue Type:** Epic
**Parent:** INIT-04
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

Strategic data center decisions are needed across multiple fronts: OpenStack decommissioning (with cost impact from Cluster Platform chargeback), RDU2 mainframe exit planning, Vera Rubin readiness in traditional hyperscalers, and labs hardware installation turnaround. These items impact Engineering budgets and roadmaps.

**Problem Statements:**
- OpenStack decommissioning pushes costs to Engineering budgets via Cluster Platform chargeback
- RDU2 mainframes need exit plan (z15 decomm agreed for CY27)
- Engineering wants Vera Rubin availability timelines in traditional hyperscalers
- Slow turnaround on hardware installation (months of waiting for lab teams)
- Scale Labs move met with zero engagement

> **Overlap Note:** BPSPSM-8 "OpenStack Migration Advisory" likely overlaps with STORY-04D-1. Review before creating to avoid duplication.

---

#### STORY-04D-1: OSP Migration Path (OpenStack decommission)

**Issue Type:** Story
**Parent:** EPIC-04D
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Engineering Portfolio Leaders
**Description:** OpenStack is being decommissioned. IT's recommendation is to move OSP workloads to Cluster Platform, but CP utilizes a chargeback model which massively impacts budgets. Need to define clear migration paths and address the OpEx cost impact. Align with Engineering Directors on DC footprint vs cloud migration budget realities.
**Business Impact:** Unplanned cost shifts to Engineering budgets create friction and resistance to migration. Clear cost projections enable informed decision-making.
**Status:** Paused / In Progress
**Date Reported:** Jan-Mar 2026
**Sources:** dep_voc_detailed (row 12)

> **Existing Ticket Overlap:** Review against BPSPSM-8 "OpenStack Migration Advisory" for scope overlap.

---

#### STORY-04D-2: Slow Turnaround on New Hardware Installation

**Issue Type:** Story
**Parent:** EPIC-04D
**Fix Version:** CY26 Q1
**Priority:** Major

**Source/Customer:** Steven Whitehouse; Dennis Gilmore
**Description:** Two labs hardware install escalations. Steven has hardware that has been in RDU3 for months waiting for the labs team to finish installing. Had to escalate twice. Found out that Mary's team e-wasted expensive drives months ago without notifying the customer. Second request from Dennis Gilmore.
**Business Impact:** Months of delay on hardware installation blocks critical sustaining engineering workflows and wastes hardware investment.
**Status:** Win (escalation got attention; drives issue surfaced)
**Date Reported:** 1/27/2026
**Sources:** influencing (row 10)

---

#### STORY-04D-3: RDU2 Mainframes Exit

**Issue Type:** Story
**Parent:** EPIC-04D
**Fix Version:** CY26 Q3
**Priority:** Major

**Source/Customer:** Peter Martuccelli, Dennis Gregorovic, Dennis Gilmore
**Description:** A plan needs to be made regarding getting the two mainframes out of RDU2 and where their requirements can be met in the future. Already have broad agreement that the z15 in RDU2 can be decommissioned in CY27.
**Business Impact:** Mainframe exit planning is needed to avoid stranded assets and ensure continuity for dependent workloads.
**Status:** TBD
**Date Reported:** 1/27/2026
**Sources:** influencing (row 11)

---

#### STORY-04D-4: Vera Rubin in Traditional Hyperscalers

**Issue Type:** Story
**Parent:** EPIC-04D
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** Public Cloud customers (Engineering)
**Description:** One of two main feedback points from Public Cloud customer outreach is that Engineering is keen to understand what the roadmaps are for traditional hyperscalers' offerings of Vera Rubin.
**Business Impact:** Understanding Vera Rubin availability in hyperscalers informs Engineering roadmaps and reduces uncertainty about platform transitions.
**Status:** TBD
**Date Reported:** 3/1/2026
**Sources:** influencing (row 24)

---

#### STORY-04D-5: Vera Rubin Day-0 Public Cloud availability

**Issue Type:** Story
**Parent:** EPIC-04D
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Alexander Lougovski (Public Cloud)
**Description:** Request to understand when Vera Rubin will be available with traditional hyperscalers. Day-0 support will be rushed based on finding any available solution. Teams also want to know when they can "normalize" workflows.
**Business Impact:** Day-0 Vera Rubin availability determines when teams can begin migrating and standardizing cloud workflows.
**Status:** TBD
**Date Reported:** 3/19/2026
**Sources:** feature_requests (row 1)

---

#### STORY-04D-6: Scale Labs Move

**Issue Type:** Story
**Parent:** EPIC-04D
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Andy Bond
**Description:** Zero interest in engaging with feedback from internal teams. Standoff attitude of basically expecting the customer to solve their own problems whilst unwilling to engage them on a mutually agreeable solution.
**Business Impact:** Failed engagement on Scale Labs leaves the customer without support and creates resentment.
**Status:** Loss
**Date Reported:** 11/5/2025
**Sources:** influencing (row 5)

---

## INIT-05: Database & Data Services

**Issue Type:** Initiative
**Parent:** BPSPSM-52
**Fix Version:** CY26 Q2
**Priority:** Major

### Description

#### Overview

AI developers need specialized database capabilities -- graph databases for RAG contexts and knowledge graphs, vector databases for embedding-based retrieval, and curated data sources for training and querying. Standard relational databases are insufficient for these use cases. Users are building their own database services (shadow IT), and the Database team is conducting POV/POC work for graph DB management. Simultaneously, business teams struggle with data scattered across 50+ locations, making AI-driven business intelligence unreliable.

#### Goals

- Standardize graph and vector database offerings for AI workloads
- Provide validated, persistent OpenShift templates for graph databases (e.g., Oxygraph)
- Reduce data fragmentation by supporting data curation workflows
- Enable natural language query interfaces for business data (Sales chatbots)

#### Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| R1 | Validated OpenShift templates for graph databases (Oxygraph or equivalent) | Major | AI Developers |
| R2 | Vector database offering for RAG pipelines | Major | Database team |
| R3 | Formal articulation of graph/vector DB requirements from Database team | Major | Gavin Edwards |
| R4 | Data curation support for consolidating 50+ data sources | Normal | Business teams |
| R5 | Natural language query interface for Sales data | Normal | Sales Representatives |

#### Acceptance Criteria

- [ ] At least 1 graph database template available as persistent OpenShift deployment
- [ ] Vector database POV/POC completed with recommendation
- [ ] Database team requirements document published
- [ ] Customer survey completed with actionable findings
- [ ] Data curation strategy documented for at least 1 business domain

#### Customer Considerations

- Shadow IT risk: customers are already building their own database services
- Database team is proactively conducting POV/POC work -- this momentum should be supported
- Data quality issues mean AI query results are often inconsistent; curation is a prerequisite
- Sales chatbot use case has high visibility with business leadership

---

### EPIC-05A: Graph & Vector Database Standardization

**Issue Type:** Epic
**Parent:** INIT-05
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

AI developers need graph and vector databases for RAG and knowledge graph use cases, but no standardized, IT-supported offerings exist. Users are deploying their own graph databases on Mosaic and building vector DB solutions as shadow IT. The Database team is conducting POV/POC work for graph DB management and has initiated a customer survey. Requirements need to be formally articulated.

**Problem Statements:**
- Standard relational databases failing for RAG contexts
- No validated, persistent OpenShift templates for graph databases
- Customers building their own vector DB solutions (shadow IT)
- Database team needs to formally articulate graph/vector DB requirements
- No cluster scanning results to assess current shadow DB deployments

---

#### STORY-05A-1: Graph Database Standardization (Oxygraph for RAG)

**Issue Type:** Story
**Parent:** EPIC-05A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** AI Developers (VOC interviews)
**Description:** Standard relational databases are failing for RAG contexts. AI Developers need validated, persistent OpenShift templates for graph databases (like Oxygraph) to build AI Wikipedias.
**Business Impact:** Without standardized graph DB offerings, developers deploy unmanaged instances, creating operational and security risk.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 7)

---

#### STORY-05A-2: AI database drivers and graph/vector DB support

**Issue Type:** Story
**Parent:** EPIC-05A
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Database team; Gavin Edwards (coordinator)
**Description:** Database team receiving requests for graph and vector databases for RAG. Gavin Edwards to ask DB team to formally articulate the problem. Priyanka to check Velocity tracker for similar requests. Vector DB: customers building the database services themselves (shadow IT). Graph DB: customers may be running their own. DB team is doing a POV and POC for graph DB management. Cluster scanning results needed for follow-up with Kieran.
**Business Impact:** Formal requirements articulation enables the platform team to build the right solution rather than reacting to individual ad-hoc requests.
**Status:** In Progress (POV/POC ongoing)
**Date Reported:** 3/26/2026
**Sources:** ai_requests (row 7a)

---

#### STORY-05A-3: Database Customer Survey

**Issue Type:** Story
**Parent:** EPIC-05A
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Anil Prodduturi (Database team); Gavin Edwards (advisor)
**Description:** Anil approached Gavin about his plan to send out surveys to Database customers (and non-customers). Gavin gave advice centered around driving engagement by careful targeting of recipients and associated messaging. Anil has incorporated most (if not all) of the feedback into his plan.
**Business Impact:** Customer surveys provide structured input for database service prioritization and validate demand signals.
**Status:** Win (feedback incorporated into survey plan)
**Date Reported:** 4/23/2026
**Sources:** influencing (row 22)

---

### EPIC-05B: Data Curation & Business Intelligence

**Issue Type:** Epic
**Parent:** INIT-05
**Fix Version:** CY26 Q3
**Priority:** Normal

#### Description

Before AI agents can deliver business value, the underlying data must be curated and consolidated. Users report data scattered across 50+ locations, inconsistent AI query results, and a business culture running on "spreadsheets, duct tape, and bubble gum." Sales teams want natural language chatbots for customer data, and AI Project Leads want to connect business intelligence extraction to Jira.

**Problem Statements:**
- Data scattered across 50+ locations requiring manual curation before AI use
- AI query results from curated data are often inconsistent
- Business culture dependent on spreadsheets and manual processes
- Sales teams want natural language data access but data quality prevents it
- AI Project Leads want automated BI extraction connected to Jira

---

#### STORY-05B-1: Business Sprawl & Data Curation (50 sources)

**Issue Type:** Story
**Parent:** EPIC-05B
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** Business teams (VOC interviews)
**Description:** Users highlighted the urgent need to fix disorganized business states to alleviate the stigma that the organization runs on "spreadsheets, duct tape, and bubble gum." Before agents can be built, specialists must manually curate data from up to 50 different places into a single location, and early testing showed that AI query results from this data were often inconsistent.
**Business Impact:** Poor data quality makes AI tools unreliable, undermining trust and adoption. Data curation is a prerequisite to AI-driven business intelligence.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 19)

---

#### STORY-05B-2: Business Intelligence Extraction (AI for Jira)

**Issue Type:** Story
**Parent:** EPIC-05B
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** AI Project Leads (VOC interviews)
**Description:** AI Project Leads are aiming to use AI to extract business intelligence from reports and connect those customer needs directly to existing Jira issues. This is more of a goal than an immediate pain point.
**Business Impact:** Automated BI-to-Jira linkage would close the loop between customer needs and engineering prioritization.
**Status:** Open (aspirational)
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 15)

---

#### STORY-05B-3: Sales Data Chatbots (natural language queries)

**Issue Type:** Story
**Parent:** EPIC-05B
**Fix Version:** CY26 Q3
**Priority:** Normal

**Source/Customer:** Sales Representatives (VOC interviews)
**Description:** Sales Representatives want to replace manual filter-value searches with natural language chatbots to access customer data easily. This is more of a goal than a pain point.
**Business Impact:** Natural language access to customer data would reduce time-to-insight for sales conversations and improve customer engagement quality.
**Status:** Open (aspirational)
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 13a)

---

## INIT-06: Customer Engagement & Influence

**Issue Type:** Initiative
**Parent:** BPSPSM-52
**Fix Version:** CY26 Q2
**Priority:** Major

### Description

#### Overview

BPS maintains a systematic approach to tracking customer engagement outcomes, influence attempts (wins and losses), and organizational enablement across Tech Platforms. This Initiative consolidates the engagement tracking data, observability platform migration challenges, and cross-functional coordination items that do not fit cleanly into the technology-focused initiatives above but are critical to the VoC program's effectiveness.

The wins/losses data provides valuable signal on where BPS influence is effective and where engagement approaches need to change. Observability migration items (Splunk to Sumo Logic) affect a broad developer population and represent a significant compliance/cost risk.

#### Goals

- Track and analyze wins/losses to improve BPS influence effectiveness
- Support smooth observability platform migration (Splunk to Sumo Logic/Datadog)
- Drive organizational adoption of AI tools and standard platforms
- Establish service provider/consumer framework for Tech Platforms

#### Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| R1 | Wins/Losses tracking system with outcome analysis | Major | BPS team |
| R2 | Clear observability onboarding path for new services | Major | Platform Adopters |
| R3 | Fixed Sumo Logic training materials and access procedures | Major | Application Developers |
| R4 | Service Provider vs Consumer framework for Tech Platforms | Major | Sudha Ponnaganti |
| R5 | Standardized service documentation in GitLab | Normal | Gavin Edwards |

#### Acceptance Criteria

- [ ] Wins/Losses tracked in Jira with quarterly analysis reports
- [ ] Observability onboarding guide published for net-new services
- [ ] Sumo Logic training links fixed and access request process documented
- [ ] Service Provider/Consumer framework draft completed
- [ ] At least 3 service teams have documentation in GitLab

#### Customer Considerations

- Multiple engagement losses suggest the need for revised engagement approaches
- Observability migration has hard contract deadlines -- Splunk overages or monitoring gaps if migration stalls
- ServiceNow routing complexity creates friction across all IT interactions (not just observability)
- Engineering buy-in requires demonstrating AI tool value for specific daily tasks

---

### EPIC-06A: Wins/Losses Tracking & Influence Outcomes

**Issue Type:** Epic
**Parent:** INIT-06
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

BPS tracks engagement outcomes with Engineering customers across multiple domains. This epic captures specific influence attempts and their outcomes, providing signal on where BPS engagement is effective and where it is not. The data includes communication reviews, hardware tracking, mainframe strategy, and vendor engagement.

**Problem Statements:**
- Multiple engagement losses (Scale Labs, hardware tracking, GPUaaS) indicate customer disengagement or internal resistance
- Wins (AAP cleanup, LDAP sunset, Opus 4.6) demonstrate effective influence when properly executed
- Need systematic analysis of why engagements succeed or fail

---

#### STORY-06A-1: Cluster Platform Pre Go-Live Communication

**Issue Type:** Story
**Parent:** EPIC-06A
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** Internal (BPS review)
**Description:** Priyanka's rewriting of large parts of the email was utilized but otherwise none of BPS advice was acted upon.
**Business Impact:** Failed influence on go-live communication may have contributed to user confusion during Cluster Platform transition.
**Status:** Loss
**Date Reported:** 10/10/2025
**Sources:** influencing (row 1)

---

#### STORY-06A-2: IBM Systems Engagement Strategy

**Issue Type:** Story
**Parent:** EPIC-06A
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Peter Martuccelli, Dennis Gregorovic, Dennis Gilmore
**Description:** Managed to build momentum on senior leadership agreeing on an engagement strategy. Brian Cinque has presented to some Engineering leaders. Looking for Engineering to put forward a rep to work with IT across all mainframe-related challenges.
**Business Impact:** Cross-functional alignment on mainframe strategy prevents duplicative efforts and ensures Engineering needs are met.
**Status:** TBD
**Date Reported:** 10/28/2025
**Sources:** influencing (row 2)

---

#### STORY-06A-3: AAP.corp Resources Cleanup Communication

**Issue Type:** Story
**Parent:** EPIC-06A
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** Internal (BPS review)
**Description:** Jan took Priyanka/Gavin's advice at large and reconsidered their approach to contacting the customers about AAP resource cleanup.
**Business Impact:** Improved communication approach reduces customer friction during resource cleanup operations.
**Status:** Win
**Date Reported:** 10/30/2025
**Sources:** influencing (row 3)

---

#### STORY-06A-4: Konflux Dependency Mapping

**Issue Type:** Story
**Parent:** EPIC-06A
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Shai Revivo, Jeff Burke, Eyal Edri
**Description:** Agreement in principle from Engineering leads to work on dependency mapping. Gavin shared The Tool capabilities with Dennis Gregorovic. Working on 2 threads: CRQ tracking and longer-term tracking with The Tool.
**Business Impact:** Dependency mapping enables better release planning and reduces unplanned downstream impact.
**Status:** TBD
**Date Reported:** 11/4/2025
**Sources:** influencing (row 4)

---

#### STORY-06A-5: Steven Whitehouse Hardware Tracking Use Cases

**Issue Type:** Story
**Parent:** EPIC-06A
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** Steven Whitehouse
**Description:** Zero interest in following up from internal teams. Steven presented material in the IP Planning meeting and was responded to with hostility on the "negative" messaging.
**Business Impact:** Failed engagement leaves hardware tracking needs unaddressed and creates negative relationship dynamics.
**Status:** Loss
**Date Reported:** 11/11/2025
**Sources:** influencing (row 6)

---

#### STORY-06A-6: GPUaaS Engagement

**Issue Type:** Story
**Parent:** EPIC-06A
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** Aviran Badli
**Description:** BPS engagement with Aviran has ceased due to Aviran ceasing to engage.
**Business Impact:** Lost engagement on GPUaaS leaves the initiative without BPS input.
**Status:** Loss
**Date Reported:** 1/22/2026
**Sources:** influencing (row 8)

---

### EPIC-06B: Organizational Adoption & Enablement

**Issue Type:** Epic
**Parent:** INIT-06
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

Organizational challenges extend beyond technology. Teams need help with AI adoption (buy-in from non-AI-using teams), establishing service provider/consumer frameworks, standardizing documentation, and communicating platform changes (LDAP sunset, Terraform). These items represent the human and process side of platform adoption.

**Problem Statements:**
- Teams that have not used AI tools lack understanding of how to apply them to daily tasks
- Tech Platforms lacks a clear service provider/consumer framework
- Service documentation is scattered; no standard for GitLab-based documentation
- Data utilization metrics for services are not standardized or automated
- Terraform plans unclear despite Engineering interest

---

#### STORY-06B-1: Organizational Buy-in & AI Adoption

**Issue Type:** Story
**Parent:** EPIC-06B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Multiple teams (VOC interviews)
**Description:** A major roadblock is gaining organizational buy-in from teams that have not yet used AI tools like Gemini. Successful AI adoption relies on educating people to individualize the tools, showing them how the technology can augment their specific daily remedial tasks.
**Business Impact:** Without targeted adoption enablement, the AI-first mandate stalls in teams that do not see the relevance to their work.
**Status:** Open
**Date Reported:** Q1 2026 (VOC highlight)
**Sources:** ai_voc_highlights (row 19a)

---

#### STORY-06B-2: Service Provider vs Consumer Framework

**Issue Type:** Story
**Parent:** EPIC-06B
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Sudha Ponnaganti and team (Engineering)
**Description:** Transition Tech Platforms from a passive gateway to a strategic engineering partner. Establish a clear service-provider interface separating TP governance from engineering consumption. Transform the user lifecycle (solution discovery, automated onboarding, proactive feedback loops) into consistent, repeatable product features. Reduce the lack of transparency and awareness that currently drive shadow IT.
**Business Impact:** Without a service provider framework, Tech Platforms remains reactive and Engineering builds shadow infrastructure due to perceived unresponsiveness.
**Status:** TBD
**Date Reported:** 3/10/2026
**Sources:** influencing (row 19)

---

#### STORY-06B-3: Standardising Service Documentation in GitLab

**Issue Type:** Story
**Parent:** EPIC-06B
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Gavin Edwards (internal initiative)
**Description:** Many use cases for having/moving documentation to GitLab. Some teams moving already. Seth agrees on a standard in principle. Currently polling service owners to understand current efforts and standards.
**Business Impact:** Standardized documentation in GitLab improves discoverability and reduces tribal knowledge dependency.
**Status:** TBD
**Date Reported:** 4/1/2026
**Sources:** influencing (row 23)

---

#### STORY-06B-4: Data Utilisation Metrics for Services

**Issue Type:** Story
**Parent:** EPIC-06B
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Gavin Edwards and service owners
**Description:** WIP. Began engaging service owners on producing standard automated utilization metrics for incorporation into the dashboard. Met with Danka to understand the process.
**Business Impact:** Utilization metrics enable data-driven decisions about service investment and capacity planning.
**Status:** TBD (in progress)
**Date Reported:** 4/1/2026
**Sources:** influencing (row 24a)

---

#### STORY-06B-5: Legacy LDAP Sunset Communication

**Issue Type:** Story
**Parent:** EPIC-06B
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** Brian King, Dennis Gregorovic
**Description:** Successfully used the Tech Platforms-Secure Flow QBR to socialize the August 20th Legacy LDAP Sunset timeline and clarify Engineering's questions.
**Business Impact:** Clear communication of sunset timeline enables Engineering to plan migration and avoid disruption.
**Status:** Win
**Date Reported:** 2/9/2026
**Sources:** influencing (row 15)

---

#### STORY-06B-6: Terraform (Engineering inquiry)

**Issue Type:** Story
**Parent:** EPIC-06B
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Eyal Edri; Martin Moucka (interested)
**Description:** Eyal enquired about IT's plan around Terraform. Currently no plans, but no customers have asked for it. Martin is interested in talking to Eyal. After initial query, appears to have gone quiet, although Martin's team is pursuing Terraform nonetheless.
**Business Impact:** Engineering interest in Terraform suggests a potential future platform need.
**Status:** Loss (engagement went quiet)
**Date Reported:** 2/9/2026 (date format unclear)
**Sources:** influencing (row 14)

---

### EPIC-06C: Observability Platform Migration

**Issue Type:** Epic
**Parent:** INIT-06
**Fix Version:** CY26 Q2
**Priority:** Major

#### Description

The mandatory Splunk-to-Sumo Logic migration is creating significant friction for application developers. Training materials are broken (eLearning links go to FAQs), migration instructions do not match actual configurations, users do not know how to request Sumo Logic access, there is no OpenShift-specific Sumo Logic guidance, and there is confusion about whether to use SignalFx or Datadog for metrics. Missed migration deadlines risk vendor cost overages or loss of monitoring visibility.

**Problem Statements:**
- Sumo Logic training links redirect to FAQ instead of actual training
- Mass-emailed migration instructions do not match tracking spreadsheet configuration
- No Sumo Logic + OpenShift documentation for dashboards
- Confusion about SignalFx vs Datadog for net-new services
- Users cannot figure out how to request Sumo Logic access
- AI adoption reporting via Dataverse has broken access request forms

---

#### STORY-06C-1: Sumo Logic vs Datadog vs SignalFx Confusion

**Issue Type:** Story
**Parent:** EPIC-06C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Platform Adopters
**Description:** Users migrating to Datadog want to know if they should still push metrics to SignalFx for net-new services or bypass it to avoid rebuilding dashboards later. Need to publish a clear observability onboarding path and user guide.
**Business Impact:** Confusion about the target observability stack leads to wrong tool adoption, wasted migration effort, and double dashboard maintenance.
**Status:** Pending
**Date Reported:** 3/3/2026
**Sources:** dep_voc_detailed (row 1)

---

#### STORY-06C-2: Sumo Logic Training Material Missing

**Issue Type:** Story
**Parent:** EPIC-06C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Platform Adopters; Application Developers
**Description:** The "self-paced eLearning" link on the Source page redirects to an FAQ instead of actual training for fundamentals and API guides. Users do not know how to request access. User quote: "The 'self-paced eLearning' link takes me to a portal that's just an FAQ?"
**Business Impact:** Broken training materials stall the migration. Users fly blind without proper observability knowledge.
**Status:** In Progress (links being updated)
**Date Reported:** 3/24/2026
**Sources:** dep_voc_detailed (row 2), dep_voc_highlights (row 7)

> **Deduplication:** Appears in both dep_voc_detailed and dep_voc_highlights. Consolidated.

---

#### STORY-06C-3: Splunk vs Sumo Logic Routing (split endpoints)

**Issue Type:** Story
**Parent:** EPIC-06C
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Platform Adopters
**Description:** Request for separate endpoints to forward logs only to Splunk or only to Sumo Logic to test log optimization safely. Need to evaluate split routing rules at the collector level and confirm feasibility with ITML team.
**Business Impact:** Without split routing, teams cannot safely test Sumo Logic ingestion without risking production Splunk visibility.
**Status:** Pending
**Date Reported:** 3/3/2026
**Sources:** dep_voc_detailed (row 3)

---

#### STORY-06C-4: Splunk-to-Sumo migration instructions broken

**Issue Type:** Story
**Parent:** EPIC-06C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Application Developers
**Description:** The mass-emailed instructions do not match the actual configuration of the tracking spreadsheet, preventing teams from identifying their assets or reporting their migration status. User quote: "The email says... Change View, then please click on your cost center... BUT in Data-> Change View the IT Hybrid Cloud view is not listed."
**Business Impact:** If self-service instructions are broken, users abandon the effort, risking vendor overages or monitoring gaps.
**Status:** Open
**Date Reported:** Q1 2026
**Sources:** dep_voc_highlights (row 6a)

---

#### STORY-06C-5: Sumo Logic + OpenShift documentation gap

**Issue Type:** Story
**Parent:** EPIC-06C
**Fix Version:** CY26 Q2
**Priority:** Normal

**Source/Customer:** Application Developers
**Description:** Developers migrating to Sumo Logic lack platform-specific guidance on how to bridge the new tool with Red Hat's container infrastructure (OpenShift). User quote: "Wondering if there's any Sumo Logic documentation specific to OpenShift that I could use in order to develop dashboards for my applications?"
**Business Impact:** Generic vendor training is insufficient. Tailored internal documentation is required for monitoring operational health in OpenShift.
**Status:** Open
**Date Reported:** Q1 2026
**Sources:** dep_voc_highlights (row 9)

---

#### STORY-06C-6: AI Adoption Reporting (Dataverse access broken)

**Issue Type:** Story
**Parent:** EPIC-06C
**Fix Version:** CY26 Q2
**Priority:** Major

**Source/Customer:** Engineering Managers
**Description:** Engineering managers are blind to their team's AI adoption rates, and the primary data portal (Dataverse) has broken access request forms, preventing them from viewing the dashboards. User quote: "Is there reporting that management can look at to understand AI adoption in their org?" When directed to Dataverse: "Submit Access Request is always grayed out."
**Business Impact:** Leadership cannot measure ROI, enforce the AI-first mandate, or justify AI spending if they cannot see adoption metrics.
**Status:** Open
**Date Reported:** Q1 2026
**Sources:** dep_voc_highlights (row 4a)

---

### EPIC-06D: Konflux & Engineering Support

**Issue Type:** Epic
**Parent:** INIT-06
**Fix Version:** CY26 Q2
**Priority:** Normal

#### Description

Konflux-related support items including bandwidth improvements and IBM Cloud support alignment. These represent cross-functional coordination wins between IT and Engineering.

**Problem Statements:**
- Bandwidth constraints to Dallas site impacting Konflux performance
- IBM Cloud support level needed alignment across IT and Engineering

---

#### STORY-06D-1: Konflux Bandwidth and Support Issues

**Issue Type:** Story
**Parent:** EPIC-06D
**Fix Version:** CY26 Q1
**Priority:** Normal

**Source/Customer:** Eyal Edri, Michael Cada
**Description:** Agreed plan on improving bandwidth to Dallas site. Agreement across IT and Engineering about moving IBM Cloud support to C2.
**Business Impact:** Improved bandwidth and aligned support levels ensure Konflux platform reliability for Engineering teams.
**Status:** Win
**Date Reported:** 2026 (date not specified)
**Sources:** influencing (row 22a)

---

## Appendix: Items Not Mapped (Informational)

The following source data rows were intentionally excluded from the ticket hierarchy:

1. **User Personas sheet (8 rows):** These are persona definitions, not VOC items. They inform the Stories but do not represent individual requests. Persona names are referenced in Stories where applicable.

2. **Empty rows in ai_requests (rows 3-4):** No data present.

3. **ServiceNow routing complexity (dep_voc_highlights row 12):** Captured as context in STORY-04A-2 (Beaker ownership confusion) rather than a separate Story, as the root cause is the same (infrastructure ownership opacity).

---

## Deduplication Summary

The following items were identified as duplicates across sheets and consolidated into single Stories:

| Consolidated Story | Source Sheets | Notes |
|---|---|---|
| STORY-01A-1 (Scale models.corp) | ai_requests, ai_voc_highlights | Identical text |
| STORY-01B-1 (Claude Code Enterprise) | ai_requests_tracker_pc, ai_requests | Slightly different detail; merged |
| STORY-01B-6 (Halt Anthropic/OpenAI) | ai_requests_tracker_pc, ai_requests | Same item, different status updates |
| STORY-01C-1 (Gemini Vertex Tokens) | ai_requests_tracker_pc, ai_requests | Same item |
| STORY-01D-1 (GPU Capacity) | ai_requests_tracker_pc, ai_requests | Same item, different detail level |
| STORY-01E-1 (openwork/opencode models) | ai_requests_tracker_pc, ai_requests | Same item |
| STORY-02C-1 (Sovereign AI NAPS) | ai_requests_tracker_pc, ai_requests | Same item |
| STORY-02C-3 (RACI) | ai_requests_tracker_pc, ai_requests | Same item |
| STORY-03A-3 (Hosted sandboxed namespaces) | ai_requests, ai_voc_highlights | Same item |
| STORY-03A-5 (Analyze Agent) | ai_requests_tracker_pc, ai_requests | Same item |
| STORY-06C-2 (Sumo Logic Training) | dep_voc_detailed, dep_voc_highlights | Same issue from different angles |

**Total source rows:** 144
**Duplicates removed:** 11
**Empty rows excluded:** 2
**Persona definitions excluded:** 8
**Contextual items absorbed into related Stories:** 2
**Unique items mapped to Stories:** 121
