# Enterprise Order Care (EOC) — Customer Order Management REST API

## 1. Overview

The **Customer Order Management REST API** provides programmatic endpoints to submit, inspect, amend, and cancel customer orders within **Enterprise Order Care (EOC)**. Aligned with TM Forum Open API (**TMF622**) specifications, this interface enables digital storefronts, CRM platforms, and CPQ engines to orchestrate multi-play product orders and monitor real-time fulfillment state transitions.

### 1.1 Base URI and Transport

All endpoints are served over HTTPS using UTF-8 encoded JSON (`application/json`) payloads:

```text
https://{host}:{port}/eoc/CustomerOrderManagement/v4/{resourcePath}
```

* **Timestamp Format:** All date-time fields conform to ISO 8601 UTC (`YYYY-MM-DDThh:mm:ssZ`).
* **Idempotency:** Write operations (`POST`) support client-generated idempotency keys to guarantee safe retries during transient network failures.

---

## 2. Authentication and Request Headers

### 2.1 Authentication

Clients authenticate using OAuth 2.0 Bearer tokens issued by the API Gateway:

```http
Authorization: Bearer <access_token>
```

### 2.2 Standard and Custom Headers

| Header | Required | Description |
| :--- | :--- | :--- |
| `Accept` | Yes | Expected response media type and API version (e.g., `application/json;version=4.12`). |
| `Content-Type` | Conditional | Required for `POST` and `PATCH` requests (`application/json` or `application/merge-patch+json`). |
| `Idempotency-Key` | Conditional | Recommended UUID v4 header for `POST` requests to prevent duplicate order creation. |
| `X-Tenant-Id` | Conditional | Identifies the target operator tenant in multi-tenant environments. |
| `X-Correlation-Id` | No | End-to-end distributed tracing identifier propagated across downstream OSS adapters. |
| `Range` | No | Zero-based pagination range for collection queries (e.g., `items=0-24`). |

---

## 3. Query Parameters

Collection (`GET /productOrder`) endpoints support filtering, sparse fieldsets, and nested resource expansion:

| Parameter | Type | Example | Description |
| :--- | :--- | :--- | :--- |
| `fields` | String | `?fields=id,externalId,state,orderDate` | Returns only the specified top-level fields. |
| `state` | String | `?state=inProgress,held` | Filters orders by one or more lifecycle states. |
| `externalId` | String | `?externalId=CRM-ORD-2026-88412` | Queries orders by the upstream channel correlation identifier. |
| `relatedParty.id` | String | `?relatedParty.id=CUST-904821` | Retrieves all orders associated with a specific customer account. |
| `orderDate.gte` | DateTime | `?orderDate.gte=2026-06-01T00:00:00Z` | Filters orders created on or after the specified UTC timestamp. |
| `offset` / `limit` | Integer | `?offset=0&limit=50` | Offset-based pagination parameters when `Range` headers are omitted. |

---

## 4. Core Resources and Operations

### 4.1 Product Order (`/productOrder`)

A **Product Order** captures commercial items (`productOrderItem`), customer relationships (`relatedParty`), billing account references, and requested delivery dates.

#### Create a Product Order (`POST /productOrder`)

Submits a new commercial order for catalog-driven decomposition and orchestration.

```http
POST /eoc/CustomerOrderManagement/v4/productOrder
Authorization: Bearer <access_token>
Accept: application/json;version=4.12
Content-Type: application/json
Idempotency-Key: 4f8c2a19-81b4-4e2c-9d10-77a1b2c3d4e5
X-Tenant-Id: tenant-br-01
```

**Request Body:**

```json
{
  "externalId": "CRM-ORD-2026-90145",
  "category": "B2B_Enterprise",
  "priority": "1",
  "requestedCompletionDate": "2026-07-10T18:00:00Z",
  "relatedParty": [
    {
      "id": "CUST-904821",
      "role": "Customer",
      "name": "Acme Logistics S.A."
    }
  ],
  "billingAccount": {
    "id": "BA-772109"
  },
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

**Response (`201 Created`):**

```json
{
  "id": "eoc-ord-882410",
  "href": "/eoc/CustomerOrderManagement/v4/productOrder/eoc-ord-882410",
  "externalId": "CRM-ORD-2026-90145",
  "state": "acknowledged",
  "orderDate": "2026-06-18T11:30:05Z",
  "expectedCompletionDate": "2026-07-10T18:00:00Z",
  "productOrderItem": [
    {
      "id": "10",
      "action": "add",
      "state": "acknowledged",
      "productOffering": {
        "id": "po-ent-fiber-1g-001",
        "name": "Enterprise Dedicated Fiber 1 Gbps"
      }
    }
  ]
}
```

---

#### Retrieve Order Details (`GET /productOrder/{id}`)

Fetches the current execution state, decomposed service references, and item-level statuses of an order.

```http
GET /eoc/CustomerOrderManagement/v4/productOrder/eoc-ord-882410
Authorization: Bearer <access_token>
Accept: application/json;version=4.12
```

**Response (`200 OK`):**

```json
{
  "id": "eoc-ord-882410",
  "externalId": "CRM-ORD-2026-90145",
  "state": "inProgress",
  "orderDate": "2026-06-18T11:30:05Z",
  "productOrderItem": [
    {
      "id": "10",
      "action": "add",
      "state": "inProgress",
      "realizingService": [
        {
          "id": "cfs-ent-inet-44012",
          "name": "Enterprise Internet Access CFS",
          "state": "provisioning"
        }
      ]
    }
  ]
}
```

---

#### Amend an In-Flight Order (`PATCH /productOrder/{id}`)

Modifies eligible attributes (such as `requestedCompletionDate`, `priority`, or modifiable product characteristics) while an order is in `acknowledged`, `inProgress`, or `held` state, provided the target task has not passed the Point of No Return (PoNR).

```http
PATCH /eoc/CustomerOrderManagement/v4/productOrder/eoc-ord-882410
Authorization: Bearer <access_token>
Accept: application/json;version=4.12
Content-Type: application/merge-patch+json
```

**Request Body:**

```json
{
  "requestedCompletionDate": "2026-07-15T18:00:00Z",
  "note": [
    {
      "author": "channel-crm",
      "date": "2026-06-19T09:15:00Z",
      "text": "Customer requested installation window reschedule."
    }
  ]
}
```

**Response (`200 OK`):** Returns the updated `ProductOrder` representation reflecting the amended schedule.

---

### 4.2 Order Cancellation (`/cancelProductOrder`)

Requests asynchronous cancellation and compensating rollback for an in-flight `ProductOrder`.

```http
POST /eoc/CustomerOrderManagement/v4/cancelProductOrder
Authorization: Bearer <access_token>
Accept: application/json;version=4.12
Content-Type: application/json
```

**Request Body:**

```json
{
  "cancellationReason": "Customer withdrew request prior to field installation",
  "requestedCancellationDate": "2026-06-19T14:00:00Z",
  "productOrder": {
    "id": "eoc-ord-882410"
  }
}
```

**Response (`201 Created`):**

```json
{
  "id": "canc-req-30912",
  "href": "/eoc/CustomerOrderManagement/v4/cancelProductOrder/canc-req-30912",
  "state": "inProgress",
  "productOrder": {
    "id": "eoc-ord-882410"
  }
}
```

---

## 5. HTTP Status Codes and Error Handling

| Status Code | Meaning | Typical Cause |
| :--- | :--- | :--- |
| `200 OK` | Request succeeded | Successful `GET` or `PATCH` operation. |
| `201 Created` | Resource created | Order or cancellation request accepted (`Location` header included). |
| `206 Partial Content` | Paginated response | Subset of orders returned matching the requested `Range` header. |
| `400 Bad Request` | Validation failure | Malformed JSON, missing mandatory field, or invalid characteristic type. |
| `401 Unauthorized` | Authentication failed | Expired, missing, or invalid OAuth 2.0 bearer token. |
| `404 Not Found` | Resource not found | The specified `productOrder` ID does not exist in the tenant workspace. |
| `409 Conflict` | Point of No Return (PoNR) | Order reached a terminal state or passed PoNR and cannot be amended or cancelled. |
| `422 Unprocessable Entity` | Catalog validation error | Referenced `productOffering.id` is retired, non-sellable, or ineligible for the customer. |

### 5.1 Standard Error Payload

```json
{
  "code": "EOC-ORD-409",
  "reason": "Order amendment rejected past Point of No Return",
  "message": "ProductOrder 'eoc-ord-882410' cannot be cancelled because RFS 'rfs-optical-port-991' has already completed network activation.",
  "status": "409",
  "referenceError": "https://docs.example.internal/eoc/errors#EOC-ORD-409"
}
```
