<div align="center">

# GRIP — Infrastructure Generative Design System

**Multi-objective generative alignment design for highways, railways, and pipelines on SRTM/PostGIS with Ray + Celery compute.**

<p>
  <img src="https://img.shields.io/badge/Status-Phase_9_%C2%B7_105_Passing_Tests-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `GripGroup`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `GripGroup-core`.

## Overview

GRIP: AI-driven generative design system for linear civil infrastructure (highways, railways, pipelines) using SRTM/PostGIS, distributed Ray clusters, Celery, and LandXML export. Public docs.

## Key Capabilities

- **Multi-Objective Corridor Generation**: Optimizes horizontal/vertical alignments against terrain, grade, cut-fill, and exclusion constraints.
- **Distributed Compute & Tenancy**: Multi-tenant RBAC, distributed Ray workers, Celery task queues, and prepaid credit-ledger billing (Phase 9).
- **CAD/GIS Interoperability**: Standards-compliant LandXML exports verified directly in QGIS.

## High-Level Architecture

```mermaid
flowchart LR
  UI["React 19 Design Studio"] --> API["FastAPI Multi-Tenant Control Plane"]
  API --> Queue["Celery + Distributed Ray Optimization"]
  Queue --> GIS["PostGIS / SRTM Terrain -> LandXML Export"]
```

## Technology Stack

| Component / Technology |
|---|
| `Python 3.11+` |
| `FastAPI` |
| `React 19` |
| `PostGIS` |
| `SRTM DEM` |
| `Ray` |
| `Celery` |
| `LandXML` |

## Latest Updates

### v0.9.0 Distributed Compute & Billing (2026-07-09)
- Implemented multi-tenant RBAC, distributed Ray clusters, Celery queues, and prepaid credit-ledger billing.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
