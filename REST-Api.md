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
</code></pre>
<hr>
<h2>📦 5. Response Format</h2>
<p>Most REST APIs return <strong>JSON</strong>:</p>
<pre><code class="language-json">{
  "id": 123,
  "name": "Ana",
  "email": "ana@example.com"
}
</code></pre>
<hr>
<h2>🔐 6. Authentication Methods</h2>
<ul>
<li>
<p><strong>No Auth</strong> (public endpoints)</p>
</li>
<li>
<p><strong>API Key</strong></p>
</li>
<li>
<p><strong>Basic Auth</strong></p>
</li>
<li>
<p><strong>OAuth 2.0 / Bearer Tokens</strong> (most common for secure APIs)</p>
</li>
</ul>
<p>Example header:</p>
<pre><code class="language-http">Authorization: Bearer eyJhbGciOiJIUzI1...
</code></pre>
<hr>
<h2>⚙️ 7. Tools to Test REST APIs</h2>
<ul>
<li>
<p><strong>Postman</strong> 🧪 (manual testing, assertions, environments)</p>
</li>
<li>
<p><strong>curl</strong> (CLI testing)</p>
</li>
<li>
<p><strong>pytest + requests</strong> (automated API testing in Python)</p>
</li>
<li>
<p><strong>Newman</strong> (Postman test runner for CI)</p>
</li>
</ul>
<hr>
<h2>🧰 8. REST in Automated Tests (Python Example)</h2>
<pre><code class="language-python">import requests

def test_get_user():
    response = requests.get("https://api.example.com/users/1")
    assert response.status_code == 200
    data = response.json()
    assert data["name"] == "Ana"
</code></pre>
<hr>
<h2>🔄 9. REST vs SOAP (Quick Comparison)</h2>

REST | SOAP
-- | --
Lightweight, simple | Heavy, XML-based
Uses JSON or XML | Only XML
Stateless | Can be stateful
Fast and widely used | Used in enterprise systems


<hr>
<h2>❓ 10. Common REST API Interview Questions</h2>
<ul>
<li>
<p>What’s the difference between PUT and PATCH?</p>
</li>
<li>
<p>What status code do you return for a successful creation?</p>
</li>
<li>
<p>How do you test a REST API manually? And automatically?</p>
</li>
<li>
<p>What is idempotency in HTTP methods?</p>
</li>
<li>
<p>How do you handle authentication?</p>
</li>
<li>
<p>What’s the structure of a typical API request/response?</p>
</li>
<li>
<p>How do you handle pagination or filtering in APIs?</p>
</li>
</ul>
<hr>
<h2>📘 Bonus: Best Practices for REST APIs</h2>
<ul>
<li>
<p>Use nouns in URLs (<code inline="">/users</code>, not <code inline="">/getUsers</code>)</p>
</li>
<li>
<p>Use proper HTTP methods</p>
</li>
<li>
<p>Return meaningful status codes</p>
</li>
<li>
<p>Validate inputs and return error messages</p>
</li>
<li>
<p>Secure endpoints with auth</p>
</li>
<li>
<p>Use pagination for large lists (<code inline="">?page=2&amp;limit=10</code>)</p>
</li>
</ul>
<pre><code>
---
