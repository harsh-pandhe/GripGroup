<div align="center">

# GRIP — Infrastructure Generative Design System

**Multi-objective generative alignment design for highways, railways, and pipelines on SRTM/PostGIS with Ray + Celery compute.**

<p>
  <img src="https://img.shields.io/badge/Domain-Generative_Civil_Design-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Phase_9_%C2%B7_105_Passing_Tests-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `GripGroup`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `GripGroup-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Designing multi-kilometer highway, railway, or pipeline corridors across hilly terrain involves evaluating thousands of cut-and-fill, gradient, curvature, and environmental exclusion trade-offs—far beyond single-PC scripts.

### The Solution
**GRIP (`GripGroup`)** is a multi-tenant generative geospatial design platform combining **FastAPI**, **React 19**, **PostGIS + SRTM DEMs**, **distributed Ray + Celery** optimization clusters, prepaid credit-ledger billing, and QGIS-verified **LandXML** exports.

### Key Capabilities
- **Multi-Objective Corridor Generation**: Optimizes horizontal/vertical alignments against terrain, grade, cut-fill, and exclusion constraints.
- **Distributed Compute & Tenancy**: Multi-tenant RBAC, distributed Ray workers, Celery task queues, and prepaid credit-ledger billing (Phase 9).
- **CAD/GIS Interoperability**: Standards-compliant LandXML exports verified directly in QGIS.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Current Phase** | `Phase 9 (v0.9.0+)` | Multi-tenant RBAC, distributed Ray clusters, Celery queues, and credit-ledger billing |
| **Automated Tests** | `105 passing tests` | Covers geospatial constraints, tenancy isolation, and optimization pipelines |
| **GIS Output** | `QGIS-verified LandXML` | Exports production horizontal/vertical alignments directly to civil CAD/GIS |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  UI["React 19 Design Studio"] --> API["FastAPI Multi-Tenant Control Plane"]
  API --> Queue["Celery + Distributed Ray Optimization"]
  Queue --> GIS["PostGIS / SRTM Terrain -> LandXML Export"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Eng as Engineer (React 19 UI)
  participant API as FastAPI + Credit Ledger
  participant Queue as Celery + Ray Cluster
  participant GIS as PostGIS / SRTM + LandXML
  Eng->>API: Submit corridor bounds & design constraints
  API->>API: Verify RBAC & reserve compute credits
  API->>Queue: Dispatch multi-objective Ray optimization
  Queue->>GIS: Sample SRTM/PostGIS & generate LandXML
  GIS-->>Eng: Deliver Pareto alignments & QGIS-ready LandXML
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Scoped: Corridor Bounds & Constraints
  Scoped --> Metered: Credit Ledger Hold
  Metered --> Optimizing: Distributed Ray Execution
  Optimizing --> Exported: LandXML Generated & Settled
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Terrain & Constraints** | PostGIS + SRTM | Queries elevation rasters, slope penalties, and spatial exclusion polygons. |
| **Distributed Compute** | Ray + Celery Workers | Scales multi-objective alignment searches asynchronously across worker nodes. |
| **Multi-Tenant Control Plane** | FastAPI + Credit Ledger | Organization RBAC, job metering, prepaid credit ledger, and React 19 UI. |

### Technology Stack
`Python 3.11+` `FastAPI` `React 19` `PostGIS` `SRTM DEM` `Ray` `Celery` `LandXML`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Phase 8 Multi-Tenant RBAC** | `Completed` | Organization isolation and role-based access control. |
| **Phase 9 Distributed Ray & Credit Billing** | `Completed` | Ray clusters, Celery queues, and prepaid credit ledger. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Published public architecture overview and release log; optimization engine and billing code remain private.

### v0.9.0 Distributed Compute & Billing (2026-07-09)
- Implemented multi-tenant RBAC, distributed Ray clusters, Celery queues, and prepaid credit-ledger billing.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>What formats does GRIP export?</strong></summary>

Standards-compliant LandXML verified in QGIS, ready for civil CAD workflows.

</details>

<details>
<summary><strong>Where is the private codebase?</strong></summary>

Maintained privately in `GripGroup-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

