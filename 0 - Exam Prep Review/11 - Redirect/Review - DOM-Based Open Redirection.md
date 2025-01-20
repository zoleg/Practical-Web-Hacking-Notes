
---

# 🧪 **Lab: DOM-Based Open Redirection**

**🔗 Lab URL:** [Web Security Academy](https://portswigger.net/web-security/dom-based/open-redirection/lab-dom-open-redirection)

---

## **🎯 High-Level Summary**

**✅ Objective:** Exploit a DOM-based open redirection vulnerability by appending a malicious `url` parameter to redirect the victim to an external site via the **Exploit Server**.

**🛠️ Key Techniques & Concepts:**

- **DOM Manipulation:** Vulnerability arises from unvalidated handling of the `url` parameter in JavaScript.
- **Open Redirect:** JavaScript dynamically redirects based on the `url` query parameter without verifying its source.

---

## **💡 Explanation of the Payload**

### **The Payload:**

```plaintext
https://YOUR-LAB-ID.web-security-academy.net/post?postId=4&url=https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/
```

---

### **Why Adding `&url` Works:**

1. **JavaScript Code Analysis:**
    
    ```javascript
    onclick="returnUrl = /url=(https?:\/\/.+)/.exec(location); location.href = returnUrl ? returnUrl[1] : '/';"
    ```
    
    - **Regex Matching:**
        
        - `/url=(https?:\/\/.+)/` looks for the `url=` parameter in the current page's URL.
        - If a match is found, it extracts the value (e.g., `https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/`) and stores it in `returnUrl`.
    - **Redirection Logic:**
        
        - If the `url` parameter exists (`returnUrl` is truthy), the browser is redirected to the extracted URL: `location.href = returnUrl[1]`.
        - If the parameter is missing or invalid, the user is redirected to the homepage (`/`).

---

### **Payload Execution:**

1. **Appending the `url` Parameter:**
    
    - By appending `&url=<external URL>` to the blog post URL, the `onclick` handler processes the added `url` value.
    - Example:
        
        ```plaintext
        https://YOUR-LAB-ID.web-security-academy.net/post?postId=4&url=https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/
        ```
        
2. **Regex Match:**
    
    - The `url` parameter is detected and matched by the regular expression:
        
        ```plaintext
        url=https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/
        ```
        
    - The match (`https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/`) is extracted and assigned to `returnUrl`.
3. **Redirection:**
    
    - The JavaScript sets `location.href` to the extracted URL (`https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/`), redirecting the victim to the malicious site.

---

## **✅ Why This Works:**

1. **Unvalidated User Input:**
    
    - The application does not validate the `url` parameter to ensure it points to a trusted domain.
    - Any URL provided in the `url` parameter is accepted and used in the redirection.
2. **Dynamic DOM Manipulation:**
    
    - The redirection happens entirely in the browser's DOM, allowing the attacker to craft URLs that exploit the client-side code.
3. **Regex Design Flaw:**
    
    - The regular expression is overly permissive, allowing any `http` or `https` URL to pass through.

---

## **Step-by-Step Solution**

### **1️⃣ Inspect the Vulnerability**

- Go to the blog post and inspect the **Back to Blog** button.
- The button contains an `onclick` handler:
    
    ```html
    <a href="#" onclick="returnUrl = /url=(https?:\/\/.+)/.exec(location); location.href = returnUrl ? returnUrl[1] : '/';">Back to Blog</a>
    ```
    

---

### **2️⃣ Craft the Exploit**

- Construct a URL that includes a malicious `url` parameter:
    
    ```plaintext
    https://YOUR-LAB-ID.web-security-academy.net/post?postId=4&url=https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/
    ```
    

---

### **3️⃣ Execute the Exploit**

- Paste the crafted URL into the browser and press **Enter**.
- The browser is redirected to the exploit server.

✅ **Lab completed successfully.**

---

## **⚠️ Security Implications**

- **Phishing Risks:** Attackers can redirect users to malicious login pages.
- **Data Exfiltration:** Sensitive information can be leaked to external domains.
- **Mitigation:** Validate and restrict redirect URLs to trusted domains only.****