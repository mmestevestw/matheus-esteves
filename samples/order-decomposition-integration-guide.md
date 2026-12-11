# Catalog-Driven Order Decomposition & Fulfillment Integration Guide

## 1. Purpose and Scope

This guide explains how upstream commerce channels and downstream network orchestrators integrate with **Enterprise Order Care (EOC)** to submit customer orders, track multi-layer service decomposition, and handle asynchronous provisioning callbacks and fallout exceptions.

### Prerequisites

* Access to the EOC Northbound REST API (`/om/CustomerOrderManagement/v4`).
* Active product offerings published in **Enterprise Catalog Manager (ECM)** with valid CFS/RFS decomposition mappings.
* Registered webhook callback endpoint capable of receiving TLS-encrypted `POST` notifications.

---

## 2. End-to-End Decomposition Model

When an upstream channel submits a commercial **Customer Order**, EOC queries ECM at runtime to resolve the commercial offering into technical work items across three abstraction layers:

```text
Commercial Layer       Customer Order (ProductOffering: Dedicated Fiber 1 Gbps)
                                      │
                                      ▼  [Runtime Catalog Lookup]
Service Layer          Customer-Facing Service (CFS: Enterprise Internet Access)
                                      │
                       ┌──────────────┴──────────────┐
                       ▼                             ▼
Resource Layer   RFS: Optical Access Port      RFS: IPv4/IPv6 Subnet Allocation
                 (Network Orchestrator)        (IPAM / Inventory System)
```

1. **Product Order Item:** Captures commercial terms, pricing, customer account ID, and installation address.
2. **Customer-Facing Service (CFS):** Represents the service experience subscribed by the customer, independent of underlying vendor hardware.
3. **Resource-Facing Service (RFS):** Represents atomic network or IT provisioning actions executed by downstream domain controllers.

---

## 3. Submitting a Customer Order

Send a `POST` request to create and initiate orchestration for a customer order. Include an `Idempotency-Key` header to safely retry requests after network timeouts without creating duplicate orders.

```http
POST /om/CustomerOrderManagement/v4/productOrder
Authorization: Bearer <access_token>
Content-Type: application/json
Idempotency-Key: 9b2e4f10-7c3a-4d8e-9f12-3a4b5c6d7e8f
```

### Request Payload

```json
{
  "externalId": "CRM-ORD-2026-88412",
  "priority": "1",
  "requestedCompletionDate": "2026-07-01T18:00:00Z",
  "relatedParty": [
    {
      "id": "CUST-904821",
      "role": "Customer",
      "name": "Acme Logistics S.A."
    }
  ],
  "productOrderItem": [
    {
      "id": "10",
      "action": "add",
      "quantity": 1,
      "productOffering": {
        "id": "po-ent-fiber-1g-001",
        "name": "Enterprise Dedicated Fiber 1 Gbps"
      },
      "product": {
        "productCharacteristic": [
          {
            "name": "BandwidthProfile",
            "value": "1000Mbps_Symmetrical"
          },
          {
            "name": "SiteAddressId",
            "value": "ADDR-RJ-55019"
          }
        ]
      }
    }
  ]
}
```

### Synchronous Acknowledgment (`201 Created`)

EOC validates schema compliance and catalog eligibility synchronously, returning the assigned order identifier and initial `acknowledged` state:

```json
{
  "id": "eoc-ord-771290",
  "href": "/om/CustomerOrderManagement/v4/productOrder/eoc-ord-771290",
  "externalId": "CRM-ORD-2026-88412",
  "state": "acknowledged",
  "orderDate": "2026-06-15T15:04:12Z"
}
```

---

## 4. Order State Lifecycle

Orders progress through deterministic lifecycle states. Upstream channels should subscribe to state-change events rather than polling `GET` endpoints.

| State | Category | Description |
| :--- | :--- | :--- |
| `acknowledged` | Non-Terminal | Order passed initial schema validation and is queued for decomposition. |
| `inProgress` | Non-Terminal | Decomposition completed; child CFS/RFS tasks are actively executing. |
| `held` | Non-Terminal | Execution paused due to a business hold, pending customer dependency, or unresolved fallout task. |
| `completed` | Terminal | All child services and resources are provisioned and synchronized with billing/inventory. |
| `cancelled` | Terminal | Order was cancelled in-flight and compensating rollback actions have completed. |
| `failed` | Terminal | Unrecoverable technical or validation error prevented fulfillment. |

---

## 5. Asynchronous Webhook Notifications

EOC dispatches HTTP `POST` events to the registered listener URL whenever an order transitions state or encounters an operational exception.

### Sample State-Change Event (`ProductOrderStateChangeEvent`)

```json
{
  "eventId": "evt-559102",
  "eventTime": "2026-06-15T15:12:45Z",
  "eventType": "ProductOrderStateChangeEvent",
  "event": {
    "productOrder": {
      "id": "eoc-ord-771290",
      "externalId": "CRM-ORD-2026-88412",
      "state": "completed",
      "completionDate": "2026-06-15T15:12:44Z"
    }
  }
}
```

> **Delivery Guarantee:** Webhook consumers must return an HTTP `200` or `204` response within **5 seconds**. If delivery fails, EOC retries using exponential backoff (`10s`, `30s`, `2m`, `10m`) before routing the event to a dead-letter queue.

---

## 6. Fallout Handling and Operational Troubleshooting

When a downstream OSS adapter fails or times out, EOC isolates the failing RFS task without terminating healthy parallel branches.

### Common Fallout Scenarios and Resolution Procedures

| Error Code | Symptom | Root Cause | Recommended Action |
| :--- | :--- | :--- | :--- |
| `EOC-SOM-504` | RFS task stuck in `held` after 3 automatic retries | Downstream Network Orchestrator did not respond within the configured SLA window (30s). | Verify south-bound adapter connectivity, inspect target NE health, and trigger **Retry Task** from the Worklist UI or API. |
| `EOC-INV-409` | IPv4 subnet allocation rejected | Target site pool exhausted in IPAM inventory. | Assign an alternate subnet pool in the manual fallout task payload and resume execution. |
| `EOC-CAT-422` | Decomposition aborted before RFS creation | Referenced `ProductOffering` lacks an active CFS mapping for the requested region. | Publish the missing regional CFS association in ECM and resubmit the order. |
