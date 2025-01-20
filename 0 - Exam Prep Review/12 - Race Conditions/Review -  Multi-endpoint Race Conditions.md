
# 🧪 Lab: Multi-endpoint Race Conditions

Lab URL: [https://portswigger.net/web-security/race-conditions/lab-multi-endpoint](https://portswigger.net/web-security/race-conditions/lab-multi-endpoint)

## Lab Description

This lab's purchasing flow contains a race condition that enables you to purchase items for an unintended price. To solve the lab, successfully purchase a **Lightweight L33t Leather Jacket**.

Credentials:

- Username: `wiener`
- Password: `peter`

---

## PortSwigger Solution Steps

### Predict a Potential Collision

1. Log in using the provided credentials and purchase a gift card to observe the purchasing flow.
2. Identify key endpoints:
    - `POST /cart` for adding items to the cart.
    - `POST /cart/checkout` for submitting the order.
3. Examine cart management:
    - Add a gift card to the cart and send a `GET /cart` request to Burp Repeater.
    - Test the request with and without the session cookie:
        - Without the cookie, the cart is empty.
        - Indicates cart data is server-side and tied to the session ID.
4. Assess race condition potential:
    - Validation and confirmation occur within the same request/response cycle.
    - Race conditions may occur between order validation and checkout.

---

### Benchmark the Behavior

1. Send `POST /cart` and `POST /cart/checkout` to Burp Repeater.
2. Group the requests:
    - Right-click and choose "Add to Group."
3. Test sequential requests:
    - Send the requests in sequence to observe any delay.
4. Simulate network delay:
    - Add a `GET /` request before the others to simulate delay.
    - Send the requests in sequence again and observe behavior.
5. Modify the payload:
    - Change the `productId` from `2` (gift card) to `1` (leather jacket).
    - Test the modified requests sequentially and confirm failure due to insufficient funds.

---

### Prove the Concept

1. Prepare the cart:
    - Remove the leather jacket and add another gift card.
2. Send requests in parallel:
    - Use Burp's parallel request mode to send `POST /cart` and `POST /cart/checkout` simultaneously.
3. Review the responses:
    - If the order is rejected, repeat the process as race conditions can be unpredictable.
    - When the response returns `200 OK`, the leather jacket has been purchased successfully, completing the lab.

---

## Instructor Solution Walkthrough

1. Purchase a gift card:
    - Log in and add a gift card to the cart to reduce the store balance from **100 to 90**.
2. Identify key requests:
    - `POST /cart` with body:
        
        ```json
        productId=2&redirect=PRODUCT&quantity=1
        ```
        
    - `POST /cart/checkout` with CSRF token.
3. Send requests to Repeater:
    - Send `/cart` and `/cart/checkout` to Repeater for modification.
4. Modify the payload:
    - Change `productId` from `2` (gift card) to `1` (leather jacket).
5. Create a Repeater group:
    - Group the two requests under "Jacket."
6. Prepare the cart:
    - Add another gift card to the cart to ensure it's ready.
7. Send parallel requests:
    - Use parallel request mode to send the grouped requests.
8. Verify success:
    - If the order fails due to insufficient funds, repeat the steps until successful.

---

## Explanation of the Race Condition and Payload

### Why the Attack Works

- The server validates the cart contents and checks the balance.
- A race condition occurs when two simultaneous requests are processed before the balance is fully validated.

### Key Payload Components

- `POST /cart`:
    
    ```json
    productId=1&redirect=PRODUCT&quantity=1
    ```
    
    Adds the leather jacket to the cart.
- `POST /cart/checkout`: Submits the checkout process.

By sending both requests together in parallel, the server processes them before fully validating the balance, allowing the order to complete despite insufficient funds.

---

## Tools and Commands Used

- Burp Suite: Proxy, Repeater, Tab Grouping
- Parallel Request Mode: Used to exploit race conditions.

---

## Key Takeaways

- Identify endpoints with restrictions or limits.
- Exploit race conditions by sending parallel requests.
- Repeatedly send requests to improve the likelihood of bypassing server-side validation.

✅ Lab Completed Successfully! 🎉

This is considered a **multi-step race condition** because it involves exploiting the interaction between two separate requests (`POST /cart` and `POST /cart/checkout`):

1. **`POST /cart` adds an item to the cart.**
2. **`POST /cart/checkout` processes the payment and completes the purchase.**

The race condition occurs because both requests are sent simultaneously in parallel, and the server doesn’t handle the state updates (e.g., cart validation and balance checking) properly between the two steps. This allows the checkout to succeed even when funds are insufficient.

### Why It’s Tricky During a Pen Test

- It requires **identifying multiple related endpoints** (e.g., cart and checkout).
- You need to think about **timing and state dependency** to exploit the gap between adding items and validating the balance.


In essence, it's about finding **linked actions** where the server doesn’t lock or validate the state properly during concurrent requests.