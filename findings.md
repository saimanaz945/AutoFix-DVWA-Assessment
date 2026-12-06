# Security Assessment Report - AutoFix Workshop

## 1. Executive Summary

AutoFix Workshop requested a security assessment of its web-based booking system. The assessment focused on identifying Broken Access Control and Insecure Direct Object Reference (IDOR) vulnerabilities.

**Key Findings:**
- Two distinct IDOR vulnerabilities were identified in the Juice Shop application.
- An attacker could access other users' shopping baskets and view their email addresses through product reviews.
- A practical fix was demonstrated using a custom Flask application.

**Recommendation:**
It is highly recommended to implement strict server-side authorization checks to ensure users can only access their own data. Detailed remediation steps are provided in Section 3.

---

## 2. Technical Findings

### Finding 1: IDOR - Access Another User's Basket

**Description:** The API endpoint `/rest/basket/{id}` does not verify authorization. A logged-in user can access another user's shopping basket by simply changing the numeric ID in the URL.

**Steps to Reproduce:**
1. Login to Juice Shop and add an item to the basket.
2. Intercept the request `GET /rest/basket/6` using Burp Suite.
3. Send to Burp Repeater and modify the ID from `6` to `1`.
4. Send the request. The server returns basket data for `"userId": 1`.

**Evidence:** 
![Basket IDOR Exploit](./images/basket_idor_exploit.jpeg)

**CVSS Score:** 6.5 (Medium) - Unauthorized access to other users' cart data.

---

### Finding 2: IDOR - Access Other Users' Reviews (PII Exposure)

**Description:** The API endpoint `/rest/products/{id}/reviews` does not verify authorization. An attacker can access reviews posted by other users, exposing their email addresses (PII).

**Steps to Reproduce:**
1. Login to Juice Shop and go to any product's reviews.
2. Intercept the request `GET /rest/products/6/reviews` using Burp Suite.
3. Send to Burp Repeater and modify the ID from `6` to `1`.
4. Send the request. The response reveals `admin@juice-sh.op`.

**Evidence:**
![Reviews IDOR Exploit](./images/reviews_idor.jpeg)

**CVSS Score:** 5.3 (Medium) - Exposure of user email addresses (PII).

---

## 3. Remediation Plan

To fix the identified IDOR vulnerabilities:

1. **Implement Server-Side Authorization Checks:** Verify that the authenticated user has permission to access the requested resource.
2. **Use Indirect Object References:** Use random, unpredictable tokens (like UUIDs) instead of exposing database IDs.
3. **Enforce Least Privilege:** Ensure APIs return only necessary data and do not leak PII.

---

### Practical Fix Demonstration (Custom Flask App)

As recommended by my supervisor, since Juice Shop is a pre-built Docker image (black box), I built a small Flask app to demonstrate the fix practically.

**Before Fix (Vulnerable):**
1. I logged in as Alice (`/login/1`).
2. I requested Bob's record at `/api/record/2`.
3. The server returned Bob's private data without checking ownership.

![Flask IDOR Exploit](./images/before-fix.webp)
![Vulnerable Code](./images/before-fix-code.jpeg)



**After Fix (Secure):**
1. I added a server-side ownership check in the code:
   ```python
   if session['user_id'] != record_id:
       return jsonify({"error": "Forbidden: You don't own this record"}), 403
 2  ![the code which fix idor](./images/idor-fix-code.webp)
 3 ![after the idor fix result](./images/idor-fix.webp)
   **Video Demo:** [Click here to watch the IDOR Exploit & Fix Demo](
https://drive.google.com/file/d/1EQz4vi3Xtu9Cb6M8DM5RiWGenisJ8o6U/view?usp=drivesdk)
