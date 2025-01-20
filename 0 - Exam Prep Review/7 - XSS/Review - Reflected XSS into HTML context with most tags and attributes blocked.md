

---

# 🧪 **Lab: Reflected XSS into HTML Context with Most Tags and Attributes Blocked**

## **💡 Quick Overview**

1. **Key Concept**:
    
    - The lab's WAF filters common XSS tags and attributes but allows some to pass. By testing tags and attributes systematically, you can identify allowed combinations to craft a working payload.
2. **Attack Workflow**:
    
    - **Manual Testing**: Inject simple XSS payloads and observe the web app’s response (e.g., "tag not allowed").
    - **Fuzzing Tags**: Use **Burp Intruder** to identify an allowed tag (e.g., `<body>`).
    - **Attribute Testing**: Fuzz attributes to find a valid one (e.g., `onresize`).
    - **Final Payload**: Combine the tag and attribute in an iframe to auto-execute the `print()` function on the victim's browser without interaction.
3. **Final Payload**:
    
    ```html
    <iframe src="https://YOUR-LAB-ID.web-security-academy.net/?search=%22%3E%3Cbody%20onresize=print()%3E" onload=this.style.width='100px'>
    ```
    
4. **Key Takeaway**:
    
    - The WAF is ineffective if it misses lesser-known tags and attributes. Testing systematically exposes these gaps.

---

## **🛠️ Lab Goal**

- **Objective**: Exploit a reflected XSS vulnerability to bypass a WAF and execute the `print()` function.

---

## **🚀 Solution Summary**

### **1️⃣ Identify Reflection Point**

- Input `qwerty` into the search box.
- Confirm the input is reflected in the HTML response, such as within an `<h1>` tag.

### **2️⃣ Test Simple Payloads**

- Inject basic XSS payloads like `<script>alert(1)</script>` or `<img src=x onerror=alert(1)>`.
- Observe that the WAF blocks these attempts.

### **3️⃣ Fuzz Tags**

- Use **Burp Intruder** to test various HTML tags from the [XSS cheat sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet).
- Discover that `<body>` is an allowed tag with a **200 status code** response.

### **4️⃣ Fuzz Attributes**

- Modify the payload to test attributes on the `<body>` tag:
    
    ```html
    <body%20§§=1>
    ```
    
- Use Burp Intruder with event handlers like `onload`, `onerror`, and `onresize`.
- Identify `onresize` as an allowed event handler.

### **5️⃣ Craft the Final Payload**

- Combine the allowed `<body>` tag and `onresize` attribute in an iframe:
    
    ```html
    <iframe src="https://YOUR-LAB-ID.web-security-academy.net/?search=%22%3E%3Cbody%20onresize=print()%3E" onload=this.style.width='100px'>
    ```
    
- The iframe auto-executes the payload on the victim’s browser when loaded.

### **6️⃣ Deliver the Exploit**

- Use Burp Suite’s **exploit server** to send the crafted iframe payload to the victim.
- The victim’s browser executes `print()` when the iframe loads, completing the lab.

---

## **📌 Key Takeaways**

### **1️⃣ Why This Works**

- The WAF blocks common tags like `<script>` but overlooks less obvious ones like `<body>`.
- Event handlers like `onresize` bypass the filtering and allow execution.

### **2️⃣ Systematic Testing Workflow**

- Test for reflected inputs in the HTML response.
- Fuzz for allowed tags and attributes using tools like Burp Intruder.
- Combine allowed elements into a payload to bypass the WAF.

### **3️⃣ Best Practices for Secure Development**

- Use a strong Content Security Policy (CSP) to prevent XSS attacks.
- Validate and sanitize all user inputs before rendering them in the response.

---

## **🔄 Steps to Complete the Lab**

### **1️⃣ Generate Traffic**

- Visit the lab’s search page and input `qwerty` to trigger a reflected response.
- Confirm that input is reflected in the HTML response.

### **2️⃣ Test Basic Payloads**

- Inject common XSS payloads like `<script>alert(1)</script>`.
- Note that the WAF blocks these attempts.

### **3️⃣ Identify Allowed Tags**

- Use Burp Intruder to fuzz HTML tags from the XSS cheat sheet:
    - Inject `<§§>` into the reflected input.
    - Replace the marker with various tags (e.g., `<div>`, `<img>`, `<body>`).
    - Look for responses with a **200 status code**.
- Confirm that `<body>` is allowed.

### **4️⃣ Test Event Handlers**

- Use Burp Intruder to fuzz attributes on the `<body>` tag:
    - Modify the payload to `<body%20§§=1>`.
    - Replace the marker with event handlers like `onload`, `onerror`, and `onresize`.
    - Identify `onresize` as an allowed attribute.

### **5️⃣ Craft the Final Payload**

- Construct the iframe payload:
    
    ```html
    <iframe src="https://YOUR-LAB-ID.web-security-academy.net/?search=%22%3E%3Cbody%20onresize=print()%3E" onload=this.style.width='100px'>
    ```
    
- Test the payload in Burp Suite and ensure it works.

### **6️⃣ Deliver the Exploit**

- Host the payload on the Burp exploit server.
- Send the link to the victim. When they load the iframe, the `print()` function executes.

---

## **💡 Explanation of Payload**

### **Payload Components**

- **Tag (`<body>`)**: An allowed tag discovered through fuzzing.
- **Event Handler (`onresize`)**: An allowed attribute that executes when the element resizes.
- **Iframe**: Embeds the malicious payload and auto-triggers execution via `onload`.

### **How It Works**

- The iframe loads the crafted URL containing the `<body>` tag with the `onresize` attribute.
- When the iframe resizes (controlled by `onload`), the `print()` function executes in the victim's browser.

### **JavaScript Analogy**

This payload is equivalent to resizing a body element and calling a function:

```javascript
document.body.onresize = function() {
  print();
};
```

---

## **📋 Decision Tree for XSS Workflow**

1. **Reflection Check**: Confirm if input is reflected in the HTML response.
2. **Basic Payloads**: Test simple XSS payloads.
3. **Tag Testing**: Use Burp Intruder to identify allowed tags.
4. **Attribute Testing**: Fuzz attributes to find valid event handlers.
5. **Payload Construction**: Combine allowed tags and attributes into a working exploit.
6. **Delivery**: Host the payload and send it to the victim.

---

## **📚 Why This Lab is Valuable**

- Demonstrates how systematic testing can bypass WAF restrictions.
- Highlights the importance of testing lesser-known tags and attributes during XSS attacks.
- Emphasizes the need for a strong Content Security Policy (CSP) for secure web development.

---