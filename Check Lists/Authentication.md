  

# 🔒 Authentication Exam Preparation

  

## 🗂️ Checklist for Web App Testing

  

### 1️⃣ Password Reset Broken Logic

#### 🛠️ Steps

1. Log in as `wiener:peter`.

2. Request a password reset link and intercept it using Burp Suite.

   - Inspect parameters (`temp-forgot-password-token`, hidden fields).

   - Test by modifying the token (e.g., deleting or replacing it) or changing the `username` to `carlos`.

3. Confirm success with `HTTP 302 Found` and log in as `carlos`.

  

---

  

### 2️⃣ Username Enumeration via Subtly Different Responses

#### 🛠️ Steps

1. Intercept the `POST /login` request in Burp Suite.

2. Use Intruder with Grep - Match for strings like "Invalid username or password."

3. Analyze response deviations (e.g., absence of a period).

4. Identify valid usernames and test passwords by observing response lengths.

  

---

  

### 3️⃣ Username Enumeration via Response Timing

#### 🛠️ Steps

1. Use headers like `X-Forwarded-For` to bypass lockout mechanisms.

2. Test usernames with a long password string (e.g., `testtest...`).

3. Analyze response times to identify valid usernames.

4. Use valid usernames with password lists to find the correct combination.

  

---

  

### 4️⃣ Brute Forcing Authentication

#### 🛠️ Steps

1. Intercept and analyze the `POST /login` request.

2. Use Intruder to brute force `username` and `password` fields with a wordlist.

3. Identify valid credentials based on response content length.

  

---

  

### 5️⃣ Brute Forcing Stay-Logged-In Cookie

#### 🛠️ Steps

1. Intercept the login request and observe the `stay-logged-in` cookie.

2. Decode the cookie (e.g., Base64) to identify patterns like `username:md5(password)`.

3. Configure Intruder to brute force the cookie with payload processing rules.

4. Test valid cookies in the browser to confirm access.

  

---

  

### 6️⃣ 2FA Simple Bypass

#### 🛠️ Steps

1. Log in with the victim's credentials and intercept the `POST /login2` request.

2. Test if the session cookie from `/login` allows direct navigation to `/my-account`.

3. Confirm access without completing the 2FA step.

  

---

  

### 7️⃣ 2FA Broken Logic

#### 🛠️ Steps

1. Intercept the `GET /login2` request and modify the `verify` parameter (e.g., change `wiener` to `carlos`).

2. Use Intruder to brute force the `mfa-code` parameter (e.g., `0123456789`).

3. Copy the session cookie for `carlos` and inject it into the browser.

4. Access `/my-account` using the valid cookie.

  

---

  

## 🌐 Mind Map for Authentication Vulnerabilities

  

### Central Node: Authentication Vulnerabilities

- **Username Enumeration**

  - Subtle Response Differences

  - Timing Analysis

- **Brute Force Attacks**

  - Credentials

  - Cookies

- **Session Management**

  - 2FA Flaws

  - Cookie Mismanagement

- **Token Manipulation**

  - Reset Tokens

  - Hidden Parameters

  

---

  

## 📌 Key Takeaways and Techniques

- Use `302 Found` and response length as indicators of success.

- Test headers (`X-Forwarded-For`) for bypassing lockouts.

- Decode and analyze cookies for predictable patterns.

- Always test for logical flaws in multi-step authentication workflows.