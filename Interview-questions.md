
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

---

## What is the DOM?
Answer:

> The DOM stands for Document Object Model.
> It’s a programming interface for web documents — basically, it represents the structure of a web page as a tree of elements (like \<div>\, \<button>\, \<input>\, etc.).  
>
> It allows scripts like JavaScript or Selenium to access and manipulate the content, structure, and styling of the web page dynamically.
>
> Why is the DOM important for QA / Test Automation?  
> A QA engineer interacts with the DOM to:
>
> * Locate elements using locators like id, class, xpath, css selectors, etc.
> * Check visibility, state, or content of elements (is_displayed(), get_attribute())
> * Simulate user actions like clicking buttons, entering text, or submitting forms
>
> For example, in Selenium or Playwright, I use selectors to interact with elements on the DOM:
> ```
> driver.find_element(By.ID, "submit-button").click()
> ```
> Extra:
> _The DOM updates dynamically when JavaScript modifies the page, so understanding how the DOM changes is important when handling AJAX elements, waits, or dynamic content._

---
