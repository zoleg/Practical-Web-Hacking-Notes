  

# 🌐 SSRF (Server-Side Request Forgery) Exam Preparation

  

## 🗂️ Checklist for SSRF Testing

  

### 1️⃣ Basic SSRF Against Local Server

#### 🛠️ Steps

1. Intercept the **POST /product/stock** request in Burp Suite.   - Note the `stockApi` parameter.

2. Verify SSRF using Burp Collaborator:   - Replace the `stockApi` value with your Collaborator URL.

   - Send the request and confirm interaction in the Collaborator tab.

3. Access the Admin Interface:   - Modify `stockApi` to `http://localhost/admin` and send the request.

4. Delete Carlos:   - Modify `stockApi` to `http://localhost/admin/delete?username=carlos`.   - Confirm the `HTTP/2 302 Found` response.


---


### 2️⃣ Basic SSRF Against Another Backend System

#### 🛠️ Steps

1. Intercept the stock check request and analyze the `stockApi` parameter.

2. Enumerate the internal IP range (`192.168.0.X`) for an admin panel:   - Use `ffuf` or Turbo Intruder to scan for valid IPs.

3. Access the admin panel:   - Modify `stockApi` to `http://192.168.0.X:8080/admin`.   - Identify valid IPs using `200 OK` responses.

4. Delete Carlos:   - Modify `stockApi` to `http://192.168.0.X:8080/admin/delete?username=carlos`.   - Verify the action in the lab interface.

  
---

  
### 3️⃣ Blind SSRF with Out-of-Band Detection

#### 🛠️ Steps

1. Intercept a product request and locate the Referer header.

2. Replace the Referer value with your Burp Collaborator payload.

3. Send the request and poll the Collaborator tab for DNS and HTTP interactions.

4. Confirm the vulnerability:   - Look for HTTP and DNS requests logged by the Collaborator server.

  
---

  
## 🌐 Mind Map for SSRF Vulnerabilities

  
### Central Node: SSRF Exploitation

- **Target Types**:  - Internal Resources (e.g., `localhost`, `192.168.0.X`).  - External Systems (e.g., Burp Collaborator).

- **Techniques**:  - Header Manipulation:    - Modify headers like Referer or Host.  - Parameter Injection:    - Exploit `stockApi` or similar user-controlled parameters.

- **Detection Tools**:  - Out-of-Band:    - Burp Collaborator, webhook.site.  - Manual Verification:    - Monitor HTTP status codes and responses.


---

  
## 📌 Key Highlights and Techniques

- **Collaborator Usage**:  - Replace vulnerable parameters with Collaborator URLs.  - Poll for interactions to confirm SSRF.

- **Turbo Intruder for Scanning**:  - Automate internal IP range scans for admin interfaces.

- **Blind SSRF Verification**:  - Use out-of-band methods for vulnerabilities with no direct response.


---


## ✅ Best Practices for Exam Success

- Test JSON or URL inputs for server-side processing.

- Always encode URLs correctly to prevent syntax issues.

- Enumerate headers and parameters systematically.

- Use tools like Turbo Intruder to save time on large payload ranges.

  

---