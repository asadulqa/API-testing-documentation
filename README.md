# Swagger Petstore — API Test Documentation

[![API](https://img.shields.io/badge/API-Swagger%20Petstore-green)](https://petstore.swagger.io/)
[![Swagger UI](https://img.shields.io/badge/Swagger%20UI-Open%20Spec-blue)](https://petstore.swagger.io/)
[![Test Type](https://img.shields.io/badge/Test%20Type-API%20Testing-orange)]()
[![Version](https://img.shields.io/badge/API%20Version-1.0.7-lightgrey)]()

> Structured API test plan and test cases for the [Swagger Petstore demo API](https://petstore.swagger.io/) — suitable for manual API testing, Postman/Newman collections, REST Assured, pytest, and QA portfolio work.

---

## Table of Contents

- [Overview](#overview)
- [Documentation Structure](#documentation-structure)
- [Application Under Test](#application-under-test)
- [Quick Start](#quick-start)
- [Base URL & Authentication](#base-url--authentication)
- [API Modules](#api-modules)
- [Recommended Tools](#recommended-tools)
- [How to Use This Suite](#how-to-use-this-suite)
- [References](#references)

---

## Overview

| Field | Details |
|---|---|
| **Project Name** | Swagger Petstore API Test Suite |
| **Swagger UI** | https://petstore.swagger.io/ |
| **Base API URL** | `https://petstore.swagger.io/v2` |
| **OpenAPI Spec** | https://petstore.swagger.io/v2/swagger.json |
| **Document Version** | 1.0 |
| **Test Type** | API — Functional, Negative, Security, Contract, Smoke |
| **Purpose** | Validate Pet, Store, and User endpoints for correct behavior, error handling, and schema compliance |

This repository contains a **test plan** and detailed **test cases** for REST API testing of the Swagger Petstore sample server. The Petstore API is a widely used demo for learning Swagger/OpenAPI, API automation, and QA best practices.

---

## Documentation Structure

| File | Description |
|---|---|
| **[TEST-PLAN.md](./TEST-PLAN.md)** | Scope, objectives, strategy, environment, entry/exit criteria, risks, and execution schedule |
| **[TEST-CASES.md](./TEST-CASES.md)** | Detailed test cases with IDs, steps, request/response expectations, and priority |
| **README.md** (this file) | Project overview, quick reference, and navigation |

---

## Application Under Test

**Swagger Petstore** is a sample REST API that models a pet store with three resource groups:

| Module | Tag | Description |
|---|---|---|
| **Pet** | `pet` | Create, read, update, delete pets; search by status/tags; upload images |
| **Store** | `store` | Inventory, place orders, retrieve and delete orders |
| **User** | `user` | User CRUD, login/logout, bulk user creation |

### Key Data Models

| Model | Required Fields | Notable Enums |
|---|---|---|
| **Pet** | `name`, `photoUrls` | `status`: available, pending, sold |
| **Order** | — | `status`: placed, approved, delivered |
| **User** | — | `userStatus` (integer) |

---

## Quick Start

### 1. Explore the API in Swagger UI

Open [https://petstore.swagger.io/](https://petstore.swagger.io/) and expand each endpoint group (`pet`, `store`, `user`).

### 2. Smoke test with curl

```bash
# Get store inventory (no auth required for api_key scope on this endpoint)
curl -s -X GET "https://petstore.swagger.io/v2/store/inventory" \
  -H "accept: application/json"

# Get pet by ID (public endpoint)
curl -s -X GET "https://petstore.swagger.io/v2/pet/1" \
  -H "accept: application/json"

# Login user
curl -s -X GET "https://petstore.swagger.io/v2/user/login?username=user1&password=pass123" \
  -H "accept: application/json" -i
```

### 3. Create a pet (requires OAuth or try via Swagger UI Authorize)

```bash
curl -s -X POST "https://petstore.swagger.io/v2/pet" \
  -H "accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Fluffy",
    "photoUrls": ["https://example.com/photo.jpg"],
    "status": "available"
  }'
```

### 4. Run test cases

Follow the execution order in [TEST-PLAN.md](./TEST-PLAN.md) and record results using the templates in [TEST-CASES.md](./TEST-CASES.md).

---

## Base URL & Authentication

| Setting | Value |
|---|---|
| **Host** | `petstore.swagger.io` |
| **Base Path** | `/v2` |
| **Schemes** | `https`, `http` |
| **Content Types** | `application/json`, `application/xml`, `multipart/form-data`, `application/x-www-form-urlencoded` |

### Security Schemes

| Scheme | Type | Usage |
|---|---|---|
| **api_key** | Header: `api_key` | Sample value: `special-key` (per API description) |
| **petstore_auth** | OAuth2 implicit | Scopes: `read:pets`, `write:pets` |

Many Pet endpoints require `petstore_auth`. Use Swagger UI **Authorize** button to set credentials, or pass `api_key: special-key` where applicable.

---

## API Modules

### Pet Endpoints

| Method | Path | Operation |
|---|---|---|
| POST | `/pet` | Add a new pet |
| PUT | `/pet` | Update an existing pet |
| GET | `/pet/findByStatus` | Find pets by status |
| GET | `/pet/findByTags` | Find pets by tags *(deprecated)* |
| GET | `/pet/{petId}` | Find pet by ID |
| POST | `/pet/{petId}` | Update pet with form data |
| DELETE | `/pet/{petId}` | Delete a pet |
| POST | `/pet/{petId}/uploadImage` | Upload an image |

### Store Endpoints

| Method | Path | Operation |
|---|---|---|
| GET | `/store/inventory` | Returns pet inventories by status |
| POST | `/store/order` | Place an order for a pet |
| GET | `/store/order/{orderId}` | Find purchase order by ID |
| DELETE | `/store/order/{orderId}` | Delete purchase order by ID |

### User Endpoints

| Method | Path | Operation |
|---|---|---|
| POST | `/user` | Create user |
| POST | `/user/createWithArray` | Create users from array |
| POST | `/user/createWithList` | Create users from list |
| GET | `/user/login` | Log user into the system |
| GET | `/user/logout` | Log out current user session |
| GET | `/user/{username}` | Get user by username |
| PUT | `/user/{username}` | Update user |
| DELETE | `/user/{username}` | Delete user |

---

## Recommended Tools

| Tool | Use Case |
|---|---|
| [Swagger UI](https://petstore.swagger.io/) | Interactive exploration and manual "Try it out" |
| [Postman](https://www.postman.com/) / [Insomnia](https://insomnia.rest/) | Manual and automated API testing |
| [curl](https://curl.se/) / [HTTPie](https://httpie.io/) | CLI smoke tests and scripting |
| [Newman](https://www.npmjs.com/package/newman) | CI/CD Postman collection runs |
| [REST Assured](https://rest-assured.io/) / [pytest + requests](https://docs.pytest.org/) | Automated API test frameworks |
| [Schemathesis](https://schemathesis.readthedocs.io/) | Property-based testing from OpenAPI spec |

---

## How to Use This Suite

1. Read **[TEST-PLAN.md](./TEST-PLAN.md)** to understand scope, priorities, and environment setup.
2. Execute test cases from **[TEST-CASES.md](./TEST-CASES.md)** in the recommended order (Smoke → Pet → Store → User → Negative → Security).
3. Log pass/fail results in the execution log template (see TEST-CASES.md).
4. Report defects using the defect template (see TEST-CASES.md).
5. Re-run smoke tests after any environment or spec changes.

---

## References

- [Swagger Petstore UI](https://petstore.swagger.io/)
- [OpenAPI 2.0 Spec (swagger.json)](https://petstore.swagger.io/v2/swagger.json)
- [Swagger Documentation](http://swagger.io/)
- [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html)
