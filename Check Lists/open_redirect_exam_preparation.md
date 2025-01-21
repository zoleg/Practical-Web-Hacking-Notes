
# 🌐 Open Redirect Exam Preparation

## 🗂️ Checklist for Open Redirect Testing

### 1️⃣ Identifying Open Redirect Vulnerabilities
#### 🛠️ Steps
1. **Inspect Query Parameters**:
   - Look for parameters like `redirectURL`, `next`, or `returnTo` in URLs.
2. **Modify Redirect Parameters**:
   - Replace values with external domains (e.g., `https://malicious.com`).
3. **Test for Redirection**:
   - Observe if the application redirects without validating the URL.

---

### 2️⃣ DOM-Based Open Redirect Exploitation
#### 🛠️ Steps
1. **Inspect Web Page Elements**:
   - Check for JavaScript handling of URLs (e.g., `location.href`).
2. **Analyze JavaScript Code**:
   - Look for regex patterns or direct URL handling in `onclick` events.
3. **Craft Malicious URL**:
   - Embed an external URL into the vulnerable parameter (e.g., `url=https://attacker.com`).
4. **Test Redirection**:
   - Verify redirection to the external domain.

---

### 3️⃣ Lab Example: DOM-Based Open Redirect
#### 🛠️ Steps
1. **Locate the Vulnerable Element**:
   - Identify buttons or links processing `url` parameters in JavaScript.
2. **Craft Exploit URL**:
   - Example:
     ```
     https://YOUR-LAB-ID.web-security-academy.net/post?postId=4&url=https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/
     ```
3. **Execute the Exploit**:
   - Paste the crafted URL into the browser and press **Enter**.
4. **Verify Redirection**:
   - Confirm redirection to the exploit server.

---

## 🌐 Mind Map for Open Redirect Vulnerabilities

### Central Node: Open Redirect Exploitation
- **Vulnerability Types**:
  - Parameter-Based: Query parameters like `redirectURL` or `returnTo`.
  - DOM-Based: JavaScript handling unvalidated inputs.
- **Attack Techniques**:
  - Phishing: Redirect users to fake login pages.
  - Malware Delivery: Redirect users to malicious sites.
- **Indicators**:
  - Lack of validation for redirect parameters.
  - JavaScript processing user-controlled URLs directly.
- **Tools**:
  - Burp Suite: Intercept and modify redirect parameters.
  - Browser Developer Tools: Inspect JavaScript handling of URLs.

---

## 📌 Key Highlights and Techniques

### Exploitation Examples
- **Simple Redirect URL**:
  ```
  https://example.com/login?redirectURL=https://malicious.com
  ```
- **DOM-Based Exploit**:
  ```javascript
  <a href="#" onclick="location.href='/redirect?url=https://attacker.com'">Click Me</a>
  ```

### Defensive Measures
- **Input Validation**:
  - Restrict allowed redirect URLs to trusted domains only.
- **Use Secure Tokens**:
  - Replace user-controlled URLs with token-based redirections.
- **Encode Output**:
  - Properly encode URL parameters to prevent injection attacks.
- **Restrict JavaScript Access**:
  - Avoid using `location.href` with untrusted inputs.

### Tools for Testing
- **Burp Suite**:
  - Modify redirect parameters and test responses.
- **Exploit Server**:
  - Verify successful redirection to external domains.

---

## ✅ Best Practices for Exam Success
1. **Understand Application Logic**:
   - Identify how the application processes redirect URLs.
2. **Prepare Payloads**:
   - Maintain a library of common redirect parameters and payloads.
3. **Leverage Tools**:
   - Use Burp Suite and browser developer tools effectively.
4. **Document Findings**:
   - Capture successful exploits and evidence of vulnerabilities.

---
