

## 1. **Lab: Password Reset Broken Logic**

### Objectives:

- Exploit password reset functionality to access unauthorized accounts.
    

### Steps:

1. Log in as `wiener:peter`.
    
2. Request a password reset link and intercept the request using Burp Suite.
    
3. Inspect parameters like `temp-forgot-password-token` and hidden fields.
    
4. Test by:
    
    - Modifying the token (e.g., deleting or replacing it with arbitrary values).
        
    - Changing the `username` parameter to `carlos`.
        
5. Observe the response (e.g., `HTTP/2 302 Found`).
    
6. Confirm exploitation by logging in as `carlos` with the new password.
    

### Validation:

- Successfully access Carlos's account page.
    

---

## 2. **Lab: Username Enumeration via Subtly Different Responses**

### Objectives:

- Identify valid usernames based on server response differences.
    

### Steps:

1. Inspect the `POST /login` request in Burp Suite.
    
2. Add response strings (e.g., "Invalid username or password.") to **Grep - Match** in Intruder.
    
3. Use Intruder to enumerate usernames:
    
    - Look for deviations in responses (e.g., presence or absence of punctuation).
        
4. Note valid usernames.
    
5. Perform password testing:
    
    - Observe response lengths to identify valid credentials.
        

### Validation:

- Identify valid username-password combinations based on response differences.
    

---

## 3. **Lab: Username Enumeration via Response Timing**

### Objectives:

- Exploit timing differences to enumerate valid usernames.
    

### Steps:

1. Use headers like `X-Forwarded-For` to bypass lockouts:
    
    - Increment IP values (e.g., `1.2.3.4` → `1.2.3.5`).
        
2. Test usernames with long passwords (e.g., `testtest...`).
    
    - Analyze response times to identify valid usernames.
        
3. Use the valid username for password brute-forcing with Burp Intruder.
    

### Validation:

- Confirm username and password by observing `302 Found` responses.
    

---

## 4. **Lab: Brute Forcing Authentication**

### Objectives:

- Use brute force to identify valid credentials.
    

### Steps:

1. Intercept the login request and send it to Burp Intruder.
    
2. Add payload positions on `username` and `password` fields.
    
3. Use a wordlist for both parameters (e.g., `/usr/share/seclists/Usernames/`).
    
4. Identify credentials based on response content length.
    

### Validation:

- Successfully log in using brute-forced credentials.
    

---

## 5. **Lab: Brute Forcing Stay-Logged-In Cookie**

### Objectives:

- Exploit predictable `stay-logged-in` cookies to gain account access.
    

### Steps:

1. Intercept the login request and observe the `stay-logged-in` cookie.
    
2. Decode the cookie (e.g., Base64 decode to extract `username:md5(password)`).
    
3. Configure Intruder to brute force the cookie:
    
    - Use payload processing rules (e.g., MD5 hash + Base64 encoding).
        
4. Identify successful cookies based on response status (`200 OK`).
    

### Validation:

- Replace the cookie in a browser session to confirm access.
    

---

## 6. **Lab: 2FA Simple Bypass**

### Objectives:

- Exploit session cookies to bypass 2FA.
    

### Steps:

1. Log in with the victim's credentials and intercept the `POST /login2` request.
    
2. Test if the session cookie from `/login` can access `/my-account` without completing 2FA.
    
3. Directly navigate to restricted pages to confirm bypass.
    

### Validation:

- Access `/my-account` without entering the 2FA code.
    

---

## 7. **Lab: 2FA Broken Logic**

### Objectives:

- Exploit flaws in 2FA logic to access a victim's account.
    

### Steps:

1. Intercept the `GET /login2` request and modify the `verify` parameter (e.g., change `wiener` to `carlos`).
    
2. Brute force the `mfa-code` using Intruder:
    
    - Use `0123456789` as the character set.
        
    - Identify the valid code from responses (e.g., `302 Found`).
        
3. Use the session cookie to access Carlos's account.
    

### Validation:

- Navigate to `/my-account` with the captured session cookie and confirm access.