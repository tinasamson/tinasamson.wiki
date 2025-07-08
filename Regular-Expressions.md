# Regular Expressions – Interview Review Guide

---

## 1. What is a Regular Expression?

A **regular expression (regex)** is a sequence of characters that defines a search pattern.  
It’s used for:
- Searching and matching text
- Validating formats (emails, phone numbers)
- Replacing or extracting content

---

## 2. Basic Regex Syntax

| Symbol | Meaning                              | Example         |
|--------|--------------------------------------|-----------------|
| `.`    | Any character except newline         | `a.c` → `abc`   |
| `^`    | Start of string                      | `^Hello`        |
| `$`    | End of string                        | `end$`          |
| `*`    | 0 or more repetitions                | `lo*` → `loo`   |
| `+`    | 1 or more repetitions                | `lo+` → `loo`   |
| `?`    | 0 or 1 repetition (optional)         | `colou?r`       |
| `[]`   | Character class                      | `[a-z]`, `[0-9]`|
| `[^]`  | Negated character class              | `[^a-z]`        |
| `{n}`  | Exactly n times                      | `\d{3}`         |
| `{n,}` | n or more                            | `\d{2,}`        |
| `{n,m}`| Between n and m times                | `\d{2,4}`       |
| `|`    | OR operator                          | `yes|no`        |
| `()`   | Grouping / Capturing                 | `(abc)+`        |
| `\`    | Escape special characters            | `\.` → literal .|

---

## 3. Common Patterns

| Pattern        | Meaning                             |
|----------------|-------------------------------------|
| `\d`           | Digit (0–9)                         |
| `\D`           | Non-digit                           |
| `\w`           | Word character (a-z, A-Z, 0-9, _)   |
| `\W`           | Non-word character                  |
| `\s`           | Whitespace                         |
| `\S`           | Non-whitespace                     |
| `.`            | Any character                      |

---

## 4. Validation Examples

- **Email:** `^[\w\.-]+@[\w\.-]+\.\w{2,}$`
- **Phone (US):** `^\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}$`
- **Postal code:** `^\d{5}(-\d{4})?$`
- **Only letters:** `^[a-zA-Z]+$`
- **Date (yyyy-mm-dd):** `^\d{4}-\d{2}-\d{2}$`

---

## 5. Python Regex Example

```python
import re

pattern = r"^\d{3}-\d{2}-\d{4}$"
text = "123-45-6789"

if re.match(pattern, text):
    print("Valid format")
```

---

🌐 JavaScript Regex Example
```
const pattern = /^\d{3}-\d{2}-\d{4}$/;
const text = "123-45-6789";

if (pattern.test(text)) {
  console.log("Valid format");
}
```

---

## 6. Regex Flags

Flag | Python | JavaScript | Meaning
-- | -- | -- | --
i | re.IGNORECASE | /pattern/i | Case-insensitive
g | N/A | /pattern/g | Global search (all matches)
m | re.MULTILINE | /pattern/m | ^ and $ match line start/end
s | re.DOTALL | /pattern/s | . matches newline too

---

## 7. Best Practices

* Use raw strings in Python: r"^\d{3}$"
* Always test your regex with tools like [regex101.com](https://regex101.com/)
* Prefer clarity over complexity
* Use named groups or comments in complex regex (Python: (?P<name>...))

---
# Regex Interview Questions

## 1. How do you validate an email address with regex?
Answer:

> You can use a regular expression like this:
> ```
> ^[\w\.-]+@[\w\.-]+\.\w{2,}$
> ```
> It checks for:
>
> * One or more word characters, dots, or hyphens before the @
> * A valid domain with at least one dot
> * A domain extension with 2 or more characters

> Note: Email regex can get very complex. In most cases, this pattern is good enough for validation unless you need RFC-level strictness.

---

## 2. What's the difference between + and * in regex?
Answer:

> * "+ means "one or more" repetitions → Example: a+ matches a, aa, aaa"
>
> * "* means "zero or more" repetitions → Example: a* matches ``, a, aa, aaa"
>
> So, * allows empty matches, while + requires at least one character.

---

## 3. How do you extract a value using capturing groups?
Answer:
>
> You can place part of your regex inside parentheses () to capture it:
> ```
> Order ID: (\d+)
> ```
> In Python:
> ```
> match = re.search(r"Order ID: (\d+)", text)
> if match:
>     print(match.group(1))  # prints the captured number
>
> ```
> Capturing groups are useful when you want to extract specific pieces from a string (like IDs, dates, or codes).

---

## 4. How would you find all numbers in a string?
Answer:

> I would use the regex \d+, which matches one or more digits.
> In Python:
> ```
> re.findall(r"\d+", "The price is 42 and the ID is 1234")
> # Output: ['42', '1234']
> ```
> In JavaScript:
> ```
> "The price is 42".match(/\d+/g); // ['42']
> ```

---

## 5. How do regex engines behave differently in Python vs JavaScript?
Answer:

> * In Python, you need to import the re module and use functions like match(), search(), findall().
> * In JavaScript, regex is built into the language using /pattern/ and methods like .match() or .test().
>
> Example in Python:
> ```
> import re
> re.match(r"\d+", "123abc")
> ```
> Example in JS:
> ```
> /\d+/.test("123abc")
> ```
> Also, lookbehinds are supported in Python but only partially supported in JavaScript (and only in modern engines).

---
