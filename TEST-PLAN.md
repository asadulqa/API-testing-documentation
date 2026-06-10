# Swagger Petstore — API Test Plan

| Document | API Test Plan |
|---|---|
| **Application** | [Swagger Petstore](https://petstore.swagger.io/) |
| **Base URL** | `https://petstore.swagger.io/v2` |
| **Version** | 1.0 |
| **Author / Owner** | QA Team |
| **Last Updated** | June 10, 2026 |
| **Related Docs** | [README.md](./README.md) · [TEST-CASES.md](./TEST-CASES.md) |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Test Objectives](#2-test-objectives)
3. [Scope](#3-scope)
4. [Out of Scope](#4-out-of-scope)
5. [Test Items](#5-test-items)
6. [Test Environment](#6-test-environment)
7. [Test Data](#7-test-data)
8. [Test Strategy & Approach](#8-test-strategy--approach)
9. [Test Types & Coverage Matrix](#9-test-types--coverage-matrix)
10. [Entry Criteria](#10-entry-criteria)
11. [Exit Criteria](#11-exit-criteria)
12. [Suspension & Resumption Criteria](#12-suspension--resumption-criteria)
13. [Test Deliverables](#13-test-deliverables)
14. [Roles & Responsibilities](#14-roles--responsibilities)
15. [Schedule & Milestones](#15-schedule--milestones)
16. [Risks & Mitigations](#16-risks--mitigations)
17. [Defect Management](#17-defect-management)
18. [Test Execution Order](#18-test-execution-order)
19. [Smoke Test Checklist](#19-smoke-test-checklist)
20. [References](#20-references)

---

## 1. Introduction

This test plan defines the approach, scope, and schedule for API testing of the **Swagger Petstore** demo REST API hosted at [https://petstore.swagger.io/](https://petstore.swagger.io/).

The Petstore API (OpenAPI/Swagger 2.0, version **1.0.7**) exposes Pet, Store, and User resources over HTTPS. It is a shared public demo environment used for learning and tool validation; test results may vary due to shared state and intermittent availability.

---

## 2. Test Objectives

| # | Objective |
|---|---|
| O1 | Verify all documented endpoints respond with expected HTTP status codes |
| O2 | Validate request/response payloads against the OpenAPI schema |
| O3 | Confirm CRUD lifecycle for Pet, Order, and User resources |
| O4 | Validate search/filter behavior (status, tags, IDs) |
| O5 | Verify authentication and authorization behavior (`api_key`, OAuth scopes) |
| O6 | Exercise negative and boundary scenarios (invalid IDs, missing fields, bad credentials) |
| O7 | Confirm error responses are meaningful and consistent |
| O8 | Establish a repeatable smoke suite for regression |

---

## 3. Scope

### In Scope

| Area | Endpoints / Features |
|---|---|
| **Pet API** | POST/PUT `/pet`, GET `/pet/findByStatus`, GET `/pet/findByTags`, GET/POST/DELETE `/pet/{petId}`, POST `/pet/{petId}/uploadImage` |
| **Store API** | GET `/store/inventory`, POST `/store/order`, GET/DELETE `/store/order/{orderId}` |
| **User API** | POST `/user`, POST `/user/createWithArray`, POST `/user/createWithList`, GET `/user/login`, GET `/user/logout`, GET/PUT/DELETE `/user/{username}` |
| **Contract** | JSON and XML response formats where supported |
| **Security** | `api_key` header, OAuth2 `petstore_auth` scopes |
| **Headers** | `X-Expires-After`, `X-Rate-Limit` on login response |

### Test Levels

- Smoke / Sanity
- Functional (positive paths)
- Negative / error handling
- Boundary value analysis
- Security (auth required vs. optional)
- Basic performance observation (response time under normal load — not load testing)

---

## 4. Out of Scope

| Item | Reason |
|---|---|
| Swagger UI front-end testing | UI is a documentation shell; focus is REST API |
| Load / stress / soak testing | Shared demo server; not designed for performance benchmarking |
| OAuth authorization server flow (full browser redirect) | Implicit flow UI testing; use Swagger Authorize or pre-generated tokens |
| Data persistence guarantees | Demo API may reset or share data across users |
| Production SLA / uptime monitoring | Third-party demo environment |
| Mobile client integration | No mobile app in scope |

---

## 5. Test Items

| Module | Tag | # Endpoints | Priority |
|---|---|---|---|
| Pet | `pet` | 8 | P0 |
| Store | `store` | 4 | P0 |
| User | `user` | 8 | P1 |

**Total test cases:** 65 (see [TEST-CASES.md](./TEST-CASES.md))

| Priority | Count | Description |
|---|---|---|
| P0 | 28 | Critical path — smoke + core CRUD |
| P1 | 25 | Important functional and search scenarios |
| P2 | 12 | Edge cases, deprecated endpoints, optional auth |

---

## 6. Test Environment

| Component | Details |
|---|---|
| **API Base URL** | `https://petstore.swagger.io/v2` |
| **Swagger UI** | `https://petstore.swagger.io/` |
| **OpenAPI Spec** | `https://petstore.swagger.io/v2/swagger.json` |
| **Protocol** | HTTPS (preferred), HTTP supported |
| **Network** | Internet access required |
| **Test Tools** | Postman, curl, Swagger UI Try-it-out, or automation framework of choice |

### Environment Notes

- This is a **shared public demo** — data created by one tester may be visible to others.
- Pet IDs and order IDs are not guaranteed to exist; tests may need to create resources first.
- API documentation states order IDs **1–10** are valid for GET `/store/order/{orderId}`; other values may return errors.
- Sample API key for testing: `special-key`

---

## 7. Test Data

### Pet Test Data

```json
{
  "id": 0,
  "name": "TestDog",
  "photoUrls": ["https://example.com/dog.jpg"],
  "tags": [{ "id": 1, "name": "friendly" }],
  "category": { "id": 1, "name": "Dogs" },
  "status": "available"
}
```

| Field | Valid Values | Invalid Values (for negative tests) |
|---|---|---|
| `status` | available, pending, sold | `unknown`, empty, null |
| `name` | Any non-empty string | Missing (required), empty string |
| `photoUrls` | Non-empty array of strings | Missing, empty array |
| `petId` | Positive integer | 0, -1, non-numeric, very large ID |

### Order Test Data

```json
{
  "petId": 1,
  "quantity": 1,
  "status": "placed",
  "complete": false
}
```

| Field | Valid Values | Invalid Values |
|---|---|---|
| `orderId` (path) | 1–10 (per API docs) | 0, -1, 11+, non-integer |
| `status` | placed, approved, delivered | invalid enum |

### User Test Data

```json
{
  "id": 0,
  "username": "testuser_api_001",
  "firstName": "Test",
  "lastName": "User",
  "email": "testuser@example.com",
  "password": "Pass123!",
  "phone": "555-0100",
  "userStatus": 1
}
```

| Field | Notes |
|---|---|
| `username` | Use unique values per run to avoid collisions; `user1` is suggested in API docs for GET |
| Login | `username=user1`, `password=pass123` (common demo credentials — verify in Swagger UI) |

### Authentication Test Data

| Header / Auth | Value |
|---|---|
| `api_key` | `special-key` |
| OAuth scope | `read:pets`, `write:pets` |

---

## 8. Test Strategy & Approach

### 8.1 Methodology

1. **Contract-first** — Use `swagger.json` as the source of truth for paths, parameters, and schemas.
2. **Bottom-up** — Smoke individual endpoints, then chain CRUD flows.
3. **Data-driven** — Run positive, negative, and boundary cases per endpoint.
4. **Traceability** — Map each test case ID to an endpoint and requirement (OpenAPI operationId).

### 8.2 Test Design Techniques

| Technique | Application |
|---|---|
| Equivalence partitioning | Valid/invalid status, order ID ranges |
| Boundary value analysis | orderId 1, 10, 11; petId 0, MAX_INT |
| Error guessing | Duplicate pet ID, delete non-existent resource |
| State transition | Order status: placed → approved → delivered |
| Pairwise / combinatorial | Multiple status values in findByStatus |

### 8.3 Execution Modes

| Mode | When to Use |
|---|---|
| **Manual (Swagger UI / Postman)** | Exploratory, initial validation, auth setup |
| **Automated (Postman/Newman, pytest)** | Regression, CI smoke suite |
| **Hybrid** | Manual for OAuth; automated for read-only endpoints |

---

## 9. Test Types & Coverage Matrix

| Endpoint Group | Smoke | Functional | Negative | Auth | Boundary |
|---|---|---|---|---|---|
| Pet | ✓ | ✓ | ✓ | ✓ | ✓ |
| Store | ✓ | ✓ | ✓ | Partial | ✓ |
| User | ✓ | ✓ | ✓ | N/A | ✓ |

---

## 10. Entry Criteria

- [ ] Test plan reviewed and approved
- [ ] Test environment (`petstore.swagger.io`) is reachable
- [ ] OpenAPI spec accessible at `/v2/swagger.json`
- [ ] Test tools installed and configured (Postman/curl/automation)
- [ ] Test data templates prepared (unique usernames per run)
- [ ] Test cases reviewed ([TEST-CASES.md](./TEST-CASES.md))

---

## 11. Exit Criteria

- [ ] All P0 test cases executed with ≥ 95% pass rate
- [ ] All P1 test cases executed with ≥ 90% pass rate
- [ ] No open P0/P1 defects (or accepted with documented workaround)
- [ ] Smoke suite passes end-to-end
- [ ] Test execution log completed
- [ ] Test summary report delivered

---

## 12. Suspension & Resumption Criteria

### Suspend testing if:

- Petstore API is unreachable for > 30 minutes
- Widespread 5xx errors across multiple endpoints
- OAuth/authorization completely broken blocking P0 pet write tests

### Resume when:

- Service restored and smoke tests pass
- Blocker defects resolved or tests adjusted for known demo limitations

---

## 13. Test Deliverables

| Deliverable | Location |
|---|---|
| Test Plan | TEST-PLAN.md (this document) |
| Test Cases | TEST-CASES.md |
| Test Execution Log | TEST-CASES.md (template) |
| Defect Reports | TEST-CASES.md (template) |
| Test Summary Report | Created post-execution |

---

## 14. Roles & Responsibilities

| Role | Responsibility |
|---|---|
| **QA Lead** | Plan approval, reporting, exit criteria sign-off |
| **API Tester** | Execute test cases, log results, raise defects |
| **Automation Engineer** | Build/maintain Postman collection or CI smoke job |
| **Dev / API Owner** | Triage defects (N/A for demo — document as known issues) |

---

## 15. Schedule & Milestones

| Phase | Activity | Duration |
|---|---|---|
| **Phase 1** | Environment setup, smoke tests | 0.5 day |
| **Phase 2** | Pet API — full execution | 1 day |
| **Phase 3** | Store API — full execution | 0.5 day |
| **Phase 4** | User API — full execution | 0.5 day |
| **Phase 5** | Negative & security tests | 0.5 day |
| **Phase 6** | Regression smoke + report | 0.5 day |

**Total estimated effort:** 3.5 days (manual); 1 day for automation setup (optional)

---

## 16. Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Shared demo data conflicts | Medium | High | Use unique usernames/timestamps; create own pets before read/update/delete |
| OAuth setup complexity | Medium | Medium | Use Swagger UI Authorize; document token workaround |
| Intermittent 404 on demo data | Low | Medium | Create resources in same test session before dependent steps |
| API behavior differs from spec | Medium | Medium | Log as spec defect; note actual vs. expected in results |
| Rate limiting | Low | Low | Respect `X-Rate-Limit` header; add delays if needed |
| Deprecated `/pet/findByTags` | Low | Known | Test for backward compatibility only; mark P2 |

---

## 17. Defect Management

| Severity | Definition | Example |
|---|---|---|
| **Critical** | Core CRUD broken, no workaround | POST `/pet` always returns 500 |
| **High** | Major feature wrong; workaround exists | Wrong status code on valid delete |
| **Medium** | Non-critical incorrect behavior | Missing response header on login |
| **Low** | Cosmetic / doc mismatch | Description typo in error message |

Defects against the **public demo** should be documented for learning purposes; they may not be fixed by the Swagger team.

---

## 18. Test Execution Order

Execute in this sequence to respect data dependencies:

```
1. Smoke (TC-SMOKE-001 → TC-SMOKE-006)
2. User Setup (create test user for login tests)
3. Pet CRUD (create → read → update → delete)
4. Pet Search (findByStatus, findByTags)
5. Store (inventory → place order → get → delete order)
6. User CRUD & auth (login → get → update → logout → delete)
7. Negative tests (per module)
8. Security tests (missing auth, invalid api_key)
9. Regression smoke
```

---

## 19. Smoke Test Checklist

Quick validation (~15 minutes):

- [ ] `GET /store/inventory` → 200, JSON map of statuses
- [ ] `GET /pet/1` → 200 or 404 (pet may not exist)
- [ ] `POST /pet` with valid body → 200 (with auth) or document auth requirement
- [ ] `GET /pet/findByStatus?status=available` → 200, array response
- [ ] `POST /store/order` with valid order → 200, order object returned
- [ ] `GET /user/login?username=user1&password=pass123` → 200, session token in body
- [ ] `GET /user/user1` → 200, user object (if user exists)

---

## 20. References

- [Swagger Petstore UI](https://petstore.swagger.io/)
- [OpenAPI Spec](https://petstore.swagger.io/v2/swagger.json)
- [README.md](./README.md)
- [TEST-CASES.md](./TEST-CASES.md)
