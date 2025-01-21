
---

### 📝 Template

# 🛠️ Web App Penetration Testing Template

## 🌐 General Info
- **Application Name**: 
- **Main URL**: 
- **Tech Stack** (e.g., PHP, Node.js, etc.): 
- **Authentication Type** (e.g., JWT, OAuth, Cookies):
- **Environment** (e.g., Production, Staging, Dev): 

---

## 🔍 Reconnaissance
### 1️⃣ Endpoints
- **Endpoints Discovered**:
  - `/login`
  - `/admin`
  - `/api/v1/...`
- **Enumeration Tools**:
  - [ ] **ffuf**: Command and Results
  - [ ] **dirb**: Command and Results
  - [ ] **Burp Suite Spider**: Key Findings
- **Observed Parameters**:
  - Query: `id=123`, `user=admin`
  - Hidden (via Burp): ...

#### 🚩 Potential Issues:
- [ ] Sensitive endpoints (e.g., `/admin`, `/debug`).
- [ ] Open API documentation.

---

### 2️⃣ Technology-Specific Recon
- **Server Info**:
  - **Web Server**: 
  - **Headers**: (Captured via Burp or curl)
- **File Enumerations**:
  - `/robots.txt`: 
  - `/sitemap.xml`: 

---

## 🔑 Authentication & Session
### 1️⃣ Login Analysis
- **Mechanism**: 
  - [ ] Username/Password
  - [ ] Multi-Factor Authentication (2FA)
- **Test Cases**:
  - [ ] Brute Force
  - [ ] Default Credentials

### 2️⃣ Session Management
- **Observed Tokens**:
  - JWT: 
    - Header: 
    - Payload: 
    - Signature Algorithm: 
  - Cookies:
    - HttpOnly: [ ]
    - Secure: [ ]
- **Potential Issues**:
  - Missing token expiration? [ ]
  - Weak secrets? [ ]

---

## 📄 Feature Testing
### Feature: **[Feature Name]**
- **Description**: 
- **Endpoints**: `/checkout`, `/basket/update`
- **Potential Vulnerabilities**:
  - [ ] Race Conditions
  - [ ] IDOR
  - [ ] XSS

---

## 🔧 Tool-Specific Notes
### 1️⃣ Burp Suite
- **Intercepted Requests**:
  - **Endpoint**: `/api/login`
  - **Notes**: 
- **Repeater Findings**: 

### 2️⃣ FFUF
- **Command**: 
  ```bash
  ffuf -w /path/to/wordlist.txt -u https://example.com/FUZZ
```

- **Results**:
    - Status 200: `/admin`

---

## 🧠 Brainstorming & Attack Ideas

- **Based on Findings**:
    - What endpoints seem vulnerable?
    - Can any user roles be abused?
- **New Payloads to Try**:
    - SQLi: `' OR 1=1--`
    - XSS: `<script>alert(1)</script>`
- **Automated Tasks**:
    - Check all parameters for XSS using Burp Intruder.

---

## 📌 Prioritization

### Vulnerabilities

|Vulnerability|Impact|Exploitability|Priority|
|---|---|---|---|
|XSS in `/search`|High|Medium|🔥|
|IDOR in `/profile`|Medium|High|🚨|

---

## ✅ Final Thoughts

- **Next Steps**:
    - [ ]  Exploit confirmed vulnerabilities.
    - [ ]  Prepare remediation suggestions.

