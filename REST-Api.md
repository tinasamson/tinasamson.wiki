# 🌐 REST API – Interview Review Guide

---

## 📌 1. What is a REST API?

**REST** (Representational State Transfer) is an architectural style for designing networked applications.  
A **REST API** allows systems to communicate over **HTTP** using standard methods (GET, POST, etc.).

RESTful APIs are:
- Stateless
- Resource-based (each resource has a URI)
- Use standard HTTP methods

---

## 🔗 2. HTTP Methods (Verbs)

| Method | Purpose                  | Example                            |
|--------|--------------------------|-------------------------------------|
| GET    | Read/fetch data          | `GET /users`                        |
| POST   | Create new resource      | `POST /users`                       |
| PUT    | Update existing resource | `PUT /users/1`                      |
| PATCH  | Partial update           | `PATCH /users/1`                    |
| DELETE | Delete resource          | `DELETE /users/1`                   |

---

## 🧱 3. Common HTTP Status Codes

| Code | Meaning                     | Use Case                        |
|------|-----------------------------|----------------------------------|
| 200  | OK                          | Successful GET/PUT request       |
| 201  | Created                     | Resource successfully created    |
| 204  | No Content                  | Successful DELETE                |
| 400  | Bad Request                 | Invalid input                    |
| 401  | Unauthorized                | Missing/invalid auth             |
| 403  | Forbidden                   | Valid auth, but access denied    |
| 404  | Not Found                   | Resource doesn’t exist           |
| 500  | Internal Server Error       | Server-side issue                |

---

## 🧪 4. Request Structure

**Typical HTTP request to a REST API:**

```http
POST /users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer &lt;token&gt;

{
  "name": "Ana",
  "email": "ana@example.com"
}
```
---

## 📦 5. Response Format
Most REST APIs return JSON:
```
{
  "id": 123,
  "name": "Ana",
  "email": "ana@example.com"
}
```

---

## 🔐 6. Authentication Methods
* No Auth (public endpoints)
* API Key
* Basic Auth
* OAuth 2.0 / Bearer Tokens (most common for secure APIs)

Example header:
```
Authorization: Bearer eyJhbGciOiJIUzI1...
```

---

## ⚙️ 7. Tools to Test REST APIs

* Postman 🧪 (manual testing, assertions, environments)
* curl (CLI testing)
* pytest + requests (automated API testing in Python)
* Newman (Postman test runner for CI)

---

## 🧰 8. REST in Automated Tests (Python Example)
```
import requests

def test_get_user():
    response = requests.get("https://api.example.com/users/1")
    assert response.status_code == 200
    data = response.json()
    assert data["name"] == "Ana"
```

---

## 🔄 9. REST vs SOAP (Quick Comparison)

REST | SOAP
-- | --
Lightweight, simple | Heavy, XML-based
Uses JSON or XML | Only XML
Stateless | Can be stateful
Fast and widely used | Used in enterprise systems

---

## 📘 10: Best Practices for REST APIs

* Use nouns in URLs (/users, not /getUsers)
* Use proper HTTP methods
* Return meaningful status codes
* Validate inputs and return error messages
* Secure endpoints with auth
* Use pagination for large lists (?page=2&limit=10)

---

# REST API Interview Questions

---

## ✅ 1. What’s the difference between PUT and PATCH?
Answer:

> **PUT** is used to completely replace a resource. It requires the full payload.
> **PATCH** is used to partially update a resource — only the fields you want to change.
>
> Example:
> * PUT /users/1 with full user data
> * PATCH /users/1 with only {"email": "new@example.com"}

---

## ✅ 2. What status code do you return for a successful creation?
Answer:

> The correct status code is 201 Created.
> It indicates that a new resource was successfully created on the server.
>
> Example: POST /users → returns 201 Created and the new resource in the response body.

---

## ✅ 3. How do you test a REST API manually? And automatically?
Answer:

> **Manually:**
> I use tools like Postman or curl to send requests, inspect responses, and verify status codes, headers, and body data.
>
> **Automatically:**
> I use frameworks like pytest with the requests library to write automated test cases that check API behavior, including assertions for response codes, structure, and data values.

---

## ✅ 4. What is idempotency in HTTP methods?
Answer:

> An HTTP method is idempotent if making the same request multiple times has the same effect as making it once.
>
> For example:
> * GET, DELETE, and PUT are idempotent
> * POST is not idempotent, because it creates a new resource each time

---

## ✅ 5. How do you handle authentication in a REST API?
Answer:

> There are several ways, but the most common are:
>
> * API Keys (simple, but less secure)
> * Basic Auth (username/password encoded in header)
> * Bearer Tokens (usually with OAuth 2.0 or JWT)
>
> _In headers:_
>
> Authorization: Bearer <token>

---

## ✅ 6. What’s the structure of a typical API request/response?
Answer:

> A typical API request includes:
>
> * HTTP Method (GET, POST, etc.)
> * Endpoint (URL)
> * Headers (e.g. Content-Type, Authorization)
> * Body (for POST, PUT, PATCH – usually JSON)
>
> The response usually includes:
>
> * HTTP Status Code
> * Headers
> * JSON body with data or error message

---

## ✅ 7. How do you handle pagination or filtering in APIs?
Answer:

> Most REST APIs use query parameters to paginate or filter results.
>
> Pagination example:
> ```
> GET /users?page=2&limit=10
> ```
>
> Filtering example:
> ```
> GET /orders?status=completed&date=2024-01-01
> ```

---

## ✅ 8. What’s the difference between REST and SOAP?
Answer:

> * **REST** is lightweight, uses JSON or XML, and is stateless. It works over HTTP and is easier to use.
>
> * **SOAP** is a protocol that uses only XML, and is more strict and verbose. It often works over HTTP but also supports other protocols.
>
> REST is more common in modern web/mobile APIs.

---

## ✅ 9. How do you test for negative cases in API testing?
Answer:

> I test how the API behaves with invalid input, missing parameters, wrong auth, or non-existent resources.
>
> Example tests:
>
> * Send POST /users with missing email
> * Try to GET /orders/9999 (non-existing ID)
> * Use expired or missing token
>
> I assert that the API returns appropriate error codes like 400, 401, 403, or 404.

---

## ✅ 10. What are some common response codes and what do they mean?
Answer:
Code | Meaning
-- | --
200 | OK – successful request
201 | Created – new resource created
204 | No Content – successful, but no body
400 | Bad Request – invalid input
401 | Unauthorized – no/invalid auth
403 | Forbidden – access denied
404 | Not Found – resource doesn't exist
500 | Internal Server Error – server crash or bug

---

