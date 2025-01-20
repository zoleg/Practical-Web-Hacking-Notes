
---

# 🧪 Lab: Limit Overrun Race Conditions

**🔗 Lab URL:** [PortSwigger Academy - Race Conditions](https://portswigger.net/web-security/race-conditions/lab-race-conditions-limit-overrun)

---

## **🎯 High-Level Summary**

### **✅ Objective:**

Exploit a race condition vulnerability to apply the **PROMO20** coupon multiple times and purchase the **Lightweight L33t Leather Jacket** for a significantly reduced price.

### **🛠️ Key Techniques & Concepts:**

- **Race Conditions:** Exploiting timing issues where multiple simultaneous requests bypass server-side restrictions.
- **Parallel Requests:** Sending concurrent requests to trigger inconsistent server behavior.
- **Coupon Exploitation:** Reapplying the same discount code due to poor transaction locking.

### **⚠️ What Makes This Vulnerable?**

- The server doesn't enforce proper state locking during the application of a discount code, allowing multiple applications if requests are processed simultaneously.

---

## **✅ PortSwigger Solution**

### **1. Initial Setup:**

1. **Log in** with the credentials:
    
    ```
    Username: wiener  
    Password: peter
    ```
    
2. Add the **Lightweight L33t Leather Jacket** to your cart.
    
3. Apply the **PROMO20** coupon once using the provided form.
    
4. Observe that the coupon is applied successfully, reducing the price by 20%.
    

---

### **2. Analyze and Test Coupon Behavior:**

1. **Identify Endpoints:**
    
    - Use **Burp Suite** to capture and analyze the request when applying the coupon:
        
        ```
        POST /cart/coupon
        Content-Type: application/json
        {
            "coupon": "PROMO20",
            "csrf": "<CSRF_TOKEN>"
        }
        ```
        
    - Reapplying the coupon returns the message:
        
        ```
        {"error": "Coupon already applied"}
        ```
        
2. **Sequential Testing:**
    
    - Send the `POST /cart/coupon` request to **Repeater**.
    - Test sending requests one after another. Only the first request succeeds, and the rest fail.

---

### **3. Prepare Parallel Requests for Race Condition:**

1. **Remove the Coupon:**
    
    - Reset the cart by removing all items and re-adding the jacket.
    - Ensure no coupon is applied.
2. **Set Up Repeater Tabs:**
    
    - Send the `POST /cart/coupon` request to **Repeater**.
    - Duplicate the request **15 times** in separate tabs.
3. **Group Requests:**
    
    - In **Repeater**, create a **Tab Group** named `Race Condition`.
    - Add all 15 tabs to the group.

---

### **4. Execute the Race Condition Attack:**

1. **Send Requests in Parallel:**
    
    - Use **Burp Suite’s Single Group in Parallel** feature to send all requests simultaneously.
2. **Observe Results:**
    
    - Refresh the cart and verify that multiple discounts have been applied, significantly reducing the item's price.

---

### **5. Complete the Lab:**

1. **Purchase the Jacket:**
    - With the reduced price, place the order successfully to complete the lab.

✅ **Lab Completed Successfully!**

---

## **📖 Explanation of Payloads and Techniques**

### **Why the Race Condition Works:**

1. **State Management Issue:**
    
    - The server processes each request independently without locking the session state. This creates a window of opportunity where multiple requests can simultaneously apply the same coupon.
2. **Concurrency Exploitation:**
    
    - Parallel requests exploit the timing gap between validation and state update.

### **Key Vulnerability:**

- **POST /cart/coupon** allows multiple discount applications if processed concurrently.

---

## **🛠️ Tools and Commands**

- **Burp Suite Features:**
    - **Proxy:** To capture and analyze HTTP requests.
    - **Repeater:** For testing sequential and parallel requests.
    - **Tab Grouping and Parallel Sending:** Used to trigger the race condition.

---

### **Sample Request:**

```http
POST /cart/coupon
Content-Type: application/json

{
    "coupon": "PROMO20",
    "csrf": "<CSRF_TOKEN>"
}
```

---

## **🚩 Key Takeaways**

1. **Identify State Management Issues:**
    - Look for endpoints where server actions are limited (e.g., coupons, inventory).
2. **Sequential Testing:**
    - Test the behavior of endpoints manually before attempting parallel attacks.
3. **Parallel Exploitation:**
    - Use parallel request sending to exploit race conditions.
4. **Mitigation:**
    - Implement server-side state locking or idempotency checks to prevent race conditions.