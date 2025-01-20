
---

# 🧪 **Lab: JWT Authentication Bypass via Unverified Signature**

**Lab URL:** [https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature)

---

## **💡 Quick Overview**

1. **Key Concept**:
    
    - The server fails to validate the **JWT signature**, allowing direct manipulation of the token’s payload.
2. **Attack Workflow**:
    
    - **Capture the JWT**: Extract the token from the session cookie after login.
    - **Modify Claims**: Change the `sub` claim from `"wiener"` to `"administrator"`.
    - **Gain Admin Access**: Use the modified JWT to access `/admin` and delete `carlos`.
3. **Key Takeaway**:
    
    - Without signature verification, the server trusts any token modification, making privilege escalation trivial.

---

## **🚀 Solution Summary**

### **1️⃣ Log into the Application**

- Use credentials `wiener:peter` and intercept the traffic with **Burp Suite**.
- Capture the `session` cookie containing the JWT after login.

### **2️⃣ Analyze the JWT**

- Review the token in Burp’s **JWT Editor** or decode it using a tool like [jwt.io](https://jwt.io).
- Identify:
    - **Header**: Specifies the signing algorithm (`RS256`).
    - **Payload**: Includes claims such as `sub` (subject) with the value `"wiener"`.
    - **Signature**: Supposedly verifies the token’s integrity.

### **3️⃣ Modify the Token**

- Change the `sub` claim in the payload from:
    
    ```json
    "sub": "wiener"
    ```
    
    to:
    
    ```json
    "sub": "administrator"
    ```
    

### **4️⃣ Apply Changes and Test Access**

- Replace the `session` cookie value with the modified JWT in your browser or Burp Repeater.
- Send a request to `/admin` and confirm access to the admin panel.

### **5️⃣ Delete the User `carlos`**

- Use the `/admin/delete?username=carlos` endpoint with the modified JWT to delete the user and complete the lab.

---

## **📌 Key Takeaways**

### **1️⃣ Why This Works**

- The server **fails to verify the token’s signature**, meaning it blindly trusts any modified JWT.
- Changing the `sub` claim to `"administrator"` grants administrative privileges.

### **2️⃣ Common Variations**

- **Removing the Signature**: Some servers ignore the signature entirely, allowing token tampering without additional steps.
- **Algorithm Change**: Modifying the algorithm to `none` on vulnerable implementations bypasses validation entirely.

### **3️⃣ Defensive Measures**

- Always validate JWT signatures using the server’s secret key or public key.
- Implement strict token expiration and claim validation (e.g., ensuring `sub` matches an existing user in the database).

---

## **💡 Explanation of JWT Structure**

### **Parts of a JWT**

1. **Header**: Metadata about the token, including the signing algorithm:
    
    ```json
    {
      "alg": "RS256",
      "typ": "JWT"
    }
    ```
    
2. **Payload**: Contains claims like `sub` (subject), `exp` (expiration), etc.:
    
    ```json
    {
      "sub": "wiener",
      "role": "user"
    }
    ```
    
3. **Signature**: Ensures the token’s integrity, calculated using the header, payload, and a secret key.

### **How Tokens Are Tampered**

- In this lab, the signature isn’t verified, so altering the payload (e.g., changing `"sub": "wiener"` to `"administrator"`) allows privilege escalation.

---

## **🛠️ Tools and Commands**

- **Burp Suite**:
    
    - **Proxy**: Intercept requests and extract the JWT.
    - **Repeater**: Test token modifications and responses.
    - **JWT Editor Extension**: Decode, modify, and re-sign JWTs.
- **Payload Example**:
    
    ```json
    {
      "sub": "administrator"
    }
    ```
    
- **Resources**:
    
    - [PortSwigger JWT Cheat Sheet](https://portswigger.net/web-security/jwt)

---

### Why JWK is Not Relevant Here

1. **No Signature Validation:**
    
    - In this lab, the core issue is that the server completely **ignores the JWT's signature**.
    - It doesn't matter how the signature is generated, because the server doesn't check it at all.
2. **No Key Handling:**
    
    - JWKs (public keys in JSON format) are used when the server needs to verify a token signed with a private key.
    - Since the server skips signature verification, there’s no need for keys—JWKs or otherwise.