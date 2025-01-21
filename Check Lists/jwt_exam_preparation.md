
# 🔐 JSON Web Tokens (JWT) Exam Preparation

## 🗂️ Checklist for JWT Testing

### 1️⃣ JWT Authentication Bypass via Unverified Signature
#### 🛠️ Steps
1. **Capture the JWT**:
   - Log in using credentials and intercept the `session` cookie in **Burp Suite**.
2. **Modify the JWT**:
   - Decode and modify the `sub` claim (e.g., `"wiener"` → `"administrator"`).
3. **Send the Modified Token**:
   - Use Burp Repeater to send the modified token to an admin endpoint (e.g., `/admin`).
4. **Verify Access**:
   - Confirm unauthorized admin access and perform actions like deleting users.

---

### 2️⃣ JWT Authentication Bypass via Flawed Signature Verification
#### 🛠️ Steps
1. **Modify the JWT Header**:
   - Change the `alg` value from `RS256` to `none`.
2. **Remove the Signature**:
   - Delete the signature portion of the JWT, retaining only `Header.Payload.`.
3. **Submit the Token**:
   - Send the modified token to gain unauthorized access.

---

### 3️⃣ JWK Header Injection
#### 🛠️ Steps
1. **Generate an RSA Key**:
   - Use the **JWT Editor** extension in Burp Suite to create a new RSA key.
2. **Modify the JWT**:
   - Change the `sub` claim to `"administrator"` and inject the generated public key into the `jwk` header.
3. **Send the Modified Token**:
   - Submit the modified token to the server and verify access to the admin panel.

---

### 4️⃣ Cracking JWT Secrets
#### 🛠️ Steps
1. **Use `jwt_tool`**:
   - Run `jwt_tool` with the `--crack` flag and a wordlist to brute-force weak secrets.
2. **Modify the Token**:
   - After cracking the secret, modify the payload and re-sign the token.
3. **Test the Token**:
   - Use the re-signed token to verify unauthorized access.

---

## 🌐 Mind Map for JWT Vulnerabilities

### Central Node: JWT Exploitation
- **Signature Verification Issues**:
  - Unverified Signature: Accepts unsigned tokens.
  - None Algorithm: Bypasses signing by setting `alg` to `none`.
- **Header Injection**:
  - JWK Injection: Embeds attacker-controlled public keys.
  - JKU Manipulation: Points to attacker-controlled key URLs.
  - KID Manipulation: Bypasses key validation.
- **Weak Secrets**:
  - Cracked using brute-force tools like `jwt_tool`.
- **Impact**:
  - Unauthorized Access: Bypass authentication.
  - Privilege Escalation: Modify claims to escalate roles.
  - Replay Attacks: Reuse tokens without expiration validation.

---

## 📌 Key Highlights and Techniques

### Payload Examples
- **Modify Claims**:
  ```json
  {
    "sub": "administrator"
  }
  ```
- **None Algorithm**:
  ```json
  {
    "alg": "none"
  }
  ```
- **JWK Injection**:
  ```json
  {
    "alg": "RS256",
    "jwk": {
      "kty": "RSA",
      "n": "attacker-controlled-key",
      "e": "AQAB"
    }
  }
  ```

### Tools for Testing
- **Burp Suite**: Repeater, JWT Editor Extension.
- **JWT_Tool**: Crack weak HMAC secrets and tamper with tokens.

### Mitigation Strategies
- **Strong Secrets**:
  - Use long, cryptographically secure secrets for HMAC.
- **Disable Weak Algorithms**:
  - Avoid `none` and prefer asymmetric algorithms like RS256.
- **Key Validation**:
  - Always verify keys against a trusted source, ignoring untrusted headers.
- **Enforce Expiration**:
  - Use the `exp` claim to limit token reuse.

---

## ✅ Best Practices for Exam Success
1. **Understand JWT Structure**:
   - Familiarize yourself with `Header.Payload.Signature`.
2. **Use Tools Effectively**:
   - Combine manual testing with tools like **jwt_tool** and Burp Suite extensions.
3. **Prepare Payloads**:
   - Maintain a cheat sheet of payloads for quick use during testing.
4. **Document Findings**:
   - Capture evidence of successful exploits, including payloads and server responses.

---
