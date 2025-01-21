
# 🛡️ SQL Injection Exam Preparation

## 🗂️ Checklist for SQL Injection Testing

### 1️⃣ Identifying SQL Injection
#### 🛠️ Steps
1. **Intercept Requests**:
   - Use Burp Suite to capture parameters in GET, POST, or cookies.
2. **Test Basic Payloads**:
   - `' OR 1=1-- -`: Confirms injection vulnerability with always-true conditions.
   - `' AND 1=2-- -`: Confirms injection using always-false conditions.
3. **Error Messages**:
   - Inject single quotes (`'`) or other symbols to trigger SQL errors.

---

### 2️⃣ UNION-Based SQL Injection
#### 🛠️ Steps
1. **Determine Column Count**:
   - Inject: `'+UNION+SELECT+NULL,NULL-- -`.
   - Increase the number of `NULL` until no error appears.
2. **Test for Data Types**:
   - Replace `NULL` with text values (e.g., `'abc'`) to identify columns accepting text.
3. **Retrieve Data**:
   - Inject: `'+UNION+SELECT+username,password+FROM+users-- -`.

---

### 3️⃣ Blind SQL Injection (Boolean-Based)
#### 🛠️ Steps
1. **True/False Conditions**:
   - Test: `' AND 1=1-- -` (true) and `' AND 1=2-- -` (false).
   - Observe changes in responses or page content.
2. **Infer Data**:
   - Use payloads like: `' AND SUBSTRING((SELECT database()),1,1)='a'-- -`.

---

### 4️⃣ Blind SQL Injection (Time-Based)
#### 🛠️ Steps
1. **Introduce Delays**:
   - MySQL: `' AND SLEEP(10)-- -`.
   - PostgreSQL: `'||pg_sleep(10)--`.
2. **Measure Response Times**:
   - Confirm if delays match expected values to verify injection.

---

### 5️⃣ Exploiting NoSQL Injection
#### 🛠️ Steps
1. **Test Operators**:
   - MongoDB: `{ "$ne": "" }` or `{ "$regex": ".*" }`.
2. **Bypass Authentication**:
   - Inject `{ "username": "admin", "password": { "$ne": "" } }`.

---

## 🌐 Mind Map for SQL Injection Vulnerabilities

### Central Node: SQL Injection Techniques
- **Types of Injection**:
  - Classic SQLi: Union-based, Error-based.
  - Blind SQLi: Boolean, Time-based.
  - NoSQL Injection: MongoDB-specific operators.
- **Exploitation Goals**:
  - Data Retrieval: Extract sensitive data like usernames and passwords.
  - Authentication Bypass: Gain unauthorized access.
  - Database Enumeration: Discover database names, tables, and columns.
- **Defense Mechanisms**:
  - Parameterized Queries: Use placeholders (`?`) to prevent direct injection.
  - Input Validation: Reject special characters.
  - ORMs: Use secure database abstraction layers.

---

## 📌 Key Highlights and Techniques
- **Payload Basics**:
  - `' OR 1=1-- -`: Simple true condition.
  - `' AND SLEEP(10)-- -`: Time-based delay for MySQL.
  - `{ "$ne": "" }`: MongoDB NoSQL injection to bypass checks.
- **Common Tools**:
  - **Burp Suite**: Intercept, modify, and test requests.
  - **SQLmap**: Automate SQLi detection and data extraction.
- **Automation Tips**:
  - Use Burp Intruder for brute-forcing payloads.
  - Script repetitive tasks (e.g., extracting data via Blind SQLi).

---

## ✅ Best Practices for Exam Success
1. **Prepare Payloads**:
   - Maintain a cheat sheet of payloads for different database types.
2. **Use Tools Wisely**:
   - Combine manual testing with automated tools like SQLmap.
3. **Document Findings**:
   - Keep track of successful payloads and extracted data systematically.
4. **Stay Focused**:
   - Prioritize likely injection points: parameters, cookies, and headers.

---
