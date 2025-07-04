
## What is SQL injection?

> SQL Injection is a security vulnerability that happens when user input is not properly sanitized and gets inserted directly into an SQL query. It allows attackers to manipulate the query logic, potentially gaining unauthorized access to data. The best way to prevent it is by using parameterized queries or prepared statements.
>
> Example in python
> ```
> username = input("Enter username:")
> query = f"SELECT * FROM users WHERE name = '{username}'"
>
> ```
>
> if the user writes:
> ```
> ' OR 1=1 --
> ```
> The query becomes:
> ```
> SELECT * FROM users WHERE name = '' OR 1=1 --'
> ```
> This returns all users (because 1=1 is always true) and may allow unauthorized access.
>
> **❗ Why is it a risk?**
>
> * It allows you to read, modify, or delete data.
> * It can reveal passwords, card details, etc.
> * It can even delete the entire database if commands like DROP TABLE are executed.
>
> **✅ How can it be prevented?**
>
> * Use prepared statements (parameterized queries).
> * Never directly concatenate user values ​​in queries.
> * Validate and sanitize input.

---

## What is CI/CD?

> **CI/CD** stands for **Continuous Integration** and **Continuous Delivery/Deployment**.
> It's a modern software development practice used to **automate building, testing, and releasing** software.
>
> **CI – Continuous Integration**
>
> CI means that **developers frequently integrate code** into a shared repository (like Git).
> Each integration triggers **automated builds and tests** to catch bugs early.
>
> 🔹 Example tools: GitHub Actions, Jenkins, CircleCI, GitLab CI

> **CD – Continuous Delivery / Deployment**
>
> CD extends CI by **automating the delivery** of code to production or staging environments.
>
>* **Continuous Delivery** = Code is always ready to be deployed (manual approval step).
>* **Continuous Deployment** = Every change that passes tests is **automatically deployed** to production.
>
>Example from a QA/SDET perspective:
>
> In my projects, CI/CD pipelines run every time there’s a pull request.  
> The pipeline runs **unit tests, linting, UI tests (e.g., Selenium)**, and API tests automatically.  
> This helps catch bugs earlier and ensures the application is stable before release.  


