# Swagger Petstore — API Test Cases

| Document | API Test Cases |
|---|---|
| **Application** | [Swagger Petstore](https://petstore.swagger.io/) |
| **Base URL** | `https://petstore.swagger.io/v2` |
| **Version** | 1.0 |
| **Related Docs** | [README.md](./README.md) · [TEST-PLAN.md](./TEST-PLAN.md) |

---

## Table of Contents

1. [Test Case Conventions](#1-test-case-conventions)
2. [Smoke Tests](#2-smoke-tests)
3. [Pet API Test Cases](#3-pet-api-test-cases)
4. [Store API Test Cases](#4-store-api-test-cases)
5. [User API Test Cases](#5-user-api-test-cases)
6. [Security & Authentication Test Cases](#6-security--authentication-test-cases)
7. [Contract & Header Test Cases](#7-contract--header-test-cases)
8. [Defect Reporting Template](#8-defect-reporting-template)
9. [Test Execution Log Template](#9-test-execution-log-template)

---

## 1. Test Case Conventions

### ID Format

| Prefix | Module |
|---|---|
| `TC-SMOKE-` | Smoke / sanity |
| `TC-PET-` | Pet endpoints |
| `TC-STORE-` | Store endpoints |
| `TC-USER-` | User endpoints |
| `TC-SEC-` | Security / auth |
| `TC-CON-` | Contract / format |

### Priority

| Priority | Meaning |
|---|---|
| **P0** | Must pass — blocking |
| **P1** | Should pass — important |
| **P2** | Nice to have — edge / deprecated |

### Result Values

`Pass` · `Fail` · `Blocked` · `Not Run` · `N/A`

---

## 2. Smoke Tests

| ID | Title | Priority |
|---|---|---|
| TC-SMOKE-001 | GET store inventory returns 200 | P0 |
| TC-SMOKE-002 | GET pet by ID responds correctly | P0 |
| TC-SMOKE-003 | GET find pets by status (available) | P0 |
| TC-SMOKE-004 | POST place order returns order object | P0 |
| TC-SMOKE-005 | GET user login with valid credentials | P0 |
| TC-SMOKE-006 | GET user by username (user1) | P0 |

---

### TC-SMOKE-001 — GET store inventory returns 200

| Field | Value |
|---|---|
| **Endpoint** | `GET /store/inventory` |
| **Priority** | P0 |
| **Preconditions** | API reachable |

**Steps:**

1. Send `GET https://petstore.swagger.io/v2/store/inventory`
2. Set header `Accept: application/json`
3. Optionally set header `api_key: special-key`

**Expected Result:**

- HTTP **200 OK**
- Response body is JSON object (map of status → integer count)
- Content-Type includes `application/json`

---

### TC-SMOKE-002 — GET pet by ID responds correctly

| Field | Value |
|---|---|
| **Endpoint** | `GET /pet/{petId}` |
| **Priority** | P0 |
| **Preconditions** | None (uses petId=1) |

**Steps:**

1. Send `GET https://petstore.swagger.io/v2/pet/1`
2. Set header `Accept: application/json`

**Expected Result:**

- HTTP **200 OK** if pet exists, OR **404 Not Found** if pet does not exist
- If 200: body matches Pet schema (`id`, `name`, `photoUrls`, optional `status`)
- If 404: error indicates pet not found

---

### TC-SMOKE-003 — GET find pets by status (available)

| Field | Value |
|---|---|
| **Endpoint** | `GET /pet/findByStatus` |
| **Priority** | P0 |

**Steps:**

1. Send `GET https://petstore.swagger.io/v2/pet/findByStatus?status=available`
2. Authorize with `petstore_auth` if required

**Expected Result:**

- HTTP **200 OK**
- Response is JSON array
- Each pet in array has `status` = `available` (if any pets returned)

---

### TC-SMOKE-004 — POST place order returns order object

| Field | Value |
|---|---|
| **Endpoint** | `POST /store/order` |
| **Priority** | P0 |

**Request Body:**

```json
{
  "petId": 1,
  "quantity": 1,
  "status": "placed",
  "complete": false
}
```

**Steps:**

1. Send POST with JSON body above
2. Set `Content-Type: application/json`

**Expected Result:**

- HTTP **200 OK**
- Response contains order fields: `id`, `petId`, `quantity`, `status`, `complete`
- `petId` matches request; `status` is valid enum

---

### TC-SMOKE-005 — GET user login with valid credentials

| Field | Value |
|---|---|
| **Endpoint** | `GET /user/login` |
| **Priority** | P0 |

**Steps:**

1. Send `GET https://petstore.swagger.io/v2/user/login?username=user1&password=pass123`

**Expected Result:**

- HTTP **200 OK**
- Response body contains session token (string)
- Response headers may include `X-Expires-After` and `X-Rate-Limit`

---

### TC-SMOKE-006 — GET user by username (user1)

| Field | Value |
|---|---|
| **Endpoint** | `GET /user/{username}` |
| **Priority** | P0 |

**Steps:**

1. Send `GET https://petstore.swagger.io/v2/user/user1`

**Expected Result:**

- HTTP **200 OK** (if user1 exists) with User object
- OR **404** if user not found on demo server

---

## 3. Pet API Test Cases

| ID | Title | Method | Priority |
|---|---|---|---|
| TC-PET-001 | Add new pet with valid JSON body | POST `/pet` | P0 |
| TC-PET-002 | Add pet — missing required `name` | POST `/pet` | P1 |
| TC-PET-003 | Add pet — missing required `photoUrls` | POST `/pet` | P1 |
| TC-PET-004 | Add pet — invalid status enum | POST `/pet` | P1 |
| TC-PET-005 | Update existing pet with PUT | PUT `/pet` | P0 |
| TC-PET-006 | Update pet — invalid ID (non-existent) | PUT `/pet` | P1 |
| TC-PET-007 | Find pets by single status (pending) | GET `/pet/findByStatus` | P0 |
| TC-PET-008 | Find pets by multiple statuses | GET `/pet/findByStatus` | P1 |
| TC-PET-009 | Find pets by invalid status value | GET `/pet/findByStatus` | P1 |
| TC-PET-010 | Find pets by tags (deprecated endpoint) | GET `/pet/findByTags` | P2 |
| TC-PET-011 | Get pet by valid ID | GET `/pet/{petId}` | P0 |
| TC-PET-012 | Get pet by invalid ID (0) | GET `/pet/{petId}` | P1 |
| TC-PET-013 | Get pet by non-existent ID | GET `/pet/{petId}` | P1 |
| TC-PET-014 | Update pet with form data | POST `/pet/{petId}` | P1 |
| TC-PET-015 | Delete pet by valid ID | DELETE `/pet/{petId}` | P0 |
| TC-PET-016 | Delete pet — non-existent ID | DELETE `/pet/{petId}` | P1 |
| TC-PET-017 | Upload image for pet | POST `/pet/{petId}/uploadImage` | P2 |
| TC-PET-018 | Full pet CRUD lifecycle | Multiple | P0 |

---

### TC-PET-001 — Add new pet with valid JSON body

| Field | Value |
|---|---|
| **Endpoint** | `POST /pet` |
| **Auth** | `petstore_auth` (write:pets) |
| **Priority** | P0 |

**Request Body:**

```json
{
  "name": "API_Test_Dog",
  "photoUrls": ["https://example.com/test-dog.jpg"],
  "status": "available",
  "tags": [{ "id": 1, "name": "qa-tag" }],
  "category": { "id": 1, "name": "Dogs" }
}
```

**Expected Result:**

- HTTP **200 OK** (or **405** if invalid input per spec — document actual behavior)
- Response returns Pet object with assigned `id`
- `name` and `photoUrls` match request

---

### TC-PET-002 — Add pet — missing required `name`

**Request Body:** `{ "photoUrls": ["https://example.com/x.jpg"] }`

**Expected Result:** HTTP **405** Invalid input (or 400/422 — document actual)

---

### TC-PET-003 — Add pet — missing required `photoUrls`

**Request Body:** `{ "name": "NoPhotos" }`

**Expected Result:** HTTP **405** Invalid input (or equivalent error)

---

### TC-PET-004 — Add pet — invalid status enum

**Request Body:** `{ "name": "BadStatus", "photoUrls": ["x"], "status": "invalid" }`

**Expected Result:** Error response; pet not created with invalid status

---

### TC-PET-005 — Update existing pet with PUT

| Field | Value |
|---|---|
| **Preconditions** | Pet created (TC-PET-001); note `id` |

**Request Body:** Same pet object with updated `name` and `status: "pending"`

**Expected Result:**

- HTTP **200 OK**
- Response reflects updated fields

---

### TC-PET-006 — Update pet — invalid ID (non-existent)

**Request Body:** `{ "id": 999999999, "name": "Ghost", "photoUrls": ["x"] }`

**Expected Result:** HTTP **404** Pet not found OR **400** Invalid ID

---

### TC-PET-007 — Find pets by single status (pending)

**Request:** `GET /pet/findByStatus?status=pending`

**Expected Result:** HTTP **200**; array of pets with `status=pending`

---

### TC-PET-008 — Find pets by multiple statuses

**Request:** `GET /pet/findByStatus?status=available&status=sold`

**Expected Result:** HTTP **200**; pets match one of the requested statuses

---

### TC-PET-009 — Find pets by invalid status value

**Request:** `GET /pet/findByStatus?status=unknown`

**Expected Result:** HTTP **400** Invalid status value

---

### TC-PET-010 — Find pets by tags (deprecated endpoint)

**Request:** `GET /pet/findByTags?tags=tag1`

**Expected Result:** HTTP **200** (array) or empty array; endpoint marked deprecated in spec

---

### TC-PET-011 — Get pet by valid ID

**Preconditions:** Known pet ID from TC-PET-001

**Expected Result:** HTTP **200**; Pet object with matching `id`

---

### TC-PET-012 — Get pet by invalid ID (0)

**Request:** `GET /pet/0`

**Expected Result:** HTTP **400** Invalid ID supplied

---

### TC-PET-013 — Get pet by non-existent ID

**Request:** `GET /pet/999999999`

**Expected Result:** HTTP **404** Pet not found

---

### TC-PET-014 — Update pet with form data

**Request:** `POST /pet/{petId}` with `application/x-www-form-urlencoded`

| Field | Value |
|---|---|
| name | UpdatedFormName |
| status | sold |

**Expected Result:** HTTP **200** or **405** on invalid input; pet updated on success

---

### TC-PET-015 — Delete pet by valid ID

**Preconditions:** Pet created for deletion

**Expected Result:** HTTP **200** or **204**; subsequent GET returns **404**

---

### TC-PET-016 — Delete pet — non-existent ID

**Request:** `DELETE /pet/999999999`

**Expected Result:** HTTP **404** Pet not found

---

### TC-PET-017 — Upload image for pet

**Request:** `POST /pet/{petId}/uploadImage` multipart form with optional `file` and `additionalMetadata`

**Expected Result:** HTTP **200**; ApiResponse with `code`, `type`, `message`

---

### TC-PET-018 — Full pet CRUD lifecycle

| Step | Action | Expected |
|---|---|---|
| 1 | POST `/pet` — create | 200, id returned |
| 2 | GET `/pet/{id}` — read | 200, data matches |
| 3 | PUT `/pet` — update status | 200, updated |
| 4 | DELETE `/pet/{id}` — delete | Success |
| 5 | GET `/pet/{id}` — verify deleted | 404 |

---

## 4. Store API Test Cases

| ID | Title | Method | Priority |
|---|---|---|---|
| TC-STORE-001 | Get inventory map | GET `/store/inventory` | P0 |
| TC-STORE-002 | Place order with valid payload | POST `/store/order` | P0 |
| TC-STORE-003 | Place order — invalid/missing petId | POST `/store/order` | P1 |
| TC-STORE-004 | Get order by valid ID (1–10) | GET `/store/order/{orderId}` | P0 |
| TC-STORE-005 | Get order by ID below minimum (0) | GET `/store/order/{orderId}` | P1 |
| TC-STORE-006 | Get order by ID above maximum (11) | GET `/store/order/{orderId}` | P1 |
| TC-STORE-007 | Get order — non-existent valid-range ID | GET `/store/order/{orderId}` | P1 |
| TC-STORE-008 | Delete order by valid ID | DELETE `/store/order/{orderId}` | P0 |
| TC-STORE-009 | Delete order — invalid ID (-1) | DELETE `/store/order/{orderId}` | P1 |
| TC-STORE-010 | Order lifecycle (place → get → delete) | Multiple | P0 |

---

### TC-STORE-001 — Get inventory map

**Expected Result:**

- HTTP **200**
- JSON object with string keys (status names) and integer values (counts)

---

### TC-STORE-002 — Place order with valid payload

```json
{ "petId": 1, "quantity": 2, "status": "placed", "complete": false }
```

**Expected Result:** HTTP **200**; order `id` assigned; fields echoed correctly

---

### TC-STORE-003 — Place order — invalid/missing petId

**Request:** `{ "quantity": 1 }` or `{ "petId": -1, "quantity": 1 }`

**Expected Result:** HTTP **400** Invalid Order

---

### TC-STORE-004 — Get order by valid ID (1–10)

**Request:** `GET /store/order/5`

**Expected Result:** HTTP **200** Order object OR **404** if order not in demo data

---

### TC-STORE-005 — Get order by ID below minimum (0)

**Request:** `GET /store/order/0`

**Expected Result:** HTTP **400** Invalid ID supplied

---

### TC-STORE-006 — Get order by ID above maximum (11)

**Request:** `GET /store/order/11`

**Expected Result:** HTTP **400** or exception per API docs

---

### TC-STORE-007 — Get order — non-existent valid-range ID

**Request:** `GET /store/order/10` (if no order exists)

**Expected Result:** HTTP **404** Order not found

---

### TC-STORE-008 — Delete order by valid ID

**Preconditions:** Order placed in TC-STORE-002

**Expected Result:** HTTP **200**; GET same orderId returns **404**

---

### TC-STORE-009 — Delete order — invalid ID (-1)

**Request:** `DELETE /store/order/-1`

**Expected Result:** HTTP **400** Invalid ID supplied

---

### TC-STORE-010 — Order lifecycle (place → get → delete)

| Step | Action | Expected |
|---|---|---|
| 1 | POST `/store/order` | 200, orderId |
| 2 | GET `/store/order/{orderId}` | 200, matches |
| 3 | DELETE `/store/order/{orderId}` | Success |
| 4 | GET `/store/order/{orderId}` | 404 |

---

## 5. User API Test Cases

| ID | Title | Method | Priority |
|---|---|---|---|
| TC-USER-001 | Create user with valid payload | POST `/user` | P0 |
| TC-USER-002 | Create user — duplicate username | POST `/user` | P1 |
| TC-USER-003 | Create users with array input | POST `/user/createWithArray` | P1 |
| TC-USER-004 | Create users with list input | POST `/user/createWithList` | P1 |
| TC-USER-005 | Login with valid credentials | GET `/user/login` | P0 |
| TC-USER-006 | Login with invalid password | GET `/user/login` | P1 |
| TC-USER-007 | Login with missing username | GET `/user/login` | P1 |
| TC-USER-008 | Logout current session | GET `/user/logout` | P1 |
| TC-USER-009 | Get user by username | GET `/user/{username}` | P0 |
| TC-USER-010 | Get user — non-existent username | GET `/user/{username}` | P1 |
| TC-USER-011 | Update user with PUT | PUT `/user/{username}` | P0 |
| TC-USER-012 | Update user — non-existent username | PUT `/user/{username}` | P1 |
| TC-USER-013 | Delete user by username | DELETE `/user/{username}` | P0 |
| TC-USER-014 | Delete user — non-existent username | DELETE `/user/{username}` | P1 |
| TC-USER-015 | User CRUD lifecycle | Multiple | P0 |

---

### TC-USER-001 — Create user with valid payload

**Request Body:**

```json
{
  "username": "apitest_user_001",
  "firstName": "API",
  "lastName": "Tester",
  "email": "apitest@example.com",
  "password": "SecurePass123",
  "phone": "555-0199",
  "userStatus": 1
}
```

**Expected Result:** HTTP **200** or default success; user retrievable via GET

---

### TC-USER-002 — Create user — duplicate username

**Preconditions:** User from TC-USER-001 exists

**Expected Result:** Error or overwrite behavior — document actual demo behavior

---

### TC-USER-003 — Create users with array input

**Request:** POST array of 2 User objects to `/user/createWithArray`

**Expected Result:** Success response; both users retrievable

---

### TC-USER-004 — Create users with list input

**Request:** POST array of 2 User objects to `/user/createWithList`

**Expected Result:** Success response; both users retrievable

---

### TC-USER-005 — Login with valid credentials

**Request:** `GET /user/login?username=user1&password=pass123`

**Expected Result:** HTTP **200**; token string in body

---

### TC-USER-006 — Login with invalid password

**Request:** `GET /user/login?username=user1&password=wrongpassword`

**Expected Result:** HTTP **400** Invalid username/password supplied

---

### TC-USER-007 — Login with missing username

**Request:** `GET /user/login?password=pass123`

**Expected Result:** HTTP **400** or **404** — missing required parameter

---

### TC-USER-008 — Logout current session

**Preconditions:** Successful login (TC-USER-005)

**Expected Result:** HTTP **200** or default success message

---

### TC-USER-009 — Get user by username

**Request:** `GET /user/apitest_user_001`

**Expected Result:** HTTP **200**; User object with matching username

---

### TC-USER-010 — Get user — non-existent username

**Request:** `GET /user/nonexistent_user_xyz`

**Expected Result:** HTTP **404** User not found

---

### TC-USER-011 — Update user with PUT

**Request:** PUT `/user/apitest_user_001` with updated `email` and `phone`

**Expected Result:** HTTP **200** or success; GET reflects updates

---

### TC-USER-012 — Update user — non-existent username

**Request:** PUT `/user/ghost_user` with valid User body

**Expected Result:** HTTP **404** User not found

---

### TC-USER-013 — Delete user by username

**Preconditions:** Test user exists

**Expected Result:** HTTP **200**; GET returns **404**

---

### TC-USER-014 — Delete user — non-existent username

**Request:** `DELETE /user/ghost_user`

**Expected Result:** HTTP **404** User not found

---

### TC-USER-015 — User CRUD lifecycle

| Step | Action | Expected |
|---|---|---|
| 1 | POST `/user` — create | Success |
| 2 | GET `/user/{username}` — read | 200 |
| 3 | PUT `/user/{username}` — update | Success |
| 4 | GET `/user/login` — login | 200, token |
| 5 | GET `/user/logout` — logout | Success |
| 6 | DELETE `/user/{username}` — delete | Success |
| 7 | GET `/user/{username}` — verify | 404 |

---

## 6. Security & Authentication Test Cases

| ID | Title | Priority |
|---|---|---|
| TC-SEC-001 | POST /pet without OAuth token | P0 |
| TC-SEC-002 | POST /pet with valid OAuth authorization | P0 |
| TC-SEC-003 | DELETE /pet without auth | P1 |
| TC-SEC-004 | GET /store/inventory with api_key header | P1 |
| TC-SEC-005 | GET /store/inventory without api_key | P1 |
| TC-SEC-006 | GET /pet/{petId} with api_key security | P2 |
| TC-SEC-007 | Invalid api_key value | P2 |

---

### TC-SEC-001 — POST /pet without OAuth token

**Expected Result:** HTTP **401 Unauthorized** (or 403) — pet not created

---

### TC-SEC-002 — POST /pet with valid OAuth authorization

**Preconditions:** Authorized via Swagger UI or valid token

**Expected Result:** HTTP **200**; pet created

---

### TC-SEC-003 — DELETE /pet without auth

**Expected Result:** HTTP **401/403** — pet not deleted

---

### TC-SEC-004 — GET /store/inventory with api_key header

**Headers:** `api_key: special-key`

**Expected Result:** HTTP **200**; inventory returned

---

### TC-SEC-005 — GET /store/inventory without api_key

**Expected Result:** HTTP **200** (demo may allow) OR **401** — document actual

---

### TC-SEC-006 — GET /pet/{petId} with api_key security

**Headers:** `api_key: special-key`

**Expected Result:** HTTP **200** or **404** for valid request format

---

### TC-SEC-007 — Invalid api_key value

**Headers:** `api_key: invalid-key-12345`

**Expected Result:** HTTP **401/403** OR success (demo may not enforce) — document actual

---

## 7. Contract & Header Test Cases

| ID | Title | Priority |
|---|---|---|
| TC-CON-001 | Accept application/json response format | P1 |
| TC-CON-002 | Accept application/xml response format | P2 |
| TC-CON-003 | Login response includes X-Expires-After header | P2 |
| TC-CON-004 | Login response includes X-Rate-Limit header | P2 |
| TC-CON-005 | POST /pet Content-Type application/json | P1 |
| TC-CON-006 | Invalid Content-Type on POST /pet | P2 |

---

### TC-CON-001 — Accept application/json response format

**Request:** Any GET with `Accept: application/json`

**Expected Result:** JSON body; Content-Type `application/json`

---

### TC-CON-002 — Accept application/xml response format

**Request:** GET `/pet/1` with `Accept: application/xml`

**Expected Result:** XML body; Content-Type `application/xml`

---

### TC-CON-003 — Login response includes X-Expires-After header

**Expected Result:** Header present with date-time value (UTC)

---

### TC-CON-004 — Login response includes X-Rate-Limit header

**Expected Result:** Header present with integer (calls per hour)

---

### TC-CON-005 — POST /pet Content-Type application/json

**Expected Result:** Server parses JSON body correctly

---

### TC-CON-006 — Invalid Content-Type on POST /pet

**Request:** `Content-Type: text/plain` with JSON body

**Expected Result:** HTTP **415** or **405** — document actual

---

## 8. Defect Reporting Template

```markdown
## Defect ID: DEF-XXX

| Field | Value |
|---|---|
| **Title** | [Short description] |
| **Test Case ID** | TC-XXX-XXX |
| **Endpoint** | [METHOD] /path |
| **Environment** | https://petstore.swagger.io/v2 |
| **Severity** | Critical / High / Medium / Low |
| **Priority** | P0 / P1 / P2 |
| **Status** | Open / Closed / Won't Fix |

### Steps to Reproduce
1. ...
2. ...

### Expected Result
...

### Actual Result
...

### Evidence
- Request: [curl / Postman export]
- Response status:
- Response body:

### Notes
[Any workaround or demo-server caveat]
```

---

## 9. Test Execution Log Template

| Test Case ID | Title | Priority | Date | Tester | Result | Actual Status | Notes |
|---|---|---|---|---|---|---|---|
| TC-SMOKE-001 | GET store inventory | P0 | | | Not Run | | |
| TC-SMOKE-002 | GET pet by ID | P0 | | | Not Run | | |
| TC-SMOKE-003 | Find by status | P0 | | | Not Run | | |
| TC-SMOKE-004 | Place order | P0 | | | Not Run | | |
| TC-SMOKE-005 | User login | P0 | | | Not Run | | |
| TC-SMOKE-006 | Get user by name | P0 | | | Not Run | | |
| TC-PET-001 | Add pet | P0 | | | Not Run | | |
| TC-PET-005 | Update pet PUT | P0 | | | Not Run | | |
| TC-PET-015 | Delete pet | P0 | | | Not Run | | |
| TC-PET-018 | Pet CRUD lifecycle | P0 | | | Not Run | | |
| TC-STORE-002 | Place order | P0 | | | Not Run | | |
| TC-STORE-010 | Order lifecycle | P0 | | | Not Run | | |
| TC-USER-001 | Create user | P0 | | | Not Run | | |
| TC-USER-015 | User CRUD lifecycle | P0 | | | Not Run | | |
| TC-SEC-001 | Pet POST no auth | P0 | | | Not Run | | |

### Summary

| Metric | Count |
|---|---|
| Total test cases | 65 |
| Passed | |
| Failed | |
| Blocked | |
| Not Run | |
| Pass rate | |

---

## Quick Reference — All Endpoints

| # | Method | Path | Test Case IDs |
|---|---|---|---|
| 1 | POST | `/pet` | TC-PET-001–004, TC-SEC-001–002 |
| 2 | PUT | `/pet` | TC-PET-005–006 |
| 3 | GET | `/pet/findByStatus` | TC-SMOKE-003, TC-PET-007–009 |
| 4 | GET | `/pet/findByTags` | TC-PET-010 |
| 5 | GET | `/pet/{petId}` | TC-SMOKE-002, TC-PET-011–013 |
| 6 | POST | `/pet/{petId}` | TC-PET-014 |
| 7 | DELETE | `/pet/{petId}` | TC-PET-015–016, TC-SEC-003 |
| 8 | POST | `/pet/{petId}/uploadImage` | TC-PET-017 |
| 9 | GET | `/store/inventory` | TC-SMOKE-001, TC-STORE-001, TC-SEC-004–005 |
| 10 | POST | `/store/order` | TC-SMOKE-004, TC-STORE-002–003 |
| 11 | GET | `/store/order/{orderId}` | TC-STORE-004–007 |
| 12 | DELETE | `/store/order/{orderId}` | TC-STORE-008–009 |
| 13 | POST | `/user` | TC-USER-001–002 |
| 14 | POST | `/user/createWithArray` | TC-USER-003 |
| 15 | POST | `/user/createWithList` | TC-USER-004 |
| 16 | GET | `/user/login` | TC-SMOKE-005, TC-USER-005–007, TC-CON-003–004 |
| 17 | GET | `/user/logout` | TC-USER-008 |
| 18 | GET | `/user/{username}` | TC-SMOKE-006, TC-USER-009–010 |
| 19 | PUT | `/user/{username}` | TC-USER-011–012 |
| 20 | DELETE | `/user/{username}` | TC-USER-013–014 |
