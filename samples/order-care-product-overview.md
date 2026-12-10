# Enterprise Order Care (EOC) — Product Overview

## 1. Introduction

**Enterprise Order Care (EOC)** is a cloud-native, catalog-driven Order Management System (OMS) designed for end-to-end order capture, decomposition, orchestration, and fulfillment across telecommunications and digital service provider environments.

Built around TM Forum Open API standards, EOC coordinates automated service provisioning workflows alongside manual work queues across BSS, OSS, and network domains. By decoupling commercial product definitions from technical resource execution, the platform accelerates time-to-market for multi-service bundles, enterprise connectivity, and 5G/IoT offerings while maintaining real-time order visibility.

### 1.1 Audience and Scope

This document provides a high-level architectural and functional overview of Enterprise Order Care for:

* **Solution Architects and System Integrators** designing end-to-end BSS/OSS fulfillment topologies.
* **Technical Product Managers and Business Analysts** evaluating catalog-driven order orchestration capabilities.
* **Operations and DevOps Engineers** planning cloud-native deployment, observability, and exception handling workflows.

---

## 2. Key Capabilities

EOC manages the complete order lifecycle from pre-order validation to post-fulfillment billing synchronization:

* **Catalog-Driven Order Automation:** Dynamically generates execution plans at runtime by reading product, service, and resource specifications from the centralized **Enterprise Catalog Manager (ECM)**, eliminating hardcoded workflow logic for new commercial offers.
* **Order Negotiation and Pre-Validation:** Evaluates eligibility, pricing rules, bundle dependencies, discounts, and resource availability prior to committing an order to downstream fulfillment.
* **Multi-Layer Order Decomposition:** Translates high-level commercial customer orders into granular service-facing and resource-facing technical tasks executed in parallel or sequence.
* **Fallout and Exception Management:** Detects technical timeouts, downstream system errors, and data validation failures in real time, routing affected orders to automated retry policies or prioritized manual work queues.
* **Hybrid Automated and Manual Orchestration:** Coordinates asynchronous API calls to network orchestrators alongside human-in-the-loop tasks (such as field technician dispatch, document verification, and enterprise site surveys) within a single unified process model.
* **Batch, Multi-Site, and Complex Hierarchy Support:** Processes bulk B2B/IoT orders, multi-location enterprise rollouts, and parent-child order dependencies with coordinated milestone synchronization.
* **End-to-End Status Tracking and Analytics:** Publishes real-time state change notifications to upstream CRM/commerce channels and provides operational dashboards for SLA tracking, bottleneck analysis, and fallout root-cause reporting.

---

## 3. Functional Architecture

Enterprise Order Care follows a modular, layered orchestration architecture aligned with TM Forum Business Process Framework (eTOM) and Information Framework (SID) principles.

```text
+-----------------------------------------------------------------------+
|                    Upstream Channels (CRM, Portal, CPQ)               |
+-----------------------------------+-----------------------------------+
                                    | TM Forum Open APIs (REST/JSON)
                                    v
+-----------------------------------------------------------------------+
|                       Enterprise Order Care (EOC)                     |
|                                                                       |
|  +-----------------------+     +-----------------------------------+  |
|  | Customer Order        |     | Orchestration & Process Engine    |  |
|  | Management (COM)      |---->| - Dynamic Execution Plan Builder  |  |
|  | - Capture & Validation|     | - Dependency & Milestone Control  |  |
|  | - Decomposition       |     | - State Machine & Rollback        |  |
|  +-----------------------+     +-----------------+-----------------+  |
|                                                  |                    |
|  +-----------------------+     +-----------------v-----------------+  |
|  | Fallout & Worklist    |<----| Service Order Management (SOM)    |  |
|  | Management            |     | - CFS/RFS Task Routing            |  |
|  | - Exception Policies  |     | - Downstream Adapter Mediation    |  |
|  | - Manual Task Queues  |     +-----------------+-----------------+  |
+--------------------------------------------------|--------------------+
                                                   |
         +-----------------------------------------+
         |                                         |
         v                                         v
+------------------------+              +-------------------------------+
| Enterprise Catalog     |              | Downstream OSS / Network      |
| Manager (ECM)          |              | - Network Orchestrators       |
| - Product/Service Specs|              | - Inventory & Charging (OCS)  |
| - Decomposition Rules  |              | - Billing & Activation        |
+------------------------+              +-------------------------------+
```

### 3.1 Core Functional Layers

| Layer / Component | Primary Responsibilities |
| :--- | :--- |
| **Customer Order Management (COM)** | Handles order ingestion, schema validation, commercial decomposition, order amendment/cancellation (in-flight changes), and customer-facing status aggregation. |
| **Service Order Management (SOM)** | Manages Customer-Facing Service (CFS) and Resource-Facing Service (RFS) orders, sequencing technical provisioning steps across network domains. |
| **Orchestration & Process Engine** | Executes catalog-derived workflows, evaluates conditional branching rules, manages parallel task execution, and enforces compensation/rollback flows. |
| **Fallout & Worklist Manager** | Captures business and technical exceptions, applies configurable auto-retry thresholds, and assigns unresolved tasks to operations queues based on role and SLA priority. |
| **Integration & Adapter Layer** | Provides standardized REST/JSON (TM Forum compliant), SOAP, and event-streaming connectors for CRM, CPQ, Inventory, Charging, and Service Assurance systems. |

---

## 4. Packaging and Modular Value Packs

EOC is structured into modular application packages that allow operators to deploy standalone order orchestration or a combined Configure-Price-Quote (CPQ) and fulfillment suite:

1. **Core Orchestration Foundation:** Provides the runtime Orchestration Framework, Service Registry, Process Controller, and modeling studio for defining business rules and integration flows.
2. **Customer Order Manager (COM) Package:** Delivers commercial order capture, quote-to-order conversion, order enrichment, and customer-level lifecycle tracking.
3. **Service Order Manager (SOM) Package:** Adds technical service decomposition, resource reservation coordination, and network activation orchestration.
4. **Configure, Price, Quote (CPQ) Package:** Enables guided product configuration, real-time pricing calculation, and commercial bundle validation prior to order submission.
5. **Enterprise Project Manager (Optional Add-On):** Extends order management with multi-site project tracking, milestone scheduling, and bulk B2B rollout coordination.

---

## 5. Order Lifecycle and Execution Flow

A standard fulfillment lifecycle in EOC progresses through five deterministic stages:

1. **Capture and Validation:** Upstream channels submit a Customer Order payload via REST API. EOC validates payload syntax, customer eligibility, and catalog compatibility.
2. **Decomposition:** Based on rules defined in Enterprise Catalog Manager, EOC decomposes commercial product offerings into constituent CFS and RFS work items and resolves inter-task dependencies.
3. **Orchestration and Provisioning:** The Process Engine schedules tasks in topological order, invoking downstream inventory reservation, network activation, and charging/billing interfaces.
4. **Exception and Fallout Handling:** If a downstream system returns an error or exceeds a response SLA timeout, the Fallout Manager intercepts the failure, executes configured retry policies, or routes the task to a manual intervention queue without blocking unrelated order branches.
5. **Completion and Notification:** Once all child tasks reach a terminal `Completed` state, EOC aggregates final service identifiers, updates product inventory, and dispatches completion events to upstream BSS and billing systems.

---

## 6. Cloud-Native Deployment Architecture

Enterprise Order Care is engineered for containerized, cloud-native operation on **Kubernetes** platforms:

* **Microservices Topology:** Core orchestration, API gateways, worklist services, and adapter workers run as stateless, horizontally scalable containers managed via Helm charts.
* **Persistence Layer:** Transactional order state, audit trails, and process checkpoints are stored in high-availability relational database clusters deployed on dedicated virtual machines or managed database services.
* **Observability and Operations:** Exposes Prometheus-compatible metrics, structured JSON logs, and distributed tracing headers to support automated autoscaling, SLA alerting, and end-to-end transaction diagnostics.
* **High Availability and Zero-Downtime Upgrades:** Supports active-active multi-zone deployment with rolling container updates and schema-compatible API versioning.
