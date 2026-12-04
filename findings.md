# Security Assessment Findings - Task 3

## Finding 1: IDOR - Access Another User's Basket

**Description:** The API endpoint `/rest/basket/{id}` does not verify authorization. A user can access another user's shopping basket by changing the numeric ID.

**Steps to Reproduce:**
1. Login to Juice Shop and add an item to the basket.
2. Intercept the request `GET /rest/basket/6` using Burp Suite.
3. Send the request to Repeater and modify the ID to `1`.
4. The response returns another user's basket data (userId: 1).

**Evidence:** 
![Basket IDOR Exploit](./images/basket_idor.png)

**CVSS Score:** 6.5 (Medium) - Unauthorized access to other users' cart data.

---

## Finding 2: IDOR - Access Another User's Profile Data

**Description:** The endpoint `/api/Users/{id}` exposes other users' personally identifiable information (PII) without ownership verification.

**Steps to Reproduce:**
1. Login to Juice Shop.
2. Intercept the request `GET /api/Users/26` (your user ID) using Burp Suite.
3. Send to Repeater and change the ID to `1`.
4. The response contains another user's email and profile details.

**Evidence:**
![User IDOR Exploit](./images/user_idor.png)

**CVSS Score:** 7.1 (High) - Exposure of PII such as email addresses.
