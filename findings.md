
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

## Finding 2: IDOR - Access Another User's Profile Data (TODO)

*(Note: I will add the second finding here once I confirm the User API IDOR).*
