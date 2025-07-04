# 🌐 REST API – Interview Review Guide (QA/SDET Focus)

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
