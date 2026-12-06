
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
---

## 3. Remediation Plan

To fix the identified IDOR vulnerabilities, the following steps must be taken:

1. **Implement Server-Side Authorization Checks:** The server must verify that the authenticated user has permission to access the requested resource. For example, before returning a basket, check if `session.user_id == basket.user_id`.
2. **Use Indirect Object References:** Instead of exposing database IDs (like `1`, `2`, `6`) in URLs, use random, unpredictable tokens (like UUIDs) that are mapped to the user's session.
3. **Enforce Least Privilege:** Ensure that APIs return only the data necessary for the specific user and do not leak PII like email addresses unnecessarily.

---

### Practical Fix Demonstration (Custom Flask App)

As recommended by my supervisor, since the Juice Shop is a pre-built Docker image (a "black box") and cannot be patched directly, I built a small custom Flask application to demonstrate the exploit and the fix practically.

**App Structure:**
- The app contains a single API endpoint (`/api/record/<id>`) that returns a user record based on the requested ID.
- It uses Flask's `session` to simulate a real login, so the "logged-in user" is not a hardcoded ID.
- There are two users in the mock database: Alice (ID 1) and Bob (ID 2).

**Before Fix (Vulnerable):**
1. I logged in as Alice (`/login/1`).
2. I requested Bob's record by changing the URL to `/api/record/2`.
3. The server returned Bob's private data without checking ownership. This confirmed the IDOR vulnerability.
4. ![code with idor](./images/before-fix-code.jpeg)
5. ![exploit idor result](./images/before-fix.webp)

**After Fix (Secure):**
1. I added a server-side ownership check in the code:
   ```python
   if session['user_id'] != record_id:
       return jsonify({"error": "Forbidden: You don't own this record"}), 403
 2  ![the code which fix idor](./images/idor-fix-code.webp)
 3 ![after the idor fix result](./images/idor-fix.webp)
   **Video Demo:** [Click here to watch the IDOR Exploit & Fix Demo](
https://drive.google.com/file/d/1EQz4vi3Xtu9Cb6M8DM5RiWGenisJ8o6U/view?usp=drivesdk)
