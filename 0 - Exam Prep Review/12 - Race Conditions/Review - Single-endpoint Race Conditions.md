
---
# 🧪 Lab: Single-endpoint Race Conditions

Lab URL: [https://portswigger.net/web-security/race-conditions/lab-race-conditions-single-endpoint](https://portswigger.net/web-security/race-conditions/lab-race-conditions-single-endpoint)

## Lab Description

This lab's email change feature contains a race condition that enables you to associate an arbitrary email address with your account.  
Someone with the address `carlos@ginandjuice.shop` has a pending invite to be an administrator for the site, but they have not yet created an account. Any user who successfully claims this address will automatically inherit admin privileges.

### Objective

- Identify a race condition that lets you claim an arbitrary email address.
- Change your email address to `carlos@ginandjuice.shop`.
- Access the admin panel.
- Delete the user `carlos`.

You can log in to your account using the credentials: `wiener:peter`.

---

## PortSwigger Solution

### Predict a Potential Collision

1. Log in and attempt to change your email to `anything@exploit-<YOUR-EXPLOIT-SERVER-ID>.exploit-server.net`.
    - Observe that a confirmation email is sent to the provided email address, and you're prompted to click a unique link to confirm the change.
2. Complete the process and confirm your email address has been updated.
3. Submit two different emails in succession and check your email client.
4. If the first confirmation link becomes invalid, it indicates the server only stores one pending email address at a time, pointing to a race condition vulnerability.

### Benchmark the Behavior

1. Send the `POST /my-account/change-email` request to Burp Repeater.
2. Create a new tab group by selecting the request and clicking the `+` button.
3. Duplicate the request 9 times (total of 10 tabs).
4. Modify each request with a unique email address:
    - Example: `john1@exploit-...`, `john2@exploit-...`, up to `john10@exploit-...`.
5. Send the group sequentially to verify the behavior.
    - Observe a confirmation email for each request sent.

### Probe for Clues

1. Resend the group in parallel.
2. Check the email client.
    - Observe that some confirmation emails were sent to unintended addresses, indicating a race condition.

---

## Prove the Concept

1. Create a new group in Burp Repeater with two requests:
    - Request 1: Use an arbitrary email like `test@exploit-...`.
    - Request 2: Use the victim's email `carlos@ginandjuice.shop`.
2. Send the group in parallel and repeat the process multiple times to maximize the chance of winning the race condition.
3. Check your email client.
    - If the confirmation email sent to `test@exploit-...` contains a confirmation link for `carlos@ginandjuice.shop`, click it to confirm the change.
4. Return to the web app and refresh the "My Account" page.
    - Verify that your email has changed to `carlos@ginandjuice.shop`.
5. Access the admin panel and delete the user `carlos` to complete the lab.

---

## Explanation of the Race Condition

### Why This Worked

- The server processes multiple email change requests simultaneously.
- **Database Update Delay:** There is a slight delay between when the server receives a request and updates the database.
- Sending parallel requests exploits this delay, leading to multiple simultaneous updates that overwrite each other.

### Key Factors

- The server does not adequately lock database transactions during email updates.
- The confirmation process relies on a race condition to determine the email associated with the account.

---

## Tools and Commands Used

- Burp Suite: Proxy, Repeater, Group Tabs, Parallel Request Sending
- Key Concepts: Race Conditions, Email Verification

---

✅ Lab Completed Successfully!