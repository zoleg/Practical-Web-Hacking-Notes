
# 🚀 Capstone Web Application Penetration Testing Walkthrough

---

## 🎯 Objective

This document provides a comprehensive methodology for conducting a **web application penetration test**, including **IDOR**, **JWT attacks**, **XSS**, and **Race Conditions**. This serves as a structured blueprint for performing a successful pen test.

---

## 📚 High-Level Summary

The walkthrough focuses on:

- **IDOR (Insecure Direct Object References)**: Testing access control flaws in object-level operations.
- **JWT Manipulation**: Exploiting improperly implemented token-based authentication.
- **XSS (Cross-Site Scripting)**: Testing for unsanitized inputs leading to script execution.
- **Race Conditions**: Exploiting concurrent requests to manipulate application state.

### Key Takeaway: **Observe, Document, and Test All Inputs and Outputs.**

---

## 📦 Definitions

| **Term**              | **Definition**                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **IDOR (BOLA)**       | Insecure Direct Object Reference or Broken Object Level Authorization.         |
| **JWT (JSON Web Token)** | A token used for authentication and session management.                     |
| **XSS**               | Cross-Site Scripting, injecting malicious scripts into web pages.              |
| **Race Condition**    | A flaw where simultaneous operations cause unexpected application behavior.     |

---

## 🛡️ Methodologies

### ✅ 1. IDOR Testing

#### Steps:
1. Identify numerical IDs in URLs (e.g., `/purchase-history?id=1`).
2. Increment or decrement the IDs using **Burp Suite Repeater**.
3. Confirm unauthorized access when viewing another user’s data.

#### Example:
```http
GET /purchase-history?id=2 HTTP/1.1
```

#### Tools:
- **Burp Suite Repeater**

---

### ✅ 2. JWT Manipulation

#### Steps:
1. Remove the `Cookie: token` header and resend the request to check enforcement.
2. Crack weak secrets using tools like `jwt_tool`.
3. Modify the token payload using `jwt.io` and resend it with **Burp Suite Repeater**.

#### Example:
```bash
python3 jwt_tool.py [token] --crack -d /usr/share/seclists/passwords.txt
```

#### Tools:
- **jwt_tool**
- **jwt.io**
- **Burp Suite**

---

### ✅ 3. XSS Testing

#### Steps:
1. Identify reflected parameters (e.g., `/login?error=Test`).
2. Inject payloads like `<script>alert(1)</script>`.
3. Use **Burp Intruder** with **Cluster Bomb** for tag and event handler combinations.

#### Example Payload:
```html
<body onkeypress=prompt()>
```

#### Tools:
- **Burp Intruder**
- **DOM Invader**

---

### ✅ 4. Race Condition Exploitation

#### Steps:
1. Identify endpoints for critical actions (e.g., `/checkout`, `/basket/update`).
2. Use **Burp Suite Repeater** to send requests in parallel.
3. Exploit race windows to manipulate application state.

#### Example:
Send `/checkout` once and `/basket/update` multiple times simultaneously.

#### Tools:
- **Burp Suite** (Parallel Requests)
- **Turbo Intruder**

---

## 🎯 Step-by-Step Walkthrough

### 🖥️ Initial Reconnaissance
- Start at `localhost` and inspect the source (`Ctrl+U`).
- Note references like `/js/custom.js` and error messages.

### 🔑 Account Creation and Enumeration
1. Create two accounts (e.g., **Poppy** and **Elfie**).
2. Test access controls using one verified and one unverified account.

### 🛡️ IDOR Testing
1. Use `/purchase-history?id=2` and test by changing IDs.
2. Observe if unauthorized data is accessed.

### 🔑 JWT Cracking and Forgery
1. Crack the JWT secret using `jwt_tool`.
2. Modify the payload (e.g., `sub=2`) and sign it with the cracked key.
3. Replace the original token in requests.

### 💥 XSS Testing
1. Inject reflected payloads into query parameters.
2. Use **Burp Intruder** to automate testing for bypasses.

### 🏁 Race Condition Testing
1. Identify endpoints for critical actions like **checkout**.
2. Group parallel requests in Burp Suite to exploit timing flaws.

---

## 🧰 Tools Used

- **Burp Suite**: Repeater, Intruder, JWT Editor
- **jwt_tool**: Cracking JWT secrets
- **DOM Invader**: DOM-based XSS analysis
- **Python Scripts**: For automated testing

---

## ✅ Key Takeaways

1. **Document Every Step**:
   - Keep track of all requests, endpoints, and test results.
2. **Automate When Possible**:
   - Leverage tools like **Burp Intruder** and **jwt_tool**.
3. **Test Access Controls**:
   - Always confirm user-level and role-based restrictions.
4. **Focus on Race Windows**:
   - Exploit timing gaps between validation and updates.

💡 _Stay organized and methodical to excel in open book exams._ 🚀
