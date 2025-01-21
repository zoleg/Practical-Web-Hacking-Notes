  

# 🔒 Access Control Exam Preparation

  

## 🗂️ Checklist for Access Control Testing

  

### 1️⃣ IDOR (Insecure Direct Object Reference)

#### 🛠️ Steps

1. Intercept a request containing user-controlled parameters (e.g., `id=123`).

2. Modify the parameter value to another user's identifier (e.g., `id=124`).

3. Analyze the response for unauthorized access to sensitive information or actions.

4. Automate enumeration using Burp Intruder for sequential or predictable IDs.

5. Validate successful exploitation by accessing restricted data or functions.

  

---

  

### 2️⃣ Multi-Step Processes with Missing Access Control

#### 🛠️ Steps

1. Log in as an administrator and capture sensitive requests (e.g., `POST /admin-roles`).

2. Replay the captured request using a low-privileged user’s session cookie.

3. Modify parameters like `username` to escalate privileges or perform admin actions.

4. Validate role or privilege changes by checking the affected account or function.

  

---

  

### 3️⃣ Referer-Based Access Control

#### 🛠️ Steps

1. Intercept an admin action request dependent on the `Referer` header.

2. Remove or modify the `Referer` header in Burp Suite Repeater.

3. Replace the admin session cookie with a standard user's session cookie.

4. Send the modified request to test if access is granted without proper validation.

  

---

  

### 4️⃣ Unprotected Admin Functionality

#### 🛠️ Steps

1. Enumerate hidden endpoints using `/robots.txt` or tools like `ffuf`.

2. Access sensitive paths directly (e.g., `/administrator-panel`).

3. Perform admin actions (e.g., deleting a user) without authentication.

4. Confirm actions are successful by checking the application interface.

  

---

  

## 🌐 Mind Map for Access Control Vulnerabilities

  

### Central Node: Access Control Issues

- **IDOR (Insecure Direct Object Reference)**:

  - Modify user-controlled parameters to access unauthorized data.

  - Common in APIs with predictable object identifiers.

- **Multi-Step Process Vulnerabilities**:

  - Missing validation on critical steps allows privilege escalation.

  - Exploit by capturing and replaying admin requests with modified sessions.

- **Referer-Based Access Control**:

  - Weak reliance on client-provided headers for sensitive actions.

  - Exploited by removing or manipulating the Referer header.

- **Unprotected Admin Functionality**:

  - Sensitive admin endpoints accessible without proper authentication.

  - Easily found via enumeration tools or `/robots.txt` files.

  

---

  

## 📌 Key Highlights and Techniques

- **IDOR Detection**:

  - Test sequential or predictable IDs in URLs or API requests.

  - Verify responses for unauthorized access to data or functionality.

- **Session Cookie Manipulation**:

  - Replace admin session cookies with low-privileged session cookies to test validation.

  - Ensure cookies are tied to both role and identity server-side.

- **Tools for Testing**:

  - **Burp Suite**: Repeater for manual requests, Intruder for automation.

  - **ffuf**: For endpoint enumeration (e.g., finding `/administrator-panel`).

  

---

  

## ✅ Best Practices for Exam Success

1. Test all endpoints for role and object-level authorization.

2. Always validate user-controlled inputs, including headers and parameters.

3. Use tools to automate repetitive testing, like parameter enumeration or endpoint discovery.

4. Document findings with detailed steps to reproduce vulnerabilities.

  

---