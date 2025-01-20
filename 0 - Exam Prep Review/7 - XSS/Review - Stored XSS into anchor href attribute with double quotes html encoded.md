
---

# 🧪 **Lab: Stored XSS into Anchor `href` Attribute with Double Quotes HTML-Encoded**

## **💡 Quick Overview**

1. **Why This Vulnerability Exists**:
    
    - User input is reflected inside the `href` attribute of an anchor tag without proper validation or sanitization.
    - While double quotes are encoded to prevent breaking the HTML structure, certain payloads (like `javascript:`) do not rely on breaking out of quotes, enabling the XSS attack.
2. **Key Payload Explanation**:
    
    - The `javascript:` URI scheme is used to directly execute JavaScript code when a link is clicked.
    - Example payload:
        
        ```html
        <a href="javascript:alert(1)">Click me!</a>
        ```
        
        - **`javascript:`**: Tells the browser to treat the following text as executable JavaScript.
        - **`alert(1)`**: Executes a simple alert box, confirming XSS.
3. **How the Attack Works**:
    
    - Inject the `javascript:alert(1)` payload into the "Website" field of a comment.
    - When the comment is submitted, the payload is stored and reflected in the anchor tag (`href`) on the page.
    - Clicking the author link executes the JavaScript.
4. **Key Takeaway**:
    
    - This vulnerability highlights the danger of unsanitized input in HTML attributes and the power of the `javascript:` URI scheme to bypass encoding restrictions.

---

## **🛠️ Lab Goal**

- **Objective**: Exploit a stored XSS vulnerability by injecting JavaScript into the `href` attribute of a comment author's name, triggering an alert box when clicked.

---

## **🚀 Solution Summary**

### **1️⃣ Identify the Reflection Point**

- Post a comment with a random alphanumeric string in the "Website" field.
- Use **Burp Suite** to intercept the request and send it to **Repeater**.
- Submit the comment and view the page source to confirm the string is reflected in the anchor tag’s `href` attribute.

### **2️⃣ Test the Payload**

- Inject the following payload into the "Website" field:
    
    ```plaintext
    javascript:alert(1)
    ```
    
- Intercept the request in Burp Suite and forward it to the server.
- Confirm the payload is stored by viewing the page source.

### **3️⃣ Trigger the XSS**

- Right-click the comment author’s name, copy the link, and paste it into the browser address bar.
- Clicking the link or pressing Enter should trigger the `alert()` box.

---

## **📌 Key Takeaways**

### **1️⃣ Why `javascript:alert(1)` Works**

- **`javascript:`**: A URI scheme supported by browsers that executes JavaScript code directly.
- **No Quotes Needed**: Unlike other XSS payloads that break out of quotes, this payload is self-contained within the `href` attribute.

### **2️⃣ Why Other Payloads Fail**

- `<script>` tags are sanitized or encoded by the server.
- Double quotes and special characters are HTML-encoded, preventing traditional XSS injection.

### **3️⃣ Secure Development Practices**

- Validate and sanitize all user inputs.
- Restrict URI schemes in `href` attributes to safe options like `https:` or `mailto:`.
- Use a Content Security Policy (CSP) to block unsafe script execution.

---

## **🔄 Steps to Complete the Lab**

### **1️⃣ Submit a Test Comment**

- Navigate to the lab’s comment section.
- Submit a comment with a random string in the "Website" field (e.g., `test123`).
- View the page source to confirm the string is reflected in the `href` attribute.

### **2️⃣ Inject the Payload**

- Replace the random string with:
    
    ```plaintext
    javascript:alert(1)
    ```
    
- Intercept the submission request using **Burp Suite** and send it to **Repeater**.
- Modify the request to include the payload and forward it to the server.

### **3️⃣ Verify the Stored Payload**

- Reload the page and inspect the comment author's name.
- Confirm the `href` attribute contains the payload:
    
    ```html
    <a href="javascript:alert(1)">Comment Author</a>
    ```
    

### **4️⃣ Trigger the XSS**

- Click the author’s name or copy the link and paste it into the browser.
- Verify the `alert()` box appears.

---

## **💡 Explanation of Payload**

### **What is `javascript:`?**

- A **URI scheme** that allows JavaScript execution directly from a link.
- Supported by browsers to provide functionality like bookmarklets.

### **Why It Works**

- The `javascript:` scheme fits naturally into the `href` attribute without breaking the HTML structure.
- The application does not sanitize or restrict the `javascript:` scheme.

### **Key Components**

- **`javascript:`**: Executes inline JavaScript when the link is clicked.
- **`alert(1)`**: A harmless function used to demonstrate XSS.

---

## **📚 Why This Lab is Valuable**

- Demonstrates how simple HTML attribute injection can lead to stored XSS.
- Highlights the power and risks of the `javascript:` URI scheme.
- Reinforces the importance of input validation, sanitization, and CSP implementation.

---
