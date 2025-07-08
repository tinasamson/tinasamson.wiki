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


