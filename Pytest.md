# 🧪 pytest – Backend Testing Cheat Sheet

---

## 📌 1. What is pytest?

**pytest** is a popular Python testing framework used for:
- Unit testing
- Integration testing
- API/backend testing

✅ Key benefits:
- Simple syntax
- Rich plugin support
- Powerful fixtures system
- Easy to scale from small to large test suites

---

## 🧱 2. Basic Test Structure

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


