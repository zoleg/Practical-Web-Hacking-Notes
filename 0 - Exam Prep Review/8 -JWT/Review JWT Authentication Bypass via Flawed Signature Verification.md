
---
# 🧪 Lab: JWT Authentication Bypass via Flawed Signature Verification

**Lab URL:** [https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification)

---

## 💡 Quick Overview

1. **Key Concept**:
    
    - The server accepts JWT tokens with the `alg` (algorithm) header set to `none`, making it possible to bypass signature validation and escalate privileges.
2. **Attack Workflow**:
    
    - **Capture the JWT**: Extract the token after login.
    - **Modify Claims**: Change the `sub` claim to `"administrator"`.
    - **Remove Signature**: Set `alg` to `none` and remove the signature while keeping the trailing dot (`.`).
    - **Access Admin Panel**: Use the modified token to gain access and delete `carlos`.
3. **Key Takeaway**:
    
    - Misconfigured JWT validation accepting `alg: none` allows attackers to bypass signature verification entirely.

---

## 🚀 Solution Summary

### 1️⃣ Log into the Application

- Use credentials `wiener:peter` and intercept the traffic with **Burp Suite**.
- Locate the `session` cookie containing the JWT in the `/login` response.

### 2️⃣ Analyze and Modify the JWT

- Review the token’s structure in **Burp JWT Editor** or a decoding tool like [jwt.io](https://jwt.io).
- Modify the `sub` claim in the payload from:
    
    ```json
    "sub": "wiener"
    ```
    
    to:
    
    ```json
    "sub": "administrator"
    ```
    

### 3️⃣ Change the Signing Algorithm

- Change the `alg` value in the header from:
    
    ```json
    "alg": "RS256"
    ```
    
    to:
    
    ```json
    "alg": "none"
    ```
    
- Remove the signature but retain the trailing dot (`.`), creating a token structure like this:
    
    ```
    header.payload.
    ```
    

### 4️⃣ Use the Modified Token

- Replace the existing `session` cookie with the modified JWT in the browser’s **Developer Tools > Application > Cookies**.
- Navigate to `/admin` to confirm admin access.

### 5️⃣ Complete the Lab

- Use the endpoint `/admin/delete?username=carlos` to delete the user `carlos`.

---

## 📌 Key Takeaways

### **1️⃣ Why This Works**

- The server **accepts tokens with `alg: none`**, which bypasses signature verification.
- Removing the signature effectively disables the integrity check, making the token tamperable.

### **2️⃣ Common Variations**

- **Manual Signature Removal**: Directly delete the signature portion of the token.
- **Automated Modification**: Use Burp Suite’s **Attack Button** to streamline the process.

### **3️⃣ Defensive Measures**

- Disallow the `none` algorithm in production environments.
- Ensure all tokens are verified using the correct signing key or public/private keypair.

---

## 💡 Explanation of JWT Structure

### **JWT Components**

1. **Header**: Specifies metadata about the token, including the algorithm:
    
    ```json
    {
      "alg": "RS256",
      "typ": "JWT"
    }
    ```
    
2. **Payload**: Contains claims like `sub` (subject) or `exp` (expiration):
    
    ```json
    {
      "sub": "wiener",
      "role": "user"
    }
    ```
    
3. **Signature**: Verifies the integrity of the header and payload using a secret or private key.

### Why Changing `alg` Works

- Setting `alg: none` disables the server’s verification of the signature, making the token entirely trust-based.

---

## 🛠️ Tools and Commands

- **Burp Suite**:
    
    - **Proxy**: Capture and modify requests.
    - **Repeater**: Test changes to the JWT.
    - **JWT Editor Extension**: Decode and edit tokens.
- **Example Payload**:
    
    ```json
    {
      "sub": "administrator",
      "alg": "none"
    }
    ```
    
- **Resources**:
    
    - [PortSwigger JWT Cheat Sheet](https://portswigger.net/web-security/jwt)

---

## Does the Lab Use JWK?

**No, JWK is not involved here.** The server does not use public/private keys for verifying the JWT signature when `alg: none` is specified. Instead, it skips the signature verification entirely. This misconfiguration renders the entire signature and integrity mechanism useless.