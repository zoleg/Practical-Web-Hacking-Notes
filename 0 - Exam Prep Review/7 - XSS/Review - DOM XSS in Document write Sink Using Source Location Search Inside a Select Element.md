

---

# 🧪 **Lab: DOM XSS in `document.write` Sink Using Source `location.search` Inside a Select Element**

## **💡 Quick Overview**

1. **Key Concept**:
    
    - The application uses `document.write()` to dynamically insert user-controlled input (from the `storeId` parameter in the URL) into the DOM. Improper sanitization allows attackers to inject malicious HTML and JavaScript.
2. **Attack Workflow**:
    
    - **Input Reflection**: The `storeId` parameter is directly written into a `<select>` dropdown.
    - **Break Context**: Use a payload (`</select><img src=x onerror=alert()>`) to close the `<select>` tag and inject malicious elements.
    - **Trigger Execution**: The browser parses the injected HTML, triggering the `onerror` JavaScript event.
3. **Final Payload**:
    
    ```plaintext
    </select><img src=x onerror=alert()>
    ```
    
    - **`</select>`**: Closes the dropdown.
    - **`<img src=x onerror=alert()>`**: Injects an invalid image element that triggers the `alert()` function on error.
4. **Key Takeaway**:
    
    - DOM-based XSS occurs when user input is unsafely written to the DOM without sanitization, allowing attackers to inject arbitrary HTML and JavaScript.

---

## **🛠️ Lab Goal**

- **Objective**: Exploit a DOM-based XSS vulnerability to inject and execute JavaScript code, demonstrated by triggering an `alert()` function.

---

## **🚀 Solution Summary**

### **1️⃣ Identify the Reflection Point**

- The `storeId` parameter in the URL is reflected in the DOM via the following JavaScript code:
    
    ```javascript
    var store = (new URLSearchParams(window.location.search)).get('storeId');
    document.write('<option selected>' + store + '</option>');
    ```
    
- This code inserts the `storeId` value into an `<option>` tag in a `<select>` dropdown.

### **2️⃣ Test the Payload**

- Inject the following payload into the `storeId` parameter in the URL:
    
    ```plaintext
    </select><img src=x onerror=alert()>
    ```
    
- The payload:
    - Closes the `<select>` tag prematurely.
    - Injects an `<img>` tag with an invalid `src` attribute.
    - Triggers the `onerror` event to execute the `alert()` function.

### **3️⃣ Verify the XSS**

- After injecting the payload, the resulting DOM will look like this:
    
    ```html
    <select name="storeId">
      <option selected></select><img src=x onerror=alert()></option>
    </select>
    <img src=x onerror=alert()>
    ```
    
- The browser executes the `alert()` function when it encounters the invalid `src` in the `<img>` tag.

---

## **📌 Key Takeaways**

### **1️⃣ Why the Payload Works**

- **Breaking Out**: `</select>` closes the dropdown tag, allowing new elements to be injected.
- **Code Injection**: The `<img>` tag with an `onerror` event allows JavaScript execution.
- **Error Handling**: The invalid `src="x"` triggers the `onerror` event, executing the `alert()` function.

### **2️⃣ Why This Vulnerability Exists**

- The application directly inserts user input from the `storeId` parameter into the DOM using `document.write()`.
- No sanitization or validation is applied, enabling attackers to inject arbitrary HTML and JavaScript.

### **3️⃣ Secure Development Practices**

- Avoid using `document.write()` for dynamic content generation.
- Properly sanitize and escape all user inputs before inserting them into the DOM.
- Use Content Security Policy (CSP) headers to block inline scripts and events.

---

## **🔄 Steps to Complete the Lab**

### **1️⃣ Submit a Test Input**

- Add `storeId=test123` to the URL query string:
    
    ```plaintext
    https://YOUR-LAB-ID.web-security-academy.net/?storeId=test123
    ```
    
- Use **Burp Suite** to intercept and inspect the response.
- Confirm the input is reflected in the DOM:
    
    ```html
    <option selected>test123</option>
    ```
    

### **2️⃣ Inject the Payload**

- Modify the `storeId` parameter in the URL to:
    
    ```plaintext
    https://YOUR-LAB-ID.web-security-academy.net/?storeId=</select><img src=x onerror=alert()>
    ```
    
- Reload the page and observe the DOM changes:
    
    ```html
    <select name="storeId">
      <option selected></select><img src=x onerror=alert()></option>
    </select>
    ```
    

### **3️⃣ Verify the XSS**

- The browser parses the injected HTML.
- The invalid `src` triggers the `onerror` event, executing the `alert()` function.

---

## **💡 Explanation of Payload**
### **Real-World Implications**

- Attackers can use similar vulnerabilities to steal sensitive data, hijack sessions, or perform phishing attacks.

---

1. **What the JavaScript Does**:
    
    - It takes the `storeId` parameter from the URL:
        
        ```javascript
        var store = (new URLSearchParams(window.location.search)).get('storeId');
        ```
        
    - It generates a `<select>` dropdown menu and adds an `<option>` tag with the value of `storeId`:
        
        ```javascript
        document.write('<option selected>' + store + '</option>');
        ```
        
2. **How the Payload Works**:
    
    - The payload you provide:
        
        ```
        </select><img src=x onerror=alert()>
        ```
        
    - Breaks out of the intended structure:
        - `</select>` closes the `<select>` tag prematurely.
        - `<img src=x onerror=alert()>` injects an additional `<img>` tag that triggers JavaScript (`alert()`) when it encounters an error loading the `src` attribute.
3. **Injected HTML**: After injecting the payload, the final HTML looks like:
    
    ```html
    <select name="storeId">
        <option selected></select><img src=x onerror=alert()></option>
    </select>
    <img src=x onerror=alert()>
    ```
    
4. **Execution**:
    
    - The browser parses this HTML.
    - The `<img>` tag causes an error because `src="x"` is invalid.
    - The `onerror=alert()` attribute executes the `alert()` function.

---
### **Payload Breakdown**

1. **`</select>`**: Closes the dropdown element prematurely, breaking out of the intended structure.
2. **`<img src=x onerror=alert()>`**:
    - Creates an invalid image element.
    - Triggers the `onerror` event when the image fails to load.
    - Executes the `alert()` function.

### **Why This Works**

- The `document.write()` function inserts user-controlled input directly into the DOM without sanitization.
- The payload exploits this by injecting closing tags and JavaScript, effectively escaping the intended structure.

