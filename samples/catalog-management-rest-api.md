# Enterprise Catalog Manager (ECM) — Catalog Management REST API

## 1. Overview

The **Catalog Management REST API** provides programmatic CRUD access to commercial and technical catalog entities within **Enterprise Catalog Manager (ECM)**. Aligned with TM Forum Open API (TMF620) design principles, the interface allows upstream commerce channels, Configure-Price-Quote (CPQ) engines, and order orchestration platforms to query, create, and update product offerings, specifications, pricing rules, and service mappings.

### 1.1 Base URI and Transport

All API endpoints are exposed over HTTPS using UTF-8 encoded JSON (`application/json`) payloads:

```text
https://{host}:{port}/ecm/CatalogManagement/v2/{resourcePath}
```

* **Timestamp Format:** All date-time attributes follow ISO 8601 UTC format (`YYYY-MM-DDThh:mm:ssZ`).
* **Versioning:** Interface versions are negotiated via HTTP `Accept` and `Content-Type` headers.

---

## 2. Authentication and Request Headers

### 2.1 Authentication

Clients authenticate using HTTP Basic Authentication over TLS 1.2+ or an API Gateway bearer token mapped to an authorized catalog role:

```http
Authorization: Basic <base64_encoded_credentials>
```

### 2.2 Standard and Custom Headers

| Header | Required | Description |
| :--- | :--- | :--- |
| `Accept` | Yes | Media type and interface version (e.g., `application/json;version=2.24`). |
| `Content-Type` | Conditional | Required for `POST`, `PUT`, and `PATCH` requests (`application/json`). |
| `X-Tenant-Id` | Conditional | Identifies the target operator tenant in multi-tenant deployments. |
| `OnBehalfOf` | No | Propagates the external user or system identifier for audit logging. |
| `Accept-Language` | No | Preferred locale code (e.g., `en-US`, `pt-BR`) for localized catalog descriptions. |
| `Range` | No | Zero-based pagination range for collection queries (e.g., `items=0-49`). |

---

## 3. Query Parameters

Collection (`GET`) endpoints support server-side filtering, field projection, association expansion, and workspace scoping:

| Parameter | Type | Example | Description |
| :--- | :--- | :--- | :--- |
| `fields` | String | `?fields=id,name,lifecycleStatus` | Returns only the specified top-level attributes to reduce payload size. |
| `expand` | String | `?expand=productOfferingPrice,bundledProductOffering` | Resolves linked resource references inline instead of returning URI pointers. |
| `project` | String | `?project=PRJ-2026-5G-LAUNCH` | Scopes reads and writes to an isolated design-time catalog project workspace. |
| `lifecycleStatus` | String | `?lifecycleStatus=Active` | Filters entities by lifecycle state (`In Design`, `Active`, `Launched`, `Retired`). |
| `offset` / `limit` | Integer | `?offset=0&limit=25` | Alternative offset-based pagination parameters when `Range` headers are omitted. |

---

## 4. Core Resources

### 4.1 Product Offering (`/productOffering`)

A **Product Offering** represents a commercial package or standalone product made available to customers through sales channels, linking a technical `ProductSpecification` with commercial pricing (`ProductOfferingPrice`), eligibility rules, and bundle relationships.

#### Create a Product Offering

```http
POST /ecm/CatalogManagement/v2/productOffering
Accept: application/json;version=2.24
Content-Type: application/json
X-Tenant-Id: tenant-br-01
```

**Request Body:**

```json
{
  "name": "Enterprise Dedicated Fiber 1 Gbps",
  "description": "Symmetrical 1 Gbps dedicated fiber connectivity with static IPv4/IPv6 block and 99.95% SLA.",
  "isBundle": false,
  "isSellable": true,
  "lifecycleStatus": "Active",
  "validFor": {
    "startDateTime": "2026-01-01T00:00:00Z",
    "endDateTime": "2028-12-31T23:59:59Z"
  },
  "productSpecification": {
    "id": "ps-fiber-dedicated-v2",
    "name": "Dedicated Fiber Access Specification"
  },
  "productOfferingPrice": [
    {
      "id": "pop-mrc-1gbps-usd",
      "name": "Monthly Recurring Charge - 1 Gbps",
      "priceType": "recurring",
      "recurringChargePeriod": "month",
      "price": {
        "unit": "USD",
        "value": 450.00
      }
    }
  ],
  "prodSpecCharValueUse": [
    {
      "name": "BandwidthProfile",
      "valueType": "string",
      "productSpecCharacteristicValue": [
        {
          "value": "1000Mbps_Symmetrical",
          "isDefault": true
        }
      ]
    }
  ]
}
```

**Response (`201 Created`):**

```json
{
  "id": "po-ent-fiber-1g-001",
  "href": "/ecm/CatalogManagement/v2/productOffering/po-ent-fiber-1g-001",
  "name": "Enterprise Dedicated Fiber 1 Gbps",
  "lifecycleStatus": "Active",
  "version": "1.0",
  "lastUpdate": "2026-06-15T14:22:10Z",
  "isBundle": false,
  "isSellable": true
}
```

#### Retrieve Active Offerings with Expanded Pricing

```http
GET /ecm/CatalogManagement/v2/productOffering?lifecycleStatus=Active&expand=productOfferingPrice&fields=id,name,productOfferingPrice
Accept: application/json;version=2.24
Range: items=0-19
```

**Response Headers (`206 Partial Content`):**

```http
Content-Type: application/json;version=2.24
Content-Range: items 0-19/142
```

---

### 4.2 Product Specification (`/productSpecification`)

A **Product Specification** defines the technical and functional blueprint of a product, including configurable characteristics and references to underlying **Customer-Facing Service Specifications (CFSS)** and **Resource-Facing Service Specifications (RFSS)**.

#### Partially Update a Product Specification

Use `PATCH` with JSON Merge Patch (`application/merge-patch+json`) to update specific attributes without replacing the entire resource representation:

```http
PATCH /ecm/CatalogManagement/v2/productSpecification/ps-fiber-dedicated-v2
Accept: application/json;version=2.24
Content-Type: application/merge-patch+json
```

**Request Body:**

```json
{
  "lifecycleStatus": "Launched",
  "serviceSpecification": [
    {
      "id": "cfss-enterprise-internet-v3",
      "name": "Enterprise Internet Access CFS"
    }
  ]
}
```

**Response (`200 OK`):** Returns the updated `ProductSpecification` resource with an incremented revision timestamp.

---

## 5. HTTP Status Codes and Error Handling

ECM uses standard HTTP status codes paired with a structured JSON error payload.

| Status Code | Meaning | Typical Cause |
| :--- | :--- | :--- |
| `200 OK` | Request succeeded | Successful `GET`, `PUT`, or `PATCH` operation. |
| `201 Created` | Resource created | Successful `POST` request; `Location` header contains the new resource URI. |
| `204 No Content` | Resource deleted | Successful `DELETE` operation. |
| `206 Partial Content` | Paginated response | Collection subset returned in response to a `Range` request header. |
| `400 Bad Request` | Validation failure | Malformed JSON syntax, missing mandatory attribute, or invalid enum value. |
| `401 Unauthorized` | Authentication failed | Missing, expired, or invalid credentials. |
| `404 Not Found` | Resource not found | The requested entity `id` or `project` workspace does not exist. |
| `409 Conflict` | State conflict | Attempted to modify a locked entity or delete a specification referenced by an active offering. |
| `422 Unprocessable Entity` | Business rule violation | Catalog integrity check failed (e.g., `endDateTime` precedes `startDateTime`). |

### 5.1 Error Payload Schema

```json
{
  "code": "ECM-CAT-422",
  "reason": "Catalog integrity validation failed",
  "message": "Cannot retire ProductSpecification 'ps-fiber-dedicated-v2' while referenced by active ProductOffering 'po-ent-fiber-1g-001'.",
  "status": "422",
  "referenceError": "https://docs.example.internal/ecm/errors#ECM-CAT-422"
}
```
