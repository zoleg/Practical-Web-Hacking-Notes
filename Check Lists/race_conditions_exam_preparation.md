
# 🏁 Race Conditions Exam Preparation

## 🗂️ Checklist for Race Condition Testing

### 1️⃣ Identifying Race Condition Vulnerabilities
#### 🛠️ Steps
1. **Inspect Critical Endpoints**:
   - Look for endpoints handling sensitive actions like **password resets**, **payments**, or **coupon applications**.
2. **Analyze Request-Response Flow**:
   - Use tools like **Burp Suite** to intercept and review HTTP requests.
3. **Send Parallel Requests**:
   - Utilize **Turbo Intruder** or **Repeater Tab Groups** in Burp Suite to send concurrent requests.
4. **Observe Timing Delays**:
   - Spot inconsistencies in responses or unintended results caused by multiple simultaneous requests.

---

### 2️⃣ Exploiting Race Windows (Limit Overruns)
#### 🛠️ Steps
1. **Log in to the Application**:
   - Use provided credentials to access the account.
2. **Target Critical Actions**:
   - Identify actions like **redeeming a coupon** or **purchasing an item**.
3. **Send Parallel Requests**:
   - Use Burp Suite to send multiple `POST` requests with the same payload (e.g., coupon code).
4. **Verify Exploitation**:
   - Check if the action (e.g., applying the coupon) is processed multiple times.

---

### 3️⃣ Multi-Endpoint Race Conditions
#### 🛠️ Steps
1. **Map Application Flow**:
   - Identify endpoints interacting in a sequence (e.g., cart validation and payment).
2. **Simulate Sequential Requests**:
   - Use **Repeater** to test requests sequentially, ensuring each works as expected.
3. **Send Requests in Parallel**:
   - Modify payloads (e.g., changing product IDs) and send them simultaneously.
4. **Verify Results**:
   - Check if items are added or transactions are completed incorrectly.

---

### 4️⃣ Single Endpoint Race Conditions
#### 🛠️ Steps
1. **Locate the Endpoint**:
   - Target actions like **email changes** or **password resets**.
2. **Modify Parameters**:
   - Test payloads with valid and invalid values (e.g., user emails).
3. **Send Requests Simultaneously**:
   - Use parallel requests to trigger session collisions.
4. **Observe Results**:
   - Check if sensitive actions are processed out of order.

---

## 🌐 Mind Map for Race Condition Vulnerabilities

### Central Node: Race Condition Exploitation
- **Types of Race Conditions**:
  - Single Endpoint: Collisions at one endpoint (e.g., email changes).
  - Multi-Endpoint: Interaction between multiple endpoints (e.g., cart and checkout).
- **Techniques**:
  - Parallel Requests: Exploit race windows with simultaneous requests.
  - Timing Attacks: Manipulate delays between checks and updates.
- **Impact**:
  - Double Spending: Apply coupons or discounts multiple times.
  - Data Overwrites: Collisions leading to unauthorized data changes.
- **Tools**:
  - Burp Suite: Repeater, Intruder, and Parallel Request Mode.
  - Turbo Intruder: High-speed parallel request testing.

---

## 📌 Key Highlights and Techniques

### Exploitation Examples
- **Limit Overrun**:
  ```json
  POST /cart/coupon
  {
      "coupon": "PROMO20",
      "csrf": "<CSRF_TOKEN>"
  }
  ```
- **Email Race Condition**:
  ```json
  POST /my-account/change-email
  {
      "email": "carlos@ginandjuice.shop"
  }
  ```

### Defensive Measures
- **Atomic Transactions**:
  - Ensure validation and updates are part of a single, indivisible operation.
- **Concurrency Control**:
  - Use database locks or semaphores to prevent simultaneous access.
- **Rate Limiting**:
  - Limit the number of requests users can send within a short timeframe.
- **Tokenization**:
  - Use unique, one-time tokens for sensitive actions like coupon redemptions.

### Tools for Testing
- **Burp Suite**:
  - For intercepting requests and sending them in parallel.
- **Turbo Intruder**:
  - For automated high-speed parallel request testing.

---

## ✅ Best Practices for Exam Success
1. **Understand Race Windows**:
   - Identify timing gaps between validation and update steps.
2. **Prepare Payloads**:
   - Maintain a library of common race condition payloads for quick testing.
3. **Leverage Tools**:
   - Use Burp Suite and Turbo Intruder effectively for testing and validation.
4. **Document Findings**:
   - Record successful payloads and outcomes for reporting.

---
