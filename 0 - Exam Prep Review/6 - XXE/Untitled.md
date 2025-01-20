
---

# **📦 Lab: Exploiting XInclude to Retrieve Files**

## **💡 Quick Overview**

1. **What is the Objective?**
    
    - Exploit an **XInclude injection** vulnerability to retrieve the server's `/etc/passwd` file.
2. **How Does It Work?**
    
    - **XInclude** allows XML documents to include external resources via `<xi:include>`.
    - By injecting a malicious payload, we can trick the server into reading and including sensitive files in its response.
3. **Payload Explanation**:
    
    - The payload uses the `xi` namespace for XInclude and specifies the file to be read:
        
        ```xml
        <foo xmlns:xi="http://www.w3.org/2001/XInclude">
          <xi:include parse="text" href="file:///etc/passwd"/>
        </foo>
        ```
        
        - **Namespace (`xmlns:xi`)**: Activates XInclude processing.
        - **`<xi:include>`**: Executes the inclusion.
        - **`parse="text"`**: Reads the file as plain text.
        - **`href="file:///etc/passwd"`**: Points to the file to retrieve.
4. **JavaScript Analogy**:  
    This payload behaves similarly to a JavaScript method call:
    
    ```javascript
    xi.include({
      parse: "text",
      href: "file:///etc/passwd"
    });
    ```
    
    - **`xi` acts like an object**, representing the XInclude namespace.
    - **`<xi:include>` calls a method**, pulling in the specified file as plain text.

1. **Key Takeaway**:
    
    - XInclude provides a powerful mechanism for file inclusion, which can be exploited if not securely configured.

---

## **🛠️ Lab Goal**

- **Objective**: Retrieve the contents of `/etc/passwd` using an XInclude injection.

---

## **🚀 Solution Summary**

### **1️⃣ Generate Traffic**

- Navigate to the product page and click **"View Stock"**.
- Use **Burp Suite** to intercept the `POST /product/stock/` request.

### **2️⃣ Identify the Vulnerable Parameter**

- Inspect the `productId` parameter in the intercepted request:
    
    ```plaintext
    productId=2&storeId=1
    ```
    

### **3️⃣ Modify the Payload**

- Replace the `productId` parameter with the following XInclude payload:
    
    ```xml
    <foo xmlns:xi="http://www.w3.org/2001/XInclude">
      <xi:include parse="text" href="file:///etc/passwd"/>
    </foo>
    ```
    

### **4️⃣ Send the Request**

- Submit the modified request using **Repeater**.
- Check the response for the `/etc/passwd` file contents.

### **5️⃣ Verify Completion**

- The lab is solved once the server responds with the `/etc/passwd` file, showing lines like:
    
    ```plaintext
    root:x:0:0:root:/root:/bin/bash
    bin:x:1:1:bin:/bin:/sbin/nologin
    ```
    

---

## **📌 Key Takeaways**

### **1️⃣ Why This Works**

- **Namespace Activation**: The `xmlns:xi` attribute enables XInclude processing.
- **File Inclusion**: The `<xi:include>` tag with `href="file:///etc/passwd"` fetches the file.

### **2️⃣ Important Payload Components**

- **Namespace (`xmlns:xi`)**: Required to define the XInclude functionality.
- **`href`**: Points to the file to retrieve.
- **`parse="text"`**: Ensures the file is included as plain text.

### **3️⃣ Best Practices to Prevent XInclude Injection**

- Disable XInclude processing in XML parsers.
- Sanitize all user inputs to prevent injection attacks.

---

## **📦 Step-by-Step Solution**

### **1️⃣ Generate Traffic**

- Visit a product page on the application and click **"View Stock"**.
- Intercept the `POST /product/stock/` request in **Burp Suite**:
    
    ```plaintext
    POST /product/stock/
    Host: target.com
    Content-Type: application/x-www-form-urlencoded
    
    productId=2&storeId=1
    ```
    

### **2️⃣ Modify the Request**

- Replace the `productId` with the XInclude payload:
    
    ```xml
    productId=<foo xmlns:xi="http://www.w3.org/2001/XInclude">
      <xi:include parse="text" href="file:///etc/passwd"/>
    </foo>&storeId=1
    ```
    

### **3️⃣ Send the Modified Request**

- Submit the request using **Repeater**.
- Check the server’s response for the `/etc/passwd` file contents.

### **4️⃣ Verify Completion**

- Confirm the lab is solved when the server displays the `/etc/passwd` content.

---

## **📖 Key Concepts**

### **What is XInclude?**

- A feature of XML that allows inclusion of external resources using the `<xi:include>` tag.

### **How the Payload Works**

- **Namespace Activation**: The `xmlns:xi` attribute enables the use of `<xi:include>`.
- **Inclusion Directive**: The `<xi:include>` tag fetches the file specified in `href`.
- **Plain Text Parsing**: The `parse="text"` attribute ensures the file is read as plain text.

### **Real-World Implications**

- XInclude can be abused to read sensitive files on the server if proper input validation and XML parsing restrictions are not in place.

---
