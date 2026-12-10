# Enterprise Catalog Manager (ECM) — Product Overview

## 1. Executive Summary

**Enterprise Catalog Manager (ECM)** is a cloud-native, centralized Product and Service Catalog platform designed for telecommunications operators and digital service providers. By decoupling commercial product definitions from underlying network and IT resource specifications, ECM enables product teams to design, validate, and launch complex offerings—such as 5G enterprise slices, dedicated fiber, and multi-play bundles—without requiring custom code deployments in downstream billing or fulfillment systems.

---

## 2. Core Architectural Principles

ECM implements a **SID-aligned (Shared Information/Data Model)** and **TM Forum Open API** architecture built around three primary design pillars:

* **Single Source of Truth:** Consolidates commercial pricing, eligibility rules, technical service blueprints, and resource mappings into one versioned repository consumed at runtime by commerce, CPQ, order orchestration, and billing engines.
* **Commercial-to-Technical Decoupling:** Separates market-facing **Product Offerings** from technical **Customer-Facing Services (CFS)** and **Resource-Facing Services (RFS)**, allowing network engineers to evolve infrastructure independently of commercial packages.
* **Isolated Project Workspaces:** Supports parallel catalog development through time-bounded design projects with automated conflict detection, dependency validation, and atomic promotion to runtime environments.

---

## 3. Functional Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        Design-Time Authoring                            │
│  [Catalog Studio UI]    [Project Workspaces]    [Validation & Governance]│
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ Atomic Publish / Versioning
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     Enterprise Catalog Manager (ECM)                    │
│                                                                         │
│  ┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────┐  │
│  │ Commercial Catalog  │  │  Technical Catalog  │  │  Pricing & Rule │  │
│  │ • Product Offerings │  │  • Product Specs    │  │  • Tariffs/MRC  │  │
│  │ • Bundles & Groups  │  │  • CFS / RFS Specs  │  │  • Eligibility  │  │
│  └─────────────────────┘  └─────────────────────┘  └─────────────────┘  │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ TM Forum Open APIs (TMF620 / TMF633)
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
┌───────────────┐           ┌───────────────┐           ┌───────────────┐
│ Digital Store │           │  Order Care   │           │ Billing & OCS │
│   & CPQ       │           │    (EOC)      │           │               │
└───────────────┘           └───────────────┘           └───────────────┘
```

### 3.1 Layer Responsibilities

| Layer | Key Capabilities |
| :--- | :--- |
| **Commercial Catalog** | Defines sellable `ProductOffering` entities, bundle cardinalities, promotional campaigns, channel visibility, and customer segment eligibility. |
| **Technical Catalog** | Models reusable `ProductSpecification`, `CustomerFacingServiceSpecification` (CFSS), and `ResourceFacingServiceSpecification` (RFSS) templates along with configurable characteristics. |
| **Pricing & Rules Engine** | Manages one-time charges (OTC), monthly recurring charges (MRC), usage-based tariffs, tax categories, and declarative qualification rules. |
| **Governance & Runtime Distribution** | Enforces referential integrity across entity lifecycles (`In Design` → `Active` → `Launched` → `Retired`) and exposes low-latency REST APIs and event streams to consuming OSS/BSS applications. |

---

## 4. Catalog Modeling Hierarchy

ECM structures catalog entities in a four-tier hierarchy that bridges commercial intent and network execution:

1. **Product Offering:** The commercial item presented to customers (e.g., *Enterprise Dedicated Fiber 1 Gbps*), binding a specification to pricing and validity dates.
2. **Product Specification:** The functional definition of the product, specifying allowable bandwidth profiles, SLA tiers, and technical attributes.
3. **Customer-Facing Service (CFS):** The service abstraction delivered to the subscriber (e.g., *Enterprise Internet Access CFS*), encapsulating service-level parameters.
4. **Resource-Facing Service (RFS):** The atomic network or IT component (e.g., *Optical Access Port RFS*, *IPv4/IPv6 Subnet RFS*) executed by domain orchestrators.

---

## 5. Lifecycle Governance and Integration Interfaces

### 5.1 Entity Lifecycle States

| State | Description | Runtime Behavior |
| :--- | :--- | :--- |
| `In Design` | Entity is editable inside an isolated project workspace. | Not visible to external commerce or order capture systems. |
| `Active` | Entity passed validation and is published to the shared catalog. | Available for internal testing, pre-launch staging, and dependency linking. |
| `Launched` | Commercial offering is live for customer acquisition. | Exposed to digital channels, CPQ, and order orchestration APIs. |
| `Retired` | Offering is withdrawn from new sales. | Blocked for new acquisitions; retained for active subscriber modifications and renewals. |

### 5.2 Supported Integration Standards

* **TMF620 — Product Catalog Management API:** Exposes commercial offerings, categories, specifications, and pricing structures over REST/JSON.
* **TMF633 — Service Catalog Management API:** Publishes CFS and RFS specifications for service orchestration and inventory alignment.
* **Catalog Event Notifications:** Emits asynchronous webhook events (`ProductOfferingCreateEvent`, `ProductOfferingStateChangeEvent`) to invalidate downstream caches upon catalog publication.
