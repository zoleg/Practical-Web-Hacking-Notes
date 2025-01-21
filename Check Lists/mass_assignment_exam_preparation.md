
# 🔑 Mass Assignment Exam Preparation

## 🗂️ Checklist for Mass Assignment Testing

### 1️⃣ Identify Vulnerable Endpoints
#### 🛠️ Steps
1. **Intercept Requests**:
   - Use Burp Suite to capture POST/PUT requests.
2. **Analyze API Responses**:
   - Look for parameters like `"role"`, `"isAdmin"`, or `"discount"` in JSON payloads.
3. **Modify Parameters**:
   - Inject unauthorized fields (e.g., `"admin": true`, `"discount": 100`).
4. **Test API Endpoints**:
   - Send the modified request and verify changes in roles, privileges, or discounts.

---

### 2️⃣ Exploiting Mass Assignment Vulnerabilities
#### 🛠️ Steps
1. **Capture HTTP Requests**:
   - Observe the `GET` and `POST` requests for fields like `"chosen_discount"`.
2. **Inject Unauthorized Fields**:
   - Modify the JSON payload to include sensitive fields (e.g., `{"admin": true}`). 
3. **Submit Requests**:
   - Use Burp Suite's Repeater to send modified requests and validate exploitation.

---

### 3️⃣ Lab Example: Exploiting Discounts
#### 🛠️ Steps
1. **Log In**:
   - Use credentials like `wiener:peter` to log into the application.
2. **Add Items to Basket**:
   - Select items (e.g., "l33t Jacket") and proceed to checkout.
3. **Modify API Requests**:
   - Add `"chosen_discount": { "percentage": 100 }` to the checkout payload.
4. **Complete Purchase**:
   - Confirm the order with the discount applied.

---

## 🌐 Mind Map for Mass Assignment Vulnerabilities

### Central Node: Mass Assignment Exploitation
- **Common Targets**:
  - Sensitive fields: `"role"`, `"admin"`, `"discount"`, `"isVerified"`.
- **Attack Techniques**:
  - JSON Injection: Add unauthorized fields to API payloads.
  - Fuzzing: Test for unexpected fields (e.g., `"admin": true`).
- **Indicators**:
  - Parity between `GET` and `POST` responses showing exploitable fields.
  - API responses exposing unnecessary details.
- **Tools**:
  - Burp Suite: Proxy, Repeater, and JSON manipulation.
  - Postman: Manual payload testing.

---

## 📌 Key Highlights and Techniques

### Exploitation Examples
- **Privilege Escalation**:
  ```json
  {
    "role": "admin"
  }
  ```
- **Discount Manipulation**:
  ```json
  {
    "chosen_discount": { "percentage": 100 }
  }
  ```

### Defense Strategies
- **Whitelisting Input Fields**:
  - Allow only explicitly defined fields to be updated.
- **Data Validation**:
  - Ensure sensitive fields cannot be modified via user input.
- **Restrict Object Binding**:
  - Avoid using spread operators (`...req.body`) in server-side code.
- **Secure Framework Configuration**:
  - Use ORM features to prevent mass assignment vulnerabilities.

### Testing Tools
- **Burp Suite**: For intercepting and modifying requests.
- **Postman**: For crafting and testing API payloads.

---

## ✅ Best Practices for Exam Success
1. **Understand the Application**:
   - Identify APIs and form submissions that bind user input to backend objects.
2. **Prepare Payloads**:
   - Maintain a library of fields commonly targeted for privilege escalation.
3. **Leverage Tools**:
   - Use automation tools like Burp Intruder for fuzzing unexpected fields.
4. **Document Findings**:
   - Record successful payloads and results for reporting.

---
