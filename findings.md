
# Security Assessment Findings - Task 3

## Finding 1: IDOR - Access Another User's Basket

**Description:** The API endpoint `/rest/basket/{id}` does not verify authorization. A logged-in user can access another user's shopping basket by simply changing the numeric ID in the URL. This exposes sensitive data such as the victim's user ID and the items in their cart.

**Steps to Reproduce:**
1. Login to the Juice Shop application and add an item to the basket. 
2. The application assigns a basket ID to the user (in this case, ID `6`).
3. Intercept the request `GET /rest/basket/6` using Burp Suite.
4. Send the request to Burp Repeater.
5. Modify the ID in the URL from `6` to `1` (or any other number).
6. Send the request. The server responds with `"status": "success"` and returns the basket data for `"userId": 1`, including their product details.

**Evidence:** 

**1. HTTP History (Capturing the login and requests):**
![HTTP History](./images/http_history_login.jpeg)

**2. Normal Request (Accessing own basket with ID 6):**
![Normal Basket 6](./images/normal_basket_6.jpeg)

**3. IDOR Exploit (Accessing User 1's basket with ID 1):**
![IDOR Exploit](./images/basket_idor_exploit.jpeg)

**CVSS Score:** 6.5 (Medium) - This vulnerability allows unauthorized access to other users' cart data. While it may not expose critical PII directly in this endpoint, it breaks the principle of least privilege and exposes business/user data.

---

## Finding 2: IDOR - Access Other Users' Reviews (PII Exposure)

**Description:** The API endpoint `/rest/products/{id}/reviews` does not verify authorization for viewing reviews. An attacker can enumerate product IDs and access reviews posted by other users, which exposes their email addresses (Personally Identifiable Information - PII).

**Steps to Reproduce:**
1. Login to Juice Shop and navigate to any product's reviews section.
2. Intercept the request `GET /rest/products/6/reviews` using Burp Suite.
3. Send the request to Burp Repeater.
4. Modify the product ID from `6` to `1` in the URL.
5. Send the request. The response contains reviews authored by `admin@juice-sh.op`, revealing the admin's email address.

**Evidence:**
![Reviews IDOR Exploit](./images/reviews_idor.jpeg)

**CVSS Score:** 5.3 (Medium) - Exposure of user email addresses (PII) through IDOR, which can lead to phishing attacks or spam.
