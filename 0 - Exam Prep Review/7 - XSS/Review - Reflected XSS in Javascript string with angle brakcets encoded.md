
---

# 🧪 **Lab: Reflected XSS in JavaScript String with Angle Brackets Encoded**

## **💡 Quick Overview**

1. **Key Concept**:
    
    - The web application reflects user input directly into a JavaScript string. Angle brackets (`<`, `>`) are encoded to block typical XSS payloads, but single quotes (`'`) and JavaScript syntax are not properly escaped, enabling code injection.
2. **Attack Workflow**:
    
    - **Break Out of the String**: Inject a single quote (`'`) to terminate the JavaScript string.
    - **Inject Malicious Code**: Use JavaScript functions like `alert()` or `prompt()` to demonstrate the vulnerability.
    - **Comment Out Remaining Code**: Use `//` to prevent syntax errors caused by leftover JavaScript.
3. **Example Payload**:
    
    ```plaintext
    qwerty';prompt()//';
    ```
    
    - **Breaks out** of the string.
    - **Executes** the `prompt()` function.
    - **Comments out** the remaining code to avoid errors.
4. **Key Takeaway**:
    
    - Improper escaping of JavaScript string contexts makes it possible to inject and execute malicious code, even when angle brackets are encoded.

---

## **🛠️ Lab Goal**

- **Objective**: Exploit a reflected XSS vulnerability by injecting a payload that breaks out of the JavaScript string and executes the `alert()` function.

---

## **🚀 Solution Summary**

### **1️⃣ Identify the Reflection Point**

- Input a random string (e.g., `qwerty`) into the search box.
- Intercept the request using **Burp Suite** and send it to **Repeater**.
- Submit the search request and inspect the response to locate the reflection point:
    
    ```javascript
    var searchTerms = 'qwerty';
    ```
    

### **2️⃣ Test the Payload**

- Replace `qwerty` with:
    
    ```plaintext
    qwerty';prompt()//';
    ```
    
- Submit the modified request in **Burp Repeater**.
- Verify that the response now includes your payload:
    
    ```javascript
    var searchTerms = 'qwerty';prompt()//';
    ```
    

### **3️⃣ Trigger the XSS**

- Reload the page in your browser to execute the payload.
- The `prompt()` function should display a dialog box, confirming successful XSS execution.

---

## **📌 Key Takeaways**

### **1️⃣ Why the Payload Works**

- **Breaking Out**: The single quote (`'`) terminates the JavaScript string.
- **Code Injection**: The injected JavaScript (`prompt()`) is executed as part of the page.
- **Error Prevention**: The double slashes (`//`) comment out any remaining code to avoid syntax errors.

### **2️⃣ Why Other Payloads Fail**

- Angle brackets (`<`, `>`) are encoded, rendering `<script>` tags ineffective.
- Without breaking out of the string, injected JavaScript is treated as part of the string, not executable code.

### **3️⃣ Secure Development Practices**

- Properly escape all user inputs reflected in JavaScript contexts.
- Use a Content Security Policy (CSP) to block inline script execution.
- Avoid dynamically injecting user input into JavaScript without sanitization.

---

## **🔄 Steps to Complete the Lab**

### **1️⃣ Submit a Test Input**

- Input a random alphanumeric string (e.g., `qwerty`) into the search box.
- Use **Burp Suite** to intercept the request and send it to **Repeater**.
- Confirm the input is reflected in the JavaScript context:
    
    ```javascript
    var searchTerms = 'qwerty';
    ```
    

### **2️⃣ Inject the Payload**

- Replace the search term with:
    
    ```plaintext
    qwerty';prompt()//';
    ```
    
- Submit the modified request in **Repeater** and confirm the JavaScript string is broken:
    
    ```javascript
    var searchTerms = 'qwerty';prompt()//';
    ```
    

### **3️⃣ Verify Execution**

- Reload the page in your browser to trigger the payload.
- Confirm that the `prompt()` function executes, demonstrating the XSS attack.

---

## **💡 Explanation of Payload**

### **How the Payload Works**

1. **Breaks Out of the String**:
    - The single quote (`'`) ends the original JavaScript string.
2. **Injects Code**:
    - The `prompt()` function is inserted directly into the JavaScript context, making it executable.
3. **Comments Out Remaining Code**:
    - The double slashes (`//`) comment out the rest of the line, avoiding syntax errors caused by leftover code.

### **Why This Works**

- The application fails to escape single quotes, allowing the attacker to break out of the string.
- Angle brackets are irrelevant in this context since the vulnerability exists within a JavaScript string, not HTML.

---
The code:

```javascript
var searchTerms = 'asd';
document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
```

The payload:

```
qwerty';prompt()//';
```

### Summary:

The payload works because `document.write()` dynamically injects content without sanitizing `searchTerms`. The payload:

1. Closes the string with a single quote (`'`).
2. Injects `prompt()` to execute code.
3. Uses `//` to comment out the rest, avoiding errors.

Resulting injected code:

```javascript
document.write('<img src="/resources/images/tracker.gif?searchTerms=qwerty';prompt()//;'>');
```

This allows the `prompt()` function to execute.