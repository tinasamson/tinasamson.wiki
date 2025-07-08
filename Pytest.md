# pytest – Backend Testing Cheat Sheet

---

## 1. What is pytest?

**pytest** is a popular Python testing framework used for:
- Unit testing
- Integration testing
- API/backend testing

**Key benefits**:
- Simple syntax
- Rich plugin support
- Powerful fixtures system
- Easy to scale from small to large test suites

---

## 2. Basic Test Structure

```python
# test_example.py

def test_addition():
    result = 2 + 3
    assert result == 5
```
**Test functions:**

* Start with test_
* Use assert statements for validations

---

## 3. Running Tests
From the command line:
```
pytest
```
Other options:
```
pytest -v               # verbose
pytest -k "login"       # run tests with 'login' in name
pytest -m "api"         # run tests with specific marker
pytest tests/api/       # run tests from a folder
```

---

## 4. Fixtures
Fixtures are used to define setup and teardown logic, and reuse test data or configurations.
```
import pytest

@pytest.fixture
def db_connection():
    conn = connect_to_test_db()
    yield conn
    conn.close()
```
Usage:
```
def test_query_users(db_connection):
    result = db_connection.query("SELECT * FROM users")
    assert len(result) > 0
```
**Fixtures can be:**

* Scoped: function, module, session, etc.
* Auto-used: @pytest.fixture(autouse=True)

---

## 5. API / Backend Testing Example
Using requests library to test REST APIs:
```
import requests

def test_get_user():
    response = requests.get("https://api.example.com/users/1")
    assert response.status_code == 200
    assert response.json()["id"] == 1
```

---

## 6. Parametrize Tests
Use @pytest.mark.parametrize to run the same test with multiple data sets.
```
import pytest

@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 5),
    (1, 1, 2),
    (0, 0, 0)
])
def test_add(a, b, expected):
    assert a + b == expected
```

---

## 7. Markers
Custom markers let you group or categorize tests.
```
import pytest

@pytest.mark.api
def test_login_api():
    ...
```
Run tests with a marker:
```
pytest -m "api"
```
Declare custom markers in pytest.ini:
```
[pytest]
markers =
    api: mark a test as part of the API suite
    db: mark tests that use the database
```

---

## 8. pytest.ini Configuration
Common config file:
```
[pytest]
addopts = -v --tb=short
testpaths = tests
python_files = test_*.py
```

---

## 9. Setup and Teardown (Alternative to Fixtures)
Although fixtures are preferred, you can also use:
```
def setup_function():
    print("setup")

def teardown_function():
    print("teardown")
```

---

## 10. Plugins and Extensions
Useful plugins:

* pytest-cov → code coverage
* pytest-xdist → parallel test execution
* pytest-html → generate HTML reports
* pytest-mock → mocking made easy

Install with:
```
pip install pytest-cov pytest-html
```

---

## 11. Best Practices
* Use clear test names (test_user_login_success)
* Separate test data with parametrize
* Keep tests small and focused
* Use fixtures for DB, auth, setup logic
* Integrate with CI (GitHub Actions, Jenkins, etc.)

---

# 🧪 pytest – Common Interview Questions and Answers

---

## ❓ 1. How do you write reusable setup code in pytest?

**Answer:**

> You use **fixtures** with the `@pytest.fixture` decorator. Fixtures allow you to define setup (and optional teardown) logic that can be reused across multiple test functions.
>
> ```python
> import pytest
>
> @pytest.fixture
> def db_connection():
>     conn = connect_to_test_db()
>     yield conn
>     conn.close()
> ```
> You can then inject the fixture into any test:
> ```
> def test_users_query(db_connection):
>     result = db_connection.query("SELECT * FROM users")
>     assert result
> ```
> Fixtures improve readability, modularity, and test maintainability.

---

## 2. What’s the difference between @pytest.fixture and setup_function()?
Answer:

> * @pytest.fixture is modern, flexible, and reusable. It allows for:
>   * Dependency injection
>   * Different scopes (function, module, session)
>   * Multiple fixtures in a test
> * setup_function() is part of the older xUnit-style setup system. It runs before every test function in the module and doesn’t allow dependency injection.
>
> **Best practice**: Use fixtures for cleaner, modular test setups.

---

## 3. How do you test APIs with pytest?
Answer:

> You can test APIs by combining pytest with the requests library:
> ```
> import requests
>
> def test_get_user():
>     response = requests.get("https://api.example.com/users/1")
>     assert response.status_code == 200
>     assert "username" in response.json()
> ```
> You can also use fixtures to reuse common logic like authentication or base URLs:
> ```
> @pytest.fixture
> def api_headers():
>     return {"Authorization": "Bearer token123"}
> ```
> This improves test reusability and reduces duplication.

---

## 4. How do you parametrize tests?
Answer:

> You use the @pytest.mark.parametrize decorator to run the same test with different sets of inputs:
> ```
> import pytest
>
> @pytest.mark.parametrize("a, b, expected", [
>     (1, 2, 3),
>     (2, 2, 4),
>     (5, 0, 5),
> ])
> def test_add(a, b, expected):
>     assert a + b == expected
> ```
> Parametrization is useful for data-driven testing and improves coverage without writing duplicate test cases.

---

## 5. How can you organize tests into logical groups?
Answer:

> You can group tests using custom markers (tags):
> ```
> import pytest
>
> @pytest.mark.api
> def test_login_api():
>     ...
> ```
> And run specific groups like:
> ```
> pytest -m "api"
> ```
> Declare them in pytest.ini:
> ```
> [pytest]
> markers =
>     api: mark API-related tests
>     db: mark database tests
> ```
> Other ways to organize:
>
> * Group by folders and modules
> * Use test classes for shared fixtures or context

---

## 6. How do you run only a subset of tests?
Answer:

> Several ways to run specific tests:
> * By file:
> ```
> pytest tests/test_login.py
> ```
> * By test name or keyword:
> ```
> pytest -k "login"
> ```
> * By marker:
> ```
> pytest -m "api"
> ```
> * By folder:
> ```
> pytest tests/api/
> ```
> This is useful for running focused test subsets during development or CI/CD pipelines.

---
